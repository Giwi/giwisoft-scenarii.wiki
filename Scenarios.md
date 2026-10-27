# Scenarios

A scenario is a YAML file in the scenarios directory. The filename is not significant; the `name` field is the identity used by the dashboard, API, and database.

## Complete example

```yaml
name: Checkout flow
description: Login, add to cart, and verify the order API
base_url: https://shop.example.com
schedule: "*/10 * * * *"
timeout: 120000
ignoreHTTPSErrors: false
tags: [critical, checkout]
group: commerce
depends_on: Health check

variables:
  USER_EMAIL: "{{env.TEST_USER_EMAIL}}"
  USER_PASSWORD: "{{env.TEST_USER_PASSWORD}}"

headers:
  Accept: application/json
  Authorization: "Bearer {{API_TOKEN}}"

time_windows:
  - start: "08:00"
    end: "20:00"

alert:
  consecutive_failures: 3
  max_silence: 30
  failures_in_window:
    count: 4
    window: 60

steps:
  - name: Login
    action: http.post
    url: /api/login
    body:
      email: "{{USER_EMAIL}}"
      password: "{{USER_PASSWORD}}"
    variables:
      auth_token: $.token
    expect:
      status: 200
      json_path: $.token
      body_schema:
        type: object
        required: [token]
        properties:
          token: { type: string }

  - name: Open catalogue
    action: browser.navigate
    url: /catalogue

  - name: Search
    action: browser.fill
    selector: 'input[type="search"]'
    value: "monitor"

  - name: Submit search
    action: browser.press
    value: Enter
    condition:
      if_step: Search
      if_success: true

  - name: Product visible
    action: browser.assert
    selector: ".product-card"
    value: "Monitor"

  - name: Checkout API
    action: http.post
    url: /api/checkout
    headers:
      Authorization: "Bearer {{auth_token}}"
    body:
      sku: "SKU-1"
    expect:
      status: 201
      json_path: $.order_id

  - include: cleanup-cart
```

## Top-level fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Unique scenario name |
| `description` | string | no | Human-readable purpose |
| `base_url` | string | no | Base for relative step URLs |
| `schedule` | cron string | no | Run on this cron expression |
| `timeout` | number | no | Per-run timeout in ms (default 120000) |
| `ignoreHTTPSErrors` | boolean | no | Accept invalid TLS certificates |
| `variables` | map | no | Initial values resolved before the first step |
| `headers` | map | no | Headers merged into every HTTP step |
| `tags` | string[] | no | Dashboard filters and bulk selectors |
| `group` | string | no | Folder-like grouping and bulk selector |
| `depends_on` | string | no | Skip when the dependency's last run failed |
| `time_windows` | list | no | Only run inside `HH:mm` windows |
| `alert` | map | no | Per-scenario alert thresholds |
| `steps` | list | yes | Ordered steps |

## Execution model

- Steps execute in declaration order.
- A failed step does not stop the run by default; later steps still execute unless a `condition` skips them.
- Each step records success, status code, duration, attempts, error, and captured request/response details for failures.
- A run is **flaky** when any step needed more than one attempt.
- HTTP steps do not retry by default. Browser steps retry twice by default.
- `browser.evaluate`, `browser.screenshot`, and `browser.screenshot_compare` never retry.

```mermaid
sequenceDiagram
  autonumber
  participant Trigger as CLI / API / Cron / Webhook
  participant Runner
  participant DB as SQLite / PostgreSQL
  participant Worker
  participant Dash as Dashboard / WS
  participant Notify as Notifications

  Trigger->>Runner: load scenario (+ environment profile)
  Runner->>DB: create run row → run_id
  Runner->>Worker: execute steps in order
  loop each step
    Worker-->>Runner: step_progress
    Runner-->>Dash: step_progress (run_id, step, status)
  end
  Worker-->>Runner: completed metrics
  Runner->>DB: complete run + step rows
  Runner-->>Dash: scenario_run (run_id, success)
  Runner->>Notify: state transition (pass ↔ fail)
```

## Step conditions

```yaml
- name: Dashboard check
  action: http.get
  url: /api/dashboard
  condition:
    if_step: Login API
    if_success: true

- name: Cleanup only after failure
  action: http.delete
  url: /api/cart
  condition:
    if_step: Checkout
    if_success: false
```

`if_step` references the earlier step's name. `if_success` is optional; without it the condition checks only that the step exists. `if_status` is accepted by the schema for status-aware conditions.

## Includes

Split reusable steps into another scenario and include them:

```yaml
# scenarios/partials/login.yml
name: login-steps
steps:
  - name: Login
    action: http.post
    url: /api/login
    expect: { status: 200 }
```

```yaml
name: Account page
base_url: https://example.com
steps:
  - include: login-steps
  - name: Account
    action: http.get
    url: /account
    expect: { status: 200 }
```

Includes are resolved when the scenario runs. Included steps keep their order.

## Tags and groups

- `tags` are stored with each run and shown in the dashboard.
- `group` is read from the scenario file and shown as a badge.
- The overview page and bulk API can run, pause, or resume every scenario with a tag or group.

```yaml
tags: [critical, auth]
group: security
```

Bulk run from the UI: **Overview → Bulk actions**. From the API:

```bash
curl -X POST -H "Authorization: Bearer $TRIGGER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tag":"critical"}' \
  https://scenarii.example.com/api/scenarios/bulk/run
```

## Dependencies

```yaml
name: Checkout
depends_on: Health check
```

When scheduled, Scenarii reads the dependency's last stored run. If it failed, this scenario is skipped for that tick.

## Time windows

```yaml
time_windows:
  - start: "09:00"
    end: "12:00"
  - start: "22:00"
    end: "02:00"   # wraps midnight
```

Windows are evaluated in the server's local timezone. A tick outside all windows is skipped.

## Alerts

```yaml
alert:
  consecutive_failures: 3
  max_silence: 30
  failures_in_window:
    count: 4
    window: 60
```

| Field | Meaning |
|-------|---------|
| `consecutive_failures` | Warn after N failed runs in a row; defaults to 3 |
| `max_silence` | Warn when no run has finished in N minutes |
| `failures_in_window.count` | Warn when at least N failures occur inside `window` minutes |
| `failures_in_window.window` | Window size in minutes |

These checks complement state-transition notifications: `max_silence` catches a broken cron or dead worker, which never produces a pass/fail transition.

## Validation

```bash
node dist/index.js validate scenarios/checkout.yml
```

The validator rejects unknown fields, suggests close matches, checks cron syntax, and enforces action-specific required fields.

Next: [Actions](Actions).
