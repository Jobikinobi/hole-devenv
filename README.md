# hole-devenv

Portable development environment infrastructure for the HOLE Foundation.

This repo manages **what services run on each machine and how they connect**. For personal shell/editor/tool configuration, see [dotfiles](https://github.com/Jobikinobi/dotfiles).

---

## Architecture

Four layers make up the platform:

```
Layer 1: Tailscale        — mesh network, connects everything
Layer 2: chezmoi/dotfiles  — identity, makes any machine "yours"
Layer 3: Containers        — workloads (Weaviate, transparency engine)
Layer 4: Backups           — durability (R2, GHCR, Doppler)
```

This repo owns Layers 3 and 4. The [dotfiles repo](https://github.com/Jobikinobi/dotfiles) owns Layer 2. Tailscale (Layer 1) is configured in both.

## Three Container Runtimes

| Runtime | Where | Role |
|---------|-------|------|
| **OrbStack** | Mac Studio, Mac Mini | Local dev/staging. Test before deploying. |
| **Colima** | Mac Mini | Long-running infrastructure (Weaviate). |
| **LXD** | DigitalOcean droplets | Production. Native Linux, snapshot portability. |

See [ADR-001](docs/adr/001-three-runtime-strategy.md) for the full rationale.

## Stacks

- [`stacks/weaviate/`](stacks/weaviate/) — Legal corpus vector database (19 collections, 79K+ objects)
- [`stacks/hole-legal-assistant/`](stacks/hole-legal-assistant/) — Reference MCP server deployment

## Quick Start

```bash
# Clone
git clone git@github.com:Jobikinobi/hole-devenv.git
cd hole-devenv

# Deploy Weaviate on mac-mini
cd stacks/weaviate && docker compose up -d

# Backup Weaviate to R2
./scripts/weaviate-backup-r2.sh
```

## Related

- [dotfiles](https://github.com/Jobikinobi/dotfiles) — Personal environment (chezmoi, Brewfiles, shell config)
- [hole-backend](https://github.com/The-HOLE-Foundation/hole-backend) — Backend services and schemas
- [transparency-engine](https://github.com/The-HOLE-Foundation/transparency-engine) — FOIA drafting agent
