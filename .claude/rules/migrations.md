---
paths:
  - "src/main/resources/db/migration/**"
---

# Flyway migrations

- Name files `V<n>__<description>.sql` with a double underscore, e.g. `V2__create_click_events.sql`.
- Forward-only. Never edit a migration that has already been applied anywhere; write a new one.
- Breaking changes (renames, type changes, dropping columns) use expand/contract across several migrations, never a single destructive step.
- Postgres types: `TIMESTAMPTZ` for times (maps to `Instant`), `TEXT` for URLs, `BIGINT GENERATED ALWAYS AS IDENTITY` for primary keys.
- Index the columns the redirect path looks up by. Use partial indexes (`WHERE deleted_at IS NULL`) when queries filter on soft deletes.
- After adding a migration, the matching entity must still pass `ddl-auto=validate`.
