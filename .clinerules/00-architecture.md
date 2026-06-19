# Architecture (read before every task)

Metadata-driven workflow platform. PERN stack, TypeScript strict everywhere.

## The two-data-worlds rule (CRITICAL)
1. PLATFORM tables (users, roles, permissions, transition_rules,
   entity_definitions, page_definitions, workflow_definitions) are STATIC
   and KNOWN. Use the ORM with full type safety here.
2. USER-DEFINED data lives as JSONB in the generic `records` table.
   Access it ONLY through `src/data-engine/`. NEVER write raw JSONB SQL
   anywhere else.

## Vertical slice structure
Every feature is ONE folder: schema (Zod), service (logic), route (Express),
types, tests. Do not spread a feature across the codebase.

## Access control is injected, never inlined
All authorization goes through the pure `can()` and `canTransition()`
functions in `src/access/policy.ts`. Services CALL these. Never write inline
checks like `if (user.role === 'admin')`.

## Reference pattern
The `entity-definitions` slice is the canonical template. Mirror it exactly
when building any new slice.

## Hard rules
- TypeScript strict. No `any`, no `as`, no `!` to hide problems.
- All input validated with Zod at the boundary.
- All DB queries parameterized. Never string-interpolate values into SQL.
- Pure functions take all inputs as arguments — no I/O inside them.