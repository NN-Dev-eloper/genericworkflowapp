# Workflows Module — Slice Plan

**Status:** DRAFT — awaiting approval  
**Created:** 2026-06-19  
**Author:** Planning session  
**Depends on:** Entity Platform (docs/ENTITY-PLATFORM-PLAN.md)

---

## 1. Understanding Restatement

You're adding a **workflow automation layer** on top of the existing entity platform:

- **Workflows** are user-defined pipelines: **Trigger → Conditions → Actions**
- **Triggers** start workflows: record events (created/updated/deleted), field changes, scheduled (cron), or manual
- **Conditions** gate execution: built using the **existing reference picker** + comparison operators, combinable with AND/OR
- **Actions** do things: CRUD on entity records (with field references to trigger data), notifications, webhooks, run other workflows
- **Execution** must be reliable: queued, ordered, retried on failure, logged, and loop-guarded

**The unique value we own:** deep coupling to our entity schema and the reference picker.  
**The commodity parts:** queuing, retries, scheduling — where "buy" may win.

**Explicitly NOT:** a marketplace of integrations (that's n8n's job), multi-tenant, or having auth/billing initially.

---

## 2. Clarifying Questions

### Q1: Workflow scope and entity binding
**Question:** Is a workflow bound to a single "primary" entity (e.g., "this workflow is about Invoices"), or can it operate across multiple entities freely?

- (a) **Single-entity scoped** — workflow is "attached" to one entity; trigger and conditions reference that entity by default
- (b) **Multi-entity** — workflow can trigger on one entity and act on others freely
- (c) **Hybrid** — primary entity for trigger context, but actions can target any entity

*My recommendation: (c) — the trigger needs a clear context entity, but actions should be flexible. This matches how users think ("when an Invoice is created, create a Payment record").*

### Q2: Condition complexity and nesting
**Question:** How deep can condition groups nest?

- (a) **Flat** — one AND/OR group, no nesting
- (b) **One level** — top-level AND/OR with nested groups (but groups can't contain groups)
- (c) **Unlimited** — arbitrary nesting depth

*My recommendation: (b) for v1 — covers 95% of use cases, much simpler UI. Add unlimited nesting later if users demand it.*

### Q3: Action ordering and branching
**Question:** Are actions strictly sequential, or can they branch/parallelize?

- (a) **Sequential only** — actions run one after another, stop on failure
- (b) **Sequential with continue-on-error** — each action runs regardless of prior failures
- (c) **DAG** — actions can run in parallel, with dependencies

*My recommendation: (a) for v1, with a "continue on error" flag per action. DAG execution is a major complexity jump.*

### Q4: Scheduled trigger precision
**Question:** What granularity for scheduled triggers?

- (a) **Minutes** — "every 15 minutes", "every hour"
- (b) **Cron expressions** — full cron syntax (every Tuesday at 9am, etc.)
- (c) **Simple presets** — hourly, daily, weekly, monthly only

*My recommendation: (b) with a UI that offers both presets AND raw cron. Power users want cron; casual users want presets.*

### Q5: Webhook reliability requirements
**Question:** What's the expectation for webhook delivery?

- (a) **Fire and forget** — best effort, log failures, no retries
- (b) **Retry with backoff** — retry failed webhooks N times
- (c) **Guaranteed delivery** — persist until delivered, manual retry option

*My recommendation: (b) — retry 3 times with exponential backoff. Guaranteed delivery requires a dead-letter queue and more infrastructure.*

### Q6: Run history retention
**Question:** How long should workflow run history be kept?

- (a) **Forever** — all runs stored indefinitely
- (b) **Configurable per workflow** — user sets retention (7 days, 30 days, forever)
- (c) **Rolling window** — last N runs per workflow

*My recommendation: (b) — gives users control, prevents unbounded storage growth.*

### Q7: Loop detection strategy
**Question:** How should we prevent infinite loops (workflow A triggers workflow B which triggers A)?

- (a) **Depth limit** — max N nested workflow invocations per trigger event
- (b) **Cycle detection** — track which workflows have run in this "chain" and block repeats
- (c) **Both** — depth limit as safety net, cycle detection for known loops

*My recommendation: (c) — belt and suspenders. Depth limit (e.g., 10) catches unexpected chains; cycle detection catches obvious loops.*

---

## 3. Build vs. Buy: Execution Engine

This is the critical architectural decision. Let me evaluate the options:

### Option A: Build Custom Engine

**What we build:**
- Event listener hooks into entity CRUD
- Condition evaluator using reference picker paths
- Action executor (record CRUD, webhook, notification)
- Job queue (BullMQ or similar on Redis)
- Scheduler (node-cron or similar)
- Run history persistence

**Pros:**
- Tight coupling to our schema registry — conditions/actions use reference picker natively
- Full control over UX — can show real-time run status, step-by-step debugging
- No external dependencies beyond Redis (for queue)
- Simpler deployment (no separate engine to run)

**Cons:**
- We own all the hard problems: retries, backoff, scheduling reliability, crash recovery
- Estimated 4-6 weeks of additional work vs. embedding an existing engine
- Risk of subtle bugs in execution semantics (ordering, idempotency)

### Option B: Embed/Wrap Existing Engine (Temporal or n8n)

**Temporal:**
- Pros: battle-tested execution, retries, scheduling, observability
- Cons: heavy infrastructure (Temporal server), Go/Centric, mapping our entities to Temporal's model is awkward, UI is separate from ours

**n8n:**
- Pros: great webhook handling, many integrations, visual editor
- Cons: its own entity model (doesn't know about our schema registry), embedding is complex, license considerations (fair-code)

**Pros (general):**
- Don't reinvent retry/queue/scheduling
- Proven reliability

**Cons (general):**
- Integration tax: mapping our reference picker paths to their input model
- Two UIs: their editor vs. ours (or complex embedding)
- Deployment complexity
- Less control over UX

### Option C: Hybrid (Recommended)

**What we build:**
- **Trigger layer** — hooks into our entity CRUD, emits events
- **Condition evaluator** — uses our reference picker natively
- **Action definitions** — our schema-aware action configs

**What we delegate:**
- **Job queue** — BullMQ (Redis-backed, proven, lightweight)
- **Scheduling** — node-cron for simple, or integrate with a cron service
- **Retry logic** — BullMQ's built-in retry with backoff

**What we DON'T use:**
- Full workflow engines (Temporal, n8n) — too much impedance mismatch

```
┌─────────────────────────────────────────────────────────────────┐
│                      Workflow Module                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │   Trigger    │───▶│  Condition   │───▶│     Action       │  │
│  │   Layer      │    │  Evaluator   │    │    Executor      │  │
│  │  (ours)      │    │   (ours)     │    │     (ours)       │  │
│  └──────────────┘    └──────────────┘    └──────────────────┘  │
│         │                    │                     │            │
│         │           uses Reference         uses Schema         │
│         │              Picker               Registry           │
│         ▼                    │                     │            │
│  ┌──────────────┐            │                     ▼            │
│  │ Entity CRUD  │            │              ┌──────────────┐   │
│  │   Events     │            │              │   Record     │   │
│  └──────────────┘            │              │    CRUD      │   │
│                              │              └──────────────┘   │
│                              │                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Execution Infrastructure                     │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────────┐  │  │
│  │  │ BullMQ  │  │ node-   │  │  Run    │  │   Loop    │  │  │
│  │  │ (queue) │  │  cron   │  │ History │  │ Detection │  │  │
│  │  └─────────┘  └─────────┘  └─────────┘  └───────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Why this wins:**
- We own the **differentiating parts**: trigger/condition/action coupling to our schema
- We delegate the **commodity parts**: queue, retry, scheduling
- BullMQ is lightweight (just needs Redis), battle-tested, and has built-in retries/backoff
- Single deployment (no separate Temporal server)
- Full control over UX

**Tradeoff:** We still own some execution logic (action ordering, loop detection), but this is the minimum viable ownership for our use case.

---

## 4. Architectural Decisions

### 4.1 Workflow Data Shape

A workflow is a JSON document stored in the database:

```typescript
const workflowSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(200),
  description: z.string().optional(),
  entityId: z.string().uuid(), // primary entity (trigger context)
  active: z.boolean().default(false),
  
  trigger: triggerSchema,
  conditions: conditionGroupSchema.optional(), // undefined = always run
  actions: z.array(actionSchema).min(1),
  
  settings: z.object({
    continueOnError: z.boolean().default(false),
    maxRetries: z.number().int().min(0).max(10).default(3),
    runHistoryRetentionDays: z.number().int().min(1).optional(), // null = forever
  }),
  
  createdAt: z.date(),
  updatedAt: z.date(),
});
```

### 4.2 Trigger Schema

```typescript
const triggerSchema = z.discriminatedUnion("type", [
  z.object({
    type: z.literal("record.created"),
    entityId: z.string().uuid(),
  }),
  z.object({
    type: z.literal("record.updated"),
    entityId: z.string().uuid(),
  }),
  z.object({
    type: z.literal("record.deleted"),
    entityId: z.string().uuid(),
  }),
  z.object({
    type: z.literal("field.changed"),
    entityId: z.string().uuid(),
    fieldKey: z.string(), // could use reference picker here too
  }),
  z.object({
    type: z.literal("scheduled"),
    cron: z.string(), // cron expression
    timezone: z.string().default("UTC"),
  }),
  z.object({
    type: z.literal("manual"),
    // no config — user clicks "Run now"
  }),
]);
```

### 4.3 Condition Tree (Reuses Reference Picker)

```typescript
// A condition references a field via the reference picker path
const conditionSchema = z.object({
  fieldPath: z.array(z.object({
    entityId: z.string().uuid(),
    fieldKey: z.string(),
  })), // from reference picker
  operator: z.enum([
    "equals", "not_equals",
    "greater_than", "less_than", "greater_equal", "less_equal",
    "contains", "not_contains",
    "is_empty", "is_not_empty",
    "changed", // only valid for field.changed trigger
  ]),
  value: z.unknown(), // type depends on field type
});

const conditionGroupSchema = z.object({
  logic: z.enum(["and", "or"]),
  conditions: z.array(z.union([conditionSchema, z.lazy(() => conditionGroupSchema)])),
});
```

**How it reuses the reference picker:**
- User clicks "Add condition"
- Reference picker opens: select entity → select field (with drill-through)
- Based on selected field type, show appropriate operator dropdown
- Based on operator, show value input (or none for is_empty/changed)

### 4.4 Action Schema

```typescript
const actionSchema = z.discriminatedUnion("type", [
  // Create a record in any entity
  z.object({
    type: z.literal("record.create"),
    entityId: z.string().uuid(),
    fieldValues: z.record(z.string(), actionValueSchema), // fieldKey → value or reference
  }),
  // Update the triggering record or a related one
  z.object({
    type: z.literal("record.update"),
    target: z.union([
      z.literal("trigger"), // the record that triggered this
      z.object({ entityId: z.string().uuid(), recordIdPath: fieldPathSchema }),
    ]),
    fieldValues: z.record(z.string(), actionValueSchema),
  }),
  // Delete a record
  z.object({
    type: z.literal("record.delete"),
    target: z.union([
      z.literal("trigger"),
      z.object({ entityId: z.string().uuid(), recordIdPath: fieldPathSchema }),
    ]),
  }),
  // Send notification
  z.object({
    type: z.literal("notification"),
    channel: z.enum(["in_app"]), // email later
    recipient: z.union([
      z.literal("trigger_owner"), // future: when we have auth
      z.object({ userId: z.string().uuid() }),
    ]),
    title: actionValueSchema,
    message: actionValueSchema,
  }),
  // Call webhook
  z.object({
    type: z.literal("webhook"),
    url: z.string().url(),
    method: z.enum(["POST", "PUT", "PATCH"]).default("POST"),
    headers: z.record(z.string(), z.string()).optional(),
    body: actionValueSchema, // JSON template with references
  }),
  // Run another workflow
  z.object({
    type: z.literal("workflow.run"),
    workflowId: z.string().uuid(),
    inputMapping: z.record(z.string(), actionValueSchema).optional(),
  }),
]);

// Value can be a literal or a reference to trigger data
const actionValueSchema = z.union([
  z.object({ type: z.literal("literal"), value: z.unknown() }),
  z.object({ 
    type: z.literal("reference"), 
    path: fieldPathSchema, // reference picker path into trigger record
  }),
  z.object({
    type: z.literal("template"),
    template: z.string(), // "Hello {{trigger.customer.name}}"
  }),
]);
```

### 4.5 How Triggers Hook into Entity CRUD

**Decision:** Event emitter pattern with a thin integration layer.

```typescript
// In the entity platform's record service:
class RecordService {
  private emitter = new EventEmitter();
  
  async create(entityId: string, data: unknown): Promise<Record> {
    const record = await this.repo.create(entityId, data);
    this.emitter.emit("record.created", { entityId, record });
    return record;
  }
  
  async update(id: string, data: unknown): Promise<Record> {
    const old = await this.repo.findById(id);
    const record = await this.repo.update(id, data);
    this.emitter.emit("record.updated", { entityId: record.entityId, record, oldRecord: old });
    return record;
  }
  
  subscribe(event: string, handler: EventHandler): void {
    this.emitter.on(event, handler);
  }
}

// In the workflow module:
class WorkflowTriggerListener {
  constructor(recordService: RecordService, workflowRepo: WorkflowRepository) {
    recordService.subscribe("record.created", async (event) => {
      const workflows = await workflowRepo.findByTrigger("record.created", event.entityId);
      for (const wf of workflows) {
        await this.enqueueWorkflow(wf, event);
      }
    });
    // ... similar for updated, deleted
  }
}
```

**Tradeoffs:**
- In-process events are simple but don't survive crashes (if server dies mid-event, trigger is lost)
- For production: consider outbox pattern (write event to DB, then process) for reliability
- v1: in-process is fine; v2: add outbox if needed

### 4.6 Run History and Observability

```typescript
const workflowRunSchema = z.object({
  id: z.string().uuid(),
  workflowId: z.string().uuid(),
  status: z.enum(["pending", "running", "completed", "failed", "cancelled"]),
  triggerData: z.unknown(), // the record that triggered this
  startedAt: z.date(),
  completedAt: z.date().optional(),
  
  steps: z.array(z.object({
    actionIndex: z.number(),
    status: z.enum(["pending", "running", "completed", "failed", "skipped"]),
    input: z.unknown(),
    output: z.unknown().optional(),
    error: z.string().optional(),
    startedAt: z.date(),
    completedAt: z.date().optional(),
  })),
  
  error: z.string().optional(), // top-level error (e.g., condition eval failed)
});
```

**Storage:** Separate `workflow_runs` table with JSONB for steps (schema may evolve).

**Observability UI:**
- List view: all runs for a workflow, filterable by status
- Detail view: step-by-step timeline with inputs/outputs
- Manual retry button for failed runs

### 4.7 Loop Prevention

**Two-layer defense:**

1. **Cycle detection:** Track which workflows have been invoked in the current "chain" (passed via context). If a workflow tries to invoke one already in the chain, skip it and log a warning.

2. **Depth limit:** Hard cap on nested invocations (default: 10). If exceeded, fail the run with a clear error.

```typescript
interface WorkflowContext {
  triggerRecord: Record;
  invocationChain: string[]; // workflow IDs that have run in this chain
  depth: number;
}

async function executeWorkflow(workflow: Workflow, context: WorkflowContext) {
  if (context.invocationChain.includes(workflow.id)) {
    log.warn("Cycle detected, skipping", { workflow: workflow.id });
    return;
  }
  if (context.depth > MAX_DEPTH) {
    throw new Error(`Max workflow depth (${MAX_DEPTH}) exceeded`);
  }
  
  const newContext = {
    ...context,
    invocationChain: [...context.invocationChain, workflow.id],
    depth: context.depth + 1,
  };
  // ... execute
}
```

---

## 5. Vertical Slice Plan

Each slice delivers something **runnable and demoable**. Ordered by dependency.

---

### Slice W0: Workflow Infrastructure Setup
**Goal:** BullMQ + Redis running, basic job queue working.

**What becomes usable:**
- Redis connection configured
- BullMQ queue and worker set up
- Test job that logs "hello" and completes
- Run history table created

**Scope:**
- Docker compose: add Redis
- BullMQ setup in `src/workflows/queue/`
- `workflow_runs` table migration
- One passing integration test

**Risk:** Low. Infrastructure work.

---

### Slice W1: Workflow Definition CRUD
**Goal:** Create, read, update, delete workflow definitions via API.

**What becomes usable:**
- `POST /api/workflows` — create workflow (inactive by default)
- `GET /api/workflows` — list workflows
- `GET /api/workflows/:id` — get workflow with full definition
- `PATCH /api/workflows/:id` — update workflow
- `DELETE /api/workflows/:id` — delete workflow
- `POST /api/workflows/:id/activate` — activate
- `POST /api/workflows/:id/deactivate` — deactivate

**Scope:**
- Zod schemas for workflow, trigger, conditions, actions
- `WorkflowRepository` (Postgres)
- `WorkflowService` (validation, CRUD)
- Express routes
- DB migration: `workflows` table

**Risk:** Low-Medium. Schemas are complex but it's standard CRUD.

---

### Slice W2: Trigger Listener (Record Events)
**Goal:** Entity CRUD events trigger workflow evaluation.

**What becomes usable:**
- When a record is created/updated/deleted, matching workflows are identified
- Workflows are enqueued for execution (not yet executed)
- Can see enqueued jobs in BullMQ dashboard

**Scope:**
- Event emitter integration in RecordService
- `WorkflowTriggerListener` that queries for matching workflows
- Job enqueueing with trigger context

**Risk:** Medium. Integration point between entity platform and workflows.

---

### Slice W3: Condition Evaluator
**Goal:** Evaluate condition trees against trigger data.

**What becomes usable:**
- Pure function: `evaluateConditions(conditions, context) → boolean`
- Supports all operators (equals, contains, changed, etc.)
- Resolves reference picker paths against trigger record
- AND/OR group logic

**Scope:**
- `src/workflows/conditions/evaluator.ts` — pure function
- `src/workflows/conditions/path-resolver.ts` — resolves field paths to values
- Comprehensive unit tests (this is critical logic)

**Risk:** Medium. Path resolution + operator semantics need careful testing.

---

### Slice W4: Action Executor (Record CRUD)
**Goal:** Execute record.create, record.update, record.delete actions.

**What becomes usable:**
- Actions can create/update/delete records in any entity
- Field values can be literals or references to trigger data
- Run history updated with step results

**Scope:**
- `src/workflows/actions/record-actions.ts`
- Reference resolution for field values
- Integration with RecordService
- Run history step tracking

**Risk:** Medium. Reference resolution in action values is tricky.

---

### Slice W5: Workflow Execution Engine
**Goal:** End-to-end workflow execution with BullMQ.

**What becomes usable:**
- Triggered workflows actually run
- Conditions evaluated, actions executed in order
- Run history persisted with per-step status
- Retries on failure (BullMQ built-in)
- Loop prevention (cycle detection + depth limit)

**Scope:**
- BullMQ worker that processes workflow jobs
- Orchestration: trigger → conditions → actions
- Loop prevention logic
- Run history updates
- Error handling

**Risk:** High. This is the core execution engine.

**This is the MOST FOUNDATIONAL slice** — without it, nothing works.

---

### Slice W6: Workflow Builder UI
**Goal:** Visual workflow editor using existing components.

**What becomes usable:**
- Workflow list page
- Create/edit workflow form
- Trigger selector (entity + event type)
- Condition builder using reference picker
- Action builder using reference picker
- Activate/deactivate toggle

**Scope:**
- React pages for workflow management
- Trigger form (select entity, event type, field for field.changed)
- Condition tree builder (AND/OR groups, reference picker for fields)
- Action list builder (type selector, entity picker, field value mapping)
- API integration

**Risk:** Medium-High. Condition tree and action builder UIs are complex.

**This is the RISKIEST UX slice** — the condition/action builders must be intuitive.

---

### Slice W7: Run History UI
**Goal:** View workflow execution history.

**What becomes usable:**
- Run list for each workflow (filterable by status)
- Run detail view with step-by-step timeline
- Input/output display for each step
- Error messages for failed steps
- Manual retry button

**Scope:**
- Run list page with filters
- Run detail page with timeline component
- Step expansion showing inputs/outputs
- Retry action

**Risk:** Low-Medium. Standard list/detail patterns.

---

### Slice W8: Scheduled and Manual Triggers
**Goal:** Cron-based and manual workflow triggers.

**What becomes usable:**
- Scheduled workflows run on cron schedule
- "Run now" button for manual triggers
- Manual trigger can optionally provide input data

**Scope:**
- node-cron integration for scheduled triggers
- Scheduler service that manages cron jobs
- Manual trigger API endpoint
- UI for cron configuration (presets + raw expression)

**Risk:** Medium. Cron scheduling reliability needs testing.

---

### Slice W9: Webhook and Notification Actions
**Goal:** External webhook calls and in-app notifications.

**What becomes usable:**
- Webhook action sends HTTP requests with templated payloads
- Notification action creates in-app notifications
- Webhook retries on failure

**Scope:**
- `src/workflows/actions/webhook.ts` — HTTP client with retry
- `src/workflows/actions/notification.ts` — creates notification records
- Template rendering for webhook bodies
- Notification UI (bell icon, notification list)

**Risk:** Medium. Webhook reliability and template rendering.

---

### Slice W10: Workflow.run Action + Polish
**Goal:** Workflows can trigger other workflows; end-to-end polish.

**What becomes usable:**
- "Run workflow" action type works
- Loop prevention visible in run history
- E2E demo: create entities → create workflow → trigger → see run
- Error handling throughout
- Documentation

**Scope:**
- `workflow.run` action implementation
- Loop prevention testing
- E2E tests for key flows
- Error boundaries and loading states
- User documentation

**Risk:** Low. Integration and polish.

---

## 6. Risk Assessment

| Slice | Risk | Why |
|-------|------|-----|
| W0 | Low | Infrastructure |
| W1 | Low-Medium | Complex schemas |
| W2 | Medium | Integration point |
| W3 | Medium | Path resolution logic |
| W4 | Medium | Reference resolution |
| **W5** | **High** | **Core execution engine** |
| **W6** | **High** | **Complex UI (condition/action builders)** |
| W7 | Low-Medium | Standard patterns |
| W8 | Medium | Cron reliability |
| W9 | Medium | Webhook reliability |
| W10 | Low | Polish |

**Most foundational:** Slice W5 (Execution Engine) — orchestrates everything.

**Riskiest UX:** Slice W6 (Workflow Builder UI) — condition trees and action builders are complex interactions.

---

## 7. Open Decisions Needed

Before coding, I need your input on:

1. **Q1-Q7 from Section 2** — especially workflow scope (Q1), condition nesting (Q2), and loop detection (Q7)
2. **Build vs Buy** — I recommend Option C (Hybrid with BullMQ). Agree?
3. **Redis** — BullMQ requires Redis. Is that acceptable infrastructure?
4. **Outbox pattern** — For v1, in-process events are simpler. Acceptable to defer outbox pattern to v2?
5. **Notification storage** — Where do in-app notifications live? Separate table? Or a special "notification" entity?

---

## 8. Dependencies on Entity Platform

This module assumes the entity platform (docs/ENTITY-PLATFORM-PLAN.md) has:

- ✅ Schema Registry with `getEntity()`, `getAllEntities()`, `resolvePath()`
- ✅ Reference Picker component (reused for conditions and action field mapping)
- ✅ Record CRUD API with event emission capability
- ✅ Field path resolution logic

**Minimum required before starting workflows:** Slices 0-4 of entity platform (through Record CRUD).

---

## 9. What I'll Build First (After Approval)

Once you approve this plan and the entity platform prerequisites are in place:

1. **Slice W0** — Get BullMQ + Redis running
2. **Slice W1** — Workflow definition CRUD
3. **Slice W2** — Trigger listener (connects to entity events)

Each slice will follow the `plan-slice` skill format with detailed function signatures before coding.

---

**Awaiting your review and answers to the clarifying questions.**