# Views & Forms Module — Slice Plan

**Status:** DRAFT — awaiting approval  
**Created:** 2026-06-19  
**Author:** Planning session  
**Depends on:** Entity Platform (docs/ENTITY-PLATFORM-PLAN.md), Workflows (docs/WORKFLOW-PLATFORM-PLAN.md)

---

## 1. Understanding Restatement

You're building a **schema-driven rendering layer** on top of the existing entity and workflow platforms:

- **Forms** are auto-generated UIs for creating/editing records, driven by entity field definitions
- **Views** are auto-generated UIs for displaying multiple records (table/list) or a single record (detail)
- **The reference picker** is the central mechanic for selecting columns, filter fields, and relation targets
- **The same rendering engine** handles both entity records AND workflow data (manual trigger inputs, run history)

**The unique value we own:** deep coupling to the schema registry — forms and views automatically reflect schema changes without manual rework.

**Explicitly NOT:** a drag-and-drop form designer, dashboards/charts, or multi-tenant (initially).

---

## 2. Clarifying Questions

### Q1: Form customization scope
The entity schema defines field order and types. 

**Question:** Can users customize form layout BEYOND the entity schema defaults?

- (a) **Schema-only** — form layout always mirrors entity field order; to reorder, you reorder fields in the entity
- (b) **Light customization** — users can hide fields, mark fields read-only, group fields into sections (stored as form config)
- (c) **Full designer** — arbitrary layout, multi-column, conditional visibility (deferred to later per non-goals)

*My recommendation: (b) — schema provides defaults, but a form config can override visibility, read-only state, and grouping. This covers 80% of real needs without building a designer.*

### Q2: View persistence and ownership
Users will create table views with specific columns, filters, and sorts.

**Question:** Are saved views per-user or shared?

- (a) **Shared only** — views are defined per-entity, visible to all users
- (b) **Per-user** — each user has their own saved views ("My Views")
- (c) **Both** — shared "team views" + personal views

*My recommendation: (a) for v1 — simpler, and per-user views add auth complexity. Add personal views later.*

### Q3: Manual workflow input definition
Workflows with manual triggers need input forms.

**Question:** How are the input fields for manual triggers defined?

- (a) **Implicit from entity** — manual trigger is always "create a record for entity X", form is the entity's create form
- (b) **Explicit input schema** — workflow defines its own input fields (separate from any entity), which generate a form
- (c) **Hybrid** — manual trigger can optionally declare additional input fields beyond the entity's fields

*My recommendation: (b) — workflows should be able to ask for arbitrary input (e.g., "Enter approval reason"), not just entity fields. The input schema is part of the workflow definition.*

### Q4: Detail view vs edit form
When a user clicks a record row, they see a detail view.

**Question:** Is the detail view the same as the edit form in read-only mode?

- (a) **Same component** — detail view is the form with all fields disabled; "Edit" toggles to enabled
- (b) **Separate components** — detail view can have different layout (e.g., show computed fields, related records list)
- (c) **Hybrid** — shared field rendering, but detail view can include additional "panels" (related records, activity log)

*My recommendation: (c) — share the field rendering primitives, but detail view is a distinct layout that can show related records and other context.*

### Q5: Relation field UX in forms
When editing an Invoice and picking a Customer:

**Question:** What's the picker UX?

- (a) **Dropdown with search** — simple select dropdown that searches by display field
- (b) **Modal picker** — opens a modal with a full table view of the related entity, with search/filter
- (c) **Inline search** — type-ahead input that shows matching records in a dropdown

*My recommendation: (c) for v1 with (b) as an option for large datasets. Type-ahead is fast for most cases; modal picker for when you need to see more data.*

### Q6: Form/View definition storage
Form and view configurations (which columns, which filters, field groupings) are themselves data.

**Question:** How should these be stored?

| Option | Pros | Cons |
|--------|------|------|
| **A: Platform tables** | Full ORM type safety, follows architecture rules | Need migrations for schema changes |
| **B: JSONB in config table** | Flexible, easy to evolve | Less type safety at DB level |
| **C: Derive at runtime** | No storage needed for basic cases | Can't save customizations |

*My recommendation: **Option A** — form_definitions and view_definitions as platform tables. These are PLATFORM data (known schema), not user-defined data. Follows the two-data-worlds rule.*

---

## 3. Architectural Decisions

### 3.1 Form Definition Shape

**Decision:** Forms are stored as platform data with overrides to entity schema defaults.

```typescript
const formDefinitionSchema = z.object({
  id: z.string().uuid(),
  entityId: z.string().uuid(),
  name: z.string().min(1).max(100), // "Default Invoice Form", "Quick Create"
  type: z.enum(["create", "edit"]),
  
  // Field configurations (overrides to entity schema defaults)
  fields: z.array(z.object({
    fieldKey: z.string(), // references entity field
    visible: z.boolean().default(true),
    readOnly: z.boolean().default(false),
    groupKey: z.string().optional(), // for section grouping
    order: z.number(), // display order (overrides entity field order)
  })),
  
  // Field groups (sections)
  groups: z.array(z.object({
    key: z.string(),
    label: z.string(),
    order: z.number(),
    collapsed: z.boolean().default(false),
  })).optional(),
  
  createdAt: z.date(),
  updatedAt: z.date(),
});
```

**Default form generation:** If no form definition exists for an entity, generate one at runtime using the entity's field order and all fields visible.

**Tradeoffs:**
- Entity schema is the source of truth for field types and validation
- Form definition only stores UI-specific overrides
- Schema changes (new fields, removed fields) automatically propagate

### 3.2 View Definition Shape

```typescript
const viewDefinitionSchema = z.object({
  id: z.string().uuid(),
  entityId: z.string().uuid(),
  name: z.string().min(1).max(100), // "All Invoices", "Pending Approvals"
  type: z.enum(["table", "detail"]),
  
  // For table views
  columns: z.array(z.object({
    fieldPath: fieldPathSchema, // reference picker path (supports drill-through)
    width: z.number().optional(),
    order: z.number(),
  })).optional(),
  
  // Sorting
  sorts: z.array(z.object({
    fieldPath: fieldPathSchema,
    direction: z.enum(["asc", "desc"]),
  })).optional(),
  
  // Filtering (reuses workflow condition primitives)
  filters: conditionGroupSchema.optional(),
  
  // For detail views
  sections: z.array(z.object({
    key: z.string(),
    label: z.string(),
    fieldPaths: z.array(fieldPathSchema),
    showRelated: z.array(z.object({ // related records list
      entityId: z.string().uuid(),
      viaFieldKey: z.string(), // the relation field on the related entity
    })).optional(),
  })).optional(),
  
  createdAt: z.date(),
  updatedAt: z.date(),
});
```

**Key insight:** View columns use the SAME `fieldPathSchema` as workflow conditions and action mappings. The reference picker is the universal field-selection mechanic.

### 3.3 Field Binding: Read and Write

**Decision:** Field binding uses the reference picker path with a unified resolver.

```typescript
// The path type (shared across forms, views, workflows)
type FieldPath = Array<{ entityId: string; fieldKey: string }>;

// Read: resolve path to get value from a record
function resolveFieldValue(
  record: Record,
  path: FieldPath,
  recordLoader: (entityId: string, recordId: string) => Promise<Record | null>
): Promise<unknown> {
  // Walk the path: for each segment, if it's a relation, load the related record
  // Return the final field value
}

// Write: set value at path in record data
function setFieldValue(
  data: RecordData,
  path: FieldPath,
  value: unknown
): RecordData {
  // For single-segment paths: set data[fieldKey] = value
  // For multi-segment paths: only the final segment is writable
  // (can't write through relations in v1)
}
```

**Tradeoffs:**
- Read supports drill-through (Invoice → customer → name)
- Write is limited to direct fields (writing through relations would require creating/updating related records, which is complex)
- Same resolver used by forms, views, AND workflow actions

### 3.4 Relation Field Display Resolution

**Decision:** Relation fields resolve to the related record's display field value, with batch loading to prevent N+1.

```typescript
interface RelationResolver {
  // For a list of records, resolve all relation field values efficiently
  resolveForList(
    records: Record[],
    relationFields: FieldDefinition[], // fields of type "relation"
  ): Promise<Map<string, Map<string, DisplayValue>>>;
  // Returns: Map<recordId, Map<fieldKey, { id, displayValue }>>
}

// Implementation:
// 1. Collect all unique (targetEntity, recordId) pairs from all records
// 2. Batch load related records per entity
// 3. Extract display field values
// 4. Return lookup map
```

**Tradeoffs:**
- Batch loading prevents N+1 queries
- Display value is always current (not cached/stored)
- For "many" cardinality, show count or first N items

### 3.5 Unified Rendering Engine

**Decision:** Forms and views work against an abstract "data source" interface, allowing the same engine to render entity records AND workflow data.

```typescript
// Abstract data source interface
interface DataSource {
  // Schema: what fields exist and their types
  getSchema(): FieldDefinition[];
  
  // Data: get a record by ID
  getRecord(id: string): Promise<Record>;
  
  // Data: list records with optional filters/sorts
  listRecords(opts?: QueryOptions): Promise<Record[]>;
  
  // Mutation: create/update (optional — workflow runs are read-only)
  createRecord?(data: unknown): Promise<Record>;
  updateRecord?(id: string, data: unknown): Promise<Record>;
}

// Entity record data source
class EntityDataSource implements DataSource {
  constructor(
    private entityId: string,
    private schemaRegistry: SchemaRegistry,
    private recordRepo: RecordRepository
  ) {}
  // ... implementation uses entity schema and records table
}

// Workflow run data source (read-only)
class WorkflowRunDataSource implements DataSource {
  constructor(
    private workflowId: string,
    private runRepo: WorkflowRunRepository
  ) {}
  
  getSchema(): FieldDefinition[] {
    // Return fixed schema: status, startedAt, completedAt, steps, error
    return workflowRunFields;
  }
  // ... no createRecord/updateRecord
}

// Manual workflow input data source
class WorkflowInputDataSource implements DataSource {
  constructor(
    private workflow: Workflow, // has trigger.inputFields
  ) {}
  
  getSchema(): FieldDefinition[] {
    // Return the input fields defined on the manual trigger
    return this.workflow.trigger.inputFields ?? [];
  }
  // ... createRecord submits the workflow
}
```

**Why this works:**
- The form generator takes a `DataSource` and renders fields based on `getSchema()`
- The view generator takes a `DataSource` and renders rows from `listRecords()`
- Entity records, workflow runs, and workflow inputs all flow through the same UI components
- Adding a new data source type (e.g., audit logs) is just implementing the interface

### 3.6 Component Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Views & Forms Module                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │                    Rendering Engine                             │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │ │
│  │  │ FormRenderer │  │ ViewRenderer │  │  FieldRenderer       │ │ │
│  │  │              │  │              │  │  (per field type)    │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                              │                                       │
│                         uses DataSource                              │
│                              │                                       │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │                    Data Sources                                 │ │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────┐  │ │
│  │  │ EntityDataSource │  │ WorkflowRunDS    │  │ Workflow    │  │ │
│  │  │                  │  │                  │  │ InputDS     │  │ │
│  │  └──────────────────┘  └──────────────────┘  └─────────────┘  │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                              │                                       │
│                    uses Reference Picker                             │
│                              │                                       │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │                    Shared Components                            │ │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────┐  │ │
│  │  │ ReferencePicker  │  │ RecordPicker     │  │ Filter      │  │ │
│  │  │ (field select)   │  │ (record select)  │  │ Builder     │  │ │
│  │  └──────────────────┘  └──────────────────┘  └─────────────┘  │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.7 Storage: Platform Tables

Following the two-data-worlds rule, form and view definitions are PLATFORM data:

```sql
CREATE TABLE form_definitions (
  id UUID PRIMARY KEY,
  entity_id UUID REFERENCES entity_definitions(id),
  name VARCHAR(100) NOT NULL,
  type VARCHAR(10) NOT NULL, -- 'create' or 'edit'
  fields JSONB NOT NULL DEFAULT '[]',
  groups JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(entity_id, name)
);

CREATE TABLE view_definitions (
  id UUID PRIMARY KEY,
  entity_id UUID REFERENCES entity_definitions(id),
  name VARCHAR(100) NOT NULL,
  type VARCHAR(10) NOT NULL, -- 'table' or 'detail'
  columns JSONB,
  sorts JSONB,
  filters JSONB,
  sections JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(entity_id, name)
);
```

**Why JSONB for fields/columns/filters:** These are nested structures that evolve with the platform. The top-level table structure is known (platform data), but the internal shape is flexible.

---

## 4. Vertical Slice Plan

Each slice delivers something **runnable and demoable**. Ordered by dependency and risk.

---

### Slice VF0: Foundation & Field Renderer Primitives
**Goal:** Core field rendering components that all forms and views will use.

**What becomes usable:**
- `<FieldRenderer>` component that renders the appropriate input for each field type
- `<FieldDisplay>` component for read-only display
- Type-specific inputs: TextInput, NumberInput, BooleanToggle, DatePicker, SelectDropdown
- Shared validation logic (client-side, mirrors backend)

**Scope:**
- `src/views-forms/fields/FieldRenderer.tsx`
- `src/views-forms/fields/FieldDisplay.tsx`
- `src/views-forms/fields/inputs/*.tsx` (one per type)
- `src/views-forms/fields/validation.ts`
- Storybook or test page for each field type

**Risk:** Low. Standard React form components.

---

### Slice VF1: Entity Data Source & Schema Binding
**Goal:** Abstract data source interface with entity record implementation.

**What becomes usable:**
- `DataSource` interface defined
- `EntityDataSource` implementation
- Schema-to-field-definition mapping
- Record read/write through the data source

**Scope:**
- `src/views-forms/data-source/types.ts`
- `src/views-forms/data-source/EntityDataSource.ts`
- `src/views-forms/data-source/field-resolver.ts` (resolves FieldPath to values)
- Integration tests with mock schema

**Risk:** Medium. The field path resolver is foundational and must handle drill-through correctly.

---

### Slice VF2: Auto-Generated Create/Edit Forms
**Goal:** Forms generated from entity schema, bound to live data.

**What becomes usable:**
- "New Record" button on any entity → shows generated form
- Form fields match entity fields (type, validation, required)
- Submit creates the record via API
- "Edit Record" form pre-populated with existing data
- Submit updates the record

**Scope:**
- `src/views-forms/forms/FormRenderer.tsx`
- `src/views-forms/forms/useFormSubmit.ts`
- Integration with EntityDataSource
- Default form generation (no form definition → use entity field order)
- Form page with routing

**Risk:** Low-Medium. Form generation is well-trodden; main complexity is in the data source integration.

---

### Slice VF3: Record Picker for Relation Fields
**Goal:** Relation fields let users pick related records via display field.

**What becomes usable:**
- When editing an Invoice, the "customer" field shows a type-ahead picker
- Picker searches Customer records by display field
- Selected record's ID is stored in the relation field
- Existing relation values show the display field value

**Scope:**
- `src/views-forms/fields/RecordPicker.tsx`
- `src/views-forms/fields/useRecordSearch.ts`
- Backend: search endpoint for entity records (by display field)
- RelationResolver for batch loading display values

**Risk:** Medium. Search performance and UX polish matter here.

**This is a HIGH-IMPACT slice** — relation picking is core to the platform's usability.

---

### Slice VF4: Table View with Configurable Columns
**Goal:** View entity records in a table with user-selected columns.

**What becomes usable:**
- List page for any entity showing records in a table
- "Add column" button opens reference picker
- Columns can include drill-through fields (Invoice → customer → name)
- Relation columns show display field values
- Pagination

**Scope:**
- `src/views-forms/views/TableView.tsx`
- `src/views-forms/views/ColumnHeader.tsx`
- Column configuration panel (uses ReferencePicker)
- Backend: list endpoint with field selection and relation resolution
- Default columns (first 5 entity fields)

**Risk:** Medium. Relation column rendering requires efficient batch loading.

---

### Slice VF5: Sorting and Filtering
**Goal:** Sort and filter table views using reference picker.

**What becomes usable:**
- Click column header to sort (asc/desc/none)
- "Add filter" button opens reference picker → select field → show filter input
- Filter types match field types (text search, date range, select options, etc.)
- Multiple filters combinable (AND logic)
- Sort and filter state in URL params (shareable links)

**Scope:**
- `src/views-forms/views/SortControl.tsx`
- `src/views-forms/views/FilterBuilder.tsx`
- `src/views-forms/views/filter-inputs/*.tsx`
- Backend: sort and filter query parsing
- URL state management

**Risk:** Medium. Filter composition and backend query building.

**Note:** Filter primitives are the SAME as workflow condition primitives. Reuse `conditionGroupSchema` and the condition evaluator logic.

---

### Slice VF6: Detail View
**Goal:** View a single record with all fields and related records.

**What becomes usable:**
- Click a table row → opens detail view
- All entity fields displayed (read-only)
- Relation fields show display values (clickable to navigate)
- "Edit" button switches to edit form
- Related records section (e.g., "Invoices for this Customer")

**Scope:**
- `src/views-forms/views/DetailView.tsx`
- `src/views-forms/views/RelatedRecordsList.tsx`
- Backend: endpoint to fetch related records by relation
- Navigation between related records

**Risk:** Low-Medium. Standard detail layout; related records list adds some complexity.

---

### Slice VF7: Form and View Definition CRUD
**Goal:** Save and manage custom form and view configurations.

**What becomes usable:**
- Create named forms/views with custom field selections
- "Save view" after configuring columns/filters
- "Save form" after configuring field visibility/grouping
- List/manage/delete saved forms and views
- Default vs custom form/view selection

**Scope:**
- `form_definitions` and `view_definitions` tables (migration)
- CRUD API endpoints
- `FormDefinitionRepository` and `ViewDefinitionRepository`
- UI for managing saved forms/views
- Form/view configuration editors

**Risk:** Low. Standard CRUD for platform data.

---

### Slice VF8: Workflow Input Forms
**Goal:** Manual workflows can declare input fields; users fill them via generated forms.

**What becomes usable:**
- Workflow definition can include `inputFields` on manual trigger
- "Run workflow" button opens a form generated from input fields
- Submitting the form triggers the workflow with the input data
- Input validation matches field definitions

**Scope:**
- Extend workflow trigger schema with `inputFields` (in workflow module)
- `WorkflowInputDataSource` implementation
- Integration with FormRenderer
- "Run workflow" UI in workflow list/detail

**Risk:** Medium. Cross-module integration (workflows + views-forms).

**This is a KEY INTEGRATION slice** — demonstrates the unified rendering engine.

---

### Slice VF9: Workflow Run Views
**Goal:** View workflow execution history using the view engine.

**What becomes usable:**
- "Run history" tab on each workflow → table view of runs
- Columns: status, startedAt, completedAt, duration, trigger record
- Click a run → detail view with step-by-step timeline
- Each step shows: action type, input, output, status, error
- Filter by status (pending, running, completed, failed)

**Scope:**
- `WorkflowRunDataSource` implementation
- Workflow run schema (fixed fields: status, timestamps, steps)
- Step detail rendering
- Integration with existing workflow run history API

**Risk:** Low-Medium. Data source implementation is straightforward; step timeline UI needs polish.

**This demonstrates the unified engine** — same view components render workflow runs as entity records.

---

### Slice VF10: Polish & Integration Testing
**Goal:** End-to-end flows work smoothly across all modules.

**What becomes usable:**
- Complete demo: create entities → define relations → create records via forms → view/filter in tables → run workflow → see run history
- Error handling throughout
- Loading states
- Empty states
- Keyboard navigation

**Scope:**
- E2E tests for key flows
- Error boundary components
- Toast notifications
- Performance optimization (virtual scrolling for large tables)
- Documentation

**Risk:** Low. Integration and polish work.

---

## 5. Risk Assessment

| Slice | Risk | Why |
|-------|------|-----|
| VF0 | Low | Standard form components |
| **VF1** | **Medium-High** | **Field path resolver is foundational** |
| VF2 | Low-Medium | Form generation patterns |
| **VF3** | **Medium-High** | **Record picker UX is critical** |
| VF4 | Medium | Relation column efficiency |
| VF5 | Medium | Filter query building |
| VF6 | Low-Medium | Standard detail layout |
| VF7 | Low | Standard CRUD |
| **VF8** | **Medium** | **Cross-module integration** |
| VF9 | Low-Medium | Data source implementation |
| VF10 | Low | Polish |

**Most foundational:** Slice VF1 (Entity Data Source & Field Resolver) — the field path resolver is used by forms, views, AND workflow actions. If it doesn't work correctly, nothing works.

**Riskiest UX:** Slice VF3 (Record Picker) — this is the primary way users create relationships between records. It must be fast and intuitive.

**Key integration point:** Slice VF8 (Workflow Input Forms) — proves the unified rendering engine works across modules.

---

## 6. Dependencies

### On Entity Platform
- ✅ Schema Registry with `getEntity()`, `getAllEntities()`, `resolvePath()`
- ✅ Reference Picker component (reused for column/filter selection)
- ✅ Record CRUD API
- ✅ Field path resolution logic (shared with VF1)
- ✅ Display field on entities (for record picker)

**Minimum required before starting:** Entity Platform Slices 0-6 (through Reference Picker).

### On Workflow Platform
- ✅ Workflow definition schema (for VF8 input fields)
- ✅ Workflow run history API (for VF9)
- ✅ Manual trigger support (for VF8)

**Minimum required before VF8/VF9:** Workflow Platform Slices W1, W5, W7.

---

## 7. Open Decisions Needed

Before coding, I need your input on:

1. **Q1-Q6 from Section 2** — especially form customization scope (Q1) and manual workflow inputs (Q3)
2. **Default form behavior** — When no form definition exists, generate from entity schema? Or require explicit form creation?
3. **View sharing** — For v1, all views are shared (no per-user views). Acceptable?
4. **Record picker UX** — Type-ahead (Q5 option c) for v1, with modal picker as enhancement?
5. **Filter complexity** — AND-only for v1 (no OR between filters)? OR adds significant UI complexity.

---

## 8. What I'll Build First (After Approval)

Once you approve this plan and prerequisites are in place:

1. **Slice VF0** — Field renderer primitives (foundation for everything)
2. **Slice VF1** — Entity data source and field resolver (the core binding logic)
3. **Slice VF2** — Auto-generated create/edit forms (first user-visible feature)

Each slice will follow the `plan-slice` skill format with detailed function signatures before coding.

---

## 9. Summary: The Unified Engine Vision

```
                    ┌─────────────────────────────────────┐
                    │         Reference Picker             │
                    │  (entity → field → drill-through)   │
                    └─────────────────────────────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            │                       │                       │
            ▼                       ▼                       ▼
    ┌───────────────┐       ┌───────────────┐       ┌───────────────┐
    │    Forms      │       │    Views      │       │  Workflows    │
    │               │       │               │       │               │
    │ • Create/Edit │       │ • Table/List  │       │ • Conditions  │
    │ • Workflow    │       │ • Detail      │       │ • Actions     │
    │   Input       │       │ • Run History │       │ • Input       │
    │               │       │               │       │   Fields      │
    └───────┬───────┘       └───────┬───────┘       └───────┬───────┘
            │                       │                       │
            └───────────────────────┼───────────────────────┘
                                    │
                                    ▼
                    ┌─────────────────────────────────────┐
                    │         Data Source Interface        │
                    │                                      │
                    │  • EntityDataSource                  │
                    │  • WorkflowRunDataSource             │
                    │  • WorkflowInputDataSource           │
                    └─────────────────────────────────────┘
                                    │
                                    ▼
                    ┌─────────────────────────────────────┐
                    │         Field Path Resolver          │
                    │                                      │
                    │  resolvePath(record, path) → value   │
                    │  setFieldValue(data, path, val)      │
                    └─────────────────────────────────────┘
```

**The key insight:** Forms, views, and workflow configurations all use the SAME primitives:
- **Reference picker** for selecting fields
- **Field path resolver** for reading/writing values
- **Data source interface** for abstracting where data comes from

This means:
- Schema changes propagate automatically to forms and views
- Workflow input forms "just work" using the form renderer
- Workflow run history "just works" using the view renderer
- Adding new data types (audit logs, notifications) is just a new DataSource implementation

---

**Awaiting your review and answers to the clarifying questions.**