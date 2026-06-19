# SKILL: Debug a failure

Use when a test fails unexpectedly or behavior is wrong.

## Procedure
1. STATE the exact error and expected vs actual. Quote real output — no
   guessing.
2. Form ONE hypothesis about root cause. Write it down.
3. Gather MINIMAL evidence to confirm/deny (a log, a focused test, reading
   one file). Do NOT change code yet.
4. After confirming the cause, make the SMALLEST fix.
5. Re-run. Green → done. Not green → REVERT the change, return to step 2
   with a new hypothesis.

## Hard limits
- NEVER weaken or delete a test to make it pass.
- NEVER add try/catch to swallow an error you don't understand.
- After 3 failed hypotheses, STOP and summarize what you've ruled out and
  what you suspect. Do not keep flailing.