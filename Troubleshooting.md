# Troubleshooting

## The dashboard redirects to /login repeatedly

- Check that cookies are not blocked.
- Behind TLS termination, forward `X-Forwarded-Proto: https`.
- If `auth.enabled: false`, `/login` should show the open-dashboard state.
- Clear stale `scenarii-session` cookies.

## `401 Unauthorized` on API calls

- When `api.auth.enabled` is true, send `Authorization: Bearer <token>` or a valid session cookie.
- Confirm the token exists under `api.auth.tokens` or is the legacy `api_key`.
- Check the scope: `read`, `trigger`, or `admin`.
- `/api/webhooks/*` does not use bearer tokens; it uses the webhook secret/signature.

```bash
curl -i -H "Authorization: Bearer $TOKEN" \
  https://scenarii.example.com/api/scenarios
```

## `403 API token is missing the "trigger" scope`

Use a token whose scopes include `trigger` (or `admin`, which implies it). Read-only tokens cannot run scenarios.

## Unknown environment

```text
Unknown environment "staging" (available: production)
```

The profile is missing from `settings.environments`, or `--settings` points at the wrong file. Profiles are validated at server/trigger startup.

## Scenario not found when running via API

- The scenario must exist as a `.yml`/`.yaml` file in `--scenarios-dir`.
- The `name:` field is the identity, not the filename.
- The scanner runs every 5 seconds; a just-created file may take one tick.

## Database errors

### `SQLITE_BUSY`

- The SQLite backend sets `busy_timeout = 5000`.
- Avoid running multiple server processes against the same file.
- For concurrent API instances, use PostgreSQL.

### `Database not initialized`

Storage failed to initialize. Check:

```bash
node dist/index.js server --db ./db/scenarii.db
```

Look for permission errors on the directory or an unreachable PostgreSQL host.

### Migrations

Migrations are additive and automatic. If a column seems missing, restart once and check startup logs. Back up before upgrades.

## Browser steps fail immediately

- Browser scenarios require Lightpanda. Check logs for `Lightpanda unavailable`.
- The server starts a shared Lightpanda instance; if it fails, workers fall back to per-run instances.
- Increase the scenario or step `timeout`.
- Use `browser.wait_for` before interacting with dynamic elements.
- For local development without a browser, test HTTP-only paths first.

## `browser.upload_file` cannot find the file

`value` is resolved on the **runner host**, not in the browser. Use an absolute path or a path relative to the server working directory. Scenarii checks existence before setting the input.

## `browser.screenshot_compare` always fails

- The first run creates a baseline and returns an error saying so.
- Later runs compare byte size, which is sensitive to dynamic content.
- Increase data retention or approve a new baseline from **Artifacts**.
- Ensure the process can write to `SCENARII_DATA_DIR` (default `./data`).

## Screenshots missing

- Relative paths live under `data/screenshots/`.
- Check `SCENARII_DATA_DIR` in containers.
- Old files are pruned using `storage.retentionDays`.

## Run wait hangs

`POST /run?wait=true` blocks until the run finishes. Check:

- scenario timeout (default 120s),
- browser startup,
- a stalled HTTP request,
- the worker safety timeout.

Prefer fire-and-forget plus polling `/api/runs/:id` for very long suites.

## Webhook returns 401

GitHub:

- `X-Hub-Signature-256` must be HMAC-SHA256 of the exact raw body.
- Use the same secret as `webhooks.secret`.
- Content type must be `application/json`.

GitLab:

- `X-Gitlab-Token` must exactly match `webhooks.secret`.

Check the body is not modified by a proxy.

## Webhook returns 404

- `webhooks.enabled` is false, or
- the matched scenario does not exist.

## Webhook returns 202 ignored

- Event action is not in the accepted list (for example PR `closed`).
- No rule matched the repository/event/branch, and no fallback `scenario` is set.

## Notifications not arriving

- Alerts fire only on state transitions (pass→fail, fail→pass).
- Check `notifications.muted` and `notifications.maintenance`.
- Check the per-scenario override `scenarios.<name>.notifications.enabled`.
- Delivery retries three times; inspect logs for `Notification delivery failed`.
- For webhooks, verify the HMAC signature against the raw body.

Test with ntfy:

```yaml
notifications:
  ntfy:
    enabled: true
    url: "https://ntfy.sh"
    topic: "scenarii-test-<random>"
```

## Email fails

- SMTP `tls: true` is implicit TLS (usually 465); `tls: false` uses STARTTLS (usually 587).
- For self-signed relays only, set `rejectUnauthorized: false`.
- Check `MAILGUN_*` or `SMTP_*` environment variables when YAML values are empty.

## Prometheus scrape fails

- `/api/metrics` requires a read token when API auth is enabled.
- Use `authorization.credentials` with the raw token (no `Bearer` prefix in Prometheus config).

## Validation errors

```bash
node dist/index.js validate scenarios/problem.yml
```

Common causes:

- unknown field (the message suggests the closest match),
- missing `url`/`selector`/`value` for an action,
- invalid cron,
- unknown action,
- browser expectation used on an HTTP step.

## High disk usage

- Lower `storage.retentionDays`.
- Prune backups with `storage.backup.retention`.
- Reject screenshot diffs and keep baselines small.
- Check `data/screenshots/diffs/` for accumulated current images.

## Still stuck

Collect:

- the `X-Request-Id` response header,
- server logs around the request,
- the scenario YAML (redact secrets),
- run id and `GET /api/runs/:id` output.

Open an issue: <https://github.com/Giwi/giwisoft-scenarii/issues>.
