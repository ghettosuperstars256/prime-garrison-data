# prime-garrison-data

**Data Bus Repository** — Shared state between the Prime Garrison Vercel frontend and VPS backend.

## Architecture

This repository acts as the data layer between two independently deployed systems:
- **Frontend**: Next.js on Vercel (primegarrison.cloud) — reads/writes via GitHub API
- **Backend**: FastAPI on VPS (72.62.37.6) — reads/writes via GitHub API (cron jobs, workflows)

## File Structure

| File | Purpose | Read By | Write By |
|------|---------|---------|----------|
| `action-items.json` | Action items log | Frontend | Frontend (admin), Backend (status updates) |
| `settings.json` | Organization settings | Both | Frontend (admin) |
| `clients.json` | Client records | Frontend | Backend (workflows) |
| `cron-status.json` | Cron job status | Frontend | Backend (cron runner) |
| `workflows.json` | Available workflows | Frontend | Backend (updates) |
| `cron/output/` | Cron job output files | Frontend | Backend |

## Conventions

- All JSON files include `version` and `last_updated` fields
- Dates use ISO 8601 format (YYYY-MM-DD or YYYY-MM-DDTHH:MM:SSZ)
- IDs follow format: `AI-XXX` (action items), `CL-XXX` (clients), `cron-XXX` (jobs)
- Status values: `open`, `in_progress`, `resolved`, `wont_do`, `active`, `archived`

## Atomic Commits

All writes use the GitHub Contents API with `message` + `sha` for optimistic concurrency.
If a write fails due to stale SHA, the caller should re-read and retry.

## Rate Budget

GitHub API: 5,000 requests/hour (authenticated).
Typical usage:
- Frontend: ~100 requests/hour (polling every 60s, 3 endpoints)
- Backend: ~50 requests/hour (cron output writes, action item updates)
- Total: ~150 requests/hour (well within budget)
