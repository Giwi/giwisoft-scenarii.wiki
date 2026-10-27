# Notifications

Notifications fire on **state transitions**: pass → fail and fail → pass. A run that stays failed does not repeat the alert; use alert thresholds and external dashboards for sustained-failure paging.

Supported channels:

- Telegram
- Email (SMTP or Mailgun)
- Slack
- Discord
- Generic webhook
- Microsoft Teams
- ntfy
- PagerDuty

Delivery retries three times with exponential backoff. Successful and failed deliveries are counted in Prometheus metrics.

```mermaid
flowchart TD
  E{"Run finished"} --> C{"State changed?<br/>pass ↔ fail"}
  C -- no --> Stop["No notification"]
  C -- yes --> S{"muted or maintenance?"}
  S -- yes --> Stop
  S -- no --> R["Build event payload"]
  R --> T["Telegram"]
  R --> M["Email"]
  R --> SL["Slack / Discord / Teams"]
  R --> N["ntfy / PagerDuty"]
  R --> W["Generic webhook<br/>template + HMAC"]
```

## Minimal configuration

```yaml
notifications:
  telegram:
    enabled: true
    bot_token: "{{env.TELEGRAM_BOT_TOKEN}}"
    chat_id: "{{env.TELEGRAM_CHAT_ID}}"
  slack:
    enabled: true
    webhook_url: "https://hooks.slack.com/services/..."
```

## Telegram

```yaml
notifications:
  telegram:
    enabled: true
    bot_token: "123456:ABC"
    chat_id: "-1001234567890"
```

Environment fallbacks: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`.

## Email

SMTP:

```yaml
notifications:
  email:
    enabled: true
    from: "scenarii <alerts@example.com>"
    to: [oncall@example.com, qa@example.com]
    smtp:
      host: smtp.example.com
      port: 587
      username: "{{env.SMTP_USERNAME}}"
      password: "{{env.SMTP_PASSWORD}}"
      tls: false
      rejectUnauthorized: true
```

Mailgun:

```yaml
notifications:
  email:
    enabled: true
    from: "scenarii <alerts@example.com>"
    to: [oncall@example.com]
    mailgun:
      api_key: "{{env.MAILGUN_API_KEY}}"
      domain: "mg.example.com"
```

- `tls: true` uses implicit TLS (SMTPS, usually port 465).
- `tls: false` uses STARTTLS when advertised.
- `rejectUnauthorized: false` is only for self-signed relays.
- `ca` accepts an extra PEM certificate.

## Slack

```yaml
notifications:
  slack:
    enabled: true
    webhook_url: "https://hooks.slack.com/services/T000/B000/XXXX"
```

Sends an attachment with status, duration, step counts, and failed steps.

## Discord

```yaml
notifications:
  discord:
    enabled: true
    webhook_url: "https://discord.com/api/webhooks/..."
```

## Microsoft Teams

```yaml
notifications:
  teams:
    enabled: true
    webhook_url: "https://outlook.office.com/webhook/..."
```

Uses a MessageCard with theme color, duration, step counts, and failed steps.

## ntfy

```yaml
notifications:
  ntfy:
    enabled: true
    url: "https://ntfy.sh"          # or your self-hosted server
    topic: "scenarii-alerts"
    token: "{{env.NTFY_TOKEN}}"     # optional
    priority: 4                     # 1-5
```

Failures use priority 4 and a warning tag; recoveries use priority 3 and a check tag.

## PagerDuty

```yaml
notifications:
  pagerduty:
    enabled: true
    routing_key: "{{env.PAGERDUTY_ROUTING_KEY}}"
    severity: critical              # critical | error | warning | info
```

Uses Events API v2:

- failure → `trigger`,
- recovery → `resolve`,
- `dedup_key` is `scenarii/<scenario name>`, so recovery closes the same incident.

## Generic webhook

```yaml
notifications:
  webhook:
    enabled: true
    url: "https://example.com/scenarii"
    method: POST                    # POST | PUT | PATCH
    headers:
      X-Environment: "production"
    template: |
      {"text":"{{event}} {{scenario}} ({{duration_ms}}ms)"}
    signing_secret: "{{env.WEBHOOK_SECRET}}"
    signing_header: "X-Scenarii-Signature"
    signature_prefix: "sha256="
```

### Default payload

```json
{
  "event": "failure",
  "scenario": "Smoke",
  "success": false,
  "duration_ms": 183,
  "started_at": "2026-10-27T18:00:00.000Z",
  "finished_at": "2026-10-27T18:00:01.000Z",
  "steps": [
    {
      "step_name": "Homepage",
      "action": "http.get",
      "success": false,
      "response_time_ms": 183,
      "error": "Expected status 200, got 500",
      "status_code": 500
    }
  ]
}
```

### Templates

Available placeholders:

- `{{scenario}}`
- `{{event}}`
- `{{success}}`
- `{{duration_ms}}`
- `{{started_at}}`
- `{{finished_at}}`
- `{{steps}}` (JSON array)

```yaml
template: |
  {"message":"{{scenario}} {{event}} in {{duration_ms}}ms"}
```

When `template` is set, the body is sent as `text/plain; charset=utf-8` unless a `Content-Type` header is supplied.

### HMAC signing

The signature is HMAC-SHA256 over the exact delivered body:

```text
X-Scenarii-Signature: sha256=<hex>
```

Verify in Node:

```js
const crypto = require('node:crypto');
const expected = 'sha256=' + crypto.createHmac('sha256', process.env.WEBHOOK_SECRET)
  .update(rawBody)
  .digest('hex');
if (received !== expected) return res.status(401).end();
```

`signing_header` and `signature_prefix` are configurable. Signing works with or without a template.

## Global mute and maintenance windows

```yaml
notifications:
  muted: false
  maintenance:
    enabled: true
    start: "2026-07-01T22:00:00Z"
    end: "2026-07-01T23:00:00Z"
```

- `muted: true` silences every channel.
- `maintenance` suppresses alerts only inside the window.
- Missing/blank maintenance dates mean "active indefinitely" while enabled.
- Invalid timestamps **fail open**: alerts still send instead of muting forever.

## Per-scenario overrides

```yaml
scenarios:
  noisy-canary:
    notifications:
      enabled: false
```

This suppresses all global channels for that scenario. It does not affect other scenarios.

## Environment variable fallbacks

| Variable | Used for |
|----------|----------|
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Telegram |
| `MAILGUN_API_KEY`, `MAILGUN_DOMAIN` | Mailgun |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` | SMTP |

Secrets placed directly in YAML are not redacted from logs; prefer environment variables.

## Testing a channel

Temporarily point a webhook at a request bin, or use ntfy:

```yaml
notifications:
  ntfy:
    enabled: true
    url: "https://ntfy.sh"
    topic: "my-scenarii-test-7f3a"
```

Subscribe in the ntfy app or open `https://ntfy.sh/my-scenarii-test-7f3a`, then fail a run.

Next: [Inbound Webhooks](Webhooks).
