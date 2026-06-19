# SKILL: TDD a single function

Use when implementing ONE function. Do not batch.

## Procedure (do not skip)
1. RESTATE signature, inputs, outputs, and PURE vs I/O. If pure, no
   DB/network inside it.
2. ENUMERATE test cases BEFORE any implementation:
   - happy path(s)
   - boundary/edge (empty, null, max, min)
   - failure cases (invalid input → expected error)
   - for query/SQL functions: an injection-attempt case proving
     parameterization
3. WRITE the tests. Run them — they MUST fail (red), proving they're real.
4. WRITE the minimal implementation to pass. Nothing extra.
5. RUN tests. All green. Show output.
6. REFACTOR only if needed, keeping green.
7. STOP. Report. Do not move to the next function.

## Rules
- If a function can't be pure, explain why before writing I/O code.
- Never weaken a test to make code pass. If a test is wrong, flag it.
- No implementation may exist that isn't covered by a test.