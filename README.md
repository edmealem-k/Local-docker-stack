# Docker Images Local Stack

Local development infrastructure for apps that need:

- Redis
- RedisInsight
- RabbitMQ
- PostgreSQL
- pgvector
- Keycloak
- TigerBeetle
- Mailpit for local email capture

This stack is designed for local development only and is managed with Docker Compose.

## Files

- `docker-compose.yml` — main local stack
- `.env` — your local configuration values
- `.env.example` — safe template for setup
- `postgres/init/01-init-multiple-dbs.sh` — first-run PostgreSQL bootstrap
- `STACK_DOCUMENTATION.md` — detailed architecture and explanation
- `STACK_REFERENCE_EXTRAS.md` — diagrams, examples, and troubleshooting

## Quick Start

```bash
cd ~/Documents/Local-docker-stack
cp .env.example .env
# edit .env if needed
docker compose up -d
```

## Services

- Redis: `localhost:6379`
- RedisInsight: `http://localhost:5540`
- RabbitMQ: `localhost:5672`
- RabbitMQ UI: `http://localhost:15672`
- PostgreSQL: `localhost:5432`
- Keycloak: `http://localhost:8080`
- Keycloak Admin: `http://localhost:8080/admin/`
- TigerBeetle: `localhost:4555`
- Mailpit SMTP: `127.0.0.1:1025`
- Mailpit UI: `http://127.0.0.1:8025`

## Local email with Mailpit

Mailpit captures SMTP messages for inspection; it does not deliver them to real recipients. Its SMTP and web ports bind to loopback, and the SMTP server requires the credential configured by `MAILPIT_SMTP_AUTH` in `.env`. The message database persists in the `mailpit_data` volume.

Set matching values in both the Nexudy app and job worker environments (replace the example password with the value from `.env`):

```env
EMAIL_DELIVERY_MODE=queue
MAIL_HOST=127.0.0.1
MAIL_PORT=1025
MAIL_SECURE=false
MAIL_REQUIRE_TLS=false
MAIL_USERNAME=nexudy-local
MAIL_PASSWORD=change_me
```

The app publishes email jobs to RabbitMQ; the job worker sends them to Mailpit over SMTP. Restart both processes after changing their environment. Open `http://127.0.0.1:8025` to inspect captured messages.

Keycloak local login defaults come from `.env`:

```text
username: admin
password: admin
```

Keycloak stores its internal tables in the separate local database `nexudy_keycloak_db`.

## Screenshot

Docker stack status from `docker ps`:

![Docker stack screenshot](public/image.png)

## Common Commands

### Start

```bash
docker compose up -d
```

### Start TigerBeetle

Format the local TigerBeetle data volume once:

```bash
docker compose --profile tigerbeetle-format run --rm tigerbeetle-format
```

Then start the service:

```bash
docker compose up -d tigerbeetle
```

TigerBeetle listens on `localhost:4555` for local apps and tests.

### Stop

```bash
docker compose down
```

### Reset all local data

```bash
docker compose down -v
```

### Show merged config

```bash
docker compose config
```

### View logs

```bash
docker compose logs -f
```

## Notes

- PostgreSQL extra databases are created from `APP_DATABASES`.
- The init script runs only on the first Postgres volume initialization.
- If you change bootstrap DB names later, recreate volumes or create the DBs manually.
- If an existing Postgres volume is missing the Keycloak DB, create it once:

```bash
docker compose exec -T postgres psql -U postgres -d postgres -c "CREATE DATABASE nexudy_keycloak_db"
docker compose restart keycloak
```

## Suggested Git Workflow

```bash
git init
git add .
git commit -m "Initial local docker stack"
```

## Study References

- See `STACK_DOCUMENTATION.md` for detailed explanations.
- See `STACK_REFERENCE_EXTRAS.md` for diagrams and app connection examples.
