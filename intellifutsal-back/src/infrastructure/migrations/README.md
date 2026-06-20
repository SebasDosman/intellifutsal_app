# Migrations

TypeORM migration files for PostgreSQL schema changes.

Generate migrations from the backend root with:

```bash
npm run migration:generate -- src/infrastructure/migrations/<MigrationName>
```

Run migrations with:

```bash
npm run migration:run
```

Review generated migrations before committing them.
