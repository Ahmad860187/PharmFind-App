# PharmFind

PharmFind is a pharmacy ordering web app for Lebanon. Patients search for a medicine across nearby pharmacies and order it for delivery or pickup, pharmacists manage their stock and approve orders (including prescription items), and drivers pick up and deliver them.

Team project by students at the American University of Beirut, started in fall 2025. This repository is my fork of [han33-dotcom/PharmFind](https://github.com/han33-dotcom/PharmFind) and tracks the team's `main` branch.

## What it does

There are three roles, each with its own protected set of pages:

- **Patient**: search medicines, compare prices and stock across pharmacies, add items from one or more pharmacies to a cart, check out with a saved address, upload a prescription when an item needs one, track the order, keep favorites and reorder past purchases.
- **Pharmacist**: register a pharmacy, manage its inventory (price, quantity, stock status), work through an incoming orders queue, review attached prescriptions and move orders through fulfillment.
- **Driver**: see confirmed delivery orders that have no driver yet, accept one active delivery at a time, and mark it picked up, in transit and delivered.

Accounts support email verification, password reset and profile updates. In local development, verification and reset emails are printed to the console instead of being sent.

## How it works

```mermaid
flowchart LR
    UI["React + TypeScript SPA<br/>(contexts + service layer)"]
    subgraph Services["Express services (one process each)"]
        A["auth :4000"]
        M["medicines :4001"]
        P["pharmacies :4002"]
        O["orders :4003"]
        AD["addresses :4004"]
        F["favorites :4005"]
        RX["prescriptions :4006"]
    end
    DB[("PostgreSQL<br/>or local JSON files")]
    UI -- "JWT in Authorization header" --> Services
    Services --> DB
```

- **Frontend** (`src/`): React 18, Vite and TypeScript with shadcn/ui components. State for the cart, orders, favorites, addresses and the current role lives in React contexts (`src/contexts`). All network calls go through `src/services`, and `src/services/api/config.ts` routes each endpoint prefix (`/auth`, `/orders`, `/prescriptions`, ...) to the right service URL. Routes are grouped by role behind an `AuthGate` (`src/app/routes`).
- **Backend** (`server/`): seven small Express services in `server/services`, started together by `server/bin/microservices.js` or one at a time with `npm run start:<name>`. They share helpers in `server/lib` for JWT auth, CORS and security headers, per-IP rate limiting on login, registration and password reset, and environment validation that refuses to start in production without `JWT_SECRET`, `DATABASE_URL` and allowed origins.
- **Data**: `server/lib/database.js` picks the storage adapter at startup. With `DATABASE_URL` set it uses PostgreSQL (`server/database/postgres.js`, schema in `server/database/schema.sql`, 12 tables, with order creation wrapped in a transaction). Without it, it falls back to JSON files in `server/data/`, seeded with sample Beirut pharmacies, which keeps local setup and tests free of external dependencies. The services share one database rather than owning separate ones.
- **Order flow**: checkout creates an order with its items and a status history entry. The pharmacist who owns the pharmacy reviews it (and the prescription, if any) and updates its status. Once it is confirmed, delivery orders show up for drivers, and the orders service tracks assignment, pickup and delivery timestamps. Role checks happen server side on every pharmacist and driver endpoint.

## Testing and CI

- Frontend smoke tests with Vitest and Testing Library (`src/test`, `src/lib/formatters.test.ts`).
- Backend integration tests with `node --test` (`server/tests/integration.test.mjs`) that start all seven services against the JSON store and run three cross-service flows: account recovery and settings, pharmacist inventory lifecycle, and a prescription order going from patient to pharmacist to driver.
- Playwright end-to-end tests (`tests/e2e`) that drive the browser through checkout, pharmacist order acceptance, a full driver delivery and inventory edits.
- GitHub Actions (`.github/workflows/ci.yml`) runs lint, build, all three test layers on every push and pull request.

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), TanStack Query, React Router, Node.js, Express, PostgreSQL (`pg`), bcrypt, JSON Web Tokens, Nodemailer, Vitest, Playwright, Docker Compose, Kubernetes manifests, GitHub Actions.

## Running it locally

Requires Node.js 20 or newer.

```bash
# install frontend and backend dependencies
npm install
npm --prefix server install

# backend config (JSON storage and console emails by default)
cp server/.env.example server/.env      # Windows: copy server\.env.example server\.env

# terminal 1: start all seven services on ports 4000-4006
npm --prefix server start

# terminal 2: start the frontend on http://localhost:8082
npm run dev
```

Set `JWT_SECRET` in `server/.env` to any long random string. To use PostgreSQL instead of JSON files, set `DATABASE_URL` in the same file and run `npm --prefix server run setup-db` once to create the tables and seed data. The frontend needs no config for local work; `.env.example` lists the `VITE_*_API_URL` variables if the services run somewhere else.

Checks:

```bash
npm run lint
npm run build
npm test              # Vitest smoke tests + backend integration tests
npm run test:e2e      # Playwright (run `npx playwright install chromium` first)
```

With Docker, the full stack (PostgreSQL, the seven services and an nginx-served frontend on http://localhost:5173) starts with:

```bash
JWT_SECRET=some-long-random-value docker compose up --build
```

Kubernetes manifests for each service are in `infra/k8s`, with secrets expected in a `pharmfind-secrets` object (see `k8s-secrets.example.yaml`).

## Project structure

```
src/
  app/            router, role-based AuthGate, providers
  pages/          patient pages, plus pharmacist/ and driver/
  contexts/       cart, orders, favorites, addresses, role
  services/       typed API clients, one per backend service
server/
  services/       auth, medicines, pharmacies, orders, addresses, favorites, prescriptions
  lib/            JWT auth, env validation, rate limiting, HTTP headers
  database/       PostgreSQL adapter, schema.sql, seed.sql, setup script
  database.js     JSON file adapter used for local dev and tests
  tests/          backend integration tests
tests/e2e/        Playwright browser flows
infra/            nginx config and Kubernetes manifests
docs/             architecture, setup, schema and testing notes
```

More detail is in [docs/](./docs/README.md), including the [architecture notes](./docs/ARCHITECTURE.md) and [database schema](./docs/backend/DATABASE_SCHEMA.md).

## Team and my role

Built by a team of AUB students:

- [han33-dotcom](https://github.com/han33-dotcom): led the v1.0 MVP. Moved the services into `server/services`, implemented role-based auth and the pharmacist and driver order flows on the backend, added account recovery and management APIs, the integration tests, Playwright suite and CI, and reorganized the repo and docs.
- [TheodoreALSammour](https://github.com/TheodoreALSammour): split the original single Express server into separate services and set up Docker, Docker Compose, Kubernetes manifests and a Jenkins pipeline (Jenkins was later removed from the repo).
- [koumaira](https://github.com/koumaira): replaced the placeholder pharmacy and inventory data with real Beirut pharmacies.
- Much of the initial frontend UI was generated with Lovable, then wired to the real backend by the team.

My part ([Ahmad860187](https://github.com/Ahmad860187)):

- Built the first backend: an Express API with bcrypt password hashing, JWT auth and email verification through Nodemailer, which the services were later split out of.
- Designed the data layer that is still in use: the PostgreSQL schema (`server/database/schema.sql`) and seed data, the PostgreSQL adapter (`server/database/postgres.js`), the JSON file fallback (`server/database.js`) and the `setup-db` script. About 1,000 lines of these files are still mine according to `git blame`.
- On the frontend, wrote the auth service (`src/services/auth.service.ts`), the email verification page and the API client changes that connected the UI to the backend.
- Later connected the driver's available orders and active delivery pages to the backend.
