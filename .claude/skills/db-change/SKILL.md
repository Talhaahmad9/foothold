---
name: db-change
description: How to change the database safely. Use before editing the Drizzle schema or a migration.
---

1. Edit `src/db/schema.ts`. Every table has `id`, `owner_id`, `created_at` and `.enableRLS()`.
2. Put rules in the database when it can hold them: `notNull`, `unique`, foreign keys, checks.
3. Run `npx drizzle-kit generate --name <short-name>`. Open the SQL and explain each statement to Talha.
4. Never edit a migration that has already run. Write a new one.
5. Warn before anything that drops or rewrites data, and wait for a yes.
6. Run the tests. They apply every migration to an empty in-memory database.
7. Only then, with Talha's yes, run `npx drizzle-kit migrate` on the real one. Never use `drizzle-kit push`.
