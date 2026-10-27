# Getting Started

This walkthrough creates an HTTP scenario, validates it, schedules it, and reads the result.

## 1. Create a scenario

`scenarios/smoke.yml`:

```yaml
name: Smoke
description: Homepage and health endpoint
base_url: https://example.com
schedule: "*/5 * * * *"
tags: [smoke, api]
group: core
timeout: 30000

variables:
  EXPECTED_TITLE: "Example Domain"

headers:
  User-Agent: "scenarii-monitor/1.0"

steps:
  - name: Homepage
    action: http.get
    url: /
    expect:
      status: 200
      body_contains: "{{EXPECTED_TITLE}}"
      response_time_under: 2000

  - name: Health
    action: http.get
    url: /health
    retries: 2
    retry_delay: 500
    expect:
      status_in: [200, 204]
```

## 2. Validate

```bash
node dist/index.js validate scenarios/smoke.yml
```

Machine-readable validation for CI:

```bash
node dist/index.js validate --all --json
```

Validation checks YAML syntax, unknown fields (with suggestions), cron expressions, and fields required by each action.

## 3. Run once

```bash
node dist/index.js trigger scenarios/smoke.yml --fail-on failure
```

Exit code `1` means the scenario failed. Use `--fail-on none` when a non-blocking run is wanted.

## 4. Start the server

```bash
node dist/index.js server --scenarios-dir ./scenarios
```

Open <http://localhost:3000>, sign in, and open **Scenarios**. The scenario refreshes automatically over WebSocket.

## 5. Inspect a run

Click the scenario name. The detail page shows:

- duration and success trends,
- SLA for the last 7 days,
- per-run step results,
- captured request/response details for failed HTTP steps,
- a **Compare** action for two runs.

## 6. Automate

Trigger from CI with a scoped token:

```bash
curl -X POST \
  -H "Authorization: Bearer $TRIGGER_TOKEN" \
  "https://scenarii.example.com/api/scenarios/Smoke/run?wait=true"
```

Response:

```json
{
  "status": "passed",
  "run_id": 42,
  "metrics": {
    "run_id": 42,
    "scenario_name": "Smoke",
    "success": true,
    "duration_ms": 183,
    "steps": []
  }
}
```

Fetch the stored run later:

```bash
curl -H "Authorization: Bearer $READ_TOKEN" \
  https://scenarii.example.com/api/runs/42
```

## Next steps

- Add browser steps: [Actions](Actions)
- Keep secrets out of YAML: [Variables and Secrets](Variables-and-Secrets)
- Target staging/production: [Environments](Environments)
- Configure alerts: [Notifications](Notifications)
