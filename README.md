# VPS stacks

Docker Compose stacks for the Contabo VPS (Debian 12, einzcloud.com), mirrored from `/home/einzerox/docker` on the server.

## Stacks

| Directory | Service | Notes |
|---|---|---|
| `pangolin/` | Pangolin 1.28.3 + Gerbil 1.6.1 + Traefik v3.7.23 | Remote-access front door; `blueprint.yaml` is the Pangolin blueprint |
| `pocketid/` | Pocket-ID v3.2.0 | OIDC/SSO at auth.einzcloud.com; data/cache owned by 65532:65532 |
| `uptimekuma/` | Uptime Kuma 2.5.13 | status.einzcloud.com; exact tag pin (`:latest` is stuck on 1.x) |
| `ntfy/` | ntfy v2.38.4 | ntfy.einzcloud.com |
| `backrest/` | Backrest v1.15.1 | UI on 127.0.0.1:9898 only |
| `vscode/` | code-server | Dormant; mounts docker.sock — review before reviving |
| `webtop/` | Webtop | Dormant |

## Secrets

Real `.env` files, data directories, and Pangolin's `config/` (database, certificates) are **not** in this repo — see `.gitignore` and each stack's `.env.example` for the variables to fill in on the server.

## Updating

Edit on the server, verify the service is healthy, then sync the changed compose file here. Backups live on the VPS under `~/backup-YYYY-MM-DD/`.
