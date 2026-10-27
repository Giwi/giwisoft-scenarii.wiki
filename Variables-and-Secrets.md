# Variables and Secrets

Scenarii uses `{{NAME}}` placeholders in URLs, headers, bodies, selectors, scripts, expected text, and file paths.

## Sources

| Source | Scope | Resolved |
|--------|-------|----------|
| Scenario `variables` | Whole run | Once before the first step |
| Environment profile | Whole run | Merged before execution |
| Process environment | Whole run | On each placeholder |
| Step `variables` extraction | Later steps | After the step succeeds |

## Scenario variables

```yaml
variables:
  API_BASE: "{{env.API_BASE:-https://example.com}}"
  API_TOKEN: "{{env.API_TOKEN}}"
  REGION: "eu"
base_url: "{{API_BASE}}"
headers:
  Authorization: "Bearer {{API_TOKEN}}"
```

- `{{env.NAME}}` reads a process environment variable.
- `{{NAME:-fallback}}` uses the fallback when the value is missing or empty.
- Variables may reference other variables, as long as there is no cycle.
- Missing values fail before a request is sent, naming the scenario or step.

## Secrets

Keep credentials out of YAML:

```bash
export API_TOKEN='super-secret'
export STAGING_API_TOKEN='staging-secret'
```

```yaml
variables:
  API_TOKEN: "{{env.API_TOKEN}}"
```

Use an [environment profile](Environments) to map different secrets per target:

```yaml
environments:
  staging:
    secrets:
      API_TOKEN: "{{env.STAGING_API_TOKEN}}"
  production:
    secrets:
      API_TOKEN: "{{env.PROD_API_TOKEN}}"
```

`secrets` is merged into the variable namespace exactly like `variables`; the separation is organisational and keeps secret-bearing values in the profile block.

## Step variables

Extract values from a response and use them in later steps:

```yaml
- name: Login
  action: http.post
  url: /api/login
  body:
    email: "{{env.TEST_EMAIL}}"
    password: "{{env.TEST_PASSWORD}}"
  variables:
    auth_token: $.token
    user_id: $.user.id
    first_role: $.user.roles[0]
  expect:
    status: 200

- name: Profile
  action: http.get
  url: "/api/users/{{user_id}}"
  headers:
    Authorization: "Bearer {{auth_token}}"
  expect:
    status: 200
```

`variables` values are JSONPath expressions. A missing path is skipped silently; a present value is stringified.

Browser `evaluate` can extract values too:

```yaml
- name: Read CSRF token
  action: browser.evaluate
  script: "document.querySelector('meta[name=csrf]').content"
  variables:
    csrf: $
```

## Header precedence

1. Scenario-level `headers`
2. Environment profile `headers`
3. Step-level `headers`

Step headers override profile headers, which override scenario headers, compared case-insensitively.

## Defaults

```yaml
variables:
  TIMEOUT_MS: "{{env.TIMEOUT_MS:-5000}}"
  API_URL: "{{env.API_URL:-https://api.example.com}}"
  API_VERSION: "{{env.API_VERSION:-v1}}"
```

## Common patterns

### Bearer token

```yaml
variables:
  TOKEN: "{{env.API_TOKEN}}"
headers:
  Authorization: "Bearer {{TOKEN}}"
```

### Per-run correlation ID

```yaml
variables:
  CORRELATION_ID: "{{env.CI_RUN_ID:-local}}"
headers:
  X-Correlation-Id: "{{CORRELATION_ID}}"
```

### Chain an order id

```yaml
- name: Create order
  action: http.post
  url: /api/orders
  body: { sku: "ABC", qty: 2 }
  variables:
    order_id: $.id

- name: Fetch order
  action: http.get
  url: "/api/orders/{{order_id}}"
  expect:
    status: 200
```

## Debugging unresolved values

```bash
node dist/index.js validate scenarios/checkout.yml
node dist/index.js trigger scenarios/checkout.yml --env staging
```

Errors include the variable name and the step or scenario context. Avoid printing secrets in logs; captured request headers are redacted for `authorization`, `cookie`, `x-api-key`, `proxy-authorization`, and `x-auth-token`.

Next: [Environments](Environments).
