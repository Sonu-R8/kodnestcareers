# KodNestCareers

Production-ready monorepo for a scalable microservices-based career platform.

## Project overview

KodNestCareers is a microservices-based web application with a Next.js frontend and NestJS backend services. The architecture supports independent scaling, clear boundaries between domains, and Docker-based deployment.

## Tech stack

| Layer        | Technology   |
| ------------ | ------------ |
| Frontend     | Next.js (TypeScript), App Router |
| Backend      | NestJS (Node.js microservices)    |
| Database     | PostgreSQL   |
| Cache        | Redis        |
| Queue        | RabbitMQ     |
| Deployment   | Docker       |
| CI/CD        | GitHub Actions |

## Architecture summary

```
kodnestcareers/
├── apps/
│   └── web/                    # Next.js frontend (App Router)
├── services/                   # NestJS microservices
│   ├── api-gateway/
│   ├── auth-service/
│   ├── profile-service/
│   ├── job-service/
│   ├── resume-service/
│   ├── readiness-service/
│   ├── notification-service/
│   └── analytics-service/
├── packages/
│   ├── shared-types/           # Shared TypeScript types
│   └── shared-utils/           # Shared utilities
├── infrastructure/
│   ├── docker/
│   └── terraform/
├── scripts/
├── docs/
└── .github/workflows/          # CI/CD pipelines
```

- **apps/web**: Single frontend application; communicates with the API gateway.
- **services**: Domain-focused microservices; each has its own data model, DTOs, and optional event/queue usage.
- **packages**: Shared code consumed by frontend and services to keep contracts and helpers in sync.

## How to run locally

### Prerequisites

- Node.js 20+
- Docker and Docker Compose (for PostgreSQL, Redis, RabbitMQ)
- npm or pnpm

### Steps (placeholder)

1. **Start infrastructure** (PostgreSQL, Redis, RabbitMQ):
   - Add a `docker-compose.yml` under `infrastructure/docker/` and run:
   - `docker compose -f infrastructure/docker/docker-compose.yml up -d`

2. **Install dependencies** (from repo root):
   - `npm install` in each of `apps/web`, each service under `services/`, and each package under `packages/`.

3. **Configure environment**:
   - Copy `.env.example` to `.env` in each app/service (create these when adding config).
   - Set database, Redis, and RabbitMQ connection strings.

4. **Run the frontend**:
   - `cd apps/web && npm run dev`

5. **Run a backend service** (e.g. API gateway):
   - `cd services/api-gateway && npm run start:dev`

6. **Build shared packages first** (if apps/services depend on them):
   - `cd packages/shared-types && npm run build`
   - `cd packages/shared-utils && npm run build`

Detailed runbooks and environment variable documentation will be added under `docs/` as the project is implemented.
