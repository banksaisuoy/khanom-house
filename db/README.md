# Runtime database files

SQLite database files are runtime data and must not be committed. Keep production data in the configured PostgreSQL database and use Prisma migrations/seed scripts for schema and demo data. Existing local database files may remain in a developer workspace but are intentionally ignored by git.
