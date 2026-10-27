# Deployment

## Topology

```mermaid
flowchart LR
  U["Browser / CI"] --> P["TLS reverse proxy"]
  P --> A["Scenarii API + dashboard"]
  A --> S["Scheduler"]
  A --> DB[("PostgreSQL / SQLite")]
  A --> D["data/ screenshots"]
  A --> BK["backups/"]
  S --> W["Worker threads"]
  W --> L["Lightpanda"]
  W --> API["Target APIs / sites"]
  A --> N["Notification channels"]
```

## Container image

Build:

```bash
docker build -f Containerfile -t scenarii .
```

Run:

```bash
docker run -d \
  --name scenarii \
  -p 3000:3000 \
  -v "$PWD/scenarios:/app/scenarios" \
  -v "$PWD/db:/app/db" \
  -v "$PWD/data:/app/data" \
  -v "$PWD/settings.yml:/app/settings.yml:ro" \
  --env-file .env \
  scenarii
```

The image health check calls `/api/health`.

## Compose with PostgreSQL

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: scenarii
      POSTGRES_USER: scenarii
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U scenarii"]
      interval: 5s
      timeout: 5s
      retries: 10

  scenarii:
    build:
      context: .
      dockerfile: Containerfile
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://scenarii:${POSTGRES_PASSWORD}@db:5432/scenarii
      STAGING_API_TOKEN: ${STAGING_API_TOKEN}
      PROD_API_TOKEN: ${PROD_API_TOKEN}
      SCENARII_DATA_DIR: /app/data
    volumes:
      - ./scenarios:/app/scenarios
      - ./data:/app/data
      - ./settings.yml:/app/settings.yml:ro
    command: ["node", "dist/index.js", "server", "--env", "production"]
    restart: unless-stopped

volumes:
  pgdata:
```

## Reverse proxy

Nginx with TLS and WebSocket support:

```nginx
server {
    listen 443 ssl http2;
    server_name scenarii.example.com;

    ssl_certificate     /etc/letsencrypt/live/scenarii.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/scenarii.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ws {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }
}
```

Set secure cookies by terminating TLS at the proxy. Forward `X-Forwarded-Proto` so session cookies use the `Secure` attribute.

## Volumes

| Path | Contents |
|------|----------|
| `/app/scenarios` | Scenario YAML, watched and rescanned |
| `/app/db` | SQLite database |
| `/app/data` | Screenshots and artifacts |
| `/app/backups` | Scheduled backups |
| `/app/settings.yml` | Configuration |

## Health and readiness

```bash
curl -fsS https://scenarii.example.com/api/health
```

- `200 {"status":"ok"}` — storage ready.
- `503` — storage still initializing.

## Metrics

```bash
curl -H "Authorization: Bearer $READ_TOKEN" \
  https://scenarii.example.com/api/metrics
```

Prometheus scrape config:

```yaml
scrape_configs:
  - job_name: scenarii
    authorization:
      credentials: "YOUR_READ_TOKEN"
    static_configs:
      - targets: ["scenarii.example.com"]
        metrics_path: "/api/metrics"
```

## Multiple instances

The scheduler runs in-process. Running several replicas against the same scenario directory will schedule duplicate runs. Options:

- one scheduler instance, with the API scaled behind a load balancer only for reads, or
- separate instances per environment with distinct scenario sets, or
- disable local schedules and trigger runs through the API/webhooks from a single coordinator.

Use PostgreSQL for shared history across instances.

## Backups and upgrades

Before upgrading:

```bash
curl -X POST -H "Authorization: Bearer $ADMIN_TOKEN" \
  https://scenarii.example.com/api/backup
```

Back up volumes (`db`, `data`, `scenarios`, `settings.yml`), then rebuild and restart. Schema migrations run automatically.

## Logging

Logs are structured JSON on stdout. Collect them with your platform's log driver. Useful events include request ids, runs, notification failures, webhook rejections, and backup results.

```bash
docker compose logs -f scenarii
journalctl -u scenarii -f
```

## Time zones

Cron and time windows use the server process timezone. Set `TZ` explicitly:

```yaml
environment:
  TZ: Europe/Paris
```

Next: [Development](Development).
