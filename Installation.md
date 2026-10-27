# Installation

## Requirements

| Component | Requirement |
|-----------|-------------|
| Node.js | 26 or newer |
| npm | Bundled with Node.js |
| Browser scenarios | `@lightpanda/browser` (installed as a dependency) |
| Database | SQLite by default; PostgreSQL optional |

HTTP-only scenarios use the built-in `fetch` implementation and do not need a browser.

## Install from source

```bash
git clone https://github.com/Giwi/giwisoft-scenarii.git
cd giwisoft-scenarii
npm install
npm run build
```

Start the server:

```bash
node dist/index.js server
```

Or run one scenario without the dashboard:

```bash
node dist/index.js trigger scenarios/lusk.yml --fail-on none
```

## First start

On first start Scenarii creates:

- the SQLite database (default `db/scenarii.db`),
- an `admin` user with a generated password printed in the logs,
- default settings from `settings.yml` when present.

Follow the log line:

```text
Created default user "admin" with generated password ...
```

Change it immediately:

```bash
node dist/index.js user passwd admin 'a-long-new-password'
```

## Docker

Build the image:

```bash
docker build -t scenarii .
```

Run it:

```bash
docker run -d \
  --name scenarii \
  -p 3000:3000 \
  -v "$PWD/scenarios:/app/scenarios" \
  -v "$PWD/db:/app/db" \
  -v "$PWD/settings.yml:/app/settings.yml:ro" \
  scenarii
```

## Docker Compose

```yaml
services:
  scenarii:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - ./scenarios:/app/scenarios
      - ./db:/app/db
      - ./settings.yml:/app/settings.yml:ro
    environment:
      SCENARII_DATA_DIR: /app/data
    restart: unless-stopped
```

```bash
docker compose up -d
docker compose logs -f scenarii
```

## PostgreSQL

Start a database and pass a connection URL:

```bash
node dist/index.js server \
  --db 'postgres://scenarii:secret@localhost:5432/scenarii'
```

The schema is created automatically. See [Storage](Storage).

## Environment variables

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | PostgreSQL URL or SQLite path fallback |
| `SCENARII_DATA_DIR` / `DATA_DIR` | Root for screenshots and artifacts |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Telegram credentials |
| `MAILGUN_API_KEY`, `MAILGUN_DOMAIN` | Mailgun credentials |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` | SMTP credentials |
| `STAGING_API_TOKEN`, `PROD_API_TOKEN` | Example profile secrets used by scenario variables |

## Verify the installation

```bash
curl -s http://localhost:3000/api/health
# {"status":"ok"}
```

```bash
curl -s -H "Authorization: Bearer $API_TOKEN" \
  http://localhost:3000/api/scenarios | head
```

Next: [Getting Started](Getting-Started).
