# SKILL: End-to-end test a slice

Use when a slice's functions are individually tested and you need to prove
the full request → DB → response path, INCLUDING access control.

## Procedure
1. Run against the TEST database only. Reset state in beforeEach so tests
   are independent and order-free.
2. Full HTTP lifecycle per route:
   - authenticated happy path → correct status + body shape
   - unauthenticated → 401
   - authenticated-but-unauthorized → 403 (MANDATORY for every protected
     route; prove the access layer blocks)
   - invalid input → 422 with validation errors
   - not-found → 404
3. Workflow routes: test an allowed transition, a forbidden one (must 403
   via canTransition), and one blocked by a failing condition.
4. Records routes: prove row-level filtering (user A can't read user B's
   restricted rows) and field masking (hidden fields absent from response).
5. Assert side effects in the DB (state changed, action fired), not just
   the response body.
6. Run full suite. Report pass/fail with output. Slice isn't done while any
   E2E test fails.