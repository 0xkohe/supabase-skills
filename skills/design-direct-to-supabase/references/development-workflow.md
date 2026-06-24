# Development Workflow

## Contents

- Local environment
- Declarative schemas
- Migration review
- Generated types
- CI gates
- Suggested layout
- Official references

## Local Environment

Use a disposable local Supabase stack. Keep deterministic seed data with multiple tenants, roles, and denial cases. A database reset must reproduce the schema and test fixtures.

## Declarative Schemas

Keep the desired database state under `supabase/schemas`. Order files by dependency and configure `db.migrations.schema_paths` when directory structure makes ordering ambiguous.

Suggested responsibility order:

1. setup and extensions;
2. types;
3. tables and constraints;
4. functions and RPCs;
5. policies;
6. views;
7. triggers;
8. indexes;
9. storage policies.

This is a dependency strategy, not a mandatory naming convention. Split files enough to make ownership and review clear without creating needless fragmentation.

## Migration Review

Generate a migration from the declared state, then review it before applying.

Do not expect schema diff to capture every change. Use explicit versioned migrations where required, including:

- data changes;
- view ownership and grants;
- view security mode edge cases;
- column and schema privileges;
- some policy alterations;
- other PostgreSQL objects not tracked reliably by the diff tool.

Treat destructive down or replacement operations as high risk. Never rewrite migrations already applied to production; roll forward with a new migration.

## Generated Types

Generate TypeScript database types from the local schema and use the same contract in clients and Edge Functions.

```bash
supabase gen types typescript --local > app/database.types.ts
supabase gen types typescript --local > supabase/functions/_shared/database.types.ts
```

Generated types improve compiler feedback but do not prove authorization, runtime validity, or migration safety.

## CI Gates

At minimum:

- reset the local database from migrations and seed data;
- run database and RLS tests;
- regenerate TypeScript types and fail on a diff;
- run frontend and Edge Function type checks;
- inspect generated migration drift where the workflow supports it.

Example type drift check:

```bash
supabase gen types typescript --local > app/database.types.ts
git diff --exit-code app/database.types.ts
```

## Suggested Layout

```text
supabase/
├── config.toml
├── schemas/
│   ├── 00_setup/
│   ├── 01_types/
│   ├── 02_tables/
│   ├── 03_functions/
│   ├── 04_policies/
│   ├── 05_views/
│   ├── 06_triggers/
│   ├── 07_indexes/
│   └── 08_storage_policies/
├── migrations/
├── seed.sql
└── tests/
```

## Official References

- [Local development](https://supabase.com/docs/guides/local-development)
- [Declarative database schemas](https://supabase.com/docs/guides/local-development/declarative-database-schemas)
- [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Database functions](https://supabase.com/docs/guides/database/functions)
- [Database testing](https://supabase.com/docs/guides/database/testing)
- [Generating TypeScript types](https://supabase.com/docs/guides/api/rest/generating-types)
