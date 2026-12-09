# SOPS Secret Layer

This layer is intentionally empty until an off-cluster SOPS age or KMS root of
trust is provisioned. It will contain encrypted Secrets for the infrastructure
and application credentials referenced by the later layers.

The Flux Git SSH identity is not placed here because source-controller needs it
before Flux can fetch this repository. Bootstrap automation must provision that
Secret first.

## Secrets currently created outside Git

Until then, these Secrets must exist before the layers that use them. Where a
bootstrap kustomization exists, copy its `.env.example` file(s) to the name
without `.example`, fill them in and run `kubectl apply -k <dir>/` from the
repository root. None of these directories creates its namespace, so the
apply fails until the namespace exists: `kube-system` comes with the cluster,
`flux-system` with `flux-system/gotk-components.yaml`, and all others with
`flux-system/layers/l2-namespaces/`. On a new cluster, follow recovery step 1
in [DISASTER-RECOVERY.md](../../DISASTER-RECOVERY.md).

| Namespace | Secret | Keys | Bootstrap |
|-----------|--------|------|-----------|
| `flux-system` | `forgejo-flux-runtime` | `identity`, `identity.pub`, `known_hosts` | manual |
| `kube-system` | `cloudflare-api-token-secret` | `api-token` | `cert-manager/` |
| `longhorn-system` | `cluster-key` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_ENDPOINTS` | `longhorn/` |
| `forgejo-k8s` | `db-secret` | `username`, `password` | `forgejo/` |
| `forgejo-k8s` | `forgejo-admin-secret` | `username`, `password` | `forgejo/` |
| `forgejo-k8s` | `forgejo-runner-secret` | `token` | manual (runner registration token) |
| `forgejo-k8s` | `flake-bot-deploy-key` | `id_ed25519` | manual |
| `forgejo-k8s` | `shark-renovate-token` | `token` | manual (Forgejo token) |
| `forgejo-k8s` | `shark-github-token` | `token` | manual (GitHub token) |
| `nextcloud-k8s` | `nextcloud-app-secret` | `nextcloud_admin_username`, `nextcloud_admin_password` | `nextcloud/` |
| `nextcloud-k8s` | `nextcloud-db-secret` | `nextcloud_db_username`, `nextcloud_db_password`, `nextcloud_db_admin_password` | `nextcloud/` |
| `metrics-k8s` | `vm-grafana` | `admin-user`, `admin-pass`, `ldap-toml` | `metrics/` |
| `commafeed-k8s` | `commafeed-postgresql` | `database`, `username`, `password` | `commafeed/` |
| `vaultwarden-k8s` | `vaultwarden-postgresql` | `database`, `username`, `password` | `vaultwarden/` |
| `attic-k8s` | `attic-secret` | `ATTIC_SERVER_TOKEN_RS256_SECRET_BASE64`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | `attic/` |

No manifest or Helm value in this repository reads `ldap-toml` from
`vm-grafana` (the Grafana `ldap` values are not set), and the key is empty in
`metrics/.grafana-secret.env.example`. Whether anything outside this
repository reads the live key has not been checked, so keep it until that is
known.

The `wildcard-valentinus.dev-tls` Secret is issued by cert-manager in
`traefik` and copied to the application namespaces by reflector.

`l4-prerequisites/forgejo-db-backup.yaml` adds reflector annotations to
`longhorn-system/cluster-key` (with `kustomize.toolkit.fluxcd.io/ssa: Merge`, so
Flux never takes over its data). Reflector mirrors it to `forgejo-k8s/cluster-key`
for the CloudNativePG Barman Cloud plugin; do not create that copy by hand.
Applied by hand with `kubectl apply` after `kubectl apply -k longhorn/`, that
file deletes the Secret's data; recovery step 3 in
[DISASTER-RECOVERY.md](../../DISASTER-RECOVERY.md) shows the safe order.
