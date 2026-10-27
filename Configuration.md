# Configuration

Scenarii reads `settings.yaml`/`settings.yml` from the working directory, `/app/settings.*` in containers, or `--settings <path>`. The file is hot-reloaded every few seconds.

## Complete reference

```yaml
api:
  auth:
    enabled: true
    api_key: "LEGACY_ADMIN_TOKEN"
    tokens:
      - name: ci-read
        token: "READ_TOKEN"
        scopes: ["read"]
      - name: ci-trigger
        token: "TRIGGER_TOKEN"
        scopes: ["trigger", "read"]
      - name: ci-admin
        token: "ADMIN_TOKEN"
        scopes: ["admin"]

auth:
  enabled: true
  default_user: admin
  default_user_role: admin
  oidc:
    issuer_url: "https://accounts.google.com"
    client_id: "..."
    client_secret: "..."
    redirect_uri: "https://scenarii.example.com/api/auth/callback"
    scopes: "openid profile email"
    username_claim: "preferred_username"
    groups_claim: "groups"
    admin_group: "scenarii-admins"

storage:
  type: sqlite              # sqlite | postgres
  path: ./db/scenarii.db    # sqlite only
  # url: postgres://user:pass@host:5432/scenarii
  retentionDays: 30
  backup:
    enabled: true
    cron: "0 4 * * *"
    directory: ./backups
    retention: 14

notifications:
  telegram:
    enabled: false
    bot_token: "..."
    chat_id: "..."
  email:
    enabled: false
    from: "scenarii <alerts@example.com>"
    to: [oncall@example.com]
    smtp:
      host: smtp.example.com
      port: 587
      username: "..."
      password: "..."
      tls: false
      rejectUnauthorized: true
    # mailgun:
    #   api_key: "..."
    #   domain: "mg.example.com"
  slack:
    enabled: false
    webhook_url: "https://hooks.slack.com/services/..."
  discord:
    enabled: false
    webhook_url: "https://discord.com/api/webhooks/..."
  webhook:
    enabled: false
    url: "https://example.com/scenarii"
    method: POST
    headers:
      X-Environment: production
    template: '{"text":"{{event}} {{scenario}}"}'
    signing_secret: "..."
    signing_header: "X-Scenarii-Signature"
    signature_prefix: "sha256="
  teams:
    enabled: false
    webhook_url: "https://outlook.office.com/webhook/..."
  ntfy:
    enabled: false
    url: "https://ntfy.sh"
    topic: "scenarii-alerts"
    token: "..."
    priority: 4
  pagerduty:
    enabled: false
    routing_key: "..."
    severity: critical
  muted: false
  maintenance:
    enabled: false
    start: "2026-07-01T22:00:00Z"
    end: "2026-07-01T23:00:00Z"

environments:
  staging:
    base_url: "https://staging.example.com"
    headers:
      X-Environment: staging
    variables:
      REGION: eu
    secrets:
      API_TOKEN: "{{env.STAGING_API_TOKEN}}"
  production:
    base_url: "https://example.com"
    secrets:
      API_TOKEN: "{{env.PROD_API_TOKEN}}"

webhooks:
  enabled: true
  secret: "..."
  rules:
    - provider: github
      repository: acme/web
      events: [push, pull_request]
      branches: [main, "release/*"]
      scenario: preview-check
      variables:
        PREVIEW_URL: "https://preview-{{pr}}.example.com"

scenarios:
  noisy-canary:
    ignoreHTTPSErrors: true
    timeout: 60000
    notifications:
      enabled: false
```

## Sections

### api.auth

| Key | Description |
|-----|-------------|
| `enabled` | Require bearer tokens for `/api/*` when no session is present |
| `api_key` | Legacy admin-scoped token |
| `tokens[]` | `{ name, token, scopes }`; scopes `read`, `trigger`, `admin` |

### auth

| Key | Description |
|-----|-------------|
| `enabled` | Dashboard authentication; default on |
| `default_user` | First auto-created username, default `admin` |
| `default_user_role` | `admin` or `user` |
| `oidc` | Switch to SSO and disable local password login |

### storage

| Key | Description |
|-----|-------------|
| `type` | `sqlite` or `postgres` |
| `path` | SQLite file |
| `url` | PostgreSQL connection string |
| `retentionDays` | Run and screenshot retention, default 7 |
| `backup.*` | Scheduled backup cron, directory, retention |

### notifications

See [Notifications](Notifications). Every channel has `enabled`; webhooks also support method, headers, template, signing. `muted` and `maintenance` suppress globally.

### environments

See [Environments](Environments). `base_url` replaces, `headers` merge, `variables`/`secrets` merge.

### webhooks

See [Inbound Webhooks](Webhooks). Rules match provider, repository, events, and branch globs.

### scenarios

Per-scenario overrides:

```yaml
scenarios:
  my-scenario:
    ignoreHTTPSErrors: true
    timeout: 60000
    notifications:
      enabled: false
```

## Precedence

### Storage

1. `--db` argument
2. `DATABASE_URL`
3. `storage.url` / `storage.path` for the configured type
4. `./db/scenarii.db`

### Notifications credentials

YAML values win. Empty values fall back to environment variables:

- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`
- `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`

### Headers

1. Scenario `headers`
2. Environment profile `headers`
3. Step `headers`

### Variables

1. Scenario variables
2. Profile variables
3. Profile secrets
4. Step-extracted variables (later steps)

## Hot reload

Settings are watched and reloaded automatically. Changes apply to the next run. Scenario files are rescanned every 5 seconds; schedules and files are updated without restart.

## Environment variables inherited by scenarios

Any process environment variable is accessible with `{{env.NAME}}`. Missing values fail before a request unless a default is supplied with `{{env.NAME:-fallback}}`.

## Validate configuration changes

There is no separate settings validator. Start the server and check logs:

```bash
node dist/index.js server --settings ./settings.yml
```

Invalid YAML or an unknown environment exits early with an error.

Next: [Deployment](Deployment).
