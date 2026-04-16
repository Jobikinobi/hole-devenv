# ADR-001: Three Container Runtime Strategy

## Status
Accepted (2026-04-15)

## Context
The HOLE Foundation runs containerized services across macOS workstations and DigitalOcean droplets. We need to choose container runtimes that support local development, staging, and production deployment — all connected via Tailscale mesh networking.

Docker Desktop is slow and expensive ($11/mo per seat). Native Linux containers (LXD) don't run on macOS. OrbStack is fast but costs $8/mo. Colima is free but has fewer features.

## Decision
Use three complementary runtimes, each for a specific role:

### OrbStack (Mac Studio + Mac Mini) — Local Dev/Staging
- Fast Docker + Linux machine support
- Native macOS filesystem sharing
- Test multi-container stacks before deployment
- Tailscale can be installed inside OrbStack Linux machines
- Cost: $8/mo (shared across all machines)

### Colima (Mac Mini) — Long-Running Infrastructure
- Free, already deployed and optimized (virtiofs mount type)
- Runs Weaviate and other persistent services
- Docker Compose for service management
- Volume persistence across restarts

### LXD (DigitalOcean) — Production
- Native Linux, zero VM overhead
- System containers that behave like real machines (systemd, sshd)
- Snapshot and export for portability between droplets
- `lxc export` → move to any LXD host → `lxc import`

## Consequences
- Must maintain awareness of which runtime is active (docker context)
- OrbStack and Colima can conflict if both try to claim the Docker socket
- LXD requires Linux hosts (not available on macOS natively)
- Services must be parameterized to work across all three runtimes
