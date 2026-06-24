# Direct-to-Supabase Decision Guide

## Contents

- Architecture fit
- Operation placement
- RLS complexity budget
- Multi-tenant baseline
- Views
- RPCs
- Edge Functions
- BFF indicators

## Architecture Fit

Direct-to-Supabase fits when most product behavior is:

- straightforward authenticated CRUD;
- ownership- or tenant-scoped access;
- expressible with short, independently testable policies;
- safe to expose through intentionally granted database objects.

It becomes a poor fit when most requests need privileged orchestration, cross-system consistency, opaque business rules, or a policy graph that developers cannot confidently review.

Do not use an arbitrary percentage as a hard rule. Judge the complexity and blast radius of each operation.

## Operation Placement

| Requirement | Primary boundary | Reason |
| --- | --- | --- |
| User reads or edits owned rows | RLS | Native row filtering |
| Tenant member accesses tenant rows | RLS plus membership helper | Simple reusable predicate |
| Read model joins tables and hides columns | View | Stable projection |
| Read model intentionally bypasses base-table RLS | Owner-privileged view | Explicit exception API |
| Multi-table atomic mutation | RPC | One database transaction |
| Controlled mutable columns | RPC and table privileges | Narrow mutation API |
| State transition | RPC or trigger plus constraints | Validate old and new state |
| External API, email, payment, webhook | Edge Function | Database-external side effect |
| Secret or service-role operation | Edge Function | Keep credentials server-side |
| Most endpoints require orchestration | BFF | Centralize application boundary |

## RLS Complexity Budget

Keep a policy in RLS when a reviewer can answer all of these quickly:

- Which role can perform the operation?
- Which row relationship grants access?
- Does the rule apply to old rows, new rows, or both?
- Which indexes support the predicate?
- Can a negative test demonstrate denial?

Move logic out of a policy when it accumulates:

- several unrelated `exists` branches;
- joins across changing authorization models;
- time windows, invitations, blocks, clearances, and hierarchy together;
- workflow state transitions;
- old-versus-new value comparisons;
- duplicated logic across `select`, `insert`, `update`, and `delete`.

Helper functions can improve readability but can also hide cost and privilege behavior. Review volatility, execution privilege, `search_path`, and indexes.

## Multi-Tenant Baseline

- Put an explicit tenant identifier on tenant-owned rows.
- Derive authorization from authenticated identity, not client claims alone.
- Validate that inserted and updated rows remain in an authorized tenant.
- Prevent tenant identifier mutation unless a dedicated privileged operation requires it.
- Index columns used by policy predicates and membership lookups.
- Test with at least two tenants and users with different roles.

Avoid relying on a client-selected “current tenant” without proving that the user belongs to it. If tenant context is stored in JWT claims, account for claim freshness and revocation behavior.

## Views

Use views to expose a deliberate read contract.

For an invoker view, verify that base-table permissions and RLS apply as intended.

For an owner-privileged view:

- treat it as a privileged API;
- expose only required columns;
- include explicit filtering;
- grant access only to intended roles;
- test that base tables remain inaccessible;
- review ownership and grants in versioned migrations where schema diff cannot track them reliably.

Do not describe an owner-privileged view as merely a convenient join. It can cross an RLS boundary.

## RPCs

Use RPCs to make database transactions and mutation contracts explicit.

- Prefer `security invoker` unless elevated privilege is required.
- For `security definer`, set a safe `search_path`, schema-qualify references, minimize the owner’s power, and validate the caller inside the function.
- Revoke broad default execution and grant only intended roles.
- Validate all identifiers supplied by the client.
- Return only required fields.
- Keep external side effects out of a transaction-oriented RPC unless a deliberate asynchronous design exists.

## Edge Functions

Use Edge Functions for work requiring secrets or systems outside PostgreSQL.

- Authenticate every protected request.
- Authorize the specific resource and operation, not only the presence of a JWT.
- Treat service-role clients as RLS-bypassing privileged clients.
- Make retryable side effects idempotent.
- Separate database commit guarantees from external delivery guarantees.
- Use an outbox, queue, or webhook retry design when consistency spans systems.

## BFF Indicators

Recommend a BFF when:

- most operations use service-role access;
- authorization is duplicated across many Edge Functions;
- clients must coordinate several privileged calls;
- API contracts must be independent from the database schema;
- audit, rate limiting, abuse prevention, or orchestration dominates;
- the team cannot reliably review PostgreSQL privileges and RLS.
