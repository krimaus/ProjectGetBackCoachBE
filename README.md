# GetBackCoach backend

REST API for **GetBackCoach**, an app that helps coaches run their teams. It handles:

- **Accounts and login**: sign-up, profile updates and JWT-based authentication.
- **Teams**: creating teams, searching for them, and managing members and their ranks (owner, coach, member).
- **Membership requests**: users ask to join a team, and the team's staff accept or reject them.
- **Practices**: one-off and recurring practice sessions, with planned and actual attendance.
- **Attendance**: a per-team grid of who attended which practice.

## Tech stack

| Area | Tooling |
| --- | --- |
| Language | Python 3.12 |
| Web framework | [FastAPI](https://fastapi.tiangolo.com/) |
| Database | PostgreSQL, run locally with Docker Compose |
| ORM | SQLAlchemy 2 (async, `asyncpg` driver) |
| Migrations | Alembic (sync, `psycopg2` driver) |
| Auth | OAuth2 password flow with JWTs (`python-jose`), Argon2 password hashing (`pwdlib`) |
| Validation | Pydantic 2 |
| Dependencies | Poetry |
| Tests | pytest, pytest-asyncio, httpx, pytest-cov |

## Project layout

```
src/
├── alembic/                    # Alembic environment and migration scripts
└── app/
    ├── main.py                 # FastAPI app, CORS and router registration
    ├── db.py                   # async engine and session factory
    ├── auth_util.py            # JWT encoding/decoding, password hashing
    ├── communications_layer/   # HTTP endpoints (routers)
    ├── service_layer/          # services and Pydantic models
    ├── db_layer/               # SQLAlchemy ORM models
    └── tests/                  # API and service tests
alembic.ini
compose.yaml                    # local PostgreSQL
pyproject.toml / poetry.lock
```

## Prerequisites

- Python 3.12
- [Poetry](https://python-poetry.org/docs/#installation)
- Docker with the Compose plugin (for the local database)

## Setup

1. Install the dependencies:

   ```bash
   poetry install
   ```

2. Create a `.env` file in the repository root (it is git-ignored). See [Configuration](#configuration) for every variable and an example.

3. Start PostgreSQL:

   ```bash
   docker compose up
   ```

   Compose reads `.env`, publishes the database on `POSTGRES_PORT` and passes the whole file into the container. If `POSTGRES_DB` is set there, the official Postgres image creates that database on first start.

4. Apply the database migrations:

   ```bash
   poetry run alembic upgrade head
   ```

## Configuration

All settings come from environment variables, loaded from `.env` in the repository root.

| Variable | Used by | Description | Example |
| --- | --- | --- | --- |
| `POSTGRES_USER` | app, Alembic, Compose | Database user | `getbackcoach` |
| `POSTGRES_PASSWORD` | app, Alembic, Compose | Database password | `example-password` |
| `POSTGRES_HOST` | app, Alembic | Database host | `localhost` |
| `POSTGRES_PORT` | app, Alembic, Compose | Database port (also the port Compose publishes) | `5432` |
| `POSTGRES_DB` | app, Alembic, Compose | Database name | `getbackcoach` |
| `SQLALCHEMY_DB_TYPE` | app | Async SQLAlchemy URL scheme | `postgresql+asyncpg` |
| `ALEMBIC_DB_SCHEME` | Alembic | Sync SQLAlchemy URL scheme for migrations | `postgresql+psycopg2` |
| `SECRET_KEY` | app | Key used to sign JWTs. Use a long random value. | output of `openssl rand -hex 32` |
| `ALGORITHM` | app | JWT signing algorithm | `HS256` |
| `TEST_DB_NAME` | tests | Database the test suite creates and drops | `getbackcoach_test` |
| `TEST_DB_USER` | tests | User for the test database | same as `POSTGRES_USER` |
| `TEST_DB_PASSWORD` | tests | Password for the test database | same as `POSTGRES_PASSWORD` |
| `TEST_DB_HOST` | tests | Host for the test database | `localhost` |
| `TEST_DB_PORT` | tests | Port for the test database | `5432` |

Example `.env` for local development:

```dotenv
# Database (used by the app, Alembic and docker compose)
POSTGRES_USER=getbackcoach
POSTGRES_PASSWORD=example-password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=getbackcoach

# SQLAlchemy URL schemes
SQLALCHEMY_DB_TYPE=postgresql+asyncpg
ALEMBIC_DB_SCHEME=postgresql+psycopg2

# JWT
SECRET_KEY=output-of-openssl-rand-hex-32
ALGORITHM=HS256

# Tests (the suite creates and drops this database)
TEST_DB_NAME=getbackcoach_test
TEST_DB_USER=getbackcoach
TEST_DB_PASSWORD=change-me
TEST_DB_HOST=localhost
TEST_DB_PORT=5432
```

## Running locally

With the database up and migrated:

```bash
PYTHONPATH=src poetry run fastapi dev src/app/main.py
```

The API listens on <http://127.0.0.1:8000> and reloads on code changes. Interactive docs are at <http://127.0.0.1:8000/docs> (Swagger UI) and <http://127.0.0.1:8000/redoc>.

### Authentication

1. Create an account with `POST /users`.
2. Get a token with `POST /auth/token`, sending `username` and `password` as form data (OAuth2 password flow).
3. Send `Authorization: Bearer <token>` with every other request. In Swagger UI, the **Authorize** button does this for you.

### Endpoints

| Router | Prefix | What it covers |
| --- | --- | --- |
| auth | `/auth` | `POST /auth/token` login |
| users | `/users` | sign-up, current user, profile update and delete, user search, a user's roles, a user's own membership requests, leaving a team |
| teams | `/teams` | create, rename and delete teams, team search, member list, ranks and ownership transfer, membership requests and removing members |
| practice | `/practice` | list, create, update and delete practices and recurring practice series, record planned and actual attendance |
| attendance | `/attendance` | `GET /attendance/{team_id}/grid` attendance grid for a team |

See `/docs` for the full request and response schemas.

## Database migrations

Migrations live in `src/alembic/versions`. Alembic builds its connection URL from `ALEMBIC_DB_SCHEME` and the `POSTGRES_*` variables, so the URL in `alembic.ini` is ignored.

```bash
# Apply all migrations
poetry run alembic upgrade head

# Create a migration after changing the ORM models
poetry run alembic revision --autogenerate -m "revision message"

# Roll back the last migration
poetry run alembic downgrade -1
```

## Tests

The tests need a running PostgreSQL and the `TEST_DB_*` variables. The suite connects to the server's `postgres` database, creates `TEST_DB_NAME`, builds the schema from the ORM models (not from migrations), and drops the database when it finishes. The test user therefore needs permission to create databases. Don't point `TEST_DB_NAME` at a database you want to keep.

```bash
docker compose up -d
poetry run pytest
```

With coverage:

```bash
poetry run pytest --cov=app --cov-report=term-missing
```

Tests are split into `src/app/tests/API` (endpoint tests through an httpx client) and `src/app/tests/service` (service-layer tests).

### VS Code

To run the tests from the VS Code Testing panel, add this to `.vscode/settings.json`:

```json
{
  "python.testing.pytestEnabled": true,
  "python.testing.pytestArgs": ["src"],
  "python.testing.cwd": "${workspaceFolder}",
  "python-envs.defaultEnvManager": "ms-python.python:poetry",
  "python-envs.defaultPackageManager": "ms-python.python:poetry",
  "files.exclude": {
    "**/__pycache__": true,
    "**/*.pyc": true
  }
}
```
