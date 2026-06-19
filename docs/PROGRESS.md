# Build Progress

**Last updated:** 2026-06-19

## Current Status

**Phase:** Planning complete, awaiting approval and clarifying decisions before implementation begins.

**Current slice:** None started — all plans in DRAFT status awaiting approval.

---

## Plan Status Summary

| Plan | Status | Slices | Dependencies |
|------|--------|--------|--------------|
| Access Control | DRAFT | 10 slices (AC0-AC9) | None |
| Entity Platform | DRAFT | 11 slices (0-10) | None |
| Workflows | DRAFT | 11 slices (W0-W10) | Entity Platform (Slices 0-4) |
| Views & Forms | DRAFT | 11 slices (VF0-VF10) | Entity Platform (Slices 0-6), Workflows (W1, W5, W7) |

---

## Completed

- (none yet)

## In Progress

- (none yet)

---

## Build Phases (Recommended Order)

### Phase 1: Foundation & Auth

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 1 | **0.5** | Test harness (Vitest + test Postgres + beforeEach reset) | Low | None |
| 2 | **AC0** | Auth infrastructure (users table, JWT, bcrypt, sessions) | Low | None |
| 3 | **AC1** | Roles & permissions (fixed roles: admin/manager/member/viewer) | Low | AC0 |

**Phase 1 delivers:** Users can register, log in, and have roles assigned.

---

### Phase 2: Access Control (Reference Pattern)

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 4 | **AC2** | Policy functions (pure `can()` / `canTransition()`) | **High** | AC1 |
| 5 | **AC3** | Access middleware (route protection, permission injection) | Medium | AC2, Entity Slice 1 |

**Phase 2 delivers:** Authorization foundation. The `can()` function is the security cornerstone — every protected endpoint calls it.

**Why AC2 is high risk:** If `can()` has bugs, security is compromised across the entire platform. Must be exhaustively tested.

---

### Phase 3: Entity Platform Core

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 6 | **0** | Project scaffolding (monorepo, TypeScript strict, ESLint, Prettier) | Low | None |
| 7 | **1** | Entity definition CRUD (establishes reference pattern) | Low | AC3 |
| 8 | **2** | Field definition CRUD (discriminated union field types) | Medium | Slice 1 |
| 9 | **3** | Schema registry service (caching, path resolution) | Medium | Slice 2 |
| 10 | **4** | Record CRUD (dynamic validation against schema) | **High** | Slice 3 |

**Phase 3 delivers:** Users can define entities with fields, and create/read/update/delete records.

**Why Slice 4 is high risk:** Dynamic validation against user-defined schemas with JSONB storage. Must handle all field types, required constraints, and relation references correctly.

**Reference pattern:** Slice 1 (entity-definitions) is the canonical template for all future slices. Mirror it exactly.

---

### Phase 4: Frontend Foundation

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 11 | **5** | Frontend shell & entity management UI | Low | Slice 1-2 APIs |
| 12 | **6** | Reference picker component (entity → field → drill-through) | **High** | Slice 3, Slice 5 |

**Phase 4 delivers:** Visual entity/field management and the reference picker — the universal field-selection mechanic reused by forms, views, and workflows.

**Why Slice 6 is high risk:** The reference picker is the most complex UX component. It must handle drill-through relations, type-ahead search, and be intuitive for non-technical users. Everything downstream depends on it.

---

### Phase 5: Views & Forms (starts after Slice 6)

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 13 | **VF0** | Field renderer primitives (per-type inputs/displays) | Low | Slice 5 |
| 14 | **VF1** | Entity data source & field resolver | **Medium-High** | Slice 3, VF0 |
| 15 | **VF2** | Auto-generated create/edit forms | Low-Medium | VF1 |
| 16 | **VF3** | Record picker for relation fields | **Medium-High** | VF2, Slice 6 |
| 17 | **VF4** | Table view with configurable columns | Medium | VF3 |
| 18 | **VF5** | Sorting and filtering | Medium | VF4 |
| 19 | **VF6** | Detail view with related records | Low-Medium | VF4 |
| 20 | **VF7** | Form and view definition CRUD | Low | VF2 |

**Phase 5 delivers:** Schema-driven forms and views. Users can create/edit records via generated forms and view them in configurable tables.

**Why VF1 is foundational:** The field path resolver is used by forms, views, AND workflow actions. If it doesn't resolve drill-through paths correctly, nothing works.

**Why VF3 is high-impact:** Relation picking is core to platform usability. Creating an Invoice requires picking a Customer — this must be fast and intuitive.

---

### Phase 6: Workflows (starts after Slice 4)

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 21 | **W0** | Workflow infrastructure (BullMQ + Redis) | Low | Slice 4 |
| 22 | **W1** | Workflow definition CRUD | Low-Medium | W0 |
| 23 | **W2** | Trigger listener (record events → workflow enqueue) | Medium | W1, Slice 4 |
| 24 | **W3** | Condition evaluator (condition trees, reference paths) | Medium | W2, Slice 6 |
| 25 | **W4** | Action executor (record CRUD actions) | Medium | W3 |
| 26 | **W5** | Workflow execution engine (orchestration, retries, loops) | **High** | W4 |
| 27 | **W6** | Workflow builder UI (trigger/condition/action editors) | **High** | W1, Slice 6 |
| 28 | **W7** | Run history UI (step-by-step timeline) | Low-Medium | W5 |
| 29 | **W8** | Scheduled and manual triggers | Medium | W5 |
| 30 | **W9** | Webhook and notification actions | Medium | W5 |
| 31 | **W10** | Workflow.run action + polish | Low | W9 |

**Phase 6 delivers:** User-defined automation pipelines. "When an Invoice is created, send a notification" becomes possible.

**Why W5 is high risk:** The execution engine orchestrates everything — trigger → conditions → actions with retries and loop prevention. Subtle bugs here cause data corruption or infinite loops.

**Why W6 is high risk:** The condition tree and action builder UIs are complex interactions. Users must be able to build conditions like "customer.country = 'US' AND total > 1000" using the reference picker.

---

### Phase 7: Cross-Module Integration

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 32 | **VF8** | Workflow input forms (manual trigger inputs) | Medium | W8, VF2 |
| 33 | **VF9** | Workflow run views (run history via view engine) | Low-Medium | W7, VF4 |
| 34 | **VF10** | Views & Forms polish & integration testing | Low | VF9 |

**Phase 7 delivers:** Unified rendering engine proven — same form/view components render entity records AND workflow data.

---

### Phase 8: Advanced Access Control

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 35 | **AC4** | Workflow permissions (enter/run/edit/activate/view_logs) | **High** | W1, AC3 |
| 36 | **AC5** | Views & forms permissions (view/submit) | Low-Medium | VF2, AC3 |
| 37 | **AC6** | Admin UI for roles & permissions | Medium | AC3 |
| 38 | **AC7** | Per-workflow permission editor | Low-Medium | AC4, W6 |
| 39 | **AC8** | Workflow execution permissions UI | Medium | AC4, W6 |
| 40 | **AC9** | Access control polish & E2E testing | Low | AC8 |

**Phase 8 delivers:** Per-workflow access control — the primary requirement. Users can control who can enter, run, edit, activate, and view logs for each workflow.

**Why AC4 is high risk:** This is the primary focus of the brief. Five independent permission types per workflow with correct inheritance and enforcement.

---

### Phase 9: Entity Platform Completion

| # | Slice | Goal | Risk | Dependencies |
|---|-------|------|------|--------------|
| 41 | **7** | Relation fields (cross-entity references) | Medium | Slice 4, Slice 6 |
| 42 | **8** | Computed fields (read-only derived values) | Medium | Slice 7 |
| 43 | **9** | Entity import/export | Low | Slice 4 |
| 44 | **10** | Entity platform polish & integration testing | Low | Slice 9 |

**Phase 9 delivers:** Complete entity platform with relations, computed fields, and data portability.

---

## Blocking Decisions Required

Before implementation can begin, the following decisions need user input:

### Critical (blocks all work)
| Decision | Question | Recommendation | Status |
|----------|----------|----------------|--------|
| Entity Q1 | Replacement, foundation, or separate project? | (b) Foundation layer | ⚠️ Pending |

### High Priority (blocks specific slices)
| Decision | Question | Recommendation | Status |
|----------|----------|----------------|--------|
| Entity Q3 | Relation cardinality | (a) One-to-many only for v1 | ⚠️ Pending |
| Entity Q4 | Display field constraints | (a) Simple types only | ⚠️ Pending |
| Entity Q5 | Field configuration beyond "required" | (a) Start minimal | ⚠️ Pending |
| Workflow Q4 | Scheduled trigger precision | (b) Cron + presets | ⚠️ Pending |
| Workflow Q5 | Webhook reliability | (b) Retry with backoff | ⚠️ Pending |
| Workflow Q6 | Run history retention | (b) Configurable per workflow | ⚠️ Pending |
| Workflow | Redis infrastructure acceptable? | Yes (required for BullMQ) | ⚠️ Pending |
| Workflow | Outbox pattern deferred to v2? | Yes (in-process for v1) | ⚠️ Pending |
| Views Q3 | Manual workflow input definition | (b) Explicit input schema | ⚠️ Pending |
| Views Q4 | Detail view vs edit form | (c) Hybrid (shared primitives) | ⚠️ Pending |
| Views | Filter complexity for v1 | AND-only | ⚠️ Pending |

### Already Resolved (from DECISIONS.md)
| Decision | Resolution |
|----------|------------|
| Data storage | JSONB in `records` table, accessed only via `src/data-engine/` |
| Authorization | Pure `can()`/`canTransition()` functions in `src/access/policy.ts` |
| Delete strategy | Soft-delete for records |
| Schema registry | DB-backed with in-memory cache |
| Field paths | Arrays of `{ entityId, fieldKey }` segments |
| Frontend stack | React + TypeScript + Tailwind + Zod + React Query |
| Repository pattern | Interface-based with Postgres implementation |
| Full stack | PERN from start |
| Execution engine | Hybrid (BullMQ + custom trigger/condition/action) |
| Trigger events | Event emitter pattern (in-process for v1) |
| Loop prevention | Two-layer (cycle detection + depth limit) |
| Workflow scope | Hybrid (primary entity + cross-entity actions) |
| Condition nesting | One-level (top AND/OR with nested groups) |
| Action ordering | Sequential with continue-on-error flag |
| Data source | Unified DataSource interface |
| Form/view storage | Platform tables (form_definitions, view_definitions) |
| Reference picker | Universal field-selection mechanic |
| Form customization | Light (visibility, read-only, grouping) |
| View sharing | Shared only for v1 |
| Record picker UX | Type-ahead with modal option |
| User identity | Platform users only for v1 |
| Role model | Fixed roles (admin, manager, member, viewer) |
| Permission granularity | Entity-level for v1 |
| Transition rules | User-configurable per workflow |
| Token strategy | JWT access (15min) + refresh token (7d) |

---

## Risk Summary

| Risk Level | Slices | Notes |
|------------|--------|-------|
| **High** | AC2 (Policy functions), AC4 (Workflow permissions), Slice 4 (Record CRUD), Slice 6 (Reference Picker), W5 (Execution Engine), W6 (Workflow Builder UI) | Security foundation, core complexity, critical UX |
| **Medium-High** | VF1 (Field resolver), VF3 (Record picker) | Foundational logic, high-impact UX |
| **Medium** | AC3, AC6, AC8, Slice 2, 3, 7, 8, VF4, VF5, VF8, W2, W3, W4, W8, W9 | Complex UI, integration points, foundational logic |
| **Low** | AC0, AC1, AC5, AC7, AC9, Slice 0, 1, 5, 9, 10, VF0, VF2, VF6, VF7, VF9, VF10, W0, W1, W7, W10 | Standard patterns, polish work |

---

## Dependency Graph

```
Phase 1: Foundation
    AC0 → AC1
         │
Phase 2: Access Control (Reference Pattern)
    AC2 → AC3
         │
Phase 3: Entity Platform Core
    Slice 0 → 1 → 2 → 3 → 4
                       │
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
Phase 4: Frontend   Phase 6:      (AC4-AC9 can
    Slice 5 → 6     Workflows     start after
         │          W0 → W1       Slice 1 + AC3)
         │              │
         ▼              ▼
Phase 5: Views      W2 → W3 → W4 → W5
    VF0 → VF1 → VF2                    │
              │                        ▼
              ▼                   W6, W7, W8, W9, W10
         VF3 → VF4 → VF5
              │         │
              ▼         ▼
           VF6, VF7   Phase 7: Integration
                         VF8, VF9, VF10
```

**Parallel opportunities:**
- Phase 1 (AC0-AC1) and Phase 3 scaffolding (Slice 0) can run in parallel
- Phase 6 (W0-W1) can start once Slice 4 is complete
- Phase 5 (VF0-VF2) can start once Slice 6 is complete
- AC4-AC9 can start once Slice 1 + AC3 are complete (for API security)

**Critical path:** AC0 → AC1 → AC2 → AC3 → Slice 1 → Slice 2 → Slice 3 → Slice 4 → Slice 6 → VF1 → VF3 → W3 → W5

---

## Slice Completion Tracker

| Slice | Status | Started | Completed | Notes |
|-------|--------|---------|-----------|-------|
| 0.5 | Not started | — | — | Test harness |
| AC0 | Not started | — | — | Auth infrastructure |
| AC1 | Not started | — | — | Roles & permissions |
| AC2 | Not started | — | — | Policy functions |
| AC3 | Not started | — | — | Access middleware |
| 0 | Not started | — | — | Project scaffolding |
| 1 | Not started | — | — | Entity definition CRUD |
| 2 | Not started | — | — | Field definition CRUD |
| 3 | Not started | — | — | Schema registry |
| 4 | Not started | — | — | Record CRUD |
| 5 | Not started | — | — | Frontend shell |
| 6 | Not started | — | — | Reference picker |
| VF0-VF10 | Not started | — | — | Views & Forms slices |
| W0-W10 | Not started | — | — | Workflow slices |
| AC4-AC9 | Not started | — | — | Advanced access control |
| 7-10 | Not started | — | — | Entity platform completion |

---

## Known Broken / Half-Done

- (none yet)

---

## Session Log

| Date | Session | Outcome |
|------|---------|---------|
| 2026-06-19 | Planning review | All 4 plans reviewed. Progress doc updated with phases, slices, risks, and dependencies. Awaiting blocking decisions before implementation. |