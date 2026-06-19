# Metadata-Driven Entity Platform — Slice Plan

**Status:** DRAFT — awaiting approval  
**Created:** 2026-06-19  
**Author:** Planning session

---

## 1. Understanding Restatement

You're building a **low-code data platform** where users define their own data model at runtime:

- **Entities** (e.g., Invoice, Customer) contain ordered **Fields**
- **Fields** have types: text, number, boolean, date, select, and **relation** (pointing to other entities)
- A **Schema Registry** holds all entity/field definitions as the single source of truth
- A **Reference Picker** is the central UI mechanic: pick entity → pick field → optionally drill through relations
- The platform **auto-generates**: create/edit forms, list views with selectable columns, and filters

**Explicitly NOT:** a workflow/automation engine, multi-tenant, or having auth/billing (initially).

---

## 2. Clarifying Questions

Before finalizing the slice plan, I need answers to these:

### Q1: Relationship to existing workflow-app
The existing repo has architecture for a PERN stack with workflow definitions, transition rules, and access control. Your brief says this is NOT a workflow tool.

**Question:** Is this entity platform:
- (a) A **replacement** for the existing workflow-app concept (start fresh)?
- (b) A **foundation layer** that the workflow engine will later consume?
- (c) A **separate project** that happens to live in this repo?

*My assumption: (b) — the entity platform is the data foundation, and workflow features may be added later as a consumer of this data.*

### Q2: Reference picker drill-through depth
You describe drilling through relations: `Invoice → customer → name`. 

**Question:** Is there a maximum depth? Options:
- (a) Unlimited (follow relations as deep as the schema allows, with cycle detection)
- (b) Configurable per-use (e.g., "max 3 levels" when configuring a view)
- (c) Fixed limit (e.g., always max 2 levels)

*My recommendation: (a) with cycle detection — simpler to implement correctly, and users self-limit via their schema design.*

### Q3: Relation cardinality semantics
You mention cardinality "one or many" for relations.

**Question:** For "many" relations:
- (a) Is this a one-to-many (Customer has many Invoices, Invoice has one Customer)?
- (b) Or many-to-many (Students ↔ Courses)?
- (c) Both?

*This affects storage design significantly. My recommendation: start with (a) one-to-many only, add many-to-many later if needed.*

### Q4: Display field constraints
The display field is used to label records in dropdowns.

**Question:** Can the display field be:
- (a) Any field type (including relations, which would show the related record's display field)?
- (b) Only "simple" types (text, number, date)?
- (c) Only text fields?

*My recommendation: (b) — simple types only for v1. Relations as display fields add complexity (recursive resolution, N+1 queries).*

### Q5: Field configuration beyond "required"
**Question:** What type-specific config do fields support?
- text: maxLength? pattern/regex?
- number: min/max? decimal places?
- select: static options only, or dynamic (from another entity)?
- date: date-only vs datetime? timezone handling?
- relation: cascade delete behavior?

*My recommendation: start minimal (just `options` for select, `targetEntity` for relation), expand later.*

### Q6: Persistence decision
You asked me to propose options. Given the existing architecture decisions (JSONB in `records` table, PERN stack), I see two paths:

| Option | Pros | Cons |
|--------|------|------|
| **A: Full PERN from start** | Matches existing decisions, production-ready, real DB constraints | Slower iteration, need migrations for schema changes |
| **B: In-memory + Repository interface** | Fast iteration, easy testing, swap later | No persistence until backend added, "swap later" often means "rewrite" |
| **C: SQLite + Repository interface** | Real persistence, fast, portable, can swap to Postgres later | Some SQL dialect differences, no JSONB (use JSON text) |

*My recommendation: **Option A** — the existing decisions already commit to Postgres+JSONB, and the "swap later" pattern often creates more work than it saves. The repository interface still provides testability.*

---

## 3. Architectural Decisions

### 3.1 Schema Registry Shape

**Decision:** The schema registry is a **database-backed service** that caches entity definitions in memory with invalidation on write.

```
┌─────────────────────────────────────────────────────────────┐
│                     Schema Registry                          │
├─────────────────────────────────────────────────────────────┤
│  getEntity(entityId) → EntityDefinition | null              │
│  getAllEntities() → EntityDefinition[]                      │
│  getEntityBySlug(slug) → EntityDefinition | null            │
│  createEntity(input) → EntityDefinition                     │
│  updateEntity(id, input) → EntityDefinition                 │
│  deleteEntity(id) → void                                    │
│                                                              │
│  getField(entityId, fieldKey) → FieldDefinition | null      │
│  createField(entityId, input) → FieldDefinition             │
│  updateField(id, input) → FieldDefinition                   │
│  deleteField(id) → void                                     │
│  reorderFields(entityId, orderedKeys) → void                │
│                                                              │
│  resolvePath(path: FieldPath[]) → ResolvedField             │
│  getRelatedEntities(entityId) → EntityDefinition[]          │
└─────────────────────────────────────────────────────────────┘
```

**Tradeoffs:**
- In-memory cache gives fast reads for form/view generation
- DB persistence means schema survives restarts
- Cache invalidation on writes keeps consistency simple

### 3.2 Data Storage (Records)

**Decision:** User records stored as JSONB in a `records` table, keyed by entity_id.

```sql
CREATE TABLE records (
  id UUID PRIMARY KEY,
  entity_id UUID REFERENCES entity_definitions(id),
  data JSONB NOT NULL,
  created_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ,
  deleted_at TIMESTAMPTZ  -- soft delete
);

-- Indexes for common queries
CREATE INDEX idx_records_entity ON records(entity_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_records_data ON records USING GIN(data);
```

**Tradeoffs:**
- Flexible schema (users define their own fields)
- JSONB indexing for filter performance
- Validation happens at the service layer, not DB constraints

### 3.3 Reference Path Resolution

**Decision:** Field paths are stored as arrays of `{ entityId, fieldKey }` segments, resolved at read time.

```typescript
type FieldPath = Array<{ entityId: string; fieldKey: string }>;

// Example: Invoice.customer.name
// [
//   { entityId: "invoice", fieldKey: "customer" },  // relation field
//   { entityId: "customer", fieldKey: "name" }       // text field
// ]
```

**Tradeoffs:**
- Paths are stable even if entity names change (use IDs internally)
- Resolution can validate path is still valid (target entity/field exists)
- Cycle detection via visited-set during resolution

### 3.4 Frontend Architecture

**Decision:** React + TypeScript + Tailwind, with:
- **Zod** for schema validation (shared with backend)
- **React Query** (or similar) for server state
- **Context** for schema registry cache on frontend
- **Headless UI patterns** for the reference picker (reusable across forms, views, filters)

### 3.5 Repository Interface

Even with Postgres from the start, define a clean repository boundary:

```typescript
interface EntityRepository {
  findAll(): Promise<EntityDefinition[]>;
  findById(id: string): Promise<EntityDefinition | null>;
  create(input: CreateEntityInput): Promise<EntityDefinition>;
  update(id: string, input: UpdateEntityInput): Promise<EntityDefinition>;
  delete(id: string): Promise<void>;
}

interface RecordRepository {
  findByEntity(entityId: string, opts?: QueryOptions): Promise<Record[]>;
  findById(id: string): Promise<Record | null>;
  create(entityId: string, data: unknown): Promise<Record>;
  update(id: string, data: unknown): Promise<Record>;
  delete(id: string): Promise<void>;
}
```

This gives testability (mock repos) without committing to "swap later."

---

## 4. Vertical Slice Plan

Each slice delivers something **runnable and demoable**. Slices are ordered by dependency and risk.

---

### Slice 0: Project Scaffolding & Test Harness
**Goal:** Runnable project with passing test infrastructure.

**What becomes usable:**
- Monorepo or single-package structure with TypeScript strict mode
- Vitest configured with test Postgres (testcontainers or dedicated test DB)
- One passing integration test proving DB connectivity
- ESLint, Prettier configured

**Scope:**
- `package.json` with scripts
- `tsconfig.json` (strict)
- Vitest config with setup/teardown
- Docker compose for test Postgres
- Basic folder structure: `src/schema-registry/`, `src/records/`, `src/ui/`

**Risk:** Low. Foundation work.

---

### Slice 1: Entity Definition CRUD (Backend)
**Goal:** Create, read, update, delete entities via API.

**What becomes usable:**
- `POST /api/entities` — create entity with name, description, displayField
- `GET /api/entities` — list all entities
- `GET /api/entities/:id` — get one entity
- `PATCH /api/entities/:id` — update entity
- `DELETE /api/entities/:id` — soft delete

**Scope:**
- Zod schemas: `createEntitySchema`, `updateEntitySchema`, `entitySchema`
- Repository: `EntityRepository` (Postgres implementation)
- Service: `EntityService` (validation, business logic)
- Routes: Express handlers
- DB migration: `entity_definitions` table

**Data contract:**
```typescript
const entitySchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(100),
  slug: z.string().regex(/^[a-z][a-z0-9-]*$/),
  description: z.string().optional(),
  displayFieldKey: z.string().optional(), // set after first field created
  createdAt: z.date(),
  updatedAt: z.date(),
});
```

**Risk:** Low. Standard CRUD, establishes the reference pattern.

---

### Slice 2: Field Definition CRUD (Backend)
**Goal:** Add, edit, reorder, delete fields on entities.

**What becomes usable:**
- `POST /api/entities/:id/fields` — add field
- `PATCH /api/fields/:id` — update field config
- `DELETE /api/fields/:id` — remove field
- `PUT /api/entities/:id/field-order` — reorder fields

**Scope:**
- Zod schemas for each field type with type-specific config
- Field validation (e.g., select must have options, relation must have targetEntity)
- Prevent deleting the display field without reassigning
- DB migration: `field_definitions` table (or JSONB array in entity)

**Data contract:**
```typescript
const baseFieldSchema = z.object({
  key: z.string().regex(/^[a-z][a-z0-9_]*$/),
  label: z.string().min(1),
  required: z.boolean().default(false),
});

const fieldSchema = z.discriminatedUnion("type", [
  baseFieldSchema.extend({ type: z.literal("text") }),
  baseFieldSchema.extend({ type: z.literal("number") }),
  baseFieldSchema.extend({ type: z.literal("boolean") }),
  baseFieldSchema.extend({ type: z.literal("date") }),
  baseFieldSchema.extend({ 
    type: z.literal("select"),
    options: z.array(z.string()).min(1),
  }),
  baseFieldSchema.extend({
    type: z.literal("relation"),
    targetEntityId: z.string().uuid(),
    cardinality: z.enum(["one", "many"]),
  }),
]);
```

**Risk:** Medium. The discriminated union and validation logic is foundational.

---

### Slice 3: Schema Registry Service
**Goal:** Central service that resolves entity/field lookups with caching.

**What becomes usable:**
- `SchemaRegistry.getEntity(id)` — cached lookup
- `SchemaRegistry.getAllEntities()` — for dropdowns
- `SchemaRegistry.resolvePath(path)` — validate and resolve field paths
- `SchemaRegistry.getRelatedEntities(id)` — for reference picker

**Scope:**
- In-memory cache with TTL or event-based invalidation
- Path resolution with cycle detection
- Integration with Entity/Field repositories

**Risk:** Medium. Path resolution logic is tricky; cycle detection is essential.

---

### Slice 4: Record CRUD (Backend)
**Goal:** Create, read, update, delete records for any entity.

**What becomes usable:**
- `POST /api/entities/:id/records` — create record (validates against schema)
- `GET /api/entities/:id/records` — list records (with pagination)
- `GET /api/records/:id` — get one record
- `PATCH /api/records/:id` — update record
- `DELETE /api/records/:id` — soft delete

**Scope:**
- Dynamic validation: validate record data against entity's field definitions
- Type coercion (strings to dates, numbers, etc.)
- Relation validation (verify referenced records exist)
- DB migration: `records` table with JSONB

**Risk:** High. Dynamic validation based on runtime schema is the core complexity.

---

### Slice 5: Frontend Shell & Entity Management UI
**Goal:** Basic React app where users can create and manage entities.

**What becomes usable:**
- Entity list page
- Create/edit entity form
- Field management UI (add, edit, reorder, delete fields)
- Navigation shell

**Scope:**
- React app setup with routing
- API client (fetch wrapper or React Query)
- Entity CRUD forms
- Field type selector with type-specific config forms
- Drag-to-reorder for fields

**Risk:** Low-Medium. Standard React patterns, but field config forms need to be extensible.

---

### Slice 6: Reference Picker Component
**Goal:** Reusable two-step picker for selecting entity → field (with drill-through).

**What becomes usable:**
- `<ReferencePicker>` component usable anywhere
- Step 1: Select entity from dropdown
- Step 2: Select field from that entity
- Step 3+: If field is relation, optionally drill into related entity's fields
- Returns a `FieldPath` array

**Scope:**
- Headless logic (state machine for picker steps)
- UI component with Tailwind
- Cycle detection in UI (don't show already-visited entities)
- Preview of selected path

**Risk:** High. This is the central UX mechanic and must feel smooth. State management for drill-through is non-trivial.

**This is the RISKIEST slice** — it's the signature interaction of the platform.

---

### Slice 7: Auto-Generated Forms
**Goal:** Create/edit forms generated from entity schema.

**What becomes usable:**
- "New Record" form for any entity
- "Edit Record" form pre-populated with existing data
- Field-type-specific inputs (text, number, date picker, select dropdown, relation picker)
- Validation feedback

**Scope:**
- Form generator that reads entity definition
- Input components per field type
- Relation field uses Reference Picker (single-entity selection)
- Client-side validation matching backend rules
- Submit to records API

**Risk:** Medium. Form generation is well-trodden ground, but relation pickers need good UX.

---

### Slice 8: List View with Configurable Columns
**Goal:** View records in a table with user-selected columns.

**What becomes usable:**
- List page for any entity
- Column selector (using Reference Picker)
- Relation columns show display field value
- Pagination

**Scope:**
- Table component
- Column configuration UI (add/remove/reorder columns)
- Backend support for selecting specific fields (including through relations)
- Display field resolution for relation columns

**Risk:** Medium. Relation column rendering requires efficient joins/lookups.

---

### Slice 9: Filtering with Reference Picker
**Goal:** Filter list view using the reference picker.

**What becomes usable:**
- "Add filter" button opens Reference Picker
- Select field to filter on → show appropriate filter UI (text search, date range, select options, etc.)
- Multiple filters combinable (AND logic)
- Filter persistence in URL params

**Scope:**
- Filter builder UI
- Filter-type-specific inputs (based on field type)
- Backend filter parsing and application
- URL state management

**Risk:** Medium. Filter composition and backend query building.

---

### Slice 10: Polish & Integration Testing
**Goal:** End-to-end flows work smoothly.

**What becomes usable:**
- Complete demo flow: create entities → define relations → create records → view/filter
- Error handling throughout
- Loading states
- Empty states

**Scope:**
- E2E tests for key flows
- Error boundary components
- Toast notifications for actions
- Documentation

**Risk:** Low. Integration work.

---

## 5. Risk Assessment

| Slice | Risk | Why |
|-------|------|-----|
| 0 | Low | Scaffolding |
| 1 | Low | Standard CRUD |
| 2 | Medium | Discriminated union validation |
| 3 | Medium | Path resolution + cycle detection |
| **4** | **High** | **Dynamic validation against runtime schema** |
| 5 | Low-Medium | Standard React |
| **6** | **High** | **Central UX mechanic, complex state** |
| 7 | Medium | Form generation patterns |
| 8 | Medium | Relation column efficiency |
| 9 | Medium | Filter query building |
| 10 | Low | Polish |

**Most foundational:** Slice 4 (Record CRUD with dynamic validation) — if this doesn't work well, the whole platform fails.

**Riskiest UX:** Slice 6 (Reference Picker) — this is what makes the platform feel powerful or frustrating.

---

## 6. Open Decisions Needed

Before coding, I need your input on:

1. **Q1-Q6 from Section 2** — especially the relationship to existing workflow-app architecture
2. **Monorepo vs single package?** — I'd recommend single package for now, split later if needed
3. **API style** — REST (as sketched) vs tRPC vs GraphQL? I'd recommend REST for simplicity
4. **Auth** — The existing PROGRESS.md mentions auth as Slice 0. Your brief says no auth initially. Confirm: skip auth entirely for now?

---

## 7. What I'll Build First (After Approval)

Once you approve this plan:

1. **Slice 0** — Get the test harness running
2. **Slice 1** — Entity CRUD (establishes the reference pattern)
3. **Slice 2** — Field CRUD (the discriminated union is foundational)

Each slice will follow the `plan-slice` skill format with detailed function signatures before coding.

---

**Awaiting your review and answers to the clarifying questions.**