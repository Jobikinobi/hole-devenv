# CLAUDE.md — hole-devenv

Infrastructure-as-code for the HOLE Foundation portable development platform.

## Project Scope

This repo manages container stacks, deployment profiles, backup automation, and architecture decisions. It does NOT manage personal dotfiles (shell config, editor settings, etc.) — that's the [dotfiles repo](https://github.com/Jobikinobi/dotfiles).

## Key Conventions

- **ADRs** in `docs/adr/` follow the format: title, status, context, decision, consequences
- **Docker Compose stacks** in `stacks/` are parameterized via `.env` or Doppler
- **Scripts** in `scripts/` are designed to run on any machine on the Tailscale mesh
- **Secrets** are NEVER stored in this repo — always use Doppler

## Infrastructure

- **Tailnet**: `lemming-likert.ts.net` (MagicDNS enabled)
- **Weaviate**: `http://mac-mini:8080` (19 collections, backed up to R2)
- **Doppler**: Secrets in `backend/prd` project
- **GHCR**: Docker images at `ghcr.io/jobikinobi/`

## Important

- Always use Context7 (`ctx7`) for documentation lookup before guessing
- Weaviate MUST be backed up via the `/v1/backups/s3` API, NOT by copying data directories
- When restoring Weaviate, set `CLUSTER_HOSTNAME=node1` and `RAFT_ENABLE_ONE_NODE_RECOVERY=true`
