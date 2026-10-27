# Scenarii Documentation

Scenarii runs YAML-defined web test scenarios on a schedule, stores every result, and turns failures into alerts. It covers HTTP APIs and real browser flows, and ships with a dashboard, a REST API, and CI integrations.

> **Repository:** [Giwi/giwisoft-scenarii](https://github.com/Giwi/giwisoft-scenarii)

## What you can do

- Monitor APIs and pages with HTTP or headless-browser steps.
- Run the same scenarios against staging and production with `--env`.
- Schedule with cron, pause/resume, and group runs by tag or folder.
- Alert Telegram, email, Slack, Discord, Teams, ntfy, PagerDuty, or any signed webhook.
- Trigger scenarios from GitHub/GitLab pushes and pull requests.
- Inspect pass-rate trends, p95 latency, flakiness, run diffs, and screenshots.
- Store results in SQLite (default) or PostgreSQL.

## Quick start

```bash
npm install
npm run build
node dist/index.js server
```

Open <http://localhost:3000>. The first start creates an `admin` user and prints a generated password to the logs.

Create `scenarios/smoke.yml`:

```yaml
name: Smoke
base_url: https://example.com
schedule: "*/5 * * * *"

steps:
  - name: Homepage
    action: http.get
    url: /
    expect:
      status: 200
      body_contains: Example Domain
```

Validate and run it once:

```bash
node dist/index.js validate scenarios/smoke.yml
node dist/index.js trigger scenarios/smoke.yml --fail-on none
```

## Documentation map

| Page | What it covers |
|------|----------------|
| [Installation](Installation) | Requirements, npm, Docker, first run |
| [Getting Started](Getting-Started) | Your first scenario end to end |
| [Scenarios](Scenarios) | YAML structure, variables, includes, conditions |
| [Actions](Actions) | Every HTTP and browser action, expectations, retries |
| [Variables and Secrets](Variables-and-Secrets) | Interpolation, environment variables, step extraction |
| [Environments](Environments) | Staging/production profiles with `--env` |
| [Scheduling](Scheduling) | Cron, time windows, dependencies, pause/resume, alerts |
| [Notifications](Notifications) | All channels, routing, templates, HMAC signing, mute |
| [Inbound Webhooks](Webhooks) | GitHub/GitLab push and PR triggers |
| [REST API](API) | Auth scopes, endpoints, examples, run diff |
| [Dashboard](Dashboard) | Overview, scenario detail, run diff, artifacts |
| [Authentication](Authentication) | Local users, roles, OIDC, TOTP, API tokens |
| [Storage](Storage) | SQLite, PostgreSQL, retention, backups |
| [CLI](CLI) | Commands, flags, exit codes, automation |
| [Configuration](Configuration) | Full `settings.yaml` reference |
| [Deployment](Deployment) | Containers, reverse proxy, systemd, health |
| [Development](Development) | Build, test, extend, publish this wiki |
| [Troubleshooting](Troubleshooting) | Common failures and fixes |
| [FAQ](FAQ) | Short answers |

## Typical architecture

```text
scenarios/*.yml ──► scheduler / API / CI webhook
                         │
                         ▼
                  worker thread (fetch / Lightpanda)
                         │
                         ▼
                 metrics + step results
                    │              │
                    ▼              ▼
             SQLite/Postgres   notifications
                    │
                    ▼
             dashboard + REST API
```

## Status and versioning

- Health: `GET /api/health`
- Prometheus metrics: `GET /api/metrics`
- Public per-scenario page: `/public/status/:name`

Use the [CLI](CLI) for automation and the [API](API) for integrations.
