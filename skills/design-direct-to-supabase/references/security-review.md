# Security Review

## Contents

- Inventory
- RLS
- Privileges
- Views
- Functions and RPCs
- Edge Functions
- Integrity and concurrency
- Required tests

## Inventory

- List every schema exposed through the Data API.
- List tables, views, and functions reachable by `anon` and `authenticated`.
- Identify all RLS-bypassing roles, keys, functions, and views.
- Trace each user operation from client call to final data and side effects.

## RLS

- Enable RLS on every exposed table unless a documented exception exists.
- Use explicit target roles on policies.
- Check unauthenticated behavior; `auth.uid()` can be null.
- Review `select`, `insert`, `update`, and `delete` separately.
- For updates, review old-row eligibility in `using` and new-row validity in `with check`.
- Verify tenant IDs, ownership IDs, role fields, and foreign keys cannot be reassigned to escalate access.
- Ensure policy lookup columns are indexed.

## Privileges

- Verify schema `usage`.
- Verify table privileges independently of policies.
- Prefer no client write privilege when all writes must go through RPCs.
- Review sequence privileges for generated identifiers where relevant.
- Review column privileges when used.
- Confirm default privileges do not reopen access later.

## Views

- Record whether each view uses invoker or owner privilege.
- Verify the owner and grants.
- Check that no private column is projected.
- Check joins and filters for cross-tenant leakage or row multiplication.
- Confirm underlying tables are not accidentally callable directly.

## Functions and RPCs

- Record invoker versus definer behavior.
- For definer functions, require a controlled `search_path` and qualified object names.
- Check caller identity and authorization within the function.
- Validate function execute grants, including defaults.
- Check overloads and exposed signatures.
- Validate atomicity, locking, duplicate calls, and error behavior.
- Return minimal data.

## Edge Functions

- Confirm protected routes authenticate and authorize.
- Confirm service-role keys stay server-side.
- Check CORS as browser policy, not authorization.
- Validate request bodies and resource IDs.
- Check idempotency, retries, timeouts, webhook signatures, and secret handling.
- Ensure logs do not contain tokens, secrets, or unnecessary personal data.

## Integrity and Concurrency

- Use constraints for invariants that must always hold.
- Do not rely only on UI validation.
- Review races in check-then-write logic.
- Use appropriate uniqueness, locking, or transaction isolation.
- Make state transition rules explicit.

## Required Tests

Test positive and negative cases with realistic JWT claims and separate users:

- another tenant cannot select rows;
- another tenant ID cannot be inserted;
- an update cannot move a row to another tenant;
- anonymous access is denied where intended;
- a normal user cannot call an administrative RPC;
- a view omits private columns and unauthorized rows;
- expired invitations fail;
- immutable ownership and system-managed fields cannot change;
- invalid state transitions fail;
- repeated RPC or webhook delivery does not duplicate effects;
- direct table writes fail when writes are RPC-only.

Prefer pgTAP or another database-level test harness for policies, grants, functions, and constraints. Add application tests for Edge Function authentication, authorization, and external-side-effect behavior.
