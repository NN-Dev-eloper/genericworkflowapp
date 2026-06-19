# Coding conventions

- Files: kebab-case. Types/components: PascalCase. Functions/vars: camelCase.
- Zod schema is the single source of truth; derive TS types via z.infer.
- Errors: throw typed AppError, never strings. Routes catch and map to HTTP.
- Tests live beside source as *.test.ts. Vitest.
- Never edit more than one slice per task unless explicitly told.
- If a change would touch src/data-engine/ or src/access/policy.ts, STOP and
  confirm with me first — these are load-bearing.