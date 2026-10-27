# Inbound Webhooks

Scenarii can trigger scenarios from GitHub or GitLab pushes and pull/merge requests. This is the building block for preview-deploy checks: every PR runs a scenario against the preview URL.

## Configure

```yaml
webhooks:
  enabled: true
  secret: "{{env.SCENARII_WEBHOOK_SECRET}}"
  rules:
    - provider: github
      repository: "acme/web"
      events: ["push", "pull_request"]
      branches: ["main", "release/*"]
      scenario: "preview-check"
      variables:
        PREVIEW_URL: "https://preview-{{pr}}.preview.example.com"
    - provider: gitlab
      repository: "acme/api"
      events: ["merge_request"]
      branches: ["main"]
      scenario: "api-preview"
  # Optional fallback when no rule matches
  # scenario: "smoke"
```

Endpoints:

- GitHub: `POST /api/webhooks/github`
- GitLab: `POST /api/webhooks/gitlab`

These endpoints do not use session or API-token auth. The signature/secret is the authentication.

```mermaid
sequenceDiagram
  autonumber
  participant Provider as GitHub / GitLab
  participant API as Scenarii API
  participant Rules as Rule matcher
  participant Runner
  participant DB as Database

  Provider->>API: POST /api/webhooks/{provider}
  API->>API: verify HMAC / secret token
  alt invalid signature
    API-->>Provider: 401
  else valid and duplicate
    API-->>Provider: 202 duplicate
  else valid
    API->>Rules: normalize event + match rule
    alt no match
      API-->>Provider: 202 ignored
    else match
      API->>Runner: start scenario with WEBHOOK_* vars
      API-->>Provider: 202 accepted
      Runner->>DB: persist run + steps
    end
  end
```

## GitHub setup

1. Repository → Settings → Webhooks → Add webhook.
2. Payload URL: `https://scenarii.example.com/api/webhooks/github`.
3. Content type: `application/json`.
4. Secret: same value as `webhooks.secret`.
5. Events: **Pushes** and **Pull requests** (or "Send me everything" for testing).

Scenarii verifies `X-Hub-Signature-256` as HMAC-SHA256 over the exact raw request body, in constant time.

## GitLab setup

1. Project → Settings → Webhooks.
2. URL: `https://scenarii.example.com/api/webhooks/gitlab`.
3. Secret token: same value as `webhooks.secret`.
4. Triggers: **Push events** and **Merge request events**.

Scenarii compares `X-Gitlab-Token` in constant time.

## Accepted events

| Provider | Event | Actions |
|----------|-------|---------|
| GitHub | push | all pushes |
| GitHub | pull_request | `opened`, `reopened`, `synchronize`, `ready_for_review` |
| GitLab | push | all pushes |
| GitLab | merge_request | `open`, `reopen`, `update` |

Ping events return `200 {"status":"ok"}`. Other actions return `202 {"status":"ignored"}` so providers do not retry noisily.

## Rule matching

Rules are evaluated in order; the first match wins.

| Field | Meaning |
|-------|---------|
| `provider` | `github` or `gitlab` |
| `repository` | Exact `owner/repo` or `group/project` |
| `events` | `push`, `pull_request`, `merge_request` |
| `branches` | Glob patterns matched against source or target branch |
| `scenario` | Scenario name to run |
| `variables` | Extra scenario variables |

Top-level `webhooks.scenario` is used when no rule matches.

## Scenario variables

Every triggered run receives:

| Variable | Value |
|----------|-------|
| `WEBHOOK_EVENT` | `push`, `pull_request`, or `merge_request` |
| `WEBHOOK_REPOSITORY` | Repository full name/path |
| `WEBHOOK_BRANCH` | Pushed branch or PR/MR source branch |
| `WEBHOOK_TARGET_BRANCH` | Pushed branch or PR/MR target branch |
| `WEBHOOK_SHA` | Commit SHA when available |
| `WEBHOOK_PR` | PR/MR number when available |

Rule `variables` support `{{repository}}`, `{{branch}}`, `{{target_branch}}`, `{{sha}}`, `{{pr}}`, `{{event}}`, and `{{action}}`:

```yaml
variables:
  PREVIEW_URL: "https://preview-{{pr}}.example.com"
  COMMIT_SHA: "{{sha}}"
```

## Preview-deploy recipe

Scenario `scenarios/preview-check.yml`:

```yaml
name: Preview check
timeout: 60000
steps:
  - name: Homepage
    action: http.get
    url: "{{PREVIEW_URL}}/"
    expect:
      status: 200
      response_time_under: 3000

  - name: Login page
    action: browser.navigate
    url: "{{PREVIEW_URL}}/login"

  - name: Login form visible
    action: browser.assert
    selector: "form[action*=login]"
    value: "Sign in"

  - name: Health
    action: http.get
    url: "{{PREVIEW_URL}}/api/health"
    expect:
      status: 200
      json_path: $.status
      json_value: ok
```

Settings:

```yaml
webhooks:
  enabled: true
  secret: "{{env.SCENARII_WEBHOOK_SECRET}}"
  rules:
    - provider: github
      repository: "acme/web"
      events: ["pull_request"]
      branches: ["main"]
      scenario: "Preview check"
      variables:
        PREVIEW_URL: "https://preview-{{pr}}.preview.example.com"
```

Flow:

1. PR opened → GitHub calls the webhook.
2. Rule matches repository/target branch.
3. Scenario starts with `PREVIEW_URL` set.
4. Result is stored and can be fetched via `/api/runs/:id`.
5. Use a GitHub check/action to fail the PR if the run failed.

## Responses

| Status | Meaning |
|--------|---------|
| `200` | Ping |
| `202` | Accepted, ignored, or duplicate |
| `401` | Bad signature/token |
| `404` | Webhooks disabled or scenario missing |
| `503` | Secret not configured |

Successful `202` bodies include the matched scenario and branch metadata:

```json
{
  "status": "accepted",
  "scenario": "Preview check",
  "event": "pull_request",
  "action": "opened",
  "repository": "acme/web",
  "branch": "feature/login",
  "target_branch": "main",
  "sha": "def456",
  "pr": 7
}
```

## Deduplication

Deliveries are deduplicated for 10 minutes using GitHub's `X-GitHub-Delivery` or GitLab's `X-Gitlab-Event-UUID`. Provider retries do not start duplicate runs.

## Testing locally

Generate a signature:

```bash
BODY='{"ref":"refs/heads/main","repository":{"full_name":"acme/web"},"after":"abc123"}'
SIG="sha256=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SCENARII_WEBHOOK_SECRET" -r | cut -d' ' -f1)"

curl -i -X POST http://localhost:3000/api/webhooks/github \
  -H 'Content-Type: application/json' \
  -H 'X-GitHub-Event: push' \
  -H "X-Hub-Signature-256: $SIG" \
  -d "$BODY"
```

Expect `202` and a new run. Check it with [API](API#runs).

## Security notes

- Always terminate TLS in front of the webhook endpoint.
- Rotate the shared secret like any credential.
- Rules are exact-match on repository; use separate repositories for fork previews.
- Webhook-triggered runs always persist, so results are auditable.
- Outbound generic webhook notifications are separate; see [Notifications](Notifications#generic-webhook).

Next: [REST API](API).
