# Frontend Guide

## Stack

- React 19
- TypeScript
- React Router
- Axios
- Vite

## Structure

- `src/pages/` — Page components (e.g., Home, Login, Register)
- `src/components/` — Reusable UI components
- `src/services/` — API utilities (e.g., `api.ts`)

## API Consumption

Use the `api.ts` service for HTTP requests:

```typescript
import { get } from "../services/api";

const data = await get<MyType>("/posts");
```

## Routing

Routes are defined in `App.tsx` using React Router.

## Environment Variables

Set `VITE_API_BASE_URL` in `frontend/app/.env` to configure the backend API URL.