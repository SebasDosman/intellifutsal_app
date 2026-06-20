# IntelliFutsal Node.js API

TypeScript REST API for authentication, user profiles, teams, players, training plans, dashboards, and integration with the AI API.

## Stack

- Express
- TypeScript
- TypeORM
- PostgreSQL
- JWT authentication
- Swagger API documentation
- Nodemailer and SendGrid support

## Setup

```bash
npm install
cp .env.template .env
npm run dev
```

The API listens on `APP_PORT` and serves routes under `/api/v1`.

## Scripts

```bash
npm run dev
npm run build
npm run start:prod
npm run migration:run
npm run migration:revert
```

## Structure

- `src/application`: DTOs, mappers, and service contracts.
- `src/core`: configuration and shared utilities.
- `src/domain`: domain interfaces and exceptions.
- `src/infrastructure`: TypeORM models, repositories, and migrations.
- `src/interface`: controllers, routes, middleware, and API docs.

## API Documentation

When the server is running, Swagger documentation is available at:

```text
http://localhost:<APP_PORT>/api-docs
```

## Migrations

The Docker entrypoint runs migrations when `RUN_MIGRATIONS=true`.

For local development:

```bash
npm run migration:run
```
