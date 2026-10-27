# Development

## Layout

```text
src/
  actions/          HTTP and browser step executors
  config/           parser, settings, validation, storage, users
  metrics/          reporters and Prometheus exporter
  notifications/    channel implementations
  runner/           scheduler, worker, runner
  routes/           Express app, auth, webhooks, WebSocket
  utils/            helpers, retry, logger, constants
frontend/           Angular dashboard
tests/              Node test runner suites
scenarios/          example scenarios
docs/               static site
```

The wiki is a separate repository, typically checked out beside the main repo:

```text
scenarii/           application
scenarii-wiki/      this documentation (GitHub wiki clone)
```

## Install and build

```bash
npm install
npm run build          # backend + frontend
npm run build:backend
npm run build:frontend
```

## Develop

```bash
npm run dev            # API + Angular dev server
npm run dev:server     # Express + scheduler only
npm run dev:frontend   # Angular HMR only
```

## Test and lint

```bash
npm test               # build backend, compile tests, run all suites
npm run lint           # tsc --noEmit
```

```mermaid
flowchart LR
  C["Change"] --> T["npm run lint"]
  T --> U["npm test"]
  U --> B["npm run build"]
  B --> F["frontend build"]
  B --> R["release / container"]
```

Tests use the Node test runner and include:

- HTTP action and parser/validation coverage,
- runner/scheduler behavior,
- storage and run persistence,
- run diff and overview aggregation,
- notification routing and webhook signatures,
- auth, profile, users, OIDC claims.

## Add a browser action

1. Add the action to `BrowserStep['action']` in `src/types.ts`.
2. Add it to `BROWSER_ACTIONS` and required-field validation in `src/config/validation.ts`.
3. Implement the `case` in `src/actions/browser.ts`.
4. Add parser/validation tests in `tests/parser.test.ts`.
5. Document it in `README.md`, `docs/index.html`, and `frontend/src/app/features/docs/docs.ts`.

Example executor case:

```ts
case 'browser.hover': {
  if (!step.selector) throw new Error('browser.hover requires a "selector" field');
  if (signal?.aborted) throw new Error(`Step "${step.name}" aborted by user`);
  await page.hover(step.selector);
  break;
}
```

## Add an HTTP expectation

1. Extend `HttpExpect` in `src/types.ts`.
2. Allow the key in `HTTP_EXPECT_KEYS`.
3. Implement the check in `checkExpectations` in `src/actions/http.ts`.
4. Add a test in `tests/actions/http.test.ts`.

## Add a notification channel

1. Add the config interface and field in `src/config/settings.ts`.
2. Create `src/notifications/<channel>.ts` exporting a `send<Channel>` function.
3. Dispatch it in `src/notifications/index.ts` behind `enabled` and the suppression check.
4. Document the YAML block in `README.md`, `docs/index.html`, and `settings.example.yaml`.
5. Use `fetchWithRetry` / `postJson` for retries and delivery accounting.

## Add a REST endpoint

1. Add a handler in `src/routes/server.ts` (or a route module).
2. Register it with the correct `requireScope('read'|'trigger'|'admin')`.
3. Register literal paths such as `/api/scenarios/bulk/run` **before** `/:name` routes.
4. Return `sendError(res, 500, err)` on unexpected failures.
5. Add it to the API table in `README.md` and `API.md` in the wiki repo.

## Frontend conventions

- Standalone Angular components with `ChangeDetectionStrategy.Eager`.
- Use `I18nService` for user-facing strings; add keys to all four locales (`en`, `fr`, `de`, `es`).
- Keep tables responsive with `table-responsive`.
- Add a route in `frontend/src/app/app.routes.ts` and a navbar link when the page is user-facing.
- Run `node scripts/check-i18n-keys.mjs` after adding `t('...')` keys.

## Documentation

- `README.md`: concise front matter and feature overview.
- `docs/index.html`: marketing/static site.
- this wiki repository: long-form documentation.

## Publish this wiki

The wiki repository is checked out at `../scenarii-wiki`:

```bash
cd ../scenarii-wiki
git add .
git commit -m "docs: refresh wiki"
git push
```

First-time clone, after the GitHub wiki has at least one page:

```bash
git clone git@github.com:Giwi/giwisoft-scenarii.wiki.git ../scenarii-wiki
```

GitHub renders `Home.md` as the wiki home and `_Sidebar.md` / `_Footer.md` as navigation. Mermaid blocks render as diagrams in the wiki.

## Release checklist

```bash
npm run lint
npm test
npm run build
git tag vX.Y.Z
git push --tags
```

Next: [Troubleshooting](Troubleshooting).
