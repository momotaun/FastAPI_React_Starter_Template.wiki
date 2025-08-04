# Deployment

## Production Recommendations

- Use production-ready settings in `.env` files.
- Set `DEBUG=False` for FastAPI.
- Use a production WSGI server (e.g., Gunicorn with Uvicorn workers).
- Use a reverse proxy (e.g., Nginx) for SSL and static files.

## Building Production Images

```sh
docker compose -f docker-compose.yml -f docker-compose.prod.yml up --build
```

## Static Files

- Serve frontend static files with a production server or CDN.

## Environment Variables

- Ensure all secrets and URLs are set via environment variables in production.