# API Reference

All API endpoints are available under `/api/v1/` (configurable).

## Authentication

- **POST** `/api/v1/auth/login` — Obtain JWT token
- **POST** `/api/v1/auth/register` — Register a new user

## Blog Posts

- **GET** `/api/v1/posts/` — List all posts
- **POST** `/api/v1/posts/` — Create a new post
- **GET** `/api/v1/posts/{id}` — Retrieve a post
- **PUT** `/api/v1/posts/{id}` — Update a post
- **DELETE** `/api/v1/posts/{id}` — Delete a post

## Users

- **GET** `/api/v1/users/` — List users
- **GET** `/api/v1/users/{id}` — Get user profile

> For full interactive documentation, visit [http://localhost:8000/docs](http://localhost:8000/docs) (Swagger UI).