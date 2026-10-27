# Dashboard

The Angular dashboard is served at `/` by the API process. Authentication is on by default; public status pages remain anonymous.

## Pages

| Page | Path | Purpose |
|------|------|---------|
| Scenarios | `/scenarios` | List, filter, run, pause, import, export |
| Overview | `/overview` | Cross-scenario health |
| Scenario detail | `/scenario/:name` | Trends, history, run diff |
| Editor | `/scenario/:name/edit` or `/scenario/new` | YAML editing with highlighting |
| Artifacts | `/artifacts` | Screenshots and baselines |
| Users | `/users` | Admin user management |
| Docs | `/docs` | In-app reference |
| Profile | `/profile` | Email, language, theme, avatar, password, 2FA |
| Public status | `/public/status/:name` | Shareable anonymous status page |

```mermaid
flowchart LR
  L["/scenarios<br/>list"] --> D["/scenario/:name<br/>detail"]
  O["/overview<br/>heatmap · p95 · flaky · bulk"] --> D
  D --> C["Compare two runs"]
  D --> A["/artifacts<br/>screenshots"]
  D --> E["/scenario/:name/edit<br/>YAML editor"]
  P["/public/status/:name<br/>anonymous"] -.-> D
```

## Scenario list

- Pass/fail badge for the latest run.
- Group and tag badges with filter dropdowns.
- Last run time, duration, total runs.
- Run now, cancel, pause/resume, detail link.
- Import a `.yml`/`.yaml` file; existing scenario names are replaced.
- Auto-refreshes via WebSocket and a 5-second poll fallback.

## Overview

- Pass-rate calendar heatmap for 7/30/90 days.
- Summary cards: runs, pass rate, failures, flaky runs.
- Slowest scenarios by p95, with average duration and run count.
- Flakiest scenarios by flaky-run ratio.
- Bulk run/pause/resume by tag or group.

Pick a tag or group, then choose **Run all**, **Pause all**, or **Resume all**. Pause/resume only changes scheduled scenarios.

## Scenario detail

- SLA for the last 7 days.
- Duration trend and success-rate charts.
- Per-step breakdown for each run.
- Failed request/response details, redacted and size-capped.
- Paginated history.
- **Compare** modal for any two runs.
- Live ticker while a run is in progress.
- Export JSON/CSV/YAML.
- Copy a public status link.
- Edit YAML.

### Run diff

1. Open a scenario.
2. Click **Compare** in the toolbar.
3. Select baseline and target runs.
4. Inspect run-level and per-step status, duration delta, and error changes.

Added or removed steps appear with one side empty. Status/error changes highlight the row.

## Artifacts

Screenshots are stored under the data directory:

```text
data/screenshots/
data/screenshots/baselines/
data/screenshots/diffs/
```

- View any artifact.
- Approve a diff to replace its baseline.
- Reject a diff to delete it.
- Retention follows `storage.retentionDays`; old screenshots are pruned daily.

## Users

Admins can:

- create users with a generated or explicit password,
- change roles between `admin` and `user`,
- change passwords,
- delete users.

An admin cannot delete their own account or demote themselves, preventing lockout.

## Profile

- Email, language (English/French/German/Spanish), light/dark theme.
- Avatar upload (cropped PNG, stored in the database).
- Password change.
- TOTP setup with QR code and one-time recovery codes.

## Public status page

`/public/status/:name` shows:

- current status,
- 7-day SLA,
- total/passed/failed runs,
- response-time and success-rate charts.

No authentication is required. Use it in READMEs or status dashboards.

## Real-time updates

`/ws` broadcasts:

```json
{"type":"scenario_run","run_id":42,"scenario_name":"Smoke","success":true,"duration_ms":183,"timestamp":"..."}
```

```json
{"type":"step_progress","run_id":42,"scenario_name":"Smoke","step_name":"Homepage","action":"http.get","status":"running","timestamp":"..."}
```

`run_id` is stable from the first step event and matches `/api/runs/:id`.

## Themes and languages

- Theme preference is stored per profile.
- Language preference is stored per profile.
- Public pages follow `Accept-Language` until a session exists.

Next: [Authentication](Authentication).
