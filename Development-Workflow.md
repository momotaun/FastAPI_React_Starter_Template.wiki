# Development Workflow

## Hot Reloading

- Code changes in `frontend/app` and `backend/app` are reflected live in Docker containers.

## Installing New Dependencies

### Frontend

```sh
cd frontend/app
npm install <package>
docker compose build frontend
docker compose up
```

### Backend

```sh
cd backend
pip install <package>
# Update requirements.txt as needed
docker compose build backend
docker compose up
```

## Useful Commands

- `docker compose up --build` — Build and start all services
- `docker compose down` — Stop all services
- `docker compose logs -f frontend` — View frontend logs
- `docker compose logs -f backend` — View backend logs