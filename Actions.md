# Actions

Every step has an `action`. HTTP actions start with `http.`, browser actions with `browser.`. Steps also share common fields:

| Field | Description |
|-------|-------------|
| `name` | Step label used in metrics and conditions |
| `action` | Action identifier |
| `timeout` | Per-step timeout in ms |
| `retries` | Retries after the first attempt |
| `retry_delay` | Delay between retries in ms |
| `condition` | Skip based on an earlier step |
| `expect` | Assertions checked after the action |
| `variables` | Values to extract for later steps |

## HTTP actions

| Action | Typical use |
|--------|-------------|
| `http.get` | Read an endpoint |
| `http.post` | Create a resource or submit a form |
| `http.put` | Replace a resource |
| `http.patch` | Partially update a resource |
| `http.delete` | Remove a resource |

Fields:

```yaml
- name: Create item
  action: http.post
  url: /api/items
  headers:
    Content-Type: application/json
    Authorization: "Bearer {{API_TOKEN}}"
  body:
    name: "New item"
    enabled: true
  timeout: 10000
  retries: 2
  retry_delay: 500
  variables:
    item_id: $.id
  expect:
    status: 201
```

- Object bodies are JSON-encoded and get `Content-Type: application/json` unless set.
- String bodies are interpolated and sent as-is.
- Relative URLs resolve against scenario `base_url`.
- Scenario headers are merged; step headers win case-insensitively.

## HTTP expectations

```yaml
expect:
  status: 200
  status_in: [200, 204]
  body_contains: "\"ok\":true"
  body_matches: "\"version\":\"\\d+\\.\\d+\""
  header_contains: "Content-Type: application/json"
  header_matches: "X-Request-Id: ^[a-f0-9-]+$"
  json_path: $.data.id
  json_value: 42
  response_time_under: 1500
  body_schema:
    type: object
    required: [data]
    properties:
      data:
        type: object
        required: [id, name]
        properties:
          id: { type: number, min: 1 }
          name: { type: string, pattern: "^[A-Za-z ]+$" }
          role: { type: string, enum: [admin, user] }
          tags:
            type: array
            items: { type: string }
          deleted_at: { type: string, nullable: true }
```

| Key | Meaning |
|-----|---------|
| `status` | Exact HTTP status |
| `status_in` | One of the listed statuses |
| `body_contains` | Literal substring |
| `body_matches` | Regular expression |
| `header_contains` | `"Header: value"` substring |
| `header_matches` | `"Header: regex"` |
| `json_path` | JSONPath must exist |
| `json_value` | Value at `json_path` must equal this |
| `response_time_under` | Maximum elapsed ms including body transfer |
| `body_schema` | JSON schema subset: `type`, `properties`, `required`, `items`, `enum`, `pattern`, `min`, `max`, `nullable` |

A failed expectation fails the step and stores the assertion error. Failed HTTP steps also capture the request and a redacted, size-capped response for debugging.

## Browser actions

### Navigation and interaction

| Action | Fields | Notes |
|--------|--------|-------|
| `browser.navigate` | `url`, `timeout` | Falls back to `domcontentloaded` if `load` does not fire |
| `browser.click` | `selector` | Actionability checks |
| `browser.fill` | `selector`, `value` | Native setters, React/Angular friendly |
| `browser.type` | `selector`, `value` | Focuses, sets value, dispatches input/change |
| `browser.clear` | `selector` | Clears an input or textarea |
| `browser.press` | `value`, optional `selector` | Key sequences such as `Enter`, `Escape`, `Tab`, `Control+A` |
| `browser.hover` | `selector` | Pointer hover |
| `browser.select` | `selector`, `value` | `<select>` option |
| `browser.check` / `browser.uncheck` | `selector` | Checkbox/radio state |
| `browser.scroll` | `value` pixels or `selector` | Scroll page or element into view |
| `browser.upload_file` | `selector`, `value` | Path on the runner host |
| `browser.wait_for` | `selector`, `timeout` | Wait for element |
| `browser.evaluate` | `script`, `variables` | Run JS and optionally extract JSONPath values |

Examples:

```yaml
- name: Login
  action: browser.navigate
  url: /login

- name: Fill email
  action: browser.fill
  selector: '#email'
  value: "{{USER_EMAIL}}"

- name: Clear and retype
  action: browser.clear
  selector: '#email'
- name: Retype
  action: browser.type
  selector: '#email'
  value: "corrected@example.com"

- name: Submit with Enter
  action: browser.press
  selector: '#email'
  value: Enter

- name: Dismiss modal
  action: browser.press
  value: Escape

- name: Hover menu
  action: browser.hover
  selector: '#account-menu'

- name: Upload export
  action: browser.upload_file
  selector: 'input[type=file]'
  value: "./fixtures/report.csv"
```

### Waiting for network responses

```yaml
- name: Click save
  action: browser.click
  selector: '#save'

- name: Wait for API
  action: browser.wait_for_response
  url: "*/api/items*"
  value: POST
  timeout: 10000
  expect:
    status: 201
```

`url` supports `*` wildcards or a plain substring. `value` filters by HTTP method. The response status is stored on the step.

### Assertions

`browser.assert` is a real assertion action. It accepts at least one of:

```yaml
- name: Element visible
  action: browser.assert
  selector: '.dashboard'

- name: Expected text
  action: browser.assert
  selector: '.welcome'
  value: "Welcome back"

- name: Page-level assertion
  action: browser.assert
  value: "Order confirmed"
  expect:
    url_contains: /orders/
    selector_count: 1
    not_has_text: "Error"
```

Failure messages include the selector, expected text, and actual text.

### Browser expectations

Any browser action can use `expect`:

| Key | Meaning |
|-----|---------|
| `has_text` | Page body contains text |
| `not_has_text` | Page body does not contain text |
| `url_contains` | Current URL contains text |
| `selector_count` | Number of matches for the step's `selector` |

### Screenshots

```yaml
- name: Capture dashboard
  action: browser.screenshot
  value: dashboard.png

- name: Compare dashboard
  action: browser.screenshot_compare
  value: dashboard-baseline.png
```

Relative paths are stored under the data directory (`SCENARII_DATA_DIR`, default `./data`):

- screenshots: `data/screenshots/`
- baselines: `data/screenshots/baselines/`
- current/diff images: `data/screenshots/diffs/`

`browser.screenshot_compare` creates the baseline on first run and compares byte size on later runs. Approve or reject diff artifacts in **Artifacts** or via the artifact API. Old screenshots are pruned according to `storage.retentionDays`.

## Retries and flakiness

```yaml
- name: Flaky endpoint
  action: http.get
  url: /api/report
  retries: 3
  retry_delay: 2000
```

Each attempt records `attempts`. If the step eventually succeeds after more than one attempt, the run is marked `flaky` and appears in the overview's flakiest list.

## Conditions

```yaml
- name: Only after login
  action: http.get
  url: /api/private
  condition:
    if_step: Login
    if_success: true
```

See [Scenarios](Scenarios#step-conditions) for full semantics.

Next: [Variables and Secrets](Variables-and-Secrets).
