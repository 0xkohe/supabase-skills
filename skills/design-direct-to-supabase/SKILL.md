---
name: design-direct-to-supabase
description: Design, implement, and review secure Supabase architectures where browser or SPA clients access the Data API directly. Use for Direct-to-Supabase decisions, multi-tenant authorization, RLS boundaries, views, database functions/RPCs, Edge Functions, declarative schemas, generated TypeScript types, privilege hardening, and security tests. Also use when a Supabase implementation has complex policies, unsafe service-role usage, unclear transaction boundaries, or possible cross-tenant data exposure.
---

# Design Direct-to-Supabase

Treat Direct-to-Supabase as an architectural choice, not a default. Keep simple row-level authorization in RLS and move complexity to an explicit boundary before policies become an application layer.

## Workflow

1. Inspect the schema, migrations, generated database types, policies, grants, functions, views, triggers, Edge Functions, and tests that affect the requested workload.
2. State the trust boundaries:
   - browser or SPA client
   - Supabase Data API
   - database roles and RLS
   - privileged database functions
   - Edge Functions and external systems
3. Classify each operation using [references/decision-guide.md](references/decision-guide.md).
4. Verify least privilege independently from RLS:
   - exposed schemas
   - table and column grants
   - function execute grants
   - view ownership and invoker/definer behavior
   - service-role access
5. Prefer the smallest design that preserves clear authorization, atomicity, and testability.
6. Implement changes through declarative schemas when supported. Use explicit versioned migrations for unsupported or data-changing operations. Follow [references/development-workflow.md](references/development-workflow.md).
7. Review and test the result with [references/security-review.md](references/security-review.md).

## Boundary Rules

- Use RLS for simple ownership, tenant membership, and small role checks.
- Do not encode complex workflows, state machines, or many-table authorization graphs directly in policies.
- Use a view for a stable read model or intentional column/data projection.
- Use an RPC for authorized, atomic database work and controlled mutations.
- Use an Edge Function for secrets, external APIs, email, payments, webhooks, or orchestration outside one database transaction.
- Recommend a BFF when most operations require privileged orchestration, authorization cannot be expressed clearly at the database boundary, or the team cannot maintain and test database security confidently.
- Never expose a service-role key to a client.
- Never assume RLS replaces SQL privileges.

## Review Standards

- Treat every owner-privileged view and every `security definer` function as a security boundary.
- Require a fixed safe `search_path` and schema-qualified object names in privileged functions.
- Revoke default function execution where public invocation is not intended, then grant only required roles.
- Check both `using` and `with check` for updates.
- Do not claim RLS enforces immutable columns or valid state transitions unless the implementation proves it.
- Prefer deny-by-default behavior on exposed tables.
- Require negative tests, especially cross-tenant and privilege-escalation cases.
- Flag generated migrations for human review; schema diff is not a complete representation of all PostgreSQL changes.

## Output

For a design or review, report:

1. the recommended boundary for each operation;
2. concrete risks, ordered by severity;
3. required schema, privilege, and code changes;
4. tests that demonstrate isolation and authorization;
5. assumptions or unresolved decisions.

Avoid generic Supabase tutorials. Tie recommendations to the actual workload and identify which guarantees come from RLS, privileges, constraints, RPC code, or Edge Function code.
