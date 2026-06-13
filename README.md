# Database
Database for AISI Project

PostgreSQL instance used by the [Backend](../Backend) FastAPI app. The schema itself
(tables, columns, migrations) is defined by the SQLAlchemy models and Alembic
migrations in the Backend repo — this repo only provides the running database.

## Start the database

```sh
cp .env.example .env   # adjust credentials/port if needed
docker-compose up -d
```

This starts a Postgres 16 container on `localhost:5432` (or `POSTGRES_PORT` from `.env`)
with a persistent `pgdata` volume.

## Connection info

Default credentials (from `.env.example`):

| Setting  | Value |
|----------|-------|
| Host     | `localhost` |
| Port     | `5432` |
| User     | `aisi` |
| Password | `aisi` |
| Database | `aisi` |

The Backend's `DATABASE_URL` should match:

```
postgresql+asyncpg://aisi:aisi@localhost:5432/aisi
```

## Schema overview

See `f:\GitHub\Backend\app\models` for the SQLAlchemy models and
`f:\GitHub\Backend\alembic\versions` for migration history. Running
`alembic upgrade head` from the Backend repo creates/updates all tables here.

Domains: users & auth, profile metrics, onboarding, calories, books, workouts,
nutrition (water/supplements/recipes/meal plan), progress (steps/weight), chat.
