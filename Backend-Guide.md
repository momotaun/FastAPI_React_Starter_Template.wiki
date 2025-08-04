# Backend Guide

## Stack

- FastAPI (Python 3.11+)
- JWT Authentication
- SQLAlchemy (or your ORM of choice)
- Pydantic

## Structure

- `app/main.py` — FastAPI entrypoint
- `app/routers/` — API route definitions
- `app/models/` — Database models
- `app/schemas/` — Pydantic schemas
- `app/dependencies/` — Dependency overrides

## Environment Variables

Configure settings in `backend/.env` (e.g., `DATABASE_URL`, `SECRET_KEY`).

## Running Locally

```sh
cd backend
uvicorn app.main:app --reload
```

## Database Migrations

(If using Alembic or similar, document migration commands here.)