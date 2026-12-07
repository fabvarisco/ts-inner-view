# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Structure

Two independent sub-projects sharing a git repo:

- `inner-view-client/` — Angular 20 + Ionic 8 mobile app (Capacitor for native builds)
- `server-api/` — NestJS 11 REST API backed by PostgreSQL via Prisma

---

## inner-view-client

### Commands

```bash
cd inner-view-client

npm start                                              # dev server (ng serve) with proxy to :3000
npm run build                                          # production build
npm test                                               # Karma/Jasmine unit tests
ng test --include="src/app/home/home.page.spec.ts"    # single test file
npm run lint                                           # ESLint
```

### Architecture

All source lives in `src/app/`. Uses Angular standalone components throughout (no NgModules). Lazy-loaded routes are declared in `app.routes.ts`.

**Routes:**
- `/login` → `LoginPage` — public
- `/register` → `RegisterPage` — public
- `/home` → `HomePage` — searchable list of properties (requires auth)
- `/inner-view-page/:id` → `InnerViewPagePage` — 360° viewer for a selected property (requires auth)
- `/profile` → `ProfilePage` (requires auth)
- `/upload` → `UploadTourPage` — create a property + virtual tour with panorama uploads (requires auth)
- `/embed/:id` → `EmbedPage` — public embeddable viewer

**Auth flow:** `AuthService` stores JWT access and refresh tokens in `localStorage`. The `authInterceptor` (functional interceptor) attaches the access token to all non-public requests, and automatically attempts a token refresh on 401 errors before signout. `authGuard` redirects unauthenticated users to `/login`.

**API proxy:** In dev, `proxy.conf.json` rewrites `/api/*` → `http://localhost:3000/*`, so all `HttpClient` calls use `environment.apiUrl` (`/api`) and the proxy strips the prefix. In production, `environment.prod.ts` points directly to the backend URL.

**Services:**
- `AuthService` — signin, signup, refresh, signout; exposes `isAuthenticated` as a signal/computed
- `InnerViewService` — fetches from `/assets/mock/mockInnerViewList.json` (legacy mock data, not yet replaced)
- `PropertyService`, `VirtualTourService`, `UserService` — real API clients connecting to `server-api`

**`PanoramicViewerComponent`** (`components/panoramic-viewer/`): Renders a 360° panoramic image using Three.js — loads the image as a texture on an inverted `SphereGeometry(500)` with `OrbitControls`. Navigation state is passed via router `extras.state` when navigating from the list to avoid a second fetch; falls back to re-fetching by index on direct load.

**i18n:** ngx-translate with JSON files in `src/assets/i18n/` (`en.json`, `pt.json`). Default lang is `pt`.

---

## server-api

### Commands

```bash
cd server-api

# Local dev via Docker (recommended — runs PostgreSQL + API together)
cp .env.example .env
docker compose up --build -d    # builds image, runs migrations, starts API on :3000
yarn seed                       # seed DB with sample data (run after containers are up)
docker compose logs -f          # follow logs

# Stop / reset
docker compose down             # stop containers
docker compose down -v          # stop + wipe DB volume

# Dev without Docker (requires a local Postgres matching DATABASE_URL in .env)
yarn start:dev                  # watch mode
yarn build                      # compile
yarn test                       # Jest unit tests
yarn test path/to/file.spec.ts  # single test file
yarn lint                       # ESLint + Prettier fix
```

**NixOS (no Docker):** `shell.nix` provisions PostgreSQL 16, Node 22, Yarn, and Prisma engines (official binaries don't exist for NixOS; the shell wires nixpkgs engines via `PRISMA_*_ENGINE_BINARY`). Inside `nix-shell`: `db-start` initializes/starts a local PG cluster in `.postgres/`, then `npx prisma migrate deploy`, `yarn seed`, `yarn start:dev`. `db-stop` / `db-logs` manage the cluster. See `server-api/README.md`.

**Swagger UI:** `http://localhost:3000/api` (auto-generated, available after `docker compose up`).

**Seed credentials:**
- Admin: `admin@relaxinn.com.br` / `admin123`
- Agent: `corretor@relaxinn.com.br` / `corretor123`

### Architecture

**NestJS module layout** (`src/modules/`):
- `auth/` — signup, signin, refresh, /me endpoints; JWT access (1d) + refresh (7d) via `Session` table
- `users/` — CRUD for users (admin only for most operations)
- `properties/` — real estate property listings with search/filter
- `virtual-tours/` — virtual tour lifecycle (DRAFT → PUBLISHED → ARCHIVED), analytics (views/shares)
- `panoramas/` — 360° panorama images belonging to a virtual tour
- `hotspots/` — interactive hotspots within a panorama

**One-controller-per-action pattern:** each HTTP operation has its own controller file (e.g., `create-property.controller.ts`, `list-properties.controller.ts`). Services follow the same split.

**Auth:** `JwtAccessGuard` protects most endpoints; `JwtRefreshGuard` protects `/auth/refresh`. `@CurrentUser()` decorator extracts the JWT payload. `AdminGuard` restricts admin-only routes. DTOs use Zod via `ZodValidationPipe`.

**Prisma:** schema at `prisma/schema.prisma`; client generated to `generated/prisma/`. Run `docker compose up` to apply migrations automatically, or `npx prisma migrate dev` locally.

**Key domain relationships:**
- `Agency` → `User[]` (agents) + `Property[]`
- `Property` → `Address` (1:1) + `VirtualTour` (1:1)
- `VirtualTour` → `Panorama[]` + `View[]` + `Share[]`
- `Panorama` → `Hotspot[]` (origin/target for navigation) + `Measurement[]`
- `Panorama.imageData` stores base64-encoded JPEG directly in the DB (not file paths)
- Analytics uses anonymous `Visitor` sessions tracked by `sessionId`
