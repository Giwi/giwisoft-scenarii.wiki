# Authentication

Authentication is **enabled by default** with local username/password accounts.

```yaml
auth:
  enabled: true
  default_user: admin
  default_user_role: admin
```

Set `auth.enabled: false` only for a trusted, isolated deployment.

## First login

On first start Scenarii creates `admin` with a random password and logs it:

```text
Created default user "admin" with generated password ...
```

Change it:

```bash
node dist/index.js user passwd admin 'a-long-new-password'
```

Sign in at `/login`.

## Roles

| Role | Permissions |
|------|-------------|
| `admin` | Everything, plus create/promote/demote/delete users |
| `user` | Browse scenarios, history, charts, run/pause/resume |

Safety rules:

- an admin cannot delete their own account,
- an admin cannot change their own role,
- the last admin cannot lock themselves out through the UI.

```mermaid
flowchart TD
  Q["Request"] --> A{"Session cookie?"}
  A -- yes --> R{"Role"}
  R -- admin --> OK["Full access"]
  R -- user --> U["read + trigger"]
  A -- no --> B{"Bearer token?"}
  B -- yes --> S{"Token scopes"}
  S -- admin --> OK
  S -- read/trigger --> U
  B -- no --> P{"Public path?"}
  P -- yes --> OK2["Allow"]
  P -- no --> D["401 / 403"]
```

## User management

CLI:

```bash
node dist/index.js user list
node dist/index.js user add alice 'a-long-password' user
node dist/index.js user add bob                 # generated password
node dist/index.js user passwd bob 'new-password'
node dist/index.js user role bob admin
node dist/index.js user del bob
```

API (admin session or admin token):

```bash
curl -X POST -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"a-long-password","role":"user"}' \
  https://scenarii.example.com/api/auth/users
```

## Two-factor authentication

Enable from **Profile → Two-factor**:

1. Scan the QR code or enter the secret.
2. Confirm a 6-digit code.
3. Store the one-time recovery codes.

Login becomes two-step: password → TOTP or recovery code. Recovery codes are single-use. Disabling 2FA requires the account password and a current code.

## Sessions

- HttpOnly, SameSite=Lax cookie.
- 24-hour lifetime.
- Role and preferences cached in memory for fast middleware; roles are re-read for admin checks.
- Logout clears the cookie and in-memory session.

## OIDC / SSO

```yaml
auth:
  enabled: true
  oidc:
    issuer_url: "https://accounts.google.com"
    client_id: "YOUR_CLIENT_ID"
    client_secret: "YOUR_CLIENT_SECRET"
    redirect_uri: "http://localhost:3000/api/auth/callback"
    scopes: "openid profile email"
    username_claim: "preferred_username"
    groups_claim: "groups"
    admin_group: "scenarii-admins"
```

Behavior:

- Discovery is read from `.well-known/openid-configuration`.
- Username comes from `username_claim`, then `preferred_username`, `email`, `sub`.
- Groups come from `groups_claim`, then `groups`, `roles`; arrays and space/comma-separated strings work.
- Membership in `admin_group` grants admin; everyone else is a plain user.
- Roles are re-derived on every login; group changes apply at next sign-in.

When OIDC is configured, local password login is disabled.

## API tokens

```yaml
api:
  auth:
    enabled: true
    api_key: "{{env.API_ADMIN_KEY}}"
    tokens:
      - name: grafana
        token: "{{env.API_READ_TOKEN}}"
        scopes: ["read"]
      - name: ci
        token: "{{env.API_TRIGGER_TOKEN}}"
        scopes: ["trigger", "read"]
```

```bash
curl -H "Authorization: Bearer $API_TRIGGER_TOKEN" \
  https://scenarii.example.com/api/scenarios
```

- `read`: lists, history, runs, diffs, exports, metrics, artifacts.
- `trigger`: run/cancel/pause/resume/bulk.
- `admin`: imports, config writes, backup, users, artifact approval.
- `admin` implies the other two.
- The legacy `api_key` is an admin token.
- Tokens are compared in constant time.

Tokens are independent from dashboard sessions. Sessions receive scopes from their role: users get read+trigger, admins get everything.

## Public endpoints

These do not require a session or token:

- `GET /api/health`
- `GET /api/status`
- `GET /api/public/scenario/:name`
- `GET /public/status/:name`
- `POST /api/webhooks/github` (HMAC signature)
- `POST /api/webhooks/gitlab` (secret token)
- `GET /api/auth/me` (returns anonymous status)

## Hardening checklist

- Use HTTPS and secure cookies (set a TLS-terminating proxy).
- Keep `auth.enabled: true`.
- Rotate API tokens and the webhook secret.
- Use scoped tokens rather than the legacy admin key.
- Keep secrets in environment variables, not YAML.
- Restrict `/api/metrics` with a read token.
- Use a dedicated database role for PostgreSQL.

Next: [Storage](Storage).
