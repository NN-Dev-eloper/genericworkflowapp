# SKILL: Plan a vertical slice

Use at the START of every new slice. OUTPUT A PLAN ONLY. Write zero code.

## Procedure
1. State the slice's goal in one sentence.
2. List functions grouped as PURE / I/O / INTEGRATION.
3. For each: signature, one-line purpose, dependencies on other slices
   (especially access/policy and data-engine).
4. Define the data contract: the Zod schema(s) this slice introduces.
5. Identify access-control touchpoints: which can()/canTransition() calls
   are needed and where they're injected.
6. State BUILD ORDER strictly: pure first (most tested), then I/O, then
   integration. Justify it.
7. List risks / unknowns / decisions you need from me.
8. Confirm the slice mirrors the entity-definitions reference pattern, or
   explain every deviation.

## Output
A numbered checklist I can approve. After approval, build ONE item at a time
via the tdd skill, stopping after each.