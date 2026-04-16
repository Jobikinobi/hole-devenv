# ADR-002: Weaviate Backup via API, Not File Copies

## Status
Accepted (2026-04-15)

## Context
Weaviate v1.25+ uses raft-based consensus for schema storage. The raft log is tied to the container's node identity (hostname). Copying the data directory to a new container produces a node ID mismatch — the new container bootstraps fresh and ignores the existing data files.

We learned this the hard way on 2026-04-14 when migrating Weaviate from one Colima instance to another. The data was on disk but inaccessible until we discovered the recovery env vars.

## Decision
Always use Weaviate's built-in backup API (`/v1/backups/s3`) targeting Cloudflare R2.

### Backup
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"id": "backup-YYYY-MM-DD"}' \
  http://mac-mini:8080/v1/backups/s3
```

### Restore
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"id": "backup-YYYY-MM-DD"}' \
  http://mac-mini:8080/v1/backups/s3/backup-YYYY-MM-DD/restore
```

### R2 Configuration
- Bucket: `hole-legal-assistant`
- Endpoint: `1a25a792e801e687b9fe4932030cf6a6.r2.cloudflarestorage.com`
- Credentials: `CLOUDFLARE_S3_ACCESS_KEY_ID` / `CLOUDFLARE_S3_SECRET_ACCESS_KEY` from Doppler

### Emergency Recovery (if you only have file copies)
Set these env vars on the new container:
- `CLUSTER_HOSTNAME=node1` (must match original)
- `RAFT_ENABLE_ONE_NODE_RECOVERY=true`

## Consequences
- Backups are portable and self-contained (schema + data + vectors)
- Restore works on any Weaviate instance, no node ID matching needed
- R2 storage cost is minimal (~$0.015/GB/month)
- Must schedule regular backups (not automatic by default)
