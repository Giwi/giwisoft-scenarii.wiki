# Scheduling

Scenarios with a `schedule` field run on a cron expression. Scenarios without one run once at startup when the server boots.

## Cron syntax

Standard five-field cron:

```text
┌ minute (0-59)
│ ┌ hour (0-23)
│ │ ┌ day of month (1-31)
│ │ │ ┌ month (1-12)
│ │ │ │ ┌ day of week (0-6, Sunday=0)
│ │ │ │ │
* * * * *
```

Examples:

| Expression | Meaning |
|------------|---------|
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Hourly at minute 0 |
| `0 8 * * *` | Daily at 08:00 |
| `30 6 * * 1-5` | Weekdays at 06:30 |
| `0 0 1 * *` | First day of each month |

```yaml
name: Nightly
schedule: "0 2 * * *"
steps:
  - name: Health
    action: http.get
    url: /health
    expect: { status: 200 }
```

Invalid crons fail validation:

```bash
node dist/index.js validate scenarios/nightly.yml
```

## Server rescanning

The scenarios directory is rescanned every 5 seconds:

- new files are scheduled,
- changed schedules are reloaded,
- removed files are unscheduled.

No restart needed. Use `--scenarios-dir` to point at a different folder.

```mermaid
flowchart TD
  T["Cron tick"] --> P{"Paused?"}
  P -- yes --> X["Skip this tick"]
  P -- no --> W{"Inside a time window?"}
  W -- no --> X
  W -- yes --> D{"depends_on last run failed?"}
  D -- yes --> X
  D -- no --> R["Run scenario"]
  R --> A["Evaluate alert thresholds"]
```

## Pause and resume

Pausing stops future cron ticks for that scenario without deleting the file.

- Dashboard: pause/resume button on the scenario list.
- CLI: not exposed.
- API:

```bash
curl -X POST -H "Authorization: Bearer $TRIGGER_TOKEN" \
  https://scenarii.example.com/api/scenarios/Nightly/pause

curl -X POST -H "Authorization: Bearer $TRIGGER_TOKEN" \
  https://scenarii.example.com/api/scenarios/Nightly/resume
```

Bulk by tag or group:

```bash
curl -X POST -H "Authorization: Bearer $TRIGGER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"group":"commerce"}' \
  https://scenarii.example.com/api/scenarios/bulk/pause
```

## Time windows

```yaml
time_windows:
  - start: "09:00"
    end: "17:00"
  - start: "22:00"
    end: "02:00"
```

At each tick the server checks the local clock. Outside every window the run is skipped. Windows crossing midnight are supported.

## Dependencies

```yaml
name: Checkout
depends_on: Health check
```

Before running, Scenarii checks the dependency's latest stored result. If it failed, the dependent scenario is skipped for that tick. If the dependency has no history yet, the run proceeds.

## Alerts

Per-scenario thresholds:

```yaml
alert:
  consecutive_failures: 3
  max_silence: 30
  failures_in_window:
    count: 4
    window: 60
```

| Check | Detects |
|-------|---------|
| `consecutive_failures` | Persistent failures |
| `max_silence` | Broken cron, dead worker, or missing runs |
| `failures_in_window` | Flapping or intermittent outages |

`max_silence` is evaluated when a run completes. A completely dead scheduler cannot emit its own alert; pair it with an external dead-man's-switch or `GET /api/health` probe.

## Daily report

If email notifications are configured, a daily report is sent at **08:00** server time. The cron is defined by `DAILY_REPORT_CRON` in `src/utils/constants.ts`.

## Bulk operations

Bulk endpoints accept `{"tag":"critical"}`, `{"group":"api"}`, or `{"names":["Smoke","Checkout"]}`:

```bash
# Run everything tagged critical
curl -X POST -H "Authorization: Bearer $TRIGGER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tag":"critical"}' \
  https://scenarii.example.com/api/scenarios/bulk/run

# Resume every scheduled scenario in a group
curl -X POST -H "Authorization: Bearer $TRIGGER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"group":"api"}' \
  https://scenarii.example.com/api/scenarios/bulk/resume
```

Bulk run returns `{ matched, triggered, names }`. Bulk pause/resume returns `{ matched, paused|resumed, names }` and only affects scenarios that are currently scheduled.

## CI scheduling pattern

Use cron for continuous monitoring and the API for event-driven runs:

- cron: smoke tests every 5 minutes,
- pull request webhook: preview environment checks,
- nightly cron: slower end-to-end suites,
- manual bulk run: release verification.

Next: [Notifications](Notifications).
