# CLI

The binary is `dist/index.js` after `npm run build`.

```bash
node dist/index.js --help
```

## Default run command

```bash
node dist/index.js [options] <files...>
```

Runs or schedules one or more scenario files. Without `--once`, scenarios with a `schedule` are scheduled; the process stays alive.

| Option | Description |
|--------|-------------|
| `--headless <bool>` | Browser headless mode, default `true` |
| `--json` | Print metrics as JSON |
| `--once` | Run each scenario once and exit |
| `--db <path>` | SQLite path or PostgreSQL URL; enables persistence |
| `--env <name>` | Environment profile |

Examples:

```bash
node dist/index.js --once scenarios/smoke.yml
node dist/index.js --once scenarios/smoke.yml --json
node dist/index.js --once scenarios/smoke.yml --env staging
node dist/index.js scenarios/*.yml --db db/scenarii.db
```

## server

```bash
node dist/index.js server [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `-p, --port <number>` | `3000` | HTTP port |
| `--db <path>` | auto | SQLite path or PostgreSQL URL |
| `--scenarios-dir <path>` | `./scenarios` | Scenario folder, watched every 5s |
| `--settings <path>` | auto-detect | `settings.yml` path, hot-reloaded |
| `--env <name>` | none | Environment profile |

```bash
node dist/index.js server \
  -p 3000 \
  --db ./db/scenarii.db \
  --scenarios-dir ./scenarios \
  --settings ./settings.yml \
  --env staging
```

The server starts the scheduler, API, WebSocket, dashboard, global Lightpanda browser, and backup cron.

## validate

```bash
node dist/index.js validate <file>
node dist/index.js validate --all
node dist/index.js validate --all --json
```

| Option | Description |
|--------|-------------|
| `--all` | Validate every `.yml`/`.yaml` in the scenarios directory |
| `--scenarios-dir <path>` | Folder used by `--all`, default `./scenarios` |
| `--json` | Machine-readable results |

```bash
node dist/index.js validate scenarios/smoke.yml
```

```json
[{"file":"scenarios/smoke.yml","name":"Smoke","steps":2,"valid":true}]
```

Exit code is non-zero when any file is invalid.

## trigger

```bash
node dist/index.js trigger <file> [options]
```

| Option | Description |
|--------|-------------|
| `--headless <bool>` | Browser headless mode |
| `--json` | JSON metrics |
| `--db <path>` | Persist to SQLite/PostgreSQL |
| `--fail-on <when>` | `failure` (default) exits 1 on failure; `none` always exits 0 |
| `--env <name>` | Environment profile |

```bash
node dist/index.js trigger scenarios/smoke.yml
node dist/index.js trigger scenarios/smoke.yml --fail-on none
node dist/index.js trigger scenarios/smoke.yml --db postgres://... --env production
```

## status

```bash
node dist/index.js status
```

Lists scheduled scenarios and storage readiness. Does not start the server.

## user

```bash
node dist/index.js user list
node dist/index.js user add <username> [password] [role]
node dist/index.js user passwd <username> [password]
node dist/index.js user role <username> <admin|user>
node dist/index.js user del <username>
```

| Option | Description |
|--------|-------------|
| `--db <path>` | Database to use |

Examples:

```bash
node dist/index.js user list --db ./db/scenarii.db
node dist/index.js user add alice 'a-long-password' user
node dist/index.js user role alice admin
node dist/index.js user del alice
```

Omit the password to generate one. The generated value is printed once.

## config

Generate a settings template:

```bash
node dist/index.js config
node dist/index.js config -o /etc/scenarii/settings.yml
```

| Option | Default | Description |
|--------|---------|-------------|
| `-o, --output <path>` | `settings.yaml` | Destination |

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Validation error, run failure with `--fail-on failure`, unknown user/action, bad options |

## Automation examples

### CI smoke test

```bash
#!/usr/bin/env bash
set -euo pipefail
node dist/index.js validate --all --json > validation.json
node dist/index.js trigger scenarios/smoke.yml --env staging --fail-on failure
```

### Cron on a host

```cron
*/5 * * * * cd /opt/scenarii && /usr/bin/node dist/index.js trigger scenarios/smoke.yml --db ./db/scenarii.db >> /var/log/scenarii.log 2>&1
```

### systemd

```ini
[Unit]
Description=Scenarii
After=network-online.target

[Service]
WorkingDirectory=/opt/scenarii
ExecStart=/usr/bin/node dist/index.js server --scenarios-dir ./scenarios --db ./db/scenarii.db
Restart=on-failure
RestartSec=5
Environment=NODE_ENV=production
EnvironmentFile=/etc/scenarii/env

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now scenarii
sudo journalctl -u scenarii -f
```

Next: [Configuration](Configuration).
