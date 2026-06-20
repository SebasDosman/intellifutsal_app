# Database Init Scripts

SQL scripts mounted into the PostgreSQL Docker container at startup.

Files in this folder run only when the database volume is initialized for the first time. Use TypeORM migrations for regular schema changes after the database already exists.
