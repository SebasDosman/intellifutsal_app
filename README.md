# IntelliFutsal App

IntelliFutsal is a full-stack futsal management and analytics platform. It combines a React web application, a Node.js REST API, and a Flask AI API that serves player profile predictions and OpenAI-powered training recommendations.

## Architecture

| Area | Path | Purpose |
| --- | --- | --- |
| Web client | `intellifutsal-front` | React, Vite, TypeScript, Tailwind CSS, routing, dashboards, forms, and user workflows. |
| Core API | `intellifutsal-back` | Express, TypeScript, TypeORM, PostgreSQL, authentication, domain workflows, Swagger docs, and email integration. |
| AI API | `intellifutsal-ai-back` | Flask service for ML model loading, prediction endpoints, and OpenAI-assisted recommendations. |
| Infrastructure | `infra` | Nginx reverse proxy template and TLS support for Docker deployments. |

The root `docker-compose.yml` runs PostgreSQL, the Flask AI API, the Node.js API, the React frontend, Nginx, and Certbot on a shared Docker network.
The bundled PostgreSQL container uses the `DB_DEV_*` variables, matching the backend's default `NODE_ENV=development` behavior.

## Prerequisites

- Docker and Docker Compose for the complete stack.
- Node.js 18+ for `intellifutsal-back`.
- Node.js 20+ for `intellifutsal-front`.
- Python 3.9+ for `intellifutsal-ai-back`.
- PostgreSQL 14+ when running the backend outside Docker.

## Environment Setup

Create a local environment file from the root example:

```bash
cp .env.example .env
```

Then fill in database, JWT, SMTP or SendGrid, OpenAI, model path, and deployment domain values.

Useful templates also exist inside each service:

- `intellifutsal-back/.env.template`
- `intellifutsal-ai-back/.env.template`
- `intellifutsal-front/.env.template`

Keep real `.env` files out of Git.

## Run With Docker

From the repository root:

```bash
docker compose up --build
```

Expected entry points:

- Web app: `http://localhost`
- Node API: proxied through `/api/v1`
- Node API docs: `http://localhost:<APP_PORT>/api-docs` when running the backend directly
- AI API docs: `http://localhost:5000/api-docs` when running the AI API directly

For production-style HTTPS routing, set `DOMAIN` in `.env`. The `cert-init` service creates a temporary certificate so Nginx can start before Certbot issues a real certificate.

## Local Development

Run each service separately when you need faster feedback.

Backend API:

```bash
cd intellifutsal-back
npm install
npm run dev
```

Frontend:

```bash
cd intellifutsal-front
npm install
npm run dev
```

AI API:

```bash
cd intellifutsal-ai-back
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python main.py
```

## Database Migrations

The Node.js backend uses TypeORM migrations.

```bash
cd intellifutsal-back
npm run migration:run
```

The Docker entrypoint can run migrations automatically when `RUN_MIGRATIONS=true`.

## Repository Layout

```text
.
├── infra/
├── intellifutsal-ai-back/
├── intellifutsal-back/
├── intellifutsal-front/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── LICENSE
```

## Quality Checks

Run the checks that apply to the service you changed:

```bash
cd intellifutsal-back && npm run build
cd intellifutsal-front && npm run build
```

The Flask service currently does not define a test runner. At minimum, start it locally after changing model loading, routes, or OpenAI integration.

## License

This project is released under the MIT License. See `LICENSE`.
