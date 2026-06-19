# Architecture Decision Log

Format: date — decision — why.

## Core Platform Decisions

- 2026-06-18 — User-defined data stored as JSONB in a single `records` table,
  accessed only via src/data-engine/. Why: schema is defined by users at
  runtime, so it can't be modeled as static ORM tables.
- 2026-06-18 — Authorization centralized in pure can()/canTransition()
  functions. Why: must be reusable from both API middleware and the workflow
  engine, and pure functions are exhaustively testable.
- 2026-06-18 — Soft-delete for records. Why: workflow history must survive
  deletion.

## Entity Platform Decisions (from ENTITY-PLATFORM-PLAN.md)

- 2026-06-19 — Schema Registry is a DB-backed service with in-memory cache,
  invalidated on write. Why: fast reads for form/view generation, persistence
  survives restarts, simple consistency model.
- 2026-06-19 — Field paths stored as arrays of `{ entityId, fieldKey }`
  segments, resolved at read time. Why: paths stable across renames (use IDs
  internally), resolution can validate path validity, cycle detection via
  visited-set.
- 2026-06-19 — Frontend: React + TypeScript + Tailwind, Zod for validation,
  React Query for server state. Why: matches existing stack, Zod schemas
  shared with backend, React Query handles caching/invalidation.
- 2026-06-19 — Repository interface pattern even with Postgres from start.
  Why: testability (mock repos) without "swap later" overhead.
- 2026-06-19 — Full PERN stack from start (Option A). Why: existing decisions
  already commit to Postgres+JSONB, "swap later" pattern often creates more
  work than it saves.

## Workflow Platform Decisions (from WORKFLOW-PLATFORM-PLAN.md)

- 2026-06-19 — Hybrid execution engine (Option C): build trigger/condition/
  action layer, delegate queue/retry/scheduling to BullMQ. Why: we own the
  differentiating parts (schema coupling), delegate commodity parts (queue,
  retry), single deployment (no Temporal server), full UX control.
- 2026-06-19 — Event emitter pattern for triggers, in-process for v1. Why:
  simple to implement, sufficient for v1. Outbox pattern deferred to v2 if
  reliability requires it.
- 2026-06-19 — Two-layer loop prevention: cycle detection (track invocation
  chain) + depth limit (default 10). Why: belt and suspenders — cycle
  detection catches obvious loops, depth limit catches unexpected chains.
- 2026-06-19 — Workflow scope: hybrid model (Option c) — primary entity for
  trigger context, actions can target any entity. Why: matches user mental
  model ("when Invoice created, create Payment").
- 2026-06-19 — Condition nesting: one level (Option b) for v1. Why: covers
  95% of use cases, much simpler UI. Add unlimited nesting later if needed.
- 2026-06-19 — Action ordering: sequential with continue-on-error flag per
  action. Why: DAG execution is major complexity jump, sequential covers v1.

## Views & Forms Decisions (from VIEWS&FORMS-PLATFORM-PLAN.md)

- 2026-06-19 — Unified DataSource interface for rendering engine. Why: same
  form/view components render entity records, workflow runs, workflow inputs.
  Adding new data types is just implementing the interface.
- 2026-06-19 — Form/view definitions stored as platform tables (Option A).
  Why: follows two-data-worlds rule — these are PLATFORM data (known schema),
  not user-defined data.
- 2026-06-19 — Reference picker is the universal field-selection mechanic
  across forms, views, and workflows. Why: consistent UX, shared component,
  drill-through support everywhere.
- 2026-06-19 — Form customization: light customization (Option b) — schema
  provides defaults, form config can override visibility, read-only, grouping.
  Why: covers 80% of needs without building a designer.
- 2026-06-19 — View sharing: shared only (Option a) for v1. Why: simpler,
  per-user views add auth complexity. Add personal views later.
- 2026-06-19 — Relation field UX: type-ahead picker (Option c) for v1, modal
  picker as enhancement. Why: fast for most cases, modal for large datasets.

## Access Control Decisions (from ACCESSCONTROL-PLATFORM-PLAN.md)

- 2026-06-19 — Auth scope: platform users only for v1 (Option a). Why:
  simplest starting point, record-level sharing deferred.
- 2026-06-19 — Role model: fixed roles for v1 (Option a) — admin, manager,
  member, viewer. Why: covers common cases, custom roles add complexity.
- 2026-06-19 — Permission granularity: entity-level for v1 (Option b). Why:
  field-level adds significant complexity, can add later.
- 2026-06-19 — Transition rules: user-configurable per workflow (Option b).
  Why: different workflows need different transition policies.
- 2026-06-19 — Session strategy: JWT access (15min) + refresh token (7d)
  (Option b). Why: stateless verification, rotation for security.

## Pending Decisions (Awaiting User Input)

### Entity Platform
- Q1: Relationship to existing workflow-app (replacement/foundation/separate)?
- Q2: Reference picker drill-through depth (unlimited/configurable/fixed)?
- Q3: Relation cardinality (one-to-many/many-to-many/both)?
- Q4: Display field constraints (any type/simple types/text only)?
- Q5: Field configuration beyond "required" (minimal/expanded)?

### Workflow Platform
- Q4: Scheduled trigger precision (minutes/cron/presets)?
- Q5: Webhook reliability (fire-forget/retry/guaranteed)?
- Q6: Run history retention (forever/configurable/rolling)?
- Redis infrastructure acceptable?
- Outbox pattern deferred to v2?

### Views & Forms
- Q3: Manual workflow input definition (implicit/explicit/hybrid)?
- Q4: Detail view vs edit form (same/separate/hybrid)?
- Filter complexity: AND-only for v1?

---

**Last updated:** 2026-06-19