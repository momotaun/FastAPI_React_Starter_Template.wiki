# FAQ

### How do I add a new frontend dependency?

1. Run `npm install <package>` in `frontend/app`.
2. Rebuild the Docker image: `docker compose build frontend`.
3. Restart the container: `docker compose up`.

### How do I add a new backend dependency?

1. Run `pip install <package>` in `backend`.
2. Update `requirements.txt`.
3. Rebuild the Docker image: `docker compose build backend`.
4. Restart the container: `docker compose up`.

### How do I change the API base URL?

Edit `VITE_API_BASE_URL` in `frontend/app/.env`.

### Where is the API documentation?

Visit [http://localhost:8000/docs](http://localhost:8000/docs) for Swagger UI.