# REST API

The API is served by the same process as the dashboard. JSON in, JSON out, with `X-Request-Id` on responses.

## Authentication

Two mechanisms are accepted:

1. Dashboard session cookie (browser).
2. Bearer token (CI and integrations).

```bash
curl -H "Authorization: Bearer $TOKEN" https://scenarii.example.com/api/scenarios
```

When `api.auth.enabled` is true, a token is required for API calls made without a session. Scopes:

| Scope | Allows |
|-------|--------|
| `read` | Lists, history, runs, diffs, exports, metrics, screenshots |
| `trigger` | Run, cancel, pause, resume, bulk actions |
| `admin` | Imports, config writes, backup, users, artifact approval |

`admin` implies `read` and `trigger`. The legacy `api.auth.api_key` is an admin token.

```yaml
api:
  auth:
    enabled: true
    api_key: "{{env.API_ADMIN_KEY}}"
    tokens:
      - name: ci-read
        token: "{{env.API_READ_TOKEN}}"
        scopes: ["read"]
      - name: ci-trigger
        token: "{{env.API_TRIGGER_TOKEN}}"
        scopes: ["trigger"]
```


## Endpoint summary

### Scenarios

| Method | Path | Scope | Description |
|--------|------|-------|-------------|
| GET | `/api/scenarios` | read | List scenarios; `?tag=&group=` |
| POST | `/api/scenarios/import` | admin | Import YAML bundle/string |
| GET | `/api/scenarios/export` | read | Download all scenarios as YAML |
| GET | `/api/groups` | read | Distinct groups |
| GET | `/api/scenarios/:name` | read | Detail + paginated history |
| GET | `/api/scenarios/:name/history` | read | Raw history |
| POST | `/api/scenarios/:name/run` | trigger | Trigger; `?wait=true` blocks |
| POST | `/api/scenarios/:name/cancel` | trigger | Stop a running scenario |
| POST | `/api/scenarios/:name/pause` | trigger | Pause scheduling |
| POST | `/api/scenarios/:name/resume` | trigger | Resume scheduling |
| GET | `/api/scenarios/:name/config` | read | Download YAML |
| PUT | `/api/scenarios/:name/config` | admin | Save YAML |
| DELETE | `/api/scenarios/:name/config` | admin | Delete scenario |
| GET | `/api/scenarios/:name/export/json` | read | History as JSON |
| GET | `/api/scenarios/:name/export/csv` | read | History as CSV |
| GET | `/api/scenarios/:name/sla` | read | SLA summary |
| GET | `/api/tags` | read | Distinct tags |

### Runs and overview

| Method | Path | Scope | Description |
|--------|------|-------|-------------|
| GET | `/api/overview?days=30` | read | Heatmap, slowest p95, flakiest |
| GET | `/api/runs/:id` | read | One persisted run with steps |
| GET | `/api/runs/:id/diff/:baseId` | read | Side-by-side run diff |

### Bulk actions

| Method | Path | Scope | Body |
|--------|------|-------|------|
| POST | `/api/scenarios/bulk/run` | trigger | `{"tag"}` or `{"group"}` or `{"names"}` |
| POST | `/api/scenarios/bulk/pause` | trigger | same |
| POST | `/api/scenarios/bulk/resume` | trigger | same |

### System and artifacts

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/status` | public | Summary counts |
| GET | `/api/health` | public | 200 ready, 503 initializing |
| GET | `/api/metrics` | token read | Prometheus text |
| POST | `/api/backup` | admin | Create a database backup |
| GET | `/api/artifacts/screenshots` | read | List screenshot files |
| GET | `/api/artifacts/screenshots/file?file=` | read | Serve one screenshot |
| POST | `/api/artifacts/screenshots/approve` | admin | Promote a diff to baseline |
| POST | `/api/artifacts/screenshots/reject` | admin | Delete a diff |
| POST | `/api/webhooks/github` | signature | GitHub push/PR |
| POST | `/api/webhooks/gitlab` | token | GitLab push/MR |
| GET | `/api/public/scenario/:name` | public | Public scenario detail |
| GET | `/public/status/:name` | public | Public HTML status page |

### Authentication and profile

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/login` | Local login |
| POST | `/api/auth/login/2fa` | TOTP/recovery step |
| POST | `/api/auth/logout` | Clear session |
| GET | `/api/auth/me` | Current identity |
| GET | `/api/auth/oidc` | Start OIDC |
| GET | `/api/auth/callback` | OIDC callback |
| GET/POST/PUT/DELETE | `/api/auth/users...` | User management (admin) |
| GET/PUT | `/api/profile` | Profile |
| POST/DELETE | `/api/profile/avatar` | Avatar |
| POST | `/api/profile/password` | Change password |
| POST | `/api/profile/totp/setup|enable|disable` | Two-factor |

## Triggering a run

Fire-and-forget:

```bash
curl -X POST \
  -H "Authorization: Bearer $TRIGGER_TOKEN" \
  https://scenarii.example.com/api/scenarios/Smoke/run
```

```json
{"status":"triggered","scenario":"Smoke"}
```

Blocking CI run:

```bash
curl -X POST \
  -H "Authorization: Bearer $TRIGGER_TOKEN" \
  "https://scenarii.example.com/api/scenarios/Smoke/run?wait=true"
```

```json
{
  "status": "failed",
  "run_id": 43,
  "metrics": {
    "run_id": 43,
    "scenario_name": "Smoke",
    "started_at": "2026-10-27T19:00:00.000Z",
    "finished_at": "2026-10-27T19:00:01.200Z",
    "duration_ms": 1200,
    "success": false,
    "steps": []
  }
}
```

`wait=true` forces persistence so `/api/runs/:id` is immediately usable.

```mermaid
sequenceDiagram
  autonumber
  participant CI
  participant API
  participant Runner
  participant DB as Database

  CI->>API: POST /api/scenarios/Smoke/run?wait=true
  API->>DB: create run row
  API->>Runner: execute scenario
  Runner->>DB: complete run + steps
  Runner-->>API: metrics + run_id
  API-->>CI: 200 status + run_id + metrics
  CI->>API: GET /api/runs/:id
  API->>DB: read run + steps
  API-->>CI: 200 run detail
```

## Fetching a run

```bash
curl -H "Authorization: Bearer $READ_TOKEN" \
  https://scenarii.example.com/api/runs/43
```

```json
{
  "run_id": 43,
  "scenario_name": "Smoke",
  "started_at": "2026-10-27T19:00:00.000Z",
  "finished_at": "2026-10-27T19:00:01.200Z",
  "duration_ms": 1200,
  "success": false,
  "flaky": false,
  "steps": [
    {
      "step_name": "Homepage",
      "action": "http.get",
      "success": false,
      "status_code": 500,
      "response_time_ms": 1200,
      "attempts": 1,
      "error": "Expected status 200, got 500",
      "timestamp": "2026-10-27T19:00:00.000Z",
      "request_url": "https://example.com/",
      "request_method": "GET",
      "request_headers": {"accept":"*/*"},
      "response_headers": {"content-type":"text/html"},
      "response_body": "..."
    }
  ]
}
```

Captured request/response data is only stored for failed steps, with sensitive headers redacted and bodies capped at about 8 kB.

## Comparing runs

```bash
curl -H "Authorization: Bearer $READ_TOKEN" \
  https://scenarii.example.com/api/runs/43/diff/42
```

```json
{
  "scenario_name": "Smoke",
  "base": {"run_id":42,"success":true,"duration_ms":900,"started_at":"..."},
  "target": {"run_id":43,"success":false,"duration_ms":1200,"started_at":"..."},
  "status_changed": true,
  "duration_delta_ms": 300,
  "duration_delta_pct": 33.33,
  "steps": [
    {
      "step_name": "Homepage",
      "action": "http.get",
      "base": {"success":true,"status_code":200,"duration_ms":900},
      "target": {"success":false,"status_code":500,"duration_ms":1200,"error":"Expected status 200, got 500"},
      "status_changed": true,
      "duration_delta_ms": 300,
      "duration_delta_pct": 33.33,
      "error_changed": true
    }
  ]
}
```

Both runs must belong to the same scenario.

## Overview

```bash
curl -H "Authorization: Bearer $READ_TOKEN" \
  "https://scenarii.example.com/api/overview?days=30"
```

```json
{
  "days": 30,
  "totals": {"runs":120,"passed":117,"failed":3,"flaky":2},
  "daily": [{"date":"2026-09-28","total":4,"passed":4}, "..."],
  "slowest": [
    {"name":"Checkout","total_runs":30,"passed_runs":29,"failed_runs":1,"flaky_runs":1,"avg_ms":1840,"p95_ms":2400}
  ],
  "flakiest": [
    {"name":"Search","total_runs":30,"passed_runs":30,"failed_runs":0,"flaky_runs":3,"avg_ms":420,"p95_ms":780}
  ]
}
```

## Bulk actions

```bash
curl -X POST \
  -H "Authorization: Bearer $TRIGGER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tag":"critical"}' \
  https://scenarii.example.com/api/scenarios/bulk/run
```

```json
{"matched":4,"triggered":4,"names":["Checkout","Health","Login","Search"]}
```

Pause/resume only affect scheduled scenarios:

```json
{"matched":4,"paused":2,"names":["Checkout","Search"]}
```

## Exports

```bash
curl -H "Authorization: Bearer $READ_TOKEN" \
  -o smoke.csv \
  https://scenarii.example.com/api/scenarios/Smoke/export/csv

curl -H "Authorization: Bearer $READ_TOKEN" \
  -o smoke.json \
  https://scenarii.example.com/api/scenarios/Smoke/export/json

curl -H "Authorization: Bearer $READ_TOKEN" \
  -o smoke.yml \
  https://scenarii.example.com/api/scenarios/Smoke/config
```

## Import

```bash
curl -X POST \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d "$(jq -Rs '{yaml: .}' < smoke.yml)" \
  https://scenarii.example.com/api/scenarios/import
```

The import replaces the file when the scenario name already exists.

## Prometheus

```bash
curl -H "Authorization: Bearer $READ_TOKEN" \
  https://scenarii.example.com/api/metrics
```

Exports `scenarii_scenario_runs_total`, `scenarii_scenario_duration_ms`, `scenarii_scenario_success`, `scenarii_scenario_last_run_seconds`, step metrics, and notification delivery counters.

## Errors

```json
{"error":"API token is missing the \"trigger\" scope"}
```

| Status | Meaning |
|--------|---------|
| 400 | Invalid input or missing body |
| 401 | Missing/invalid session or token |
| 403 | Token lacks scope or user lacks admin |
| 404 | Unknown scenario/run/file |
| 500 | Server error |

All responses include `X-Request-Id`; include it when reporting problems.

Next: [Dashboard](Dashboard).
