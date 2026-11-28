# WashSlot

WashSlot is a laundromat reservation service that allows customers to reserve a
specific washer or dryer in advance, without requiring new machines or changes
to the existing payment system.

The service provides a REST API and a React front end, with a focus on
concurrency-safe reservations, secure access, reliable email notifications,
and durable data storage.

**Company and product:** WashSlot

**Founders:**
- [Anthony Monaco](https://github.com/Anthony4044)
- [Firas Al Haddad](https://github.com/Lemonada10)
- [Ammar Ranko](https://github.com/ammarranko)

**Course:** SOEN 387 — Web-Based Enterprise Application Design, Fall 2026

## Tech Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React, Vite |
| Database | PostgreSQL (Neon) |
| ORM | SQLAlchemy |
| Database migrations | Alembic |
| Authentication | RS256 JWT, bcrypt |
| API contract | OpenAPI 3.1 |
| External email service | Resend, HTTPX |
| Testing | pytest |
| Code quality | Ruff, ESLint |
| Deployment | Docker, Docker Compose |
| Continuous integration | GitHub Actions |

## Features

### Customer Features

- Account registration and authentication.
- Browse laundromats and available machine slots by date.
- Place a ten-minute hold on a machine slot.
- Confirm, view and cancel personal reservations.
- Receive reservation confirmation emails.
- Check in upon arrival.
- Automatic expiration of abandoned holds.

### Operator Features

- Manage assigned laundromats.
- Switch machines between reservable and walk-in-only modes.
- Create and manage machine availability slots.
- View daily reservations and customer check-in status.
- Mark customers as present.
- Automatic no-show detection.
- View and retry failed confirmation emails.

### Engineering Features

- Layered interface, service, domain and data architecture.
- Concurrency-safe reservations using pessimistic row locking.
- Database constraints as additional protection against double-booking.
- Idempotent operations and safe request retries.
- Token-based authentication and per-user authorization.
- Transactional outbox and asynchronous email processing.
- Automatic retries with exponential backoff.
- Persistent PostgreSQL storage with Alembic migrations.
- Backward-compatible API contract evolution from v1.0 to v1.1.
- Structured JSON logging with correlation IDs.
- Liveness and readiness health checks.
- Automatic generation of a rolling seven-day availability window.
- Containerized deployment and automated testing.

## Documentation

- **API contract:** [contract/openapi.yaml](contract/openapi.yaml)
- **Frozen v1.0 API contract:** [contract/v1.0/openapi.yaml](contract/v1.0/openapi.yaml)
- **Back end:** [backend/README.md](backend/README.md)
- **Front end:** [frontend/README.md](frontend/README.md)
- **Architecture:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- **Features + how to test:** [docs/FEATURES.md](docs/FEATURES.md)
- **Proof tests (which test proves which guarantee):** [docs/TESTING.md](docs/TESTING.md)
- **Milestone 2 demo script:** [docs/MILESTONE2_DEMO.md](docs/MILESTONE2_DEMO.md)
- **Coding rules:** [docs/CODING_GUIDE.md](docs/CODING_GUIDE.md)
- **Project plan:** [PROJECT_PLAN.md](PROJECT_PLAN.md)

## How to Run

### Prerequisites

- Git
- Docker with Compose v2
- A PostgreSQL database (Neon is used for this project)
- A Resend API key (optional, for real email delivery)

### 1. Clone the Repository

```sh
git clone https://github.com/Anthony4044/WashSlot.git
cd WashSlot
```

### 2. Configure Environment Variables

From a fresh clone, copy `backend/.env.example` to `backend/.env`
(or use the team's existing `.env`).

On Windows PowerShell:

```powershell
Copy-Item backend/.env.example backend/.env
```

On Linux or macOS:

```sh
cp backend/.env.example backend/.env
```

Set `DATABASE_URL` to your direct Neon PostgreSQL connection string
and keep `sslmode=require`.

Keep `backend/.env` private. Never commit database credentials,
API keys, JWT signing keys or other secrets to GitHub.

For email delivery:

- Set `RESEND_API_KEY` to enable real email sending.
- Configure `EMAIL_FROM` with an authorized sender address.
- Leave `RESEND_API_KEY` empty to simulate email delivery through
  worker logs.
- Set `EMAIL_FAKE_FAILURES` to simulate temporary email failures
  for testing.

The default Resend testing domain restricts email delivery.
Sending emails to arbitrary customer addresses requires a verified
sender domain.

### 3. Start the Application with Docker Compose

Run this command from the repository root:

```sh
docker compose up
```

Compose builds the images on the first run and applies
`alembic upgrade head` before starting the API and worker.

PostgreSQL stays on Neon. The API generates its JWT signing keys
on first startup and keeps them in the `jwt_keys` Docker volume.

Docker Compose starts the following services:

| Service | Responsibility |
|---|---|
| migrate | Apply database migrations |
| api | Run the FastAPI REST API |
| worker | Process background jobs and email notifications |
| frontend | Serve the React application |

### 4. Seed the Database

For a fresh database, open a second terminal at the repository root
and run:

```sh
docker compose exec api python scripts/seed_users.py
docker compose exec api python scripts/seed_laundromats.py
```

These scripts create demonstration users, laundromats, machines
and availability slots.

### 5. Access the Application

| Component | URL |
|---|---|
| Front end | http://localhost:5173/ |
| API documentation | http://localhost:8000/docs |
| OpenAPI JSON | http://localhost:8000/openapi.json |
| Liveness check | http://localhost:8000/health/live |
| Readiness check | http://localhost:8000/health/ready |

### Demo Accounts

After seeding the database, the following demonstration accounts
are available:

| Email | Password | Role |
|---|---|---|
| alice@example.com | customer123 | CUSTOMER |
| bob@example.com | customer123 | CUSTOMER |
| operator@example.com | operator123 | OPERATOR |

These accounts are intended for local development, testing and
demonstration purposes only.

### 6. Verify Application Health

Use a second terminal to check for HTTP 200 from both probes:

```sh
curl -i http://localhost:8000/health/live
curl -i http://localhost:8000/health/ready
```

On Windows PowerShell, use `curl.exe`.

Liveness checks whether the API process is running.
Readiness checks PostgreSQL connectivity and returns HTTP 503
when the database is unavailable.

If startup stops at the migration step, check:

```sh
docker compose logs migrate
```

Confirm the Neon connection string in `backend/.env`.

### 7. Stop or Rebuild the Application

To stop the stack:

```sh
docker compose down
```

To rebuild after changing the source:

```sh
docker compose up --build
```

## Persistence Verification

To check that bookings survive a restart, run the following command
from the repository root:

```sh
python scripts/restart_check.py
```

It books a slot, deletes and recreates every container, and reads
the booking back.

Each run leaves a `restart-check-…@example.com` customer and a
cancelled booking in the database that `backend/.env` points at.

## Local Development

See the [front-end setup](frontend/README.md) for Vite and the
[back-end setup](backend/README.md) for Uvicorn, the worker,
database configuration and seed data.

## Testing

The project includes tests at multiple levels:

- Domain tests for business rules.
- Service tests for use cases and authorization.
- Database tests for persistence and concurrency.
- API tests for request handling and error responses.
- OpenAPI conformance tests against a running server.
- Backward-compatibility tests against the frozen v1.0 contract.
- Restart tests for durable persistence.
- Security tests for token tampering and unauthorized access.

See [docs/TESTING.md](docs/TESTING.md) for the complete mapping
between engineering guarantees and their corresponding tests.

### Backend Tests

After completing the local backend setup, run from `backend/`:

```sh
pytest
```

Database tests require `TEST_DATABASE_URL` to be configured.

**Warning:** Automated database tests reset the test database schema
and its contents. Never point `TEST_DATABASE_URL` at the shared
application database or any database containing important data.

### API Conformance Tests

With the API running against a seeded test database, set
`CONFORMANCE_BASE_URL` to `http://localhost:8000` and run from `backend/`:

```sh
pytest tests/conformance tests/conformance_v1_0
```

The current suite validates the service against the published
OpenAPI contract. The frozen v1.0 suite verifies that existing
clients remain compatible with the current implementation.

## Continuous Integration

Every push to `main` and every pull request runs
[`.github/workflows/ci.yml`](.github/workflows/ci.yml):

- **Backend:** `ruff check .` and `pytest`
  (database tests skip unless `TEST_DATABASE_URL` is set).
- **Conformance:** The current and frozen v1.0 conformance suites,
  against the API on a fresh, seeded PostgreSQL database.
- **Restart check:** `scripts/restart_check.py` on the Compose stack,
  with PostgreSQL in a container (`compose.ci.yaml`).
- **Frontend:** `npm ci` and `npm run build`.

## Repository Conventions

Development is organized around epics, user stories and individual
tasks tracked through GitHub Issues and pull requests.

Each founder contributes under their own GitHub account.

See [`.github/REPO_CONVENTIONS.md`](.github/REPO_CONVENTIONS.md)
for the pull request template and branch protection conventions.

Tag pull requests with `backend` or `frontend` as appropriate.