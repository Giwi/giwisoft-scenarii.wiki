# Environments

Environment profiles let one scenario file target staging and production without duplication.

## Define profiles

`settings.yml`:

```yaml
environments:
  staging:
    base_url: "https://staging.example.com"
    headers:
      X-Environment: "staging"
      X-Team: "qa"
    variables:
      REGION: "eu"
      FEATURE_FLAG: "true"
    secrets:
      API_TOKEN: "{{env.STAGING_API_TOKEN}}"
  production:
    base_url: "https://example.com"
    headers:
      X-Environment: "production"
    variables:
      REGION: "us"
    secrets:
      API_TOKEN: "{{env.PROD_API_TOKEN}}"
```

Scenario:

```yaml
name: Smoke
base_url: https://localhost:3000
headers:
  Accept: application/json
steps:
  - name: Me
    action: http.get
    url: /api/me
    headers:
      Authorization: "Bearer {{API_TOKEN}}"
    expect:
      status: 200
```

## Select a profile

```bash
# CLI
node dist/index.js trigger scenarios/smoke.yml --env staging
node dist/index.js --once scenarios/smoke.yml --env production

# Server
node dist/index.js server --env staging
```

The selected profile is part of the server's run options, so it applies to scheduled runs, API-triggered runs, bulk runs, and inbound CI webhooks.

## Merge rules

| Field | Rule |
|-------|------|
| `base_url` | Profile replaces the scenario value when present |
| `headers` | Profile headers override scenario headers, per key |
| `variables` | Profile variables override scenario variables |
| `secrets` | Merged after variables, so secret values win |

Step-level headers still override profile headers.

```mermaid
flowchart LR
  Y["Scenario YAML<br/>base_url, headers, variables"] --> M["Environment merge"]
  P["Profile<br/>base_url, headers, variables, secrets"] --> M
  E["Process env<br/>{{env.NAME}}"] --> P
  M --> R["Resolved scenario"]
  R --> S1["http.get /api/me"]
  R --> S2["browser.navigate /login"]
```

## Invalid profile

```bash
node dist/index.js server --env stagin
```

The process exits with:

```text
Unknown environment "stagin" (available: production, staging)
```

Unknown profiles are checked at startup for `server` and `trigger`, and when a run starts for scheduled/API executions.

## Secrets

Use process environment variables for credentials:

```bash
export STAGING_API_TOKEN="$(cat /run/secrets/staging-token)"
export PROD_API_TOKEN="$(cat /run/secrets/prod-token)"
node dist/index.js server --env production
```

In Docker Compose:

```yaml
services:
  scenarii:
    environment:
      PROD_API_TOKEN: ${PROD_API_TOKEN}
    command: ["node", "dist/index.js", "server", "--env", "production"]
```

Do not commit tokens to `settings.yml`. Values using `{{env.NAME}}` are resolved at run time.

## Multiple deployments

Run one instance per environment against the same scenario directory:

```bash
node dist/index.js server -p 3001 --env staging
node dist/index.js server -p 3002 --env production --db postgres://...
```

Or keep one instance and change the profile on restart. Hot-reloaded settings apply to the next run.

Next: [Scheduling](Scheduling).
