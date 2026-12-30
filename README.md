# Ventrix

Multi-tenant ERP covering invoicing, double-entry accounting, inventory and GST. Work in progress.

## Architecture

```mermaid
flowchart TB
  subgraph FE[Frontend: Next.js]
    UI[Pages and components]
    State[Zustand and TanStack Query]
    Client[Axios API client]
    UI --> State --> Client
  end
  subgraph BE[Backend: Express]
    MW[Auth, tenant and rate limit middleware]
    Mod[Business modules]
    ORM[Prisma ORM]
    Queue[Bull email queue]
    MW --> Mod
    Mod --> ORM
    Mod --> Queue
  end
  subgraph Data[Data and services]
    DB[(PostgreSQL)]
    Cache[(Redis)]
    Files[(S3 or MinIO)]
    Mail[SMTP]
  end
  Client -->|REST| MW
  ORM --> DB
  Mod --> Cache
  Mod --> Files
  Queue --> Mail
```

The API is a modular monolith. Each business area has its own folder.

```text
apps/
  api/src/
    modules/         billing, accounting, inventory, gst, purchases...
    infrastructure/  database, cache, queues, email, storage
    shared/          middleware, errors, helpers
  web/               Next.js frontend
```

### How an invoice is confirmed on creation
1. Calculate discounts, CGST, SGST and IGST.
2. Save the invoice and its items.
3. Post the accounting journal entry.
4. Record the stock movement.

Steps 2 to 4 share one database transaction, so a failure leaves no partial records.

## Tech
TypeScript, Node.js, Express, Prisma, PostgreSQL, Redis, Bull, Next.js, React, Tailwind CSS, Docker

## Run locally
Requires Node.js 20+ and Docker.

    cp .env.example .env
    npm install
    docker-compose up -d postgres redis minio mailhog
    npm run db:generate
    npm run db:migrate
    npm run db:seed
    npm run dev

Web: http://localhost:3000. API docs: http://localhost:8000/api/docs

## Not finished yet
- E-invoice and e-way bill integration
- Push notifications
- Multi-currency support
