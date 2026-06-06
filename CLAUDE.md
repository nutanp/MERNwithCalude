# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ThreadHive is a Reddit-like forum application with two separate packages:
- `threadhive-backend/` — Express 5 + MongoDB REST API
- `threadhive-frontend/` — React 19 + Vite SPA

## Commands

### Backend (`threadhive-backend/`)
```bash
npm run dev          # Start with nodemon (hot reload)
npm start            # Start with node
npm test             # Run all tests (unit + integration) with vitest
npm run populate     # Seed the database with sample data
npm run format       # Format with prettier
```

Run a single test file:
```bash
npx vitest run tests/unit/services/authService.test.js
```

### Frontend (`threadhive-frontend/`)
```bash
npm run dev          # Start Vite dev server
npm run build        # Production build
npm run lint         # ESLint
npm test             # Run tests in watch mode
npm run test:ui      # Vitest UI
npm run test:coverage
```

Run a single test file:
```bash
npx vitest run tests/unit/components/Header.test.jsx
```

## Backend Architecture

### Request Flow
`main.js` → `db.js` (MongoDB connect) → `server.js` (HTTP) → `src/app.js` (Express) → routes → middleware (`authHandler`) → controllers → services → Mongoose models

### Layer Responsibilities
- **Routes** (`src/routes/`): wire HTTP verbs to controller functions; apply `authHandler` middleware where auth is required
- **Controllers** (`src/controllers/`): parse request params/body, call service functions, send responses
- **Services** (`src/services/`): all business logic and database access via Mongoose
- **Models** (`src/models/`): Mongoose schemas for `User`, `Thread`, `Comment`, `Subreddit`
- **Middleware**: `authHandler.js` verifies JWT and attaches `req.user.userId`; `errorHandler.js` catches errors thrown via `createAppError`

### Error Handling Pattern
Use `createAppError(message, statusCode)` from `src/utils/createAppError.js` to throw structured errors anywhere in the stack. The global `errorHandler` middleware catches them and returns JSON.

### Environment Variables (copy `.env.example` → `.env`)
- `MONGODB_URI` — MongoDB connection string
- `PORT` — defaults to 5000
- `JWT_SECRET` — secret for signing JWTs
- `JWT_EXPIRATION` — token TTL (e.g. `7d`)
- `NODE_ENV`

### Testing (Backend)
Tests use `mongodb-memory-server` — no real MongoDB needed. Tests are intentionally serial (`fileParallelism: false`) with 60s timeouts for in-memory server startup. The global setup in `tests/setup.js` starts/stops the in-memory server and clears collections between runs.

## Frontend Architecture

### State Management (Redux Toolkit)
Six slices in `src/reducers/`, combined in `src/store/store.js`:
- `auth` — JWT token + user info (persisted via localStorage in the slice)
- `threads` — paginated thread list for Home
- `currentThread` — single thread detail view
- `comments` — comments for the current thread
- `subreddits` — subreddit list for Sidebar
- `theme` — dark mode toggle

### API Layer
All HTTP calls go through `src/api/axiosInstance.js` (base URL: `http://localhost:5000/api`). Endpoint paths are centralized in `src/config/apiConfig.js`. Async Redux actions (thunks) live in `src/services/`.

### Routing
React Router v7 in `src/App.jsx`. `/home`, `/thread/:threadId`, `/profile` are protected by `PrivateRoute` (checks `state.auth.token`). Unauthenticated users are redirected to `/login`.

### Dark Mode
Theme state drives a `data-theme="dark"` attribute on `document.documentElement`. CSS variables in `src/index.css` respond to this attribute.

### Testing (Frontend)
Uses `jsdom` environment, MSW (`tests/mocks/`) for API mocking, and `@testing-library/react`. Mock data lives in `tests/mocks/mockData.js`; the MSW service worker is set up in `tests/mocks/server.js` and started in `tests/setup.js`.
