# Agent Skills — when to invoke each

This project is built by an AI agent under human supervision. The files in
`.clinerules/` are ALWAYS loaded. The skills below are invoked EXPLICITLY by
saying e.g. "run the tdd skill on `can()`".

## The daily ritual (per slice)
1. `session-handoff`  — start of every session. Reads state, confirms plan.
2. `plan-slice`       — start of a new slice. Produces a plan, NO code.
   → human approves the plan.
3. `tdd`              — once per function, in build order. Stops after each.
4. `e2e-test`         — when the slice's functions all pass individually.
5. `code-review`      — before declaring the slice done.
6. `sync-docs`        — after the slice, to keep docs/rules current.
7. `session-handoff`  — end of session. Writes state for next time.

## Invoked as-needed (not every session)
- `debug`            — whenever a test fails unexpectedly or behavior is wrong.
- `db-migration`     — for ANY change to platform table structure.
- `add-dependency`   — before installing any package or expanding scope.
- `progress-report`  — generates timestamped HTML progress report in `reports/` folder.

## Golden rules that override everything
- One slice per task. One function per TDD loop. Stop and report after each.
- Never weaken a test to make code pass.
- After 3 failed debug attempts, STOP and ask the human.
- Touching `src/data-engine/` or `src/access/policy.ts` requires confirmation.
- Destructive DB operations require human sign-off.