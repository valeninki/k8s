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

## Recovery order after losing the cluster

Flux fetches this repository from the in-cluster Forgejo, so it cannot deploy
anything until Forgejo is back. Work from a local clone of this repository.

1. Rebuild the cluster and create the Secrets listed in
   `layers/l2-sops-secrets/README.md`, `cluster-key` included. For
   `attic-secret`, see "Attic after recovery".
2. In the local clone, switch `layers/l4-prerequisites/forgejo-db.yaml` from
   `bootstrap.initdb` to `bootstrap.recovery` (see "Forgejo database
   recovery" below). Set `recoveryTarget.targetTime` to the
   `backupCreatedAt` of the `gitea-shared-storage` backup you will restore, so
   the database and the repositories describe the same moment. Commit it.
3. Apply `l2`–`l4` from the local clone. In the Longhorn UI, check that the
   backup target is available and lists the backup volumes.
4. Restore the Tier 1 and Tier 2 volumes in the Longhorn UI ("Restore", then
   "Create PV/PVC" with the original namespace and PVC name) before
   `l5-applications` is applied; the Helm charts otherwise create new, empty
   PVCs. Take each application's volumes from the same nightly run (adjacent
   `backupCreatedAt` values).
5. Apply `l5-applications`, check that Forgejo serves this repository, push
   the local commits and let Flux take over again.
6. In Forgejo, run the admin task "Garbage collect all repositories". It
   rewrites commit-graph files; the 2026-12-05 test restore found one
   repository whose commit-graph listed commits no longer in its object
   store, while all objects were intact.
7. Nextcloud: run `occ files:scan --all` in the Nextcloud pod.
8. Tier 3 volumes can start empty. Attic then needs the steps in "Attic
   after recovery".

Longhorn backups of different volumes are taken minutes apart and are
crash-consistent per volume only. Vaultwarden, Nextcloud and CommaFeed
PostgreSQL volumes are restored as crash-consistent data directories;
PostgreSQL replays its own WAL on start.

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
Keep off-cluster copies of `attic/.token.env` and `attic/.s3.env`: with the
original JWT key, no token has to be reissued after a recovery.

## Attic after recovery

`attic-data` has no backup, so a rebuilt server starts with an empty
database: no caches and no cache keypairs. A cache's private key exists only
in that database (the server never returns it) and `attic cache create`
always generates a new one, so the recreated cache has a new keypair. The
`nix-cache` bucket survives on Garage, but the new database does not know its
chunks: Attic neither reuses nor deletes them, and they use space on `pi`
until removed by hand.

1. In recovery step 1, create `attic-secret` from the off-cluster copies.
   With the original JWT key, the existing `ATTIC_TOKEN` stays valid until it
   expires; its rights are bound to the cache name, so they cover the
   recreated cache. If that key is lost, generate a new one as
   `attic/.token.env.example` shows and do step 4 below. Until the Secret
   exists the attic pod cannot start, `l5-applications` is not Ready, and
   `l6-routes` and `l7-*` wait for it.
2. Once Flux has applied `l6-routes` (after recovery step 5), recreate the
   cache through `https://cache.valentinus.dev/` with `attic cache create
   <server>:steam-tui` (private by default). This needs a token with
   create-cache permission for `steam-tui`; CI never creates the cache, and
   its token is documented as pull and push only.
3. Read the new public key with `attic cache info <server>:steam-tui` (needs
   pull) and commit it as `ATTIC_PUBLIC_KEY` in steam-tui's workflow and in
   any other client's `trusted-public-keys`. Until then CI still pushes
   (given a valid token), but Nix ignores every path from the Attic cache and
   builds those paths itself.
4. If the JWT key changed, issue a new CI token with pull and push on
   `steam-tui` and replace `ATTIC_TOKEN` in steam-tui's Actions secrets.
   Every other token holder needs a new token too.

New tokens come from `atticadm make-token` in the attic pod, which signs
them with the key from `attic-secret`. Pass `-f /config/server.toml`;
otherwise it looks for `server.toml` in an XDG config directory the pod does
not have. Its output is a credential: put it straight into its destination.

Outside this repository, these steps need: the off-cluster copies of the
`attic/` env files, exec into the attic pod (new tokens), admin on the
steam-tui repository (Actions secret and workflow), and Garage admin on `pi`
if the Garage key is lost or to remove the old chunks.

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
