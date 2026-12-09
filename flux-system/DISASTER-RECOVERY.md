# Backup and Disaster Recovery

## What is protected

| Tier | Data | Mechanism | Schedule (cluster local time, UTC+3) | Retention |
|------|------|-----------|-------------------|-----------|
| 1 | Forgejo database (`forgejo-k8s/forgejo-db`) | CloudNativePG Barman Cloud plugin: continuous WAL archiving plus `ScheduledBackup/forgejo-db-daily` base backups | WAL at least every 30 min, base backup 04:00 | 14-day recovery window |
| 1 | Forgejo repositories (`gitea-shared-storage`) | Longhorn `backup-daily-critical-keep14` + `backup-weekly-keep4` | daily 02:00, Sunday 01:00 | 14 daily + 4 weekly |
| 1 | Vaultwarden data and PostgreSQL (`vaultwarden-data-pvc`, `database-vaultwarden-postgresql-0`) | Longhorn `backup-daily-critical-keep14` + weekly | daily 02:00, Sunday 01:00 | 14 daily + 4 weekly |
| 2 | Nextcloud files and PostgreSQL (`nextcloud-nextcloud`, `data-nextcloud-postgresql-0`) | Longhorn `backup-daily-standard-keep7` + weekly | daily 02:30, Sunday 01:00 | 7 daily + 4 weekly |
| 2 | AdGuard Home, CommaFeed (files and PostgreSQL), Jellyfin config, Grafana, Forgejo database volume (secondary copy) | Longhorn `backup-weekly-keep4` | Sunday 01:00 | 4 weekly |
| 3 | Forgejo runner data | Longhorn `backup-weekly-keep4` (labels in `l5-applications/forgejo-runner.yaml`) | Sunday 01:00 | 4 weekly |
| 3 | VictoriaMetrics TSDB | Longhorn `backup-weekly-keep4` (labels set on the Longhorn volume only, not in Git) | Sunday 01:00 | 4 weekly |
| 3 | Attic metadata and cache signing keys (`attic-data`) | none; see "Attic after recovery" | - | - |

`snapshot-delete-weekly-keep1` (Monday 03:00) keeps one local Longhorn snapshot
per volume. It does not touch backups in the backup store.

Longhorn group membership is declared on the PVCs in `layers/l7-backup` (and
on `forgejo-runner-data` in `l5-applications`). With
`recurring-job.longhorn.io/source: enabled`, Longhorn replaces the volume's
recurring-job labels with the PVC's, so every PVC there must list all of its
groups. Never add a RecurringJob to the `default` group: Longhorn puts every
volume without recurring-job labels into it, including scratch volumes.

## Where backups live

All backups go to the `cluster-backup` bucket on Garage 2.6.0 running on the
Raspberry Pi `pi` (10.10.20.10) at home, outside the Hetzner cluster:

- Longhorn: `s3://cluster-backup@garage/` under `backupstore/`, credential
  `longhorn-system/cluster-key`.
- CloudNativePG: `s3://cluster-backup/cnpg/forgejo-db/`, the same credential
  mirrored to `forgejo-k8s/cluster-key` by reflector.

Limits of this destination: one node, one microSD card, Garage
`replication_factor = 1`, no encryption at rest, no object lock. Losing the Pi
or its card loses every backup. A credential leak allows deleting all backups.

The bootstrap copy of `cluster-key` (`longhorn/.garage-creds.env`) is kept on
the ThinkPad, not in Git.

## Checking that backups run

- Longhorn: the Backup page of the Longhorn UI, or
  `kubectl get backups.longhorn.io -n longhorn-system` (state `Completed`).
- Forgejo database: `kubectl get cluster forgejo-db -n forgejo-k8s` must show
  `ContinuousArchiving` `True`; `kubectl get objectstore forgejo-db-backup -n
  forgejo-k8s -o yaml` shows `firstRecoverabilityPoint` and
  `lastSuccessfulBackupTime`; `kubectl get backups.postgresql.cnpg.io -n
  forgejo-k8s` lists the daily base backups.

If Garage is unreachable, PostgreSQL keeps unarchived WAL on the 8Gi
`forgejo-db` volume: at `archive_timeout: 30min` that is about 0.85 GB a day,
so the volume fills after roughly a week.

## Before a disaster

Recovery needs material that is not in Git, and most of it is not in the
backups on `pi` either. Check these points regularly and after changing any
of them. Record where each copy is kept, never its value.

- [ ] Every env file of the eight bootstrap directories (recovery step 1.3)
  and the value of every Secret marked "manual" in
  `layers/l2-sops-secrets/README.md` has a copy that survives the loss of
  the cluster.
- [ ] The original Attic JWT signing key (`attic/.token.env`) and the Attic
  Garage key (`attic/.s3.env`) each have an independently recoverable copy:
  it is kept outside the cluster, only its owners can read it, and it has
  been read back from where it is kept. Status on 2026-12-09: not
  confirmed; see "Attic keys and tokens".
- [ ] Decide whether the Longhorn backups of `gitea-shared-storage` on `pi`,
  the only known copies of Forgejo's `SECRET_KEY` outside the cluster, are
  enough; see "Forgejo secrets after recovery".

While the cluster runs, the live Secrets and Forgejo's `app.ini` still hold
these values, so a missing copy can still be made. After losing the cluster,
only the copies made before remain.

## Recovery order after losing the cluster

Flux fetches this repository from the in-cluster Forgejo, so it cannot deploy
anything until Forgejo is back. Work from a local clone of this repository
and run the commands below from its root.

1. Rebuild the cluster, then create the namespaces and the bootstrap Secrets
   as described in "Recovery step 1: namespaces and Secrets" below.
2. In the local clone, switch `layers/l4-prerequisites/forgejo-db.yaml` from
   `bootstrap.initdb` to `bootstrap.recovery` (see "Forgejo database
   recovery" below). Set `recoveryTarget.targetTime` to the
   `backupCreatedAt` of the `gitea-shared-storage` backup you will restore, so
   the database and the repositories describe the same moment. Commit it.
3. Apply `l1`, `l3` and `l4` from the local clone, each layer after the
   previous one is ready (`l2-namespaces` was applied in step 1;
   `l2-sops-secrets` is empty):

   ```sh
   kubectl apply -k flux-system/layers/l1-node-network/
   kubectl -n kube-system rollout status daemonset/tailscale-mss-clamp --timeout=5m
   kubectl apply -f flux-system/sources.yaml
   kubectl apply -k flux-system/layers/l3-storage/
   kubectl -n flux-system wait helmrelease/longhorn --for=condition=Ready --timeout=20m
   kubectl apply -k flux-system/layers/l3-platform/
   kubectl -n flux-system wait helmrelease --all --for=condition=Ready --timeout=20m
   kubectl -n longhorn-system annotate secret cluster-key kubectl.kubernetes.io/last-applied-configuration-
   kubectl apply -k flux-system/layers/l4-prerequisites/
   kubectl -n longhorn-system annotate secret cluster-key kubectl.kubernetes.io/last-applied-configuration-
   kubectl apply -k longhorn/
   kubectl -n longhorn-system get secret cluster-key
   kubectl -n forgejo-k8s get secret cluster-key
   ```

   The two `annotate` commands protect `cluster-key`.
   `l4-prerequisites/forgejo-db-backup.yaml` contains a `cluster-key` with
   annotations only, which Flux merges into the existing Secret
   (`kustomize.toolkit.fluxcd.io/ssa: Merge`). `kubectl apply` instead
   deletes every field that is in the object's
   `kubectl.kubernetes.io/last-applied-configuration` annotation but missing
   from the applied file (`--server-side` too, once it has taken over the
   fields of the earlier client-side apply). After `kubectl apply -k
   longhorn/` in step 1, that would delete the Secret's data. Removing the
   annotation first leaves nothing to delete; applying `longhorn/` again
   afterwards records its configuration again, so a later `kubectl apply -k
   longhorn/` keeps the reflector annotations.

   The `kubectl apply` after each `annotate` warns that
   `secrets/cluster-key` is missing the
   `kubectl.kubernetes.io/last-applied-configuration` annotation; that is
   expected. If a command fails, fix the cause and run the whole block
   again. Never run `kubectl apply -k flux-system/layers/l4-prerequisites/`
   on its own after `kubectl apply -k longhorn/`: it deletes the data. Run
   the whole block again to restore it; `kubectl apply -k longhorn/` alone
   would restore the data but remove the annotations.

   Both `get` commands must show `DATA` `3`. The `forgejo-k8s` copy is made
   by reflector, and the database recovery reads it; repeat the command until
   it appears. In the Longhorn UI, check that the backup target is available
   and lists the backup volumes.
4. Restore the Tier 1 and Tier 2 volumes in the Longhorn UI ("Restore", then
   "Create PV/PVC" with the original namespace and PVC name) before
   `l5-applications` is applied; the Helm charts otherwise create new, empty
   PVCs. Take each application's volumes from the same nightly run (adjacent
   `backupCreatedAt` values). Forgejo must never start on an empty
   `gitea-shared-storage`: it would write a new `app.ini` with a new
   `SECRET_KEY` (see "Forgejo secrets after recovery").
5. Apply `l5-applications` (`kubectl apply -k
   flux-system/layers/l5-applications/`), check that Forgejo serves this
   repository and push the local commits. Then run `kubectl apply -k
   flux-system/`: it adds the `flux-system` GitRepository, which needs
   `forgejo-flux-runtime`, and the layer Kustomizations, and Flux takes over
   from the pushed commit, the one with `bootstrap.recovery`.
6. In Forgejo, run the admin task "Garbage collect all repositories". It
   rewrites commit-graph files; the 2026-12-05 test restore found one
   repository whose commit-graph listed commits no longer in its object
   store, while all objects were intact.
7. Nextcloud: run `occ files:scan --all` in the Nextcloud pod.
8. Check that Forgejo can still decrypt its Actions secrets (see "Forgejo
   secrets after recovery"); step 4 of "Attic after recovery" depends on
   the result.
9. Tier 3 volumes can start empty. Attic then needs the steps in "Attic
   after recovery".

Longhorn backups of different volumes are taken minutes apart and are
crash-consistent per volume only. Vaultwarden, Nextcloud and CommaFeed
PostgreSQL volumes are restored as crash-consistent data directories;
PostgreSQL replays its own WAL on start.

## Recovery step 1: namespaces and Secrets

None of the eight bootstrap directories creates its namespace, and `kubectl
apply` of a namespaced object fails with `namespaces "<name>" not found`
while the namespace is missing. Run 1.1 to 1.4 in this order; every command
can be repeated safely.

| Directory | Secrets | Namespace | Namespace created by | First needed by |
|-----------|---------|-----------|----------------------|-----------------|
| `cert-manager/` | `cloudflare-api-token-secret` | `kube-system` | the cluster | `l4` (ClusterIssuer) |
| `longhorn/` | `cluster-key` | `longhorn-system` | `l2-namespaces` | `l3-storage` (backup target), `l4` (reflector copy) |
| `forgejo/` | `db-secret`, `forgejo-admin-secret` | `forgejo-k8s` | `l2-namespaces` | `l4` (`db-secret`, database recovery), `l5` |
| `nextcloud/` | `nextcloud-app-secret`, `nextcloud-db-secret` | `nextcloud-k8s` | `l2-namespaces` | `l5` |
| `metrics/` | `vm-grafana` | `metrics-k8s` | `l2-namespaces` | `l5` |
| `commafeed/` | `commafeed-postgresql` | `commafeed-k8s` | `l2-namespaces` | `l5` |
| `vaultwarden/` | `vaultwarden-postgresql` | `vaultwarden-k8s` | `l2-namespaces` | `l5` |
| `attic/` | `attic-secret` | `attic-k8s` | `l2-namespaces` | `l5` |
| manual | `forgejo-runner-secret`, `flake-bot-deploy-key`, `shark-renovate-token`, `shark-github-token` | `forgejo-k8s` | `l2-namespaces` | `l5` |
| manual | `forgejo-flux-runtime` | `flux-system` | `gotk-components.yaml` | step 5 |

### 1.1 Create the namespaces

`flux-system/gotk-components.yaml` (the output of `flux install --export`)
installs the Flux controllers and CRDs, which step 3 needs, and creates
`flux-system`. `l2-namespaces` creates every other namespace of this
repository. `kube-system` exists in every cluster.

```sh
kubectl apply -f flux-system/gotk-components.yaml
kubectl apply -k flux-system/layers/l2-namespaces/
```

### 1.2 Check the namespaces

Each one must be listed as `Active`. A `NotFound` error names a missing one;
do not continue until it exists.

```sh
kubectl get namespace kube-system flux-system longhorn-system forgejo-k8s \
  nextcloud-k8s metrics-k8s commafeed-k8s vaultwarden-k8s attic-k8s
```

### 1.3 Create the Secrets

Copy the env files back from their off-cluster copies (see "Before a
disaster") under the names each `kustomization.yml` lists. The directories
do not depend on each other. If an env file is missing, `kubectl apply -k`
fails before it applies anything.

```sh
kubectl apply -k cert-manager/
kubectl apply -k longhorn/
kubectl apply -k forgejo/
kubectl apply -k nextcloud/
kubectl apply -k metrics/
kubectl apply -k commafeed/
kubectl apply -k vaultwarden/
kubectl apply -k attic/
```

Then create the Secrets marked "manual" in
`layers/l2-sops-secrets/README.md`, with the keys listed there. For
`attic-secret`, see "Attic after recovery".

### 1.4 Check the Secrets

`kubectl describe` lists each key of a Secret with its size in bytes. It
prints a value only for the `token` key of a service-account-token Secret,
which none of these is. The `secret/<name>` form makes a missing Secret an
error instead of a search for names that start with it. Compare the keys
with `layers/l2-sops-secrets/README.md`. `0 bytes` is an empty value, which
only `ldap-toml` may have.

```sh
kubectl -n kube-system describe secret/cloudflare-api-token-secret
kubectl -n longhorn-system describe secret/cluster-key
kubectl -n forgejo-k8s describe secret/db-secret secret/forgejo-admin-secret \
  secret/forgejo-runner-secret secret/flake-bot-deploy-key \
  secret/shark-renovate-token secret/shark-github-token
kubectl -n nextcloud-k8s describe secret/nextcloud-app-secret
kubectl -n nextcloud-k8s describe secret/nextcloud-db-secret
kubectl -n metrics-k8s describe secret/vm-grafana
kubectl -n commafeed-k8s describe secret/commafeed-postgresql
kubectl -n vaultwarden-k8s describe secret/vaultwarden-postgresql
kubectl -n attic-k8s describe secret/attic-secret
kubectl -n flux-system describe secret/forgejo-flux-runtime
```

Then continue with recovery step 2.

## Forgejo database recovery

Recover into a cluster that archives under a new `serverName`, so it never
writes into the archive it is reading from:

```yaml
spec:
  bootstrap:
    recovery:
      source: forgejo-db
      database: forgejo
      owner: forgejo
      secret:
        name: db-secret
      recoveryTarget:
        targetTime: "<UTC timestamp>"
  externalClusters:
    - name: forgejo-db
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters:
          barmanObjectName: forgejo-db-backup
          serverName: forgejo-db
  plugins:
    - name: barman-cloud.cloudnative-pg.io
      isWALArchiver: true
      parameters:
        barmanObjectName: forgejo-db-backup
        serverName: forgejo-db-r1
```

Later recoveries must read from the new `serverName`. Retention no longer
prunes the old `forgejo-db` archive; remove it once the new one has a
recovery window you trust.

## Forgejo secrets after recovery

Checked against Forgejo 17.0.2 (`image.tag` in
`layers/l5-applications/forgejo.yaml`) and its Helm chart 17.3.3 (`tag` of
the `forgejo` OCIRepository in `sources.yaml`).

| Material | Stored in | Restored by |
|----------|-----------|-------------|
| Actions secrets, TOTP secrets and other data encrypted with keys derived from `SECRET_KEY`; runner registration tokens | the `forgejo-db` database | the database recovery (steps 2 and 3) |
| `[security] SECRET_KEY`, from which the encryption keys are derived | `app.ini` (`/data/gitea/conf/app.ini`) on `gitea-shared-storage` | the Longhorn restore (step 4) |
| The registration token the runner uses | `forgejo-runner-secret` | step 1.3, from its off-cluster copy |
| The runner's own credentials (`/data/.runner`) | `forgejo-runner-data` (Tier 3) | its weekly backup, or the runner registers again |

Forgejo encrypts each Actions secret and each TOTP secret with a key derived
from `SECRET_KEY` and bound to its database row. It derives further keys
from `SECRET_KEY` for encrypted data in the `webhook`, `push_mirror` and
`mirror` tables and in pending repository migrations. Restoring the
database alone therefore does not make any of them usable: Forgejo also
needs the original `SECRET_KEY`. This repository does not set it, so the
chart generated it at the first start and wrote it into `app.ini`; on later
starts the chart rewrites `app.ini` but keeps its `SECRET_KEY`. Its only
known copy is in `gitea-shared-storage` and
that volume's backups, which all hold the same key unless `app.ini` was
changed by hand. Restoring the volume before Forgejo starts (step 4) brings
it back.

When Forgejo cannot decrypt a secret, it logs `unable to decrypt
secret[id=...,name=...]` (the name, never the value), and jobs that would
receive the secrets of that repository or owner are not handed to a runner.
Without the original key, every Actions secret has to be entered again (for
example steam-tui's `ATTIC_TOKEN`), and every TOTP enrolment stops working;
with `GLOBAL_TWO_FACTOR_REQUIREMENT: all`, that affects every user who signs
in with TOTP. The encrypted webhook and mirror data cannot be read either.

Runner registration does not depend on `SECRET_KEY`. Forgejo keeps
registration tokens in its database and deactivates the previous one when a
new one is created, so `forgejo-runner-secret` must hold a token that is
active in the restored database. If `forgejo-runner-data` starts empty, the
runner registers again as a new runner, and the old entry stays offline in
Forgejo.

Not verified:

- That the live `app.ini` sets `SECRET_KEY`, rather than `SECRET_KEY_URI` or
  nothing (then Forgejo uses a built-in default). `app.ini` holds
  credentials and was not read.
- That a restored Forgejo decrypts its existing Actions secrets. The
  2026-12-05 test restored the repository volume and the database into
  separate test objects but never started Forgejo on them.
- Any copy of `SECRET_KEY` outside `gitea-shared-storage` and its backups.

After recovery, without showing a value: wait until a runner has picked up
a job that receives Actions secrets, such as the next steam-tui run.
Forgejo hands such a job to a runner only if it can decrypt the secrets of
its repository and of the repository's owner, so the job starting is the
check for those secrets. If it does not start, do not wait: `kubectl -n
forgejo-k8s logs deploy/forgejo -c forgejo | grep 'unable to decrypt
secret'` names the secrets that fail. Once the job has started, the same
command must print nothing; it reads only the current container's log.

## Attic keys and tokens

Checked against upstream Attic commit `12cbeca`, the build of the pinned image
digest.

| Material | Stored in | Used for | If replaced |
|----------|-----------|----------|-------------|
| JWT signing key, `ATTIC_SERVER_TOKEN_RS256_SECRET_BASE64` | `attic-secret`, from `attic/.token.env` | signing new tokens and verifying the token of every request | every token signed with the old key stops working (the server treats its requests as anonymous) |
| Tokens (JWTs) | their holders; for CI, the `ATTIC_TOKEN` Actions secret of `valeninki/steam-tui` | per-cache rights (pull, push, create cache, ...); the server keeps no list of them | only that holder needs a new token; the old one stays valid until it expires, because only a new JWT key revokes tokens, and then all of them |
| Cache signing keypair, one per cache | the SQLite database on `attic-data` | signing narinfo when Nix fetches a path; steam-tui's `.forgejo/workflows/ci.yaml` pins the public key as `ATTIC_PUBLIC_KEY` | Nix ignores the cache's paths until clients trust the new public key |
| Garage key, `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` | `attic-secret`, from `attic/.s3.env`; the key itself is in Garage on `pi` | the server's access to the `nix-cache` bucket | only the server's storage access |

Tokens are signed with the JWT key and nothing else depends on that key. The
cache keypairs and the Garage key are unrelated to tokens and to each other.

Known token holders: steam-tui's CI is the only one found in the 12 public
repositories of the Forgejo instance (2026-12-09). Private repositories and
clients outside Forgejo were not checked, and the rights and expiry of
`ATTIC_TOKEN` were not read from the token.

Backup status on 2026-12-09:

| Key | Off-cluster copy | After losing the cluster without a copy |
|-----|------------------|-----------------------------------------|
| JWT signing key (`attic/.token.env`) | not confirmed | generate a new key; every issued token stops working, and every holder, known or not, needs a new one ("Attic after recovery", step 4) |
| Garage key (`attic/.s3.env`) | not confirmed; the key itself stays in Garage on `pi`, and whether its secret can be read back there was not checked | create a key under a new name in Garage on `pi` and allow it on `nix-cache`, as the last two commands in `attic/.s3.env.example` show (the bucket already exists); only the server's storage access changes |

No copy of either file has been confirmed, and whether one is kept anywhere
is unknown. Until a copy of each is confirmed
(see "Before a disaster"), plan for both keys to be regenerated. With a
confirmed copy of the original JWT key, no token has to be reissued after a
recovery.

## Attic after recovery

`attic-data` has no backup, so a rebuilt server starts with an empty
database: no caches and no cache keypairs. A cache's private key exists only
in that database (the server never returns it) and `attic cache create`
always generates a new one, so the recreated cache has a new keypair. The
`nix-cache` bucket survives on Garage, but the new database does not know its
chunks: Attic neither reuses nor deletes them, and they use space on `pi`
until removed by hand.

1. In recovery step 1.3, create `attic-secret` from the off-cluster copies
   if they exist (see the backup status in "Attic keys and tokens"). With
   the original JWT key, the existing `ATTIC_TOKEN` stays valid until it
   expires (its expiry is not known); its rights are bound to the cache
   name, so they cover the recreated cache. Without a copy of the JWT key,
   generate a new one as `attic/.token.env.example` shows and do step 4
   below; without a copy of the Garage key, create a new one as the backup
   status table says. Until the Secret exists the attic pod
   cannot start, `l5-applications` is not Ready, and `l6-routes` and `l7-*`
   wait for it.
2. Once Flux has applied `l6-routes` (after recovery step 5), recreate the
   cache through `https://cache.valentinus.dev/` with `attic cache create
   <server>:steam-tui` (private by default). This needs a token with
   create-cache permission for `steam-tui`; CI never creates the cache, and
   its token is documented as pull and push only (not checked against the
   token itself).
3. Read the new public key with `attic cache info <server>:steam-tui` (needs
   pull) and commit it as `ATTIC_PUBLIC_KEY` in steam-tui's workflow and in
   any other client's `trusted-public-keys`. Until then CI still pushes
   (given a valid token), but Nix ignores every path from the Attic cache and
   builds those paths itself.
4. If the JWT key changed, issue a new CI token with pull and push on
   `steam-tui` and replace `ATTIC_TOKEN` in steam-tui's Actions secrets.
   Every other token holder needs a new token too; "Attic keys and tokens"
   says which holders are known. Replace `ATTIC_TOKEN` as well if Forgejo
   cannot decrypt its Actions secrets (see "Forgejo secrets after
   recovery").

New tokens come from `atticadm make-token` in the attic pod, which signs
them with the key from `attic-secret`. Pass `-f /config/server.toml`;
otherwise it looks for `server.toml` in an XDG config directory the pod does
not have. Its output is a credential: put it straight into its destination.

Outside this repository, these steps need: the off-cluster copies of the
`attic/` env files (or new keys, see step 1), exec into the attic pod (new
tokens), admin on the steam-tui repository (Actions secret and workflow),
and Garage admin on `pi` if the Garage key is lost or to remove the old
chunks.

To verify without showing a credential:

- `attic cache info <server>:steam-tui` succeeds and shows the public key
  the workflow pins: your token is accepted and grants pull, and the pin is
  right.
- The next steam-tui push run's "Push to binary cache" step reports a
  non-zero number "built in this job" and prints neither "ATTIC_TOKEN is not
  set" nor "attic push attempt N failed". The step can fail without failing
  the run, so read its log.
- A later run copies paths from the cache without "ignoring substitute"
  warnings: Nix trusts the signatures.

## Verified restores

2026-12-05, through the temporary `dr-restore-test` layer (removed afterwards):

| Test | Result |
|------|--------|
| Longhorn backup of `gitea-shared-storage` | one-time backup of a fresh snapshot, 4.4 GB used, 1.7 GB uploaded, about 3.5 min |
| Longhorn restore | new single-replica volume in a separate namespace, about 6 min; 19 bare repositories under 5 owners; `git fsck --full --strict` (commit-graph ignored) passed for 19/19; one repository had a stale commit-graph that a rewrite cleared |
| CloudNativePG base backup | `20261205T082812`, 10 s |
| CloudNativePG point-in-time restore | separate cluster recovered to the repository snapshot time (08:32:13 UTC): replayed WAL past the base backup and stopped at the first commit after the target; recovery job about 30 s, cluster ready about 75 s after start |
| Database and repositories match | 19 repositories and 5 owners in both; newest repository and action timestamps between the base backup and the target time |
