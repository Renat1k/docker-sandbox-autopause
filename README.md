# Docker sandbox schedule

Public automation repository. It contains no credentials, tokens, or sandbox identifiers.

The workflow starts and stops an OpenCode cloud sandbox on a schedule in **Europe/Copenhagen**:

| Time | Action |
|---|---|
| 02:00 every day | stop |
| 07:00 Monday-Friday | start |
| 09:00 Monday-Friday | stop |
| 15:00 Monday-Friday | start |

There is no automatic start on weekends. A sandbox started manually runs until the next scheduled stop.

## Credentials

Stored as GitHub Actions secrets, never in this repository:

- `DOCKER_ID` - Docker account name
- `DOCKER_PAT` - Docker token scoped to Cloud Sandboxes only, with no repository access
- `SANDBOX_ID` - the target sandbox

## Manual control

Open **Actions -> Docker sandbox schedule -> Run workflow** and choose `dry-run`, `start`, or `stop`.

The workflow also writes a monthly keepalive commit so GitHub does not disable the schedule after 60 days without repository activity.
