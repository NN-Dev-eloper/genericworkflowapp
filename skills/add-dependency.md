# SKILL: Adding a dependency or expanding scope

## Before installing ANY package
1. State what it's for and why existing deps / stdlib can't do it. Prefer a
   small function over a new dependency.
2. Check against the allowed stack. If not core/widely-used, STOP and ask.
3. Never add a dependency inside data-engine or access layer without
   explicit approval.

## Scope guard
If a task is growing beyond plan, STOP and tell me. Don't silently expand
scope. Propose splitting it. One slice, one task.