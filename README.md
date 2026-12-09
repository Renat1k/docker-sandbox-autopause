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

## How it is triggered

- A Cloudflare Worker runs hourly, checks Europe/Copenhagen local time, and dispatches this workflow with `workflow_dispatch`.
- The workflow can also be started manually from **Actions -> Docker sandbox schedule -> Run workflow**.
- The hourly `schedule` in the workflow file is a backup trigger.

## Credentials

GitHub Actions secrets, never in this repository:

- `DOCKER_ID` - Docker account name
- `DOCKER_PAT` - Docker token scoped to Cloud Sandboxes only, with no repository access
- `SANDBOX_ID` - the target sandbox

The Cloudflare Worker stores a separate GitHub token with workflow scope. It is kept in Cloudflare secrets, not here.

The workflow also writes a monthly keepalive commit so GitHub does not disable the public repository schedule after 60 days without repository activity.
