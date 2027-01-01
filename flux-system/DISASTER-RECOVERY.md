# Backup and Disaster Recovery

## What is protected

| Tier | Data | Mechanism | Schedule (cluster local time, UTC+3) | Retention |
|------|------|-----------|-------------------|-----------|
| 1 | Forgejo database (`forgejo-k8s/forgejo-db`) | CloudNativePG Barman Cloud plugin: continuous WAL archiving plus `ScheduledBackup/forgejo-db-daily` base backups | WAL at least every 30 min, base backup 04:00 | 14-day recovery window |
| 1 | Forgejo repositories (`gitea-shared-storage`) | Longhorn `backup-daily-critical-keep14` + `backup-weekly-keep4` | daily 02:00, Sunday 01:00 | 14 daily + 4 weekly |
| 1 | Vaultwarden data and PostgreSQL (`vaultwarden-data-pvc`, `database-vaultwarden-postgresql-0`) | Longhorn `backup-daily-critical-keep14` + weekly | daily 02:00, Sunday 01:00 | 14 daily + 4 weekly |
| 2 | Nextcloud files and PostgreSQL (`nextcloud-nextcloud`, `data-nextcloud-postgresql-0`) | Longhorn `backup-daily-standard-keep7` + weekly | daily 02:30, Sunday 01:00 | 7 daily + 4 weekly |
| 2 | AdGuard Home, CommaFeed (files and PostgreSQL), Jellyfin config, Grafana, Forgejo database volume (secondary copy, not restored by the recovery order; see "Forgejo database volumes") | Longhorn `backup-weekly-keep4` | Sunday 01:00 | 4 weekly |
| 3 | Forgejo runner data | Longhorn `backup-weekly-keep4` (labels in `l5-applications/forgejo-runner.yaml`) | Sunday 01:00 | 4 weekly |
| 3 | VictoriaMetrics TSDB | none (`snapshot-retention` group only); backups made before its removal from `weekly-backup` are not pruned and stay until deleted | - | - |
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
Raspberry Pi `pi` at home, outside the Hetzner cluster. This document does
not repeat its S3 address: CloudNativePG reads it from the `endpointURL` of
the ObjectStore in `layers/l4-prerequisites/forgejo-db-backup.yaml`, and
Longhorn from `AWS_ENDPOINTS` in `cluster-key` (see
`longhorn/.garage-creds.env.example`). Both must name the same Garage:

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
- Forgejo database: the default columns of `kubectl get cluster` (`AGE`,
  `INSTANCES`, `READY`, `STATUS`, `PRIMARY` in the CloudNativePG 1.30.2 CRD)
  do not show archiving. This command must show `ARCHIVING` `True`:

  ```sh
  kubectl -n forgejo-k8s get cluster forgejo-db \
    -o 'custom-columns=NAME:.metadata.name,ARCHIVING:.status.conditions[?(@.type=="ContinuousArchiving")].status,REASON:.status.conditions[?(@.type=="ContinuousArchiving")].reason'
  ```

  `kubectl get objectstore forgejo-db-backup -n forgejo-k8s -o yaml` shows
  `firstRecoverabilityPoint` and `lastSuccessfulBackupTime`; `kubectl get
  backups.postgresql.cnpg.io -n forgejo-k8s` lists the daily base backups.

A run that cannot reach Garage leaves Longhorn backups in state `Error` or a
base backup in phase `failed`. No new Longhorn restore point exists until
the next scheduled run completes; for the database, WAL archiving resumes
by itself once Garage answers again. On 2026-12-08 the daily Longhorn run failed
for every daily volume (three `Error` backups each, with a timeout
connecting to Garage), and so did the next base backup; the following runs
completed.

An `Error` backup records a failed attempt; it is not a restore point, and
it stays. Longhorn 1.13.0 deletes failed backups by itself only while the
setting `failed-backup-ttl` is above 0, and the running cluster had `0` on
2026-12-10 (this repository does not set it). The recurring jobs' retention
counts only completed backups, and an `Error` backup does not hold up the
next run or a restore. The 15 `Error` backups of 2026-12-08 have no
restore URL (`url` is empty). They stopped at their first request to
Garage, before anything was written there (their error messages and the
Longhorn 1.13.0 source). When Longhorn listed their backup volumes on
2026-12-09 between 23:00 and 23:32 UTC, it found exactly the `Completed`
backups of each and none of these 15 names (the backup volumes' sync
times, and no "need to be pulled" or "need to be deleted" line in the
manager log of that time). That is Longhorn's own listing; the bucket
itself was not inspected. The 15 objects are left untouched, and this
document does not authorize deleting them.

Deleting a Longhorn `Backup` object, by hand, through recurring-job
retention or through `failed-backup-ttl`, is not a cleanup of a record
only. What it does depends on the state at that moment (Longhorn 1.13.0
source):

- Longhorn deletes in the backup store only when all of these hold: the
  object has no `longhorn.io/delete-custom-resource-only` label; its
  backup target exists, is not being deleted, has a URL and has
  `status.available` `true`; and its backup volume object exists and is
  not being deleted. It then runs `backup rm` on the address built from
  the object's name and its `backup-volume` label, not from its `url`, so
  an object without a URL is no exception. `backup rm` takes the backup
  volume's deletion lock, deletes that backup's config if there is one,
  and then collects garbage in the whole backup volume: unless a
  remaining backup cannot be read or is still in progress, or the list of
  backups changed in the meantime, it deletes every block that no
  remaining backup config references. It rewrites `volume.cfg` when it
  collected garbage or when that backup was the volume's last one.
- Otherwise (the label is set; the target is missing, being deleted,
  without a URL or unavailable; or the backup volume object is missing or
  being deleted), Longhorn removes the object and does not call the
  backup store.

In the first branch, Longhorn removes the object once looking that
backup up in the backup store reports it as not found; until then the
object stays. The S3 driver counts any failed check of whether
`volume.cfg` or the config exists as not found, and the removal does not
wait for `backup rm` to finish: `backup rm` deletes the config before it
collects garbage, and for an object whose config never existed, such as
the 15 above, the first lookup that reaches Garage reports not found. The
object can therefore disappear while the garbage collection still runs,
and an error of `backup rm` after that shows on no object. That the
object is gone is no evidence that the deletion in the backup store
finished.

The 15 objects have no such label, their backup volumes exist, and the
target showed `status.available` `true` on 2026-12-10, so deleting one
would take the first branch, even while Garage cannot be reached, because
that `true` is stale (below). If Garage does not answer at all,
`backup rm` fails at its first request and changes nothing there; the
object then stays, in the state `Deleting`, as long as Garage does not
answer, and meanwhile Longhorn holds every new backup of that volume
`Pending`. If Garage answers only in part, the deletion can run, with
the weakness described below. A `failed-backup-ttl` above 0 would delete
them the same way: once the TTL, counted from when each failed, has
passed, at the next sync of its backup volume that lists the backup
store successfully; a sync is requested after every completed backup of
that volume, even with polling off.

The garbage collection has a weakness in the source: when listing a
backup volume's backup configs fails, Longhorn takes the failure for an
empty list. It lists them twice and compares the results, so if both
listings fail while listing the blocks succeeds, every block of the
backup volume counts as unreferenced and is deleted, including the blocks
of its `Completed` backups. Their configs stay, so they would still be
listed as `Completed`, and the loss would show only as the backup
volume's `dataStored` dropping to 0 at its next sync, or at a restore.
That needs some requests to Garage to fail while others succeed during
one deletion. Recurring-job retention runs the same deletion whenever it
removes old backups; the weakness was never observed, and how likely it
is was not measured. Deleting a `Backup` object by hand is therefore a
decision of its own, and a stale `AVAILABLE` `true` is no evidence that
Garage answers.

`AVAILABLE` of the backup target (step 2) is not a current health signal
on the running cluster: its `pollInterval` was `0s` on 2026-12-10 (see
step 3), so Longhorn reads the target again only when asked, and
`AVAILABLE` stayed `true` through the failure of 2026-12-08; the target's
`status.lastSyncedAt` was from 2026-12-05. Longhorn itself still acts on
that value, as described above. Whether backups run shows only in the
states above.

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

### Operator attestation

The person responsible fills this in for each row and keeps it outside this
repository, which is public. It records facts about copies, never a value,
a location that reveals one, or a credential. Nobody can confirm a row by
reading this document: a row counts only when it is filled in and dated.

| Material | Independent copy exists (yes / no / unknown) | Restoration access available (yes / no / unknown) | Last verified (date) | Responsible operator |
|----------|------|------|------|------|
| Garage key for the backups (`longhorn/.garage-creds.env`) | | | | |
| The other env files of step 1.3 and the manual Secrets, `ldap-toml` included | | | | |
| `forgejo-flux-runtime` (the key Flux uses to read this repository) | | | | |
| Forgejo `SECRET_KEY` (`app.ini` on `gitea-shared-storage`) | | | | |
| Attic JWT signing key (`attic/.token.env`) | | | | |
| Attic Garage key (`attic/.s3.env`) | | | | |

An independent copy is one that survives the loss of the cluster and of
`pi`. Restoration access means that the person doing the recovery can read
that copy without the cluster. For `SECRET_KEY`, the Longhorn backups on
`pi` are not independent of `pi`.

### Status on 2026-12-09

Recovery is not assured while any row below is not confirmed. "Stated"
means this document says a copy exists, but it was not read back for the
2026-12-09 audit; "unknown" means no copy is recorded anywhere.

| Material | Needed for | Copy outside the cluster | Status | If it is lost |
|----------|------------|--------------------------|--------|---------------|
| Garage key for the backups (`longhorn/.garage-creds.env`, Secret `cluster-key`) | step 1.3, then every Longhorn restore and the database recovery | on the ThinkPad ("Where backups live") | stated | no backup on `pi` can be read until a key with access to `cluster-backup` exists again; making one needs Garage admin on `pi`, which this repository does not describe |
| The other env files of step 1.3 and the manual Secrets | step 1.3 | not recorded | unknown | each has to be created again; what a new value breaks was not assessed per Secret |
| Longhorn backups and the CloudNativePG archive | steps 3 to 6 | `pi`, a single copy | tested once: on 2026-12-05 a one-time backup of `gitea-shared-storage` and a point-in-time recovery of the database were restored ("Verified restores"); no recurring backup and no other volume was restored | the data of every volume without a usable backup |
| Forgejo `SECRET_KEY` | decrypting Actions secrets, TOTP, webhook and mirror credentials | the Longhorn backups of `gitea-shared-storage` | unverified: the volume restores, but whether its `app.ini` sets the key, and whether a restored Forgejo decrypts with it, was never checked | cannot be regenerated: a new key leaves all of that data unreadable ("Forgejo secrets after recovery") |
| Attic JWT signing key (`attic/.token.env`) | `attic-secret` | none confirmed | unknown | generate a new key; every issued token stops working |
| Attic tokens | their holders; steam-tui's CI keeps one as the Actions secret `ATTIC_TOKEN` | `ATTIC_TOKEN` is in the Forgejo database, so in the CloudNativePG archive on `pi`; other holders' copies are not recorded | usable only if Forgejo has its original `SECRET_KEY` and Attic its original JWT key | issue new ones ("Attic after recovery", step 4) |
| Attic Garage key (`attic/.s3.env`) | `attic-secret` | none confirmed | unknown | create a new key in Garage on `pi` |
| Attic cache signing keypairs | signing what the cache serves | none known: they are kept in `attic-data`, which has no backup labels in this repository; the backup store was not checked for a backup labelled on the volume only | unknown, none expected | the recreated cache gets a new keypair; clients must trust its public key |

## Recovery order after losing the cluster

Flux fetches this repository from the in-cluster Forgejo
(`forgejo-ssh.forgejo-k8s.svc.cluster.local` in `gotk-sync.yaml`), so it
cannot deploy anything until Forgejo is back, and the Git remote of a
workstation (`git.valentinus.dev`) reaches Forgejo through objects of
`l6-routes`. Until step 10 the layers are applied by hand from a local
clone of this repository. Their `dependsOn` and `wait` settings act only
once Flux runs them, so the check at the end of each step replaces them:
start a step only after the previous step's check passed. If a check fails, stop, fix the cause and repeat that step; the
table says which steps can be repeated.

This order has never been run as a whole. Only the parts listed in
"Verified restores" were tested, in a running cluster.

No GitRepository and no Flux Kustomization exists before step 10, so Flux
applies nothing from Git until then. `gotk-components.yaml` holds the
controllers with their CRDs, RBAC, Services, NetworkPolicies, a
ResourceQuota and the `flux-system` namespace; `sources.yaml` holds only
HelmRepositories and an OCIRepository; the layers applied by hand contain
HelmReleases but no Flux Kustomization. The GitRepository and the layer
Kustomizations come only from `kubectl apply -k flux-system/` in step 10.
helm-controller still installs each HelmRelease as soon as it is applied,
so every gate below sits before an apply, not after it.

Run the commands in a POSIX shell from the root of the local clone, with
`kubectl` pointed at the new cluster. `<...>` marks a value you supply.

### Before you start

None of this is in the repository; confirm each point first.

- The material in "Before a disaster" is at hand.
- The nodes are named `m1`, `w1` and `w2`. Workloads select nodes by
  `kubernetes.io/hostname` (`grep -rn kubernetes.io/hostname
  flux-system/layers/` lists them): Traefik needs `m1`, Forgejo and
  `forgejo-db` need `w2`.
- The public address in the `externalIPs` of
  `layers/l3-platform/traefik.yaml` and
  `layers/l6-routes/forgejo-ssh-public-service.yaml` reaches the cluster as
  before, and the DNS records, which are kept in Cloudflare and not here,
  still point at it.
- Step 9 needs TCP port 22 of `git.valentinus.dev` to reach the Forgejo
  pod, which this repository does not ensure on its own. How it worked on
  2026-12-09, checked from a workstation outside the cluster:
  - the name had one A record, equal to the `externalIPs` entry of
    `forgejo-ssh-public`, and no AAAA record, so it was not proxied by
    Cloudflare, whose proxy does not carry SSH;
  - the provider routed that address to the server of `w2`, where Forgejo
    runs: a hop-by-hop trace to it ended at `w2`'s own address, and the
    address is not among the node addresses the cluster reports;
  - kube-proxy ran in iptables mode. The Service sets
    `externalTrafficPolicy: Local`, and kube-proxy (v1.37.2 source) forwards
    outside traffic for the address only on a node with a ready Forgejo
    endpoint and drops it on every other node. The path therefore works
    only while the provider routes the address to the node Forgejo runs on;
  - port 22 answered with Forgejo's own SSH server, its host key matched the
    pin in `l5-applications/forgejo-ssh-known-hosts.yaml`, and `git
    ls-remote` over SSH with that pin and `StrictHostKeyChecking=yes`
    returned the `k0s` branch.

  After a loss, the routing, the provider firewall and the DNS record are
  outside this repository and were not tested in a recovery. Step 9 checks
  what the cluster and DNS show before it pushes; routing and firewall show
  only as a timeout of the first `git ls-remote`. Any failed check stops
  step 9 before anything is pushed. The checks need `dig`, glibc's
  `getent` (a Linux workstation) and OpenSSH. `dig` asks a DNS server,
  while ssh resolves through the system's name service, which also reads
  `/etc/hosts`; step 9 checks both views.
- Your SSH key is registered in Forgejo for a user with write access to
  `valeninki/k8s`. The restored database holds the keys of before the loss.
- The local clone's `origin` is
  `ssh://git@git.valentinus.dev/valeninki/k8s.git` (`SSH_DOMAIN` and
  `SSH_PORT` in `layers/l5-applications/forgejo.yaml`, repository path from
  `gotk-sync.yaml`), and its `k0s` branch holds every commit to keep.
- Garage on `pi` is reachable from the nodes at the address "Where backups
  live" points to.

### Dependencies between the steps

Each step lists what must hold before it starts, what it does, what it
should produce, how that is checked, whether it may be repeated, and when to
stop. To stop means to run no later step, change nothing the steps do not
name, and find the cause first. Steps 11 to 14 do not depend on each
other: their stop applies to that step only. The commands and the exact
expected output are in the steps; "Failure modes" lists what a failed
operation can leave behind.

| Step | Preconditions | Operation | Expected result | Verification | Retry | Stop if |
|------|---------------|-----------|-----------------|--------------|-------|---------|
| 1 | an empty cluster with the nodes of "Before you start"; the env files | apply the Flux components, `l2-namespaces` and the bootstrap Secrets | Flux controllers and CRDs, the namespaces, the bootstrap Secrets | 1.2 and 1.4 | yes | a namespace is missing, or a Secret lacks a key or has an empty value other than `ldap-toml` |
| 2 | 1 | apply `l1`, the Helm sources, `l3-storage` and `l3-platform` | Longhorn with its backup target, the `l3-platform` controllers | the `wait` commands; backup target `AVAILABLE` `true` | yes; a failed install needs the forced attempt of step 2 | a `wait` still times out after the forced attempt, or the backup target stays unavailable |
| 3 | 2 | read the backup list; decide the database target time | one `Completed` backup per PVC of the table, from one run per application; the database target time, recorded with its margin and reason | the `get backups.longhorn.io` command; the record | yes | a PVC of the table has no `Completed` backup (`forgejo-runner-data` may instead start empty), no `gitea-shared-storage` backup is 30 minutes older than the loss, or the target time is not recorded with its margin and reason |
| 4 | 3 | commit `bootstrap.recovery` on the local `k0s` | one commit changing only `forgejo-db.yaml` | branch, `git log` and the committed file | until step 5.2; after that only as "If the database recovery fails" describes | the branch is not `k0s`, the commit changes another file, or the committed file still has `initdb`, lacks the source or target time, or archives under a `serverName` already used |
| 5 | 2 and 4 | the `forgejo-k8s` copy of `cluster-key` (5.1), then the rest of `l4`, which creates the Cluster `forgejo-db` and starts the recovery (5.2) | the Cluster `Ready`, holding the target moment, archiving under the new `serverName` | 5.1 and 5.2 `DATA` `3`; 5.3 | the blocks yes; the recovery runs once per Cluster object | the `forgejo-k8s` copy never shows `DATA` `3` (do not run 5.2), or any check of 5.3 fails; see "Failure modes" |
| 6 | 3 | restore each chosen backup once, then "Create PV/PVC" | the restored volumes, each PVC `Bound` to its volume | the volume columns; PVC `Bound` | the checks yes; each restore once | `ROBUSTNESS` `faulted` while `RESTORING` `true`, no volume after the restore was started, a namespace or PVC that differs from the table, or a PVC not `Bound` to its volume; see "Failure modes" |
| 7 | every line of the gate at the start of step 7 | apply `l5` | the applications; `forgejo` `Ready` on the restored PVC | `wait`; the PVC's `VOLUME` | yes; a failed install needs the forced attempt of step 2 | `gitea-shared-storage` is not `Bound` to the volume restored in step 6 |
| 8 | 7 | read the repositories and the `init-app-ini` log | the repository count of 5.3; the kept `app.ini` | the `find` count; the `init-app-ini` line | yes | the count differs, or the line is missing |
| 9 | 8; the SSH key; the checks at the start of step 9 | apply the Service `forgejo-ssh-public`, push the step 4 commit | Forgejo's `k0s` equals the local `k0s` | the host key matches the pin; `rev-parse` equals the `ls-remote` of the push block | yes; never force-push | a check at the start of step 9 fails; `wc` does not print `1`; `ssh -G` prints another line or value; the first `ls-remote` fails, times out or prints nothing; a host key error; the push block prints a stop message; or the ids differ |
| 10 | 9; `forgejo-flux-runtime`; a decision recorded at the end of step 6 for every restored volume, none of them "keep" | `kubectl apply -k flux-system/` | the GitRepository at the pushed commit; every Kustomization `Ready`; the recurring backup jobs start | revision; `wait` | yes | the revision differs from step 9, or a Kustomization does not become `Ready` |
| 11 | 10 | Forgejo admin task "Garbage collect all repositories" | rewritten commit-graph files | none defined here | yes | none defined here |
| 12 | 10 | `occ files:scan --all` | Nextcloud's file index matches the restored files | the command's exit status | yes | the command fails |
| 13 | 10 | read Forgejo's log after an Actions job that receives secrets | no decryption errors | the job starts; the `grep` in "Forgejo secrets after recovery" prints nothing | yes | `unable to decrypt secret` appears; see "Forgejo secrets after recovery" |
| 14 | 10 | none for VictoriaMetrics; Attic as "Attic after recovery" describes | an empty TSDB; Attic with a new cache | as "Attic after recovery" describes | as described there | as described there |

### Steps

1. **Namespaces and Secrets.** Follow "Recovery step 1: namespaces and
   Secrets" below.

2. **Platform.** Apply `l1` and `l3`; `l2-namespaces` was applied in step 1,
   and `l2-sops-secrets` is empty.

   ```sh
   kubectl apply -k flux-system/layers/l1-node-network/
   kubectl -n kube-system rollout status daemonset/tailscale-mss-clamp --timeout=5m
   kubectl apply -f flux-system/sources.yaml
   kubectl apply -k flux-system/layers/l3-storage/
   kubectl -n flux-system wait helmrelease/longhorn --for=condition=Ready --timeout=20m
   kubectl apply -k flux-system/layers/l3-platform/
   kubectl -n flux-system wait helmrelease --all --for=condition=Ready --timeout=20m
   kubectl -n longhorn-system get backuptargets.longhorn.io
   ```

   Expected: the rollout and both `wait` commands succeed, and the backup
   target is listed with `AVAILABLE` `true` and `LASTBACKUPAT` `5m0s` (the
   poll interval; see step 3).

   Every HelmRelease here sets `install.remediation.retries: 0`, so a failed
   install stays failed: applying the layer again does not retry it, because
   the object does not change. After fixing the cause, request one new
   attempt as the helm-controller v1.7.2 documentation describes
   ("Forcing a release"), then repeat the `wait`. This applies to step 7
   too:

   ```sh
   TOKEN="$(date +%s)" &&
     kubectl -n flux-system annotate --field-manager=flux-client-side-apply --overwrite helmrelease/<name> \
       "reconcile.fluxcd.io/requestedAt=$TOKEN" "reconcile.fluxcd.io/forceAt=$TOKEN"
   ```

3. **Choose the backups.** Longhorn lists the backups it finds on `pi` as
   `backups.longhorn.io` objects, each with the namespace and PVC it was
   taken from (`KubernetesStatus`, as JSON). This command only reads:

   ```sh
   kubectl -n longhorn-system get backups.longhorn.io \
     -o custom-columns=VOLUME:.status.volumeName,SNAPSHOT:.status.snapshotCreatedAt,STATE:.status.state,FROM:.status.labels.KubernetesStatus
   ```

   Expected: `Completed` backups whose `FROM` names each PVC of the table
   below; while Longhorn is still reading the backup target, repeat after a
   few minutes. Only `Completed` rows are restore points; never choose a row
   in another state. Longhorn 1.13.0 reads a backup target as soon as it can
   after creating it, then every `pollInterval` of the `BackupTarget`.
   `layers/l3-storage/longhorn.yaml` does not set
   `defaultBackupStore.pollInterval`, so a new target gets 300 seconds; the
   chart does not change the value of an existing target, and the target of
   the cluster before the loss had `0s` on 2026-12-10, which turns polling
   off. Step 2 shows
   the value in the column `LASTBACKUPAT`, which despite its name is that
   interval.

   Three moments belong to each backup (Longhorn 1.13.0 source):

   - The snapshot: the moment the backup's data is from. Longhorn keeps
     this time with the snapshot, in the cluster only; the backup store
     does not have it, so after a loss it is unknown.
   - `SNAPSHOT` (`.status.snapshotCreatedAt` of a `Completed` backup): when
     the replica started to back that snapshot up. The replica sets it to
     the time that backup starts, so it is later than the snapshot,
     although the CRD describes the field as the snapshot's creation time.
     Until a backup completes, the running cluster shows the snapshot's
     own time in this field instead.
   - `backupCreatedAt`: when the upload finished, later still.

   The backup store keeps no time closer to the snapshot than `SNAPSHOT`.
   A recurring job waits for its new snapshot to be ready, checking every
   5 seconds, and then requests the backup; the source sets no overall
   limit on the time from the snapshot to the start of the backup. In the
   ten backups whose snapshots still existed on 2026-12-10 (recurring jobs
   of 2026-12-05 and 2026-12-09), `SNAPSHOT` was 4 to 10 seconds after the
   snapshot (both in whole seconds, possibly from the clocks of two
   nodes). That is an observation, not a limit; a backup taken by hand can
   be of a snapshot of any age.

   For each application take the backups of one backup run (adjacent
   `SNAPSHOT` values), and note the `VOLUME` of each. For
   `forgejo-k8s/gitea-shared-storage`, take a backup whose `SNAPSHOT` is at
   least 30 minutes (`archive_timeout`) before the cluster was lost, so
   that the WAL archive reaches that moment, and note that `SNAPSHOT`.

   Then decide the database target time of step 4, and record it with its
   margin and reason before step 4. The repositories will hold the state
   of the snapshot, an unknown time before `SNAPSHOT`. With `SNAPSHOT`
   itself as the target, the database can be newer than the repositories:
   what was written in that gap, such as a push, a new repository or an
   Actions run, is in the database but not in the files. A target earlier
   than `SNAPSHOT` narrows that gap; once it is earlier than the snapshot,
   the database is older than the repositories instead, and what was
   written between the two is in the files only. Record the margin
   subtracted from `SNAPSHOT` (0 seconds if none) and why it was chosen. A
   conservative margin, one meant to keep the database from being newer
   than the repositories, is at least the largest gap there is reason to
   expect, such as those observed above; a longer margin lets the database
   lag the files further. PostgreSQL compares the target with commit times
   from the database node's clock, which may differ from the clock of the
   replica that set `SNAPSHOT`. No margin is known to make the database
   and the repositories match, and which kind of mismatch Forgejo
   tolerates better was not examined. The 2026-12-05 test
   ("Verified restores") does not settle this: its target, 08:32:13 UTC, is
   earlier than the commit that requested its backup (dated 08:32:27 UTC),
   and the commit that set the target says it recovers to the moment the
   repository test snapshot was taken, so it was most likely the time of
   the snapshot itself, read while the cluster existed, and not a
   `SNAPSHOT` value.

   Restore exactly these PVCs, the ones `layers/l7-backup/longhorn-volume-groups.yaml`
   lists except `forgejo-db-1`, plus `forgejo-runner-data`:

   | Namespace | PVC | Name in `layers/l7-volumes` |
   |-----------|-----|-----------------------------|
   | `forgejo-k8s` | `gitea-shared-storage` | `pvc-1d55d063-4b64-4cbd-8e46-015c77cf729e` |
   | `vaultwarden-k8s` | `vaultwarden-data-pvc` | `pvc-69e423ed-46d7-4076-b37d-86b7dfa93a68` |
   | `vaultwarden-k8s` | `database-vaultwarden-postgresql-0` | `pvc-2db9d661-87cb-4e76-8799-3ae94fbd15c3` |
   | `nextcloud-k8s` | `nextcloud-nextcloud` | - |
   | `nextcloud-k8s` | `data-nextcloud-postgresql-0` | - |
   | `nextcloud-k8s` | `jellyfin-config` | `pvc-213b0e93-54ce-4564-9db2-8d3527549fdc` |
   | `adguard-home-k8s` | `adguard-home-data-pvc` | - |
   | `commafeed-k8s` | `commafeed-data-pvc` | - |
   | `commafeed-k8s` | `database-commafeed-postgresql-0` | `pvc-815cc13c-6623-4178-8b64-eaa6d4a30552` |
   | `metrics-k8s` | `victoria-metrics-grafana` | `pvc-4d8bd367-c061-4a10-8c6b-5d2c9bef6542` |
   | `forgejo-k8s` | `forgejo-runner-data` (Tier 3, weekly) | `pvc-abeb14e0-f9b5-4fdf-a806-0f7194065037` |

   `forgejo-runner-data` may start empty instead; see the `l7-volumes` note
   in step 6. Never restore a backup whose `FROM` names `forgejo-k8s` and
   `forgejo-db-1`: that is the secondary copy of the database (see "Forgejo
   database volumes").

4. **Database target.** In the local clone, on the branch `k0s` (the branch
   in `gotk-sync.yaml`), switch `layers/l4-prerequisites/forgejo-db.yaml`
   from `bootstrap.initdb` to `bootstrap.recovery` as "Forgejo database
   recovery" shows, with `recoveryTarget.targetTime` set to the target time
   recorded in step 3. The database then holds the moment chosen there,
   which is not known to be the repositories' moment (step 3). Commit it;
   step 9 pushes it.

   ```sh
   git rev-parse --abbrev-ref HEAD
   git log -1 --stat
   git show refs/heads/k0s:flux-system/layers/l4-prerequisites/forgejo-db.yaml | grep -nE 'initdb|recovery:|source:|targetTime:|externalClusters:|plugins:|serverName:'
   ```

   Expected: `k0s`, then the new commit, which changes only
   `flux-system/layers/l4-prerequisites/forgejo-db.yaml`; then no line with
   `initdb`, a line each with `recovery:`, `source: forgejo-db` and
   `targetTime:` with the target time recorded in step 3, and two
   `serverName:` lines:
   below `externalClusters:`, `forgejo-db` (the archive read from), and below
   `plugins:`, a name that is not `forgejo-db` and that no attempt has used.
   Otherwise stop and fix the commit: step 5.2 applies this file. A Cluster
   created from `initdb` would be an empty database with the old
   `serverName`, and the base backup that `forgejo-db-daily` requests at once
   would be written into the archive the recovery must read (plugin v0.16.0
   checks for an empty destination only before a restore and before
   archiving WAL, not before a base backup). A commit on another branch is
   never pushed, and Flux would then apply `initdb` and the old `serverName`
   again in step 10. CloudNativePG reads `bootstrap` only when it creates
   the first instance, so the file must be right before step 5.2.

5. **`cluster-key` and `l4`.**

   5.1 Give `cluster-key` its reflector annotations, so that the copy in
   `forgejo-k8s`, which the database recovery reads, exists before the
   Cluster does:

   ```sh
   kubectl -n longhorn-system annotate secret cluster-key kubectl.kubernetes.io/last-applied-configuration- &&
     kubectl apply -f flux-system/layers/l4-prerequisites/forgejo-db-backup.yaml &&
     kubectl -n longhorn-system annotate secret cluster-key kubectl.kubernetes.io/last-applied-configuration- &&
     kubectl apply -k longhorn/
   kubectl -n longhorn-system get secret cluster-key
   kubectl -n forgejo-k8s get secret cluster-key
   ```

   Expected: both `get` commands show `DATA` `3`. Reflector makes the
   `forgejo-k8s` copy; repeat the last command until it appears. The file
   also creates the ObjectStore `forgejo-db-backup` and the ScheduledBackup
   `forgejo-db-daily`; the backup it requests at once waits for the Cluster
   (CloudNativePG retries every 30 seconds).

   5.2 Apply the whole layer. It creates the Cluster `forgejo-db`, which
   starts the database recovery:

   ```sh
   kubectl -n longhorn-system annotate secret cluster-key kubectl.kubernetes.io/last-applied-configuration- &&
     kubectl apply -k flux-system/layers/l4-prerequisites/ &&
     kubectl -n longhorn-system annotate secret cluster-key kubectl.kubernetes.io/last-applied-configuration- &&
     kubectl apply -k longhorn/
   kubectl -n longhorn-system get secret cluster-key
   kubectl -n forgejo-k8s get secret cluster-key
   ```

   Expected: `DATA` `3` for both.

   Why the `annotate` commands: `l4-prerequisites/forgejo-db-backup.yaml`
   contains `cluster-key` with annotations only. Flux merges them into the
   existing Secret (`kustomize.toolkit.fluxcd.io/ssa: Merge`, which also
   stops Flux from removing the `kubectl.kubernetes.io/last-applied-configuration`
   annotation). Client-side `kubectl apply` (checked against the source of
   kubectl 1.37.2) instead deletes exactly the fields that are in that
   annotation but not in the applied file (`--server-side` too, once it has
   taken over the fields of the earlier client-side apply). After `kubectl
   apply -k longhorn/` the annotation holds the data, so applying the
   annotations-only file deletes the data. Without the annotation, `kubectl
   apply` only adds and changes fields and records the annotation anew;
   removing an absent annotation succeeds and changes nothing. In each
   block, the first `annotate` makes the `l4` apply purely additive. The
   second `annotate` and `kubectl apply -k longhorn/` record the `longhorn/`
   configuration again: they are not needed to keep the data, but without
   them the next `kubectl apply -k longhorn/`, for example to change the
   key, would remove the reflector annotations.

   `&&` runs each command only if the one before it succeeded; on separate
   lines, a failed `annotate` followed by a successful `apply` would delete
   the data. If a block stops, fix the cause and run the whole block again:
   from any state, a block deletes nothing. Both `kubectl apply` commands
   warn that `secrets/cluster-key` is missing the
   `kubectl.kubernetes.io/last-applied-configuration` annotation; that is
   expected. Never apply `l4-prerequisites/` or `forgejo-db-backup.yaml`
   with `kubectl` without the `annotate` before it: after `kubectl apply -k
   longhorn/` that deletes the data. Running the whole block again restores
   it; `kubectl apply -k longhorn/` alone restores the data but removes the
   annotations.

   5.3 Wait for the database and check what it holds. `Ready` only says
   that PostgreSQL runs; the queries show which moment it contains:

   ```sh
   kubectl -n forgejo-k8s wait cluster/forgejo-db --for=condition=Ready --timeout=30m
   kubectl -n forgejo-k8s get cluster forgejo-db \
     -o 'custom-columns=SOURCE:.spec.bootstrap.recovery.source,TARGET:.spec.bootstrap.recovery.recoveryTarget.targetTime,ARCHIVE_SERVER:.spec.plugins[?(@.isWALArchiver==true)].parameters.serverName'
   kubectl -n forgejo-k8s get pvc -l cnpg.io/cluster=forgejo-db
   kubectl -n forgejo-k8s exec forgejo-db-1 -c postgres -- psql -d forgejo -At \
     -c 'select count(*), to_timestamp(max(updated_unix)) from repository' \
     -c 'select to_timestamp(max(created_unix)) from action'
   kubectl -n forgejo-k8s wait cluster/forgejo-db --for=condition=ContinuousArchiving --timeout=30m
   ```

   Expected: `condition met`; `SOURCE` `forgejo-db`, `TARGET` the target
   time recorded in step 3 and `ARCHIVE_SERVER` the new `serverName` of
   step 4 (a Cluster created from `initdb` shows `<none>` for the first
   two: stop); one PVC, `forgejo-db-1`, `Bound`; a non-zero
   repository count, to compare in step 8, with the newest repository
   update, and the newest action (an empty line if the `action` table is
   empty), neither later than `targetTime`. A database that `initdb` created
   empty fails the queries. The last `wait` prints `condition met` once
   PostgreSQL archives WAL under the new `serverName`; if it times out, the
   archive is not written (see "Checking that backups run" and "If the
   database recovery fails"): stop. If the recovery fails, see "If the
   database recovery fails".

6. **Restore the volumes.** In the Longhorn UI, on the Backup page, restore
   the backup chosen in step 3 for each PVC of its table, with "Use
   Previous Name" ticked, so that the volume keeps the name it was backed up
   from. Restore each backup once. Then, for each restored volume:

   ```sh
   kubectl -n longhorn-system get volumes.longhorn.io <volume> \
     -o custom-columns=STARTED:.status.restoreInitiated,RESTORING:.status.restoreRequired,ROBUSTNESS:.status.robustness,NAMESPACE:.status.kubernetesStatus.namespace,PVC:.status.kubernetesStatus.pvcName
   ```

   Expected: `STARTED` `true` and `RESTORING` `false`, with the namespace
   and PVC of the table. Repeat until then: Longhorn sets both fields to
   `true` when the restore starts, and clears `RESTORING` only when the
   volume is healthy, or degraded where its settings allow that (v1.13.0
   source), so `RESTORING` `false` alone also shows before the restore has
   started. If `ROBUSTNESS` shows `faulted`
   while `RESTORING` stays `true`, the restore failed: stop; this document
   has no tested way to retry it. Do not delete the volume or any backup
   before a retry has been worked out ("Failure modes").

   Once the restore has finished, use "Create PV/PVC" on the volume's entry
   on the Volume page, with "Use Previous PVC" ticked, which takes the
   namespace and the PVC name recorded in the backup. Then:

   ```sh
   kubectl -n <namespace> get pvc <pvc>
   ```

   Expected: `Bound`, with `VOLUME` `<volume>`. If "Create PV/PVC" fails or
   creates only one of the two, see "Failure modes". Step 7 must not start
   until every volume of the table has passed both checks.

   In the restore dialog, leave "Restore Volume Recurring Job" at its
   default, which follows the setting `restore-volume-recurring-jobs`
   (`false` unless changed). Enabled, it creates the recurring jobs stored
   with the backup volume during the restore, and they then run on their
   schedules, with their retention, before step 10.

   Backups taken after the recovery go to the same backup volumes as the
   backups from before the loss (the Longhorn UI says so when the restored
   volume keeps the old name), and retention counts both (Longhorn v1.13.0
   source). After each backup a recurring job completes, it keeps the newest
   `retain` backups of that backup volume whose `RecurringJob` label names
   the job and deletes the older ones. A run that fails deletes nothing;
   backups without the label, such as those taken by hand, are never deleted
   by a job. The recurring jobs exist only from step 10 on, when Flux applies
   `l7-backup`. Counted in completed runs of each job, not in days: where a
   backup volume already holds `retain` labelled backups of the job, as every
   weekly one did on 2026-12-09, the first completed run deletes the oldest
   backup from before the loss, and the `retain`-th run (4 for `keep4`, 7 for
   `keep7`, 14 for `keep14`) deletes the newest.

   Before step 10, record the backups from before the loss outside the
   cluster; this command only reads:

   ```sh
   kubectl -n longhorn-system get backups.longhorn.io --sort-by=.status.snapshotCreatedAt \
     -o custom-columns=VOLUME:.status.volumeName,SNAPSHOT:.status.snapshotCreatedAt,STATE:.status.state,JOB:.status.labels.RecurringJob
   ```

   Then record a decision for each restored volume: either its backups from
   before the loss may be deleted as described above, or they must be kept.
   Step 10 starts only when every restored volume has a recorded decision
   and none says "keep": this document has no tested way to keep them while
   the recurring jobs run, and changing retention is a separate, reviewed
   change.

   `layers/l7-volumes` names Longhorn volumes by their names before the
   loss. Flux applies it in step 10 with `ssa: Merge`, which still creates
   an object that does not exist, and Longhorn's admission webhook (v1.13.0
   source) gives a Volume without a size the minimum size of 2 MiB. "Use
   Previous Name" keeps the names it lists. If `forgejo-runner-data` starts
   empty instead, its new volume gets a new name, and `l7-volumes` creates an
   empty 2 MiB volume as `pvc-abeb14e0-f9b5-4fdf-a806-0f7194065037` (not
   tested).

7. **Applications.** Applying `l5` starts Forgejo at once, and nothing in
   the cluster holds it back (see below), so this gate is checked by hand.

   Gate before `l5`: go on only if every line holds; otherwise stop.

   - [ ] Step 5.3 printed `condition met` for `Ready`; `SOURCE`, `TARGET`
     and `ARCHIVE_SERVER` were as expected; the repository count was
     non-zero and neither time was later than `TARGET`; the last `wait`
     printed `condition met` for `ContinuousArchiving`.
   - [ ] Step 6 passed for every volume of the table: `STARTED` `true`,
     `RESTORING` `false`, `ROBUSTNESS` not `faulted`, and its PVC `Bound`
     with `VOLUME` the restored volume.
   - [ ] `forgejo-db-1` is the only PVC with the label
     `cnpg.io/cluster=forgejo-db`, and no PVC in `forgejo-k8s` is bound to a
     volume restored from a backup of `forgejo-db-1`.
   - [ ] `forgejo-runner-data` was restored, or it was decided to let it
     start empty.

   ```sh
   kubectl -n forgejo-k8s get pvc
   ```

   Expected: `gitea-shared-storage`, `forgejo-db-1` and, if restored,
   `forgejo-runner-data`, each `Bound`; `gitea-shared-storage` with
   `VOLUME` `pvc-1d55d063-4b64-4cbd-8e46-015c77cf729e`. Any other PVC there
   was not created by this order: stop and find out where it came from.

   Then:

   ```sh
   kubectl apply -k flux-system/layers/l5-applications/
   kubectl -n flux-system wait helmrelease/forgejo --for=condition=Ready --timeout=30m
   kubectl -n forgejo-k8s get pvc gitea-shared-storage
   ```

   Expected: `condition met`, and the PVC still `Bound` to the volume
   restored in step 6.

   Nothing else keeps Forgejo from starting too early: the `forgejo`
   HelmRelease depends only on the `longhorn`, `cloudnative-pg` and
   `traefik` HelmReleases. Without a `gitea-shared-storage` PVC, the chart
   (17.3.3, `persistence.create`) creates an empty one, and its
   `init-app-ini` container writes an `app.ini` with a new `SECRET_KEY`;
   whatever Forgejo encrypts with that key until the volume is restored
   cannot be read afterwards. With the PVC restored, `init-app-ini`
   keeps the existing `app.ini`, and helm-controller (v1.7.2: Helm 4
   server-side apply, `disableTakeOwnership: false`) takes over the existing
   PVC instead of creating one; this was read from the source, not tested.
   While `forgejo-db-rw` does not answer, the `configure-gitea` container
   fails `gitea migrate` and the pod retries. In normal operation
   `l5-applications` waits for `l4-prerequisites`, whose `wait: true`
   includes the Cluster `forgejo-db`, but neither knows about Longhorn
   restores. That model is unchanged; Flux runs no layer before step 10.

8. **Check Forgejo's data.**

   ```sh
   kubectl -n forgejo-k8s exec deploy/forgejo -c forgejo -- \
     find /data/git/gitea-repositories -mindepth 2 -maxdepth 2 -type d -name '*.git' ! -name '*.wiki.git' | wc -l
   kubectl -n forgejo-k8s logs deploy/forgejo -c init-app-ini | grep 'An app.ini file already exists'
   ```

   Expected: the repository count of step 5.3, and the line `An app.ini
   file already exists. To prevent overwriting secret keys, these settings
   are dropped and remain unchanged:` (the chart lists the names of the kept
   settings after it, never their values). A different count means that a
   repository was created or deleted between the repositories' snapshot
   and the database's target time (step 3), or another mismatch between
   them: stop and find out why. A missing line means that `init-app-ini`
   found no `app.ini` and wrote a new `SECRET_KEY`: stop. The line shows
   only what the last run of `init-app-ini` found, so it confirms the
   restored `app.ini` only together with the PVC check of step 7.

9. **Reach Forgejo and push.** The push needs Forgejo's SSH port from
   outside the cluster, which only the Service `forgejo-ssh-public` of
   `l6-routes` provides. Apply that one file; the rest of `l6-routes` waits
   for Flux in step 10. Then check the server against the host key pinned in
   this repository (it is kept in `/data/ssh` on `gitea-shared-storage`) and
   push the step 4 commit. The first commands check what "Before you start"
   describes as far as the cluster and DNS show it; they change nothing but
   the Service, which `kubectl apply` reports as `created`, or `unchanged`
   when repeated:

   ```sh
   kubectl -n kube-system get configmap kube-proxy -o 'jsonpath={.data.config\.conf}' | grep '^mode:'
   kubectl apply -f flux-system/layers/l6-routes/forgejo-ssh-public-service.yaml
   kubectl -n forgejo-k8s get endpointslices -l kubernetes.io/service-name=forgejo-ssh-public \
     -o 'custom-columns=NODE:.endpoints[*].nodeName,READY:.endpoints[*].conditions.ready'
   addr=$(kubectl -n forgejo-k8s get service forgejo-ssh-public -o 'jsonpath={.spec.externalIPs[0]}')
   [ -n "$addr" ] && [ "$(dig +short A git.valentinus.dev)" = "$addr" ] && echo 'A record matches'
   dig +short AAAA git.valentinus.dev | wc -l
   [ -n "$addr" ] && [ "$(getent ahosts git.valentinus.dev | awk '{print $1}' | sort -u)" = "$addr" ] && echo 'resolver matches'
   ```

   Expected: `mode: iptables`, the mode the path was checked with (another
   mode: stop); no error from the `apply` (an admission error, for example
   from a policy that denies `externalIPs`: stop); one endpoint with `NODE`
   `w2` and `READY` `true` (if it shows `<none>` or `No resources found`,
   repeat that command after a few seconds); `A record matches`; `0` (some
   `wc` versions pad it with spaces); `resolver matches`. A missing line or
   another value: stop. `dig` asks a DNS server; `getent ahosts` resolves
   the name through the system's name service, as ssh does, so
   `/etc/hosts` counts too, and must return exactly that one address. On a workstation without an IPv6
   address of its own, `getent` leaves out IPv6 addresses (glibc
   `AI_ADDRCONFIG`), which the `AAAA` line covers for DNS. Then, in the same
   shell, check the server without pushing:

   ```sh
   kh=$(mktemp)
   sed -n 's/^ *forgejo-ssh\.forgejo-k8s\.svc\.cluster\.local /git.valentinus.dev /p' \
     flux-system/layers/l5-applications/forgejo-ssh-known-hosts.yaml >"$kh"
   wc -l <"$kh"
   export GIT_SSH_COMMAND="ssh -o ConnectTimeout=15 -o UserKnownHostsFile=$kh -o GlobalKnownHostsFile=/dev/null -o StrictHostKeyChecking=yes -o UpdateHostKeys=no -o ControlPath=none"
   $GIT_SSH_COMMAND -G git@git.valentinus.dev | grep -E '^(hostname|proxycommand|proxyjump|hostkeyalias|knownhostscommand|verifyhostkeydns|stricthostkeychecking|globalknownhostsfile) '
   git ls-remote origin refs/heads/k0s
   ```

   Expected: `wc` prints `1`; `ssh -G`, which prints the options ssh would
   use for git's connection without connecting (as the user `git`, so that
   `Match user` blocks apply), prints exactly the four lines
   `hostname git.valentinus.dev`, `stricthostkeychecking true`,
   `verifyhostkeydns false` and `globalknownhostsfile /dev/null`; and
   `ls-remote` prints one commit id with `refs/heads/k0s`. Otherwise stop
   here, before pushing:

   - Another `ssh -G` line or value comes from the workstation's ssh
     configuration. The `-o` options take precedence over it, but a
     `ProxyJump`, `ProxyCommand` or `HostName` there would route the
     connection elsewhere, a `HostKeyAlias` would look up another name than
     the pinned one, and a `KnownHostsCommand` or `VerifyHostKeyDNS` would
     trust keys other than the pinned one. `ControlPath=none` keeps ssh from
     reusing a connection opened earlier with another `known_hosts`. Remove
     the setting for this host and run the block again.
   - A host key error means that the server is not the restored Forgejo or
     that its host key was not restored: never accept another key.
   - A timeout, although the checks above passed, most likely means that
     the provider does not route the address to the server of `w2`, or that
     its firewall blocks port 22, both outside this repository. A firewall
     on the workstation's side, kube-proxy rules not yet in place, or
     Forgejo's SSH server not listening look the same; this document cannot
     tell them apart.
   - No output means that the restored repository has no `k0s` branch.

   Only then, in the same shell, push and compare:

   ```sh
   url=ssh://git@git.valentinus.dev/valeninki/k8s.git
   case "${GIT_SSH_COMMAND:-}" in
     *"UserKnownHostsFile=${kh:-unset} "*StrictHostKeyChecking=yes*)
       if [ "$(git remote get-url --all origin)" != "$url" ] ||
         [ "$(git remote get-url --push --all origin)" != "$url" ]; then
         echo "origin must fetch from and push to $url only: stop" >&2
       elif ! git ls-remote origin refs/heads/k0s |
         awk '$2 == "refs/heads/k0s" { f = 1 } END { exit !f }'; then
         echo 'origin has no k0s branch or cannot be reached: stop' >&2
       else
         git push --no-follow-tags origin refs/heads/k0s:refs/heads/k0s
         git rev-parse refs/heads/k0s
         git ls-remote origin refs/heads/k0s
       fi
       ;;
     *) echo 'GIT_SSH_COMMAND is not set by the check block: run it in this shell first' >&2 ;;
   esac
   ```

   Where the check block has not run in this shell, the block only prints
   the last message: ssh would otherwise fall back to the user's own
   `known_hosts`. It pushes nothing, and prints the first message, when
   `origin` fetches from or pushes to anything but the URL of "Before you
   start": a `pushurl`, a second `url` or an `insteadOf` or `pushInsteadOf`
   rewrite would let the push go elsewhere than the check, or around ssh
   and its pin. It pushes nothing, and prints the second message, when
   `origin` has no `refs/heads/k0s` or cannot be reached (`ls-remote` also
   matches the end of longer ref names, so `awk` compares the full name).
   The full refspec updates only `refs/heads/k0s`, whatever
   `remote.origin.push` or `push.default` say, and never forces; only a
   deletion of the branch by someone else between the `ls-remote` and the
   push would let the push create it. Expected: the push is a fast-forward,
   or reports `Everything up-to-date` when repeated; `rev-parse` and
   `ls-remote` print the same commit id, the one of step 4 or a later one
   that contains it. Different ids mean that Forgejo's `k0s` lacks the step
   4 commit: stop, since Flux would apply `initdb` and the old `serverName`
   in step 10. If the push is rejected (`fetch first` or
   `non-fast-forward`), the restored repository has commits the clone
   lacks: `git fetch origin`, rebase the step 4 commit onto `origin/k0s` and
   push again; never force-push.

   The file is the same object that Flux applies with `l6-routes` (that
   kustomization only lists it), and Flux takes it over in step 10. It is a
   plain TCP Service to Forgejo's own SSH server and does not pass Traefik,
   Cloudflare or the `cloudflare-aop` TLS option. The HTTPS route
   (`l6-routes/forgejo.yaml`) is not needed for the push.

10. **Flux takes over.** Only after the backup decision at the end of step
    6 is recorded for every restored volume and none says "keep": this step
    applies `l7-backup`, and the recurring jobs start with their retention.

    ```sh
    kubectl apply -k flux-system/
    kubectl -n flux-system wait gitrepository/flux-system --for=condition=Ready --timeout=10m
    kubectl -n flux-system get gitrepository flux-system -o custom-columns=REVISION:.status.artifact.revision
    kubectl -n flux-system wait kustomization --all --for=condition=Ready --timeout=60m
    ```

    Expected: the GitRepository is `Ready`, its revision is `k0s@sha1:`
    followed by the commit id that `git rev-parse refs/heads/k0s` printed
    in step 9, and then every Kustomization is `Ready`. The
    GitRepository needs `forgejo-flux-runtime` (step 1.3): Forgejo must
    accept its key, and its `known_hosts` must hold the restored host key.
    `l5-applications` is `Ready` only once every application is, Attic
    included (see "Attic after recovery"), and `l6-routes`, `l7-backup` and
    `l7-volumes` wait for it.

11. In Forgejo, run the admin task "Garbage collect all repositories". It
    rewrites commit-graph files; the 2026-12-05 test restore found one
    repository whose commit-graph listed commits no longer in its object
    store, while all objects were intact.
12. Nextcloud: run `occ files:scan --all` in the Nextcloud pod.
13. Check that Forgejo can still decrypt its Actions secrets (see "Forgejo
    secrets after recovery"); step 4 of "Attic after recovery" depends on
    the result.
14. Tier 3: the VictoriaMetrics TSDB is not restored by this order and
    starts empty; its weekly backups stay in the backup store. `attic-data`
    has no backup configured in this repository and starts empty; Attic
    then needs the steps in "Attic after recovery".

Longhorn backups of different volumes are taken minutes apart and are
crash-consistent per volume only. Vaultwarden, Nextcloud and CommaFeed
PostgreSQL volumes are restored as crash-consistent data directories;
PostgreSQL replays its own WAL on start.

The Forgejo database and its repositories come from different backups:
the database is recovered to the target time of step 3, the repositories
to their snapshot, whose exact time is lost with the cluster. Nothing in
the backup metadata proves that the two match, or that any two volumes
do; step 8 compares only the repository count, and step 5.3 only the
newest repository and action times with the target time.

### Failure modes

What a failed or interrupted operation can leave behind, and what is known
about repeating it. Versions: Longhorn 1.13.0, CloudNativePG 1.30.2 with
Barman Cloud plugin v0.16.0, Kubernetes 1.37. None of these failures was
tested; where the table has no retry, there is none.

| Operation | Possible partial state | Safe read-only checks | Retry condition | Stop condition |
|-----------|------------------------|-----------------------|-----------------|----------------|
| Longhorn restore (step 6) | a volume of the old name that is still restoring, detached or `faulted`; its name is taken, so a second restore under the same name fails | the volume command of step 6; `kubectl -n longhorn-system get backups.longhorn.io` | none: each backup is restored once, and no retry of a failed restore is documented | `ROBUSTNESS` `faulted` while `RESTORING` `true`, or no volume after the restore was started; leave the volume and its backup as they are |
| "Create PV/PVC" (step 6) | a PV without a PVC, a PVC `Pending`, or a PVC bound to another volume; Longhorn refuses to create a PV for a volume that already has one, and a PVC for a volume whose PVC exists | `kubectl get pv <volume>`; `kubectl -n <namespace> get pvc <pvc>` | neither the PV nor the PVC exists, and the volume passed the first check of step 6 | either exists without the PVC being `Bound` with `VOLUME` `<volume>` |
| Database recovery (step 5.2) | the Cluster `forgejo-db` and the PVC `forgejo-db-1` holding a partial restore; the Job `forgejo-db-1-full-recovery` retried up to 6 times (Kubernetes default `backoffLimit`) | `kubectl -n forgejo-k8s get cluster forgejo-db`; `kubectl -n forgejo-k8s get jobs,pods,pvc -l cnpg.io/cluster=forgejo-db`; the log of the Job's pods | the Job retries by itself; changing `forgejo-db.yaml` after 5.2 changes nothing, because `bootstrap` is read only when the first instance is created | the Job failed, or a check of 5.3 fails: follow "If the database recovery fails" |
| Database recovery again, with a new `serverName` | archive objects under each `serverName` an attempt used; a Cluster refuses to archive into a destination that is not empty | the `ARCHIVE_SERVER` and `ARCHIVING` columns of 5.3 and "Checking that backups run"; the list of `serverName` values used so far, kept by hand | the earlier Cluster and PVC `forgejo-db-1` are gone, and `forgejo-db.yaml` names a `serverName` that no attempt used and the recovery source `forgejo-db` | the recovery Job fails on a destination that is not empty, or `ContinuousArchiving` is not `True` after 30 minutes; never set the annotation `cnpg.io/skipEmptyWalArchiveCheck`, which turns off the check that keeps two clusters out of one archive |
| Applying `l5` (step 7) | some HelmReleases installed, others failed and not retried (`install.remediation.retries: 0`); Forgejo started on an empty volume if the gate was skipped | `kubectl -n flux-system get helmreleases`; `kubectl -n forgejo-k8s get pvc gitea-shared-storage`; the checks of step 8 | after fixing the cause, the forced attempt of step 2 for that HelmRelease | `gitea-shared-storage` not `Bound` to the restored volume, or the `init-app-ini` line of step 8 missing: Forgejo may have written a new `SECRET_KEY`; push nothing and do not start step 10 |
| Push (step 9) | Forgejo's `k0s` without the step 4 commit, after a rejected or interrupted push | `git ls-remote origin refs/heads/k0s` and `git rev-parse refs/heads/k0s`, with the pinned `known_hosts` of step 9 | the remote `k0s` is unchanged and the cause is fixed; a rejected push as step 9 describes; never force-push | a host key error, a timeout or no output from the first `ls-remote`, a stop message of the push block, or different ids after the push |

The Longhorn rows rest on the v1.13.0 source: "Create PV/PVC" checks for an
existing PV or PVC of the volume before it creates one, and a Volume, like
any Kubernetes object, cannot be created under a name that exists. Whether
deleting a failed restored volume leaves its backup untouched was not
checked, which is why the restore row has no retry. The database rows rest
on the CloudNativePG and plugin source: the PVC takes the instance name, an
existing PVC of that name is reused, and both the recovery and the first WAL
archiving after it check that the archive destination, the `serverName` of the `plugins`
entry, is empty unless the annotation above is set.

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
| manual | `forgejo-flux-runtime` | `flux-system` | `gotk-components.yaml` | step 10 |

### 1.1 Create the namespaces

`flux-system/gotk-components.yaml` (the output of `flux install --export`)
installs the Flux controllers and CRDs, which step 2 needs, and creates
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

### Forgejo database volumes

Two copies of the database exist, and the recovery order restores one:

| Copy | Kept in | Restored by | PVC after recovery |
|------|---------|-------------|--------------------|
| Primary: base backups and WAL | `s3://cluster-backup/cnpg/forgejo-db/` on `pi` | CloudNativePG `bootstrap.recovery`, step 5.2 | `forgejo-k8s/forgejo-db-1`, created by CloudNativePG with the label `cnpg.io/cluster: forgejo-db` |
| Secondary: weekly Longhorn backups of the old `forgejo-db-1` volume | the Longhorn backups whose `KubernetesStatus` names `forgejo-k8s` and `forgejo-db-1` (step 3) | nothing in the recovery order | none |

CloudNativePG names an instance's PVC after the instance, `forgejo-db-1`.
When a PVC of that name already exists and is not being deleted, it uses
that PVC instead of creating one (`createIfNotExists` in CloudNativePG
1.30.2, the version of chart 0.29.2). A secondary copy restored under that
name before step 5.2 would therefore become the volume the Barman restore
writes to, with an outcome that was not checked; restored after step 5.2,
"Create PV/PVC" fails because the name is taken. Step 3 leaves it out, and
its backups stay in the backup store. Once Flux runs, `l7-backup` adds the
backup labels to the new `forgejo-db-1`, whose volume has a new name. Its
backups therefore go to a new backup volume, and retention, which counts per
backup volume, never deletes the old volume's backups: they stay until
someone deletes them. No
procedure for recovering the database from the secondary copy exists or has
been tested; if the primary cannot be used, work one out then, and never
restore the copy as `forgejo-k8s/forgejo-db-1`.

### If the database recovery fails

CloudNativePG runs the recovery as the Job `forgejo-db-1-full-recovery`
without setting its `backoffLimit`, so Kubernetes retries a failed attempt
up to 6 times. If PostgreSQL logs `recovery ended before configured
recovery target was reached`, the WAL archive does not reach `targetTime`:
choose an earlier backup run in step 3, and decide and record its target
time again. CloudNativePG uses `bootstrap` only when it creates the first
instance, so changing `forgejo-db.yaml` after step 5.2 does not change the
existing Cluster.

Starting again means deleting the Cluster `forgejo-db` and the PVC
`forgejo-db-1`, which hold only the failed attempt because step 6 never
creates that PVC, and then repeating steps 4 and 5. In step 4, also give
the `plugins` entry a `serverName` that no attempt has used yet, for
example `forgejo-db-r2` instead of `forgejo-db-r1`, and add it to the list
of `serverName` values used so far ("Failure modes"). An attempt that got as
far as archiving, or as the base backup that `forgejo-db-daily` requests
at once (`immediate: true`), has written under its `serverName`. The
Barman Cloud plugin checks that the archive destination is empty before it
restores and again before it archives the first WAL of a recovered cluster
(CloudNativePG 1.30.2 and plugin v0.16.0 source): with a used `serverName`
the recovery Job fails, or, if it gets past that, the `ContinuousArchiving`
check of step 5.3 times out. Never set the annotation
`cnpg.io/skipEmptyWalArchiveCheck` to get past this check. Later recoveries
read from the `serverName` that finally archives. This was not tested.

## Forgejo secrets after recovery

Checked against Forgejo 17.0.2 (`image.tag` in
`layers/l5-applications/forgejo.yaml`) and its Helm chart 17.3.3 (`tag` of
the `forgejo` OCIRepository in `sources.yaml`).

| Material | Stored in | Restored by |
|----------|-----------|-------------|
| Actions secrets, TOTP secrets and other data encrypted with keys derived from `SECRET_KEY`; runner registration tokens | the `forgejo-db` database | the database recovery (steps 4 and 5) |
| `[security] SECRET_KEY`, from which the encryption keys are derived | `app.ini` (`/data/gitea/conf/app.ini`) on `gitea-shared-storage` | the Longhorn restore (step 6) |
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
changed by hand. Restoring the volume before Forgejo starts (steps 6 and 7)
brings it back.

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

`attic-data` has no backup configured in this repository, so a rebuilt
server starts with an empty database: no caches and no cache keypairs. A cache's private key exists only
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
2. Once Flux has applied `l6-routes` (recovery step 10), recreate the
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
