# IntelliFutsal Frontend

React and Vite application for the IntelliFutsal web experience.

## Stack

- React 19
- TypeScript
- Vite
- Tailwind CSS
- React Router
- React Query
- React Hook Form and Zod
- Recharts

## Setup

```bash
npm install
cp .env.template .env
npm run dev
```

The frontend reads the API base URL from `VITE_API_URL`. In Docker, the default deployment routes API requests through `/api/v1`.

## Scripts

```bash
npm run dev
npm run typecheck
npm run build
npm run lint
npm run preview
```

## Structure

- `src/app`: application shell, providers, contexts, and router.
- `src/features`: feature modules for auth, dashboards, teams, players, training, AI, and profile workflows.
- `src/shared`: reusable hooks, layouts, API utilities, types, and UI components.
- `public`: static assets copied as-is by Vite.

## Import Aliases

The Vite config defines:

- `@app`
- `@features`
- `@shared`
- `@assets`

Use aliases for cross-folder imports to keep feature code readable.
