# Storage

Scenarii stores scenario runs, steps, tags, users, profiles, and password resets. SQLite is the default; PostgreSQL is supported.

## SQLite

```yaml
storage:
  type: sqlite
  path: ./db/scenarii.db
  retentionDays: 30
```

Or via CLI:

```bash
node dist/index.js server --db ./db/scenarii.db
```

SQLite settings:

- WAL journal mode,
- 5-second busy timeout so scheduler, workers, and API can share the file,
- foreign keys enabled,
- automatic schema creation and migrations.

## PostgreSQL

```yaml
storage:
  type: postgres
  url: "postgres://scenarii:secret@db:5432/scenarii"
```

Or:

```bash
node dist/index.js server \
  --db 'postgres://scenarii:secret@db:5432/scenarii'
```

`DATABASE_URL` is used as a fallback when `--db` is omitted. The schema is created on startup; a pooled client (max 10) is used.

## Data model

```mermaid
erDiagram
  scenario_runs ||--o{ step_metrics : contains
  scenario_runs {
    int id PK
    text scenario_name
    text started_at
    text finished_at
    int duration_ms
    int success
    int flaky
    text created_at
  }
  step_metrics {
    int id PK
    int run_id FK
    text step_name
    text action
    int success
    int status_code
    int response_time_ms
    int attempts
    text error
    text request_url
    text request_method
    text request_headers
    text request_body
    text response_headers
    text response_body
  }
  scenario_tags {
    text scenario_name PK
    text tags
  }
  users {
    text username PK
    text password_hash
    text role
    text totp_secret
    int totp_enabled
  }
```

| Table | Contents |
|-------|----------|
| `scenario_runs` | One row per run: scenario, start/finish, duration, success, flaky, created_at |
| `step_metrics` | One row per step: status, duration, attempts, error, captured request/response |
| `scenario_tags` | JSON tag array per scenario |
| `users` | Credentials, role, profile, avatar, TOTP |
| `password_resets` | Hashed, single-use reset tokens with expiry |

Important columns:

- `step_metrics.request_url`, `request_method`, `request_headers`, `request_body`
- `step_metrics.response_headers`, `response_body`

Only failed steps capture request/response data. Headers `authorization`, `cookie`, `x-api-key`, `proxy-authorization`, and `x-auth-token` are redacted; bodies are capped at roughly 8 kB.

## Retention

```yaml
storage:
  retentionDays: 30
```

After each persisted run, data older than the retention window is deleted. Default is 7 days. Screenshots are pruned on a daily job using the same setting.

Set a larger window when you need long-term trend analysis.

## Backups

### Manual

```bash
curl -X POST -H "Authorization: Bearer $ADMIN_TOKEN" \
  https://scenarii.example.com/api/backup
```

Response:

```json
{"status":"ok","path":"./backups/scenarii-2026-10-27T19-00-00-000Z.db","pruned":0}
```

SQLite uses a WAL checkpoint and copies the database. PostgreSQL uses `pg_dump` and creates a `.sql` file.

### Scheduled

```yaml
storage:
  backup:
    enabled: true
    cron: "0 4 * * *"
    directory: "./backups"
    retention: 14
```

- `cron` defaults to daily at 04:00.
- `directory` defaults to `./backups`.
- `retention` keeps the newest N backup files; omit or `0` to keep all.
- The same retention also applies after a manual backup.

### Restore

SQLite:

```bash
# Stop the server first
cp ./backups/scenarii-2026-10-27T04-00-00-000Z.db ./db/scenarii.db
node dist/index.js server
```

PostgreSQL:

```bash
psql 'postgres://scenarii:secret@db:5432/scenarii' < ./backups/scenarii-2026-10-27T04-00-00-000Z.sql
```

## Run identifiers

Runs get a numeric database id. It is broadcast in WebSocket events from the first step and returned by blocking runs:

```bash
curl -X POST "https://scenarii.example.com/api/scenarios/Smoke/run?wait=true"
```

```json
{"status":"passed","run_id":42,"metrics":{"run_id":42}}
```

Use `/api/runs/42` for the full record.

## Migrations

Migrations are automatic and additive:

- new columns are added with defaults,
- existing data is preserved,
- no manual migration step is required.

Back up before upgrading in production.

## Sizing notes

- SQLite is fine for a single server and moderate history.
- PostgreSQL is preferred for multiple API instances or long retention.
- The overview endpoint reads run rows inside the selected window; keep retention reasonable for large installations.
- `purgeOldData` runs after every persisted run and relies on `created_at`.

Next: [CLI](CLI).
