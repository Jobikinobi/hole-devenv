# ADR-003: Doppler Service Tokens for Headless Environments

## Status
Accepted (2026-04-15)

## Context
Doppler CLI uses the macOS keychain (or Linux keyring) to store authentication tokens. This works in interactive GUI sessions but fails in:
- SSH sessions (no keychain access)
- Docker containers (no keyring daemon)
- CI/CD environments (no interactive auth)
- LXD system containers (headless)

The failure is silent — `doppler secrets get` returns an error about keyring access, and tools that depend on those env vars (Postman CLI, Mem0) stop working.

## Decision
Use Doppler service tokens (`DOPPLER_TOKEN` env var) for all headless environments. Keep interactive keyring auth for local GUI sessions.

### How It Works
1. Create a service token in Doppler dashboard (scoped to project/config)
2. Set `DOPPLER_TOKEN=dp.st.xxx` as an environment variable
3. Doppler CLI detects `DOPPLER_TOKEN` and uses it instead of the keyring

### Where to Apply
- **chezmoi templates**: Check `$SSH_CONNECTION` before calling Doppler
- **Docker containers**: Pass `DOPPLER_TOKEN` via `-e` flag or `.env` file
- **LXD containers**: Set in container profile or `/etc/environment`
- **CI/CD**: Use GitHub Actions secrets

### Token Storage
- Service tokens go in Doppler itself (meta, but correct)
- For bootstrap scenarios, use Tailscale's encrypted secret distribution

## Consequences
- Service tokens are scoped and revocable (better security than keyring in some cases)
- Must create and manage tokens per environment
- Tokens should be rotated periodically
- Never store service tokens in git — use Doppler, GitHub Secrets, or env vars
