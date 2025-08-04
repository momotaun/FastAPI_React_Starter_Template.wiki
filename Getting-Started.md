# Getting Started

## Prerequisites

- [Docker](https://www.docker.com/get-started) and Docker Compose v2+
- (Optional) Python 3.11+ and Node.js 20+ for local development outside Docker

## Clone the Repository

```sh
git clone https://github.com/yourusername/Multi-User-Blog.git
cd Multi-User-Blog
```

## Environment Variables

- **Backend:** Create `backend/.env` for FastAPI settings (e.g., secret keys, DB URL).
- **Frontend:** Create `frontend/app/.env` for Vite settings (e.g., `VITE_API_BASE_URL`).

Example for `frontend/app/.env`:
```
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

## Build and Run

```sh
docker compose up --build
```

- Frontend: [http://localhost:5173](http://localhost:5173)
- Backend: [http://localhost:8000/docs](http://localhost:8000/docs) (Swagger UI)