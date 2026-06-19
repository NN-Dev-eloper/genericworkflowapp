# SKILL: Database migration

Use for ANY change to platform table structure. Never alter schema ad hoc.

## Procedure
1. State what changes and why. Confirm it affects only PLATFORM tables —
   user data in `records` is JSONB and must NOT be migrated this way.
2. Write the migration as a versioned, reversible file (up AND down).
3. Show me the SQL before running. Wait for approval on any operation that
   drops/renames a column or table, or alters a constraint.
4. Run against the TEST database first. Prove existing E2E tests still pass.
5. Only then apply to dev. Never touch prod without explicit instruction.

## Hard rules
- Additive (new nullable column) = low-risk. Destructive (drop, rename,
  NOT NULL on existing data) = REQUIRES my sign-off.
- Every migration paired with a test proving data survives it.