# FAQ

### Does Scenarii need a browser for API tests?

No. HTTP-only scenarios use native `fetch`. Browser steps use Lightpanda.

### Can one scenario target staging and production?

Yes. Define `environments` in settings and run with `--env staging` or `--env production`. See [Environments](Environments).

### Are secrets stored in the database?

No. Scenario variables are resolved at run time. Credentials can come from the process environment through `{{env.NAME}}`. Failed-step request/response captures redact sensitive headers.

### Where are screenshots stored?

Under `SCENARII_DATA_DIR` (default `./data`): `screenshots/`, `screenshots/baselines/`, and `screenshots/diffs/`.

### How do I compare two runs?

Open the scenario detail and click **Compare**, or call `GET /api/runs/:id/diff/:baseId`. See [API](API#comparing-runs).

### How do I get a run id for a triggered run?

Use `POST /api/scenarios/:name/run?wait=true`. The response includes `run_id`. WebSocket events also include it from the first step.

### Do notifications repeat while a scenario stays failed?

No. Notifications fire on state transitions. Use alert thresholds (`consecutive_failures`, `max_silence`, `failures_in_window`) for sustained-failure detection.

### Why did my cron scenario not run?

Check:

- `schedule` is valid cron,
- the scenario is not paused,
- the current time is inside every configured `time_windows`,
- its `depends_on` scenario did not fail,
- the server is running and the file is in `--scenarios-dir`.

### Can I run a scenario on every pull request?

Yes. Configure inbound webhooks for GitHub/GitLab and map PR events to a preview-check scenario. See [Inbound Webhooks](Webhooks).

### Does Scenarii support PostgreSQL?

Yes. Set `storage.type: postgres` and `storage.url`, or pass a `postgres://` URL to `--db`.

### How long is data kept?

Default 7 days. Set `storage.retentionDays` to change it. Screenshots follow the same retention.

### How are backups handled?

Enable `storage.backup` with a cron and optional `retention`, or call `POST /api/backup`. See [Storage](Storage#backups).

### Is there an API token per scope?

Yes. Define tokens with `read`, `trigger`, or `admin` scopes. `admin` implies the other two. Sessions receive scopes from their user role.

### Can I disable authentication?

Set `auth.enabled: false`. Only do this on a trusted network or behind an authenticating proxy.

### Does the dashboard support dark mode and other languages?

Yes. Theme and language are profile preferences. Public pages follow `Accept-Language`.

### Are runs parallel?

Steps inside a scenario run in order. Multiple scenarios can run concurrently.

### What happens when a step fails?

The failure is recorded, later steps still run unless a `condition` skips them, and the run is marked failed. Alerts fire on a state transition.

### Can I include steps from another scenario?

Yes. Use `- include: other-scenario-name`. See [Scenarios](Scenarios#includes).

### How do I migrate from SQLite to PostgreSQL?

Start fresh with a PostgreSQL URL, or export/import scenarios and accept that historical runs are not copied by the built-in backup API. The database schemas are equivalent; a manual SQL migration can copy rows if needed.

### Where is the in-app documentation?

`/docs` in the dashboard. It mirrors the core authoring and API reference.
