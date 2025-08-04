# Project Structure

```
Multi-User-Blog/
│
├── backend/                # FastAPI backend
│   ├── app/                # Application code
│   ├── Dockerfile
│   └── ...
│
├── frontend/               # React frontend
│   ├── app/                # Application code
│   ├── Dockerfile
│   └── ...
│
├── docker-compose.yml      # Multi-container orchestration
└── README.md
```

- **backend/app/**: FastAPI application code, routers, models, and dependencies.
- **frontend/app/**: React application code, components, pages, and services.
- **docker-compose.yml**: Orchestrates frontend and backend containers.