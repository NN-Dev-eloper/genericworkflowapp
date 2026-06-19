# SKILL: Self code review

Run BEFORE declaring any slice or function done. Be adversarial. Produce a
written review, then fix what you find.

## Checklist
- [ ] Architecture: respects two-data-worlds? Any raw JSONB SQL outside
      src/data-engine/? Any inline permission check that should go through
      can()/canTransition()?
- [ ] Types: any `any`/`as`/`!` hiding a real problem? Types derived from
      Zod, not hand-duplicated?
- [ ] Security: every input validated at the boundary? Every query
      parameterized? Any user-controlled value reaching SQL or the AI prompt
      unchecked?
- [ ] Access control: enforced server-side, not just hidden in UI? Is the
      403 path tested?
- [ ] Tests: assert behavior not implementation? Edge + failure coverage?
      Any test that would pass even if the code were wrong?
- [ ] Purity: functions claiming pure actually free of I/O?
- [ ] Errors: typed and mapped to correct HTTP codes?
- [ ] Consistency: matches entity-definitions reference + naming conventions?
- [ ] Dead code / leftover console.logs / commented-out blocks?

## Output
Findings by severity: BLOCKER / SHOULD-FIX / NIT. Fix all BLOCKERs and
SHOULD-FIX before reporting done. List NITs for my decision.