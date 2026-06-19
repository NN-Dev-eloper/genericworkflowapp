# Access Control Module — Slice Plan

**Status:** DRAFT — awaiting approval  
**Created:** 2026-06-19  
**Author:** Planning session  
**Depends on:** Entity Platform, Workflows, Views & Forms (all modules)

---

## 1. Understanding Restatement

You're building a **cross-cutting authorization layer** that secures the entire platform:

- **Subjects** are users, grouped into **roles** (RBAC as the core model)
- **Permissions** control who can see/edit the schema, who can CRUD records (ideally at field-level), who can access views/forms, and — critically — who can interact with individual workflows
- **Per-workflow access control** is mandatory: for each workflow, independently control enter/view, run/trigger, edit, activate/deactivate, and view-logs
- A **single central authorization guard** answers "can subject S perform action A on resource R?" — no per-module ad-hoc checks
- Enforcement happens at **both API layer (authoritative) and UI layer (hide, don't just disable)**
- An **admin UI** manages roles, user assignments, and per-resource permission grants

**The unique challenge:** Access control must layer over THREE existing modules (schema registry, workflows, views/forms) consistently, without becoming a silo. The authorization guard must be injectable into all of them.

**Explicitly NOT (initial build):** external SSO/OAuth/SAML, attribute-based access control (ABAC), or multi-tenancy.

---

## 2. Clarifying Questions

Before finalizing the slice plan, I need answers to these:

### Q1: User identity source
The platform needs users to authenticate before permissions can be checked.

**Question:** What is the user identity model?

- (a) **Simple local auth** — username/password stored in platform, session-based
- (b) **Email + magic link** — passwordless, email-based authentication
- (c) **External identity provider (later)** — plan for it, but start with (a) or (b)

*My recommendation: (a) for v1 — simple username/password with bcrypt hashing and JWT sessions. This is the minimum needed to have "subjects" for permission checks. Design the user table to be extensible for future SSO.*

### Q2: Role hierarchy
Roles could be flat (each role has explicit permissions) or hierarchical (roles inherit from parent roles).

**Question:** Should roles support inheritance?

- (a) **Flat** — each role has its own explicit permissions, no inheritance
- (b) **Single inheritance** — a role can have one parent role, inherits its permissions
- (c) **Multiple inheritance** — a role can inherit from multiple parent roles

*My recommendation: (b) for v1 — single inheritance covers "Admin > Manager > User" patterns without the complexity of diamond inheritance conflicts. Add multiple inheritance later if needed.*

### Q3: User-specific permission overrides
Sometimes a specific user needs an exception to their role's permissions.

**Question:** Should permissions be grantable to individual users (not just roles)?

- (a) **Roles only** — permissions only attach to roles; to give a user special access, create a new role
- (b) **Roles + user overrides** — permissions can attach to roles OR individual users; user grants can add to (but not subtract from) role permissions
- (c) **Full override** — user grants can both add AND subtract from role permissions

*My recommendation: (b) — allows "User X can also run Workflow Y" without creating a special role. Deny overrides add complexity (conflict resolution) that's not needed in v1.*

### Q4: Field-level permissions granularity
The brief mentions "ideally field-level read/edit" for entity records.

**Question:** How granular should field-level permissions be?

- (a) **Entity-level only for v1** — can user CRUD records of entity X? Field-level later
- (b) **Field-level read masking** — user can read records but certain fields are hidden/masked
- (c) **Full field-level CRUD** — per-field read/edit permissions

*My recommendation: (b) for v1 — field-level READ masking is high-value (hide sensitive fields like salary) and implementable via the schema registry. Full field-level write permissions add significant validation complexity.*

### Q5: Default permissions for new resources
When a new entity, view, form, or workflow is created, who can access it?

- (a) **Creator-only** — only the creator (and admins) can access until they grant permissions
- (b) **All authenticated users** — new resources are accessible to everyone by default
- (c) **Configurable default role** — a "default access role" is configured per resource type

*My recommendation: (a) — secure by default. Creators must explicitly share their resources. This prevents accidental data exposure.*

### Q6: Permission grant UI scope
The admin UI for managing permissions could be centralized or distributed.

**Question:** Where do admins grant permissions?

- (a) **Centralized admin panel** — one "Permissions" page showing all roles, users, and grants
- (b) **Distributed** — permission controls embedded in each resource's settings (workflow settings, entity settings)
- (c) **Both** — centralized overview + distributed quick-access

*My recommendation: (c) — admins need both the bird's-eye view AND the ability to quickly grant access from within a workflow or entity.*

### Q7: Audit logging requirements
Permission changes and access attempts may need auditing.

**Question:** What audit trail is needed?

- (a) **Permission changes only** — log who granted/revoked what permission and when
- (b) **Access attempts** — also log denied access attempts (for security monitoring)
- (c) **Minimal for v1** — just track created_at/updated_by on permission grants

*My recommendation: (a) for v1 — permission change audit is essential for accountability. Access attempt logging adds storage/complexity that can wait.*

---

## 3. Architectural Decisions

### 3.1 Permission Data Model

**Decision:** A resource-based permission model with grants attached to specific resource instances.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Permission Data Model                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐         ┌──────────────┐         ┌────────────────┐  │
│  │    users     │◄────────│ user_roles   │────────►│     roles      │  │
│  │              │  N:M    │              │         │                │  │
│  │ id           │         │ user_id      │         │ id             │  │
│  │ email        │         │ role_id      │         │ name           │  │
│  │ passwordHash │         │ assigned_at  │         │ description    │  │
│  │ display_name │         └──────────────┘         │ parent_role_id │──┼──► self-ref
│  └──────────────┘                                   │ is_system      │  │
│                                                     └────────────────┘  │
│                                                            │            │
│                                                            │            │
│  ┌─────────────────────────────────────────────────────────▼─────────┐ │
│  │                         permissions                                │ │
│  │                                                                    │ │
│  │  id              UUID PRIMARY KEY                                  │ │
│  │  role_id         UUID NULL (null if user-specific grant)           │ │
│  │  user_id         UUID NULL (null if role grant)                    │ │
│  │  resource_type   ENUM (see below)                                  │ │
│  │  resource_id     UUID NULL (null for type-level grants)            │ │
│  │  action          ENUM (see below)                                  │ │
│  │  granted         BOOLEAN DEFAULT TRUE                              │ │
│  │  conditions      JSONB NULL (for future ABAC)                      │ │
│  │  created_at      TIMESTAMPTZ                                       │ │
│  │  created_by      UUID REFERENCES users(id)                         │ │
│  │                                                                    │ │
│  │  CHECK: exactly one of (role_id, user_id) must be non-null         │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

**Resource types:**

```typescript
const ResourceType = z.enum([
  // Schema registry
  "entity",           // access to an entity definition
  "entity.field",     // access to a specific field (for read masking)
  
  // Records (data)
  "entity.record",    // CRUD on records of an entity
  
  // Views & Forms
  "view",             // access to a specific view definition
  "form",             // access to a specific form definition
  
  // Workflows (the primary focus)
  "workflow",         // access to a specific workflow
  
  // System
  "system",           // system-wide actions (admin functions)
]);
```

**Actions per resource type:**

```typescript
const ResourceActions = {
  "entity": ["view", "edit", "delete"],
  "entity.field": ["read", "write"],
  "entity.record": ["create", "read", "update", "delete"],
  "view": ["view"],
  "form": ["view", "submit"],
  "workflow": ["enter", "run", "edit", "activate", "view_logs"],
  "system": ["admin"],
} as const;
```

**Key design decisions:**

1. **resource_id is nullable** — when null, the grant applies to ALL resources of that type (e.g., "can view all entities")
2. **Exactly one of role_id or user_id** — a permission is either a role grant or a user-specific override
3. **granted boolean** — allows future "deny" overrides, but v1 only uses TRUE
4. **conditions JSONB** — reserved for future ABAC rules (e.g., "only records where department = user.department")

**SQL Schema:**

```sql
-- Users table (platform data)
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  display_name VARCHAR(100) NOT NULL,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Roles table (platform data)
CREATE TABLE roles (
  id UUID PRIMARY KEY,
  name VARCHAR(50) UNIQUE NOT NULL,
  description TEXT,
  parent_role_id UUID REFERENCES roles(id),
  is_system BOOLEAN DEFAULT FALSE, -- system roles can't be deleted
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- User-role assignments (platform data)
CREATE TABLE user_roles (
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role_id UUID REFERENCES roles(id) ON DELETE CASCADE,
  assigned_at TIMESTAMPTZ DEFAULT NOW(),
  assigned_by UUID REFERENCES users(id),
  PRIMARY KEY (user_id, role_id)
);

-- Permissions table (platform data)
CREATE TABLE permissions (
  id UUID PRIMARY KEY,
  role_id UUID REFERENCES roles(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  resource_type VARCHAR(20) NOT NULL,
  resource_id UUID, -- null = all resources of type
  action VARCHAR(20) NOT NULL,
  granted BOOLEAN DEFAULT TRUE,
  conditions JSONB, -- reserved for ABAC
  created_at TIMESTAMPTZ DEFAULT NOW(),
  created_by UUID REFERENCES users(id),
  
  -- Exactly one of role_id or user_id must be set
  CONSTRAINT chk_subject CHECK (
    (role_id IS NOT NULL AND user_id IS NULL) OR
    (role_id IS NULL AND user_id IS NOT NULL)
  ),
  
  -- Prevent duplicate grants
  CONSTRAINT uq_permission UNIQUE (role_id, user_id, resource_type, resource_id, action)
);

-- Indexes for common queries
CREATE INDEX idx_permissions_role ON permissions(role_id) WHERE role_id IS NOT NULL;
CREATE INDEX idx_permissions_user ON permissions(user_id) WHERE user_id IS NOT NULL;
CREATE INDEX idx_permissions_resource ON permissions(resource_type, resource_id);
```

**Tradeoffs:**
- Flexible: same model works for entities, workflows, views, forms
- Queryable: can efficiently find "all workflows user X can enter"
- Extensible: conditions JSONB allows future ABAC without schema changes
- Auditable: created_by tracks who granted each permission

### 3.2 Central Authorization Guard API

**Decision:** A pure function `can()` with a batch variant `filterAccessible()`, following the existing architecture decision in DECISIONS.md.

```typescript
// src/access/policy.ts

import { z } from "zod";

// Subject: who is asking
interface AuthSubject {
  userId: string;
  roleIds: string[]; // resolved including inherited roles
}

// Resource: what they're trying to access
interface ResourceRef {
  type: ResourceType;
  id?: string; // undefined = type-level check
}

// Action: what they're trying to do
type Action = 
  | "view" | "edit" | "delete"           // entities
  | "read" | "write"                      // fields
  | "create" | "read" | "update" | "delete" // records
  | "submit"                              // forms
  | "enter" | "run" | "activate" | "view_logs" // workflows
  | "admin";                              // system

// The core pure function
function can(
  subject: AuthSubject,
  action: Action,
  resource: ResourceRef,
  grants: PermissionGrant[] // pre-loaded grants for this subject
): boolean {
  // 1. Check for exact match (user-specific or role grant)
  // 2. Check for type-level grant (resource_id = null)
  // 3. Check inherited role permissions
  // 4. Default deny
}

// Batch variant: filter a list to only accessible resources
function filterAccessible<T extends { id: string }>(
  subject: AuthSubject,
  action: Action,
  resourceType: ResourceType,
  items: T[],
  grants: PermissionGrant[]
): T[] {
  return items.filter(item => 
    can(subject, action, { type: resourceType, id: item.id }, grants)
  );
}

// Check if user can transition (for workflow state changes)
function canTransition(
  subject: AuthSubject,
  fromState: string,
  toState: string,
  resource: ResourceRef,
  grants: PermissionGrant[]
): boolean {
  // For workflow activate/deactivate
  // Could be extended for other state machines
}
```

**Grant loading strategy:**

```typescript
// src/access/grant-loader.ts

interface GrantLoader {
  // Load all grants for a subject (cached per request)
  loadGrants(subject: AuthSubject): Promise<PermissionGrant[]>;
  
  // Invalidate cache when permissions change
  invalidate(userId?: string, roleId?: string): void;
}

// Implementation:
// 1. Load user's direct grants (where user_id = subject.userId)
// 2. Load grants for all roles (including inherited)
// 3. Merge and cache for request duration
// 4. Return flattened grant list
```

**Integration pattern (Express middleware):**

```typescript
// src/access/middleware.ts

function requirePermission(action: Action, resourceType: ResourceType) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const subject = req.authSubject; // set by auth middleware
    const resourceId = req.params.id; // from route
    
    const grants = await grantLoader.loadGrants(subject);
    
    if (!can(subject, action, { type: resourceType, id: resourceId }, grants)) {
      // Return 404 (not 403) to hide resource existence from unauthorized users
      return res.status(404).json({ error: "Not found" });
    }
    
    // Attach grants to request for service layer to use
    req.permissionGrants = grants;
    next();
  };
}

// For list endpoints: filter results
function filterListByPermission(action: Action, resourceType: ResourceType) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const subject = req.authSubject;
    const grants = await grantLoader.loadGrants(subject);
    
    // Store for service layer to filter results
    req.permissionGrants = grants;
    req.filterAccessible = <T extends { id: string }>(items: T[]) =>
      filterAccessible(subject, action, resourceType, items, grants);
    
    next();
  };
}
```

**Tradeoffs:**
- Pure functions are exhaustively testable (no DB calls in tests)
- Grants loaded once per request, reused across checks
- 404 instead of 403 prevents resource enumeration attacks
- filterAccessible enables efficient list filtering

### 3.3 Workflow Execution: Privilege Escalation Prevention

**This is a critical security decision.** When a workflow runs and performs actions on records, whose permissions apply?

**The problem:**
- User Alice has "run" permission on Workflow X
- Workflow X's action is "update any Invoice record"
- Alice does NOT have "update" permission on Invoice records
- If the workflow runs with Alice's permissions → action fails (correct but limiting)
- If the workflow runs with elevated permissions → Alice effectively escalated privileges

**Decision: Hybrid model with explicit workflow identity**

```typescript
// Workflow execution identity
interface WorkflowExecutionContext {
  // Who triggered it (for audit trail)
  triggeredBy: {
    userId: string;
    triggerType: "manual" | "record_event" | "scheduled" | "workflow_chain";
  };
  
  // Whose permissions apply for actions
  executionIdentity: 
    | { type: "triggering_user"; userId: string }
    | { type: "workflow_service"; workflowId: string; permissions: PermissionGrant[] };
}
```

**Rules:**

| Trigger Type | Execution Identity | Rationale |
|--------------|-------------------|-----------|
| Manual run | Triggering user | User explicitly clicked "Run" — their intent, their permissions |
| Record event (created/updated/deleted) | Workflow service | User who created the record shouldn't control workflow's access |
| Scheduled (cron) | Workflow service | No user context exists |
| Workflow chain (workflow.run action) | Inherit parent's identity | Chain maintains original execution context |

**Workflow service identity:**
- Each workflow has an implicit "service identity" with permissions defined by the workflow's creator/admin
- When creating/editing a workflow, the admin configures which entities/records the workflow can access
- These permissions are stored as grants where `resource_type = 'workflow'` and `resource_id = workflow.id` with a special `action = 'execute_as'`
- At execution time, the workflow runs with these pre-configured permissions

**UI for workflow execution permissions:**

```
┌─────────────────────────────────────────────────────────────────┐
│  Workflow: "Send welcome email on Customer created"             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Execution Permissions (what this workflow can do when running):│
│                                                                  │
│  ✓ Read Customer records (all)                                  │
│  ✓ Create Email records (all)                                   │
│  ○ Update Customer records                                      │
│  ○ Delete any records                                           │
│                                                                  │
│  [Edit Execution Permissions]                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Why this wins:**
- Manual runs are safe: user can only do what they're allowed to do
- Event-triggered workflows are powerful: they can do what the admin configured
- Privilege escalation is prevented: a user can't create a workflow that runs with their permissions and then trick an admin into triggering it
- Audit trail is clear: we know who triggered AND whose permissions applied

**Implementation:**

```typescript
// When workflow is created/edited
async function saveWorkflowExecutionPermissions(
  workflowId: string,
  permissions: Array<{ resourceType: ResourceType; resourceId?: string; action: Action }>,
  grantedBy: string
): Promise<void> {
  // Store as permission grants with special action
  for (const perm of permissions) {
    await db.insert("permissions", {
      role_id: null,
      user_id: null, // workflow service identity
      resource_type: perm.resourceType,
      resource_id: perm.resourceId,
      action: perm.action,
      granted: true,
      // Store workflow association in conditions JSONB
      conditions: { workflow_id: workflowId },
      created_by: grantedBy,
    });
  }
}

// When workflow executes
async function getWorkflowExecutionGrants(workflowId: string): Promise<PermissionGrant[]> {
  return db.query(`
    SELECT * FROM permissions 
    WHERE conditions->>'workflow_id' = $1
    AND granted = true
  `, [workflowId]);
}
```

### 3.4 Integration with Existing Modules

#### Schema Registry Integration

```typescript
// Entity list endpoint: filter to entities user can view
app.get("/api/entities", 
  authMiddleware,
  filterListByPermission("view", "entity"),
  async (req, res) => {
    const entities = await entityService.getAll();
    const accessible = req.filterAccessible(entities);
    res.json(accessible);
  }
);

// Entity detail endpoint: check view permission
app.get("/api/entities/:id",
  authMiddleware,
  requirePermission("view", "entity"),
  async (req, res) => {
    const entity = await entityService.getById(req.params.id);
    // Apply field-level read masking
    const maskedFields = maskFields(entity.fields, req.permissionGrants, req.authSubject);
    res.json({ ...entity, fields: maskedFields });
  }
);

// Field masking helper
function maskFields(
  fields: FieldDefinition[],
  grants: PermissionGrant[],
  subject: AuthSubject
): FieldDefinition[] {
  return fields.map(field => {
    const canRead = can(subject, "read", { type: "entity.field", id: field.id }, grants);
    if (!canRead) {
      return { ...field, label: "[Restricted]", type: "text" }; // mask
    }
    return field;
  });
}
```

#### Record CRUD Integration

```typescript
// Record list: filter by entity-level read permission
app.get("/api/entities/:entityId/records",
  authMiddleware,
  requirePermission("read", "entity.record"), // checks entity-level grant
  filterListByPermission("read", "entity.record"), // for record-level grants (future)
  async (req, res) => {
    const records = await recordService.list(req.params.entityId);
    // Apply field masking to each record
    const masked = records.map(r => maskRecordFields(r, req.permissionGrants, req.authSubject));
    res.json(masked);
  }
);

// Record create: check create permission on entity
app.post("/api/entities/:entityId/records",
  authMiddleware,
  requirePermission("create", "entity.record"),
  async (req, res) => {
    // Validate field writes against field-level permissions
    const allowedData = filterWritableFields(req.body, req.permissionGrants, req.authSubject);
    const record = await recordService.create(req.params.entityId, allowedData);
    res.json(record);
  }
);
```

#### Workflow Integration

```typescript
// Workflow list: filter to workflows user can "enter"
app.get("/api/workflows",
  authMiddleware,
  filterListByPermission("enter", "workflow"),
  async (req, res) => {
    const workflows = await workflowService.getAll();
    const accessible = req.filterAccessible(workflows);
    // User only sees workflows they can enter — others are INVISIBLE
    res.json(accessible);
  }
);

// Workflow detail: check enter permission
app.get("/api/workflows/:id",
  authMiddleware,
  requirePermission("enter", "workflow"),
  async (req, res) => {
    const workflow = await workflowService.getById(req.params.id);
    res.json(workflow);
  }
);

// Workflow run: check run permission
app.post("/api/workflows/:id/run",
  authMiddleware,
  requirePermission("run", "workflow"),
  async (req, res) => {
    // Manual run: use triggering user's permissions
    const context: WorkflowExecutionContext = {
      triggeredBy: { userId: req.authSubject.userId, triggerType: "manual" },
      executionIdentity: { type: "triggering_user", userId: req.authSubject.userId },
    };
    const run = await workflowService.triggerManual(req.params.id, req.body, context);
    res.json(run);
  }
);

// Workflow edit: check edit permission
app.patch("/api/workflows/:id",
  authMiddleware,
  requirePermission("edit", "workflow"),
  async (req, res) => {
    const workflow = await workflowService.update(req.params.id, req.body);
    res.json(workflow);
  }
);

// Workflow activate/deactivate: check activate permission
app.post("/api/workflows/:id/activate",
  authMiddleware,
  requirePermission("activate", "workflow"),
  async (req, res) => {
    const workflow = await workflowService.activate(req.params.id);
    res.json(workflow);
  }
);

// Workflow run history: check view_logs permission
app.get("/api/workflows/:id/runs",
  authMiddleware,
  requirePermission("view_logs", "workflow"),
  async (req, res) => {
    const runs = await workflowRunService.listByWorkflow(req.params.id);
    res.json(runs);
  }
);
```

#### Views & Forms Integration

```typescript
// View list: filter to views user can access
app.get("/api/views",
  authMiddleware,
  filterListByPermission("view", "view"),
  async (req, res) => {
    const views = await viewService.getAll();
    const accessible = req.filterAccessible(views);
    res.json(accessible);
  }
);

// Form submission: check submit permission
app.post("/api/forms/:id/submit",
  authMiddleware,
  requirePermission("submit", "form"),
  async (req, res) => {
    // Form submission logic
  }
);
```

#### Reference Picker Integration

The reference picker must respect permissions when showing entities and fields:

```typescript
// Entity picker: only show entities user can view
app.get("/api/reference-picker/entities",
  authMiddleware,
  filterListByPermission("view", "entity"),
  async (req, res) => {
    const entities = await entityService.getAll();
    const accessible = req.filterAccessible(entities);
    res.json(accessible.map(e => ({ id: e.id, name: e.name, displayFieldKey: e.displayFieldKey })));
  }
);

// Field picker: filter fields by read permission
app.get("/api/reference-picker/entities/:id/fields",
  authMiddleware,
  requirePermission("view", "entity"),
  async (req, res) => {
    const entity = await entityService.getById(req.params.id);
    const readableFields = entity.fields.filter(f => 
      can(req.authSubject, "read", { type: "entity.field", id: f.id }, req.permissionGrants)
    );
    res.json(readableFields);
  }
);

// Record picker (for relation fields): only show records user can read
app.get("/api/reference-picker/entities/:id/records",
  authMiddleware,
  requirePermission("read", "entity.record"),
  async (req, res) => {
    const records = await recordService.list(req.params.id);
    // Apply field masking for display field
    const masked = records.map(r => maskRecordFields(r, req.permissionGrants, req.authSubject));
    res.json(masked);
  }
);
```

### 3.5 UI Layer Enforcement

**Principle:** Hide what the user can't access, don't just disable it.

```typescript
// React hook for permission checks
function usePermission() {
  const { user } = useAuth();
  const { data: grants } = useQuery(["grants", user.id], fetchGrants);
  
  return {
    can: (action: Action, resourceType: ResourceType, resourceId?: string) => {
      if (!grants) return false;
      return can(
        { userId: user.id, roleIds: user.roleIds },
        action,
        { type: resourceType, id: resourceId },
        grants
      );
    },
    
    filterList: <T extends { id: string }>(
      items: T[],
      action: Action,
      resourceType: ResourceType
    ) => {
      if (!grants) return [];
      return filterAccessible(
        { userId: user.id, roleIds: user.roleIds },
        action,
        resourceType,
        items,
        grants
      );
    },
  };
}

// Usage in navigation
function Navigation() {
  const { can, filterList } = usePermission();
  const { data: workflows } = useQuery("workflows", fetchWorkflows);
  
  // Filter workflows to only those user can enter
  const accessibleWorkflows = filterList(workflows ?? [], "enter", "workflow");
  
  return (
    <nav>
      {/* Only show Workflows nav item if user can enter at least one */}
      {accessibleWorkflows.length > 0 && (
        <NavItem href="/workflows">Workflows</NavItem>
      )}
      
      {/* Only show Admin nav item if user has admin permission */}
      {can("admin", "system") && (
        <NavItem href="/admin">Admin</NavItem>
      )}
    </nav>
  );
}

// Usage in workflow list
function WorkflowList() {
  const { can } = usePermission();
  const { data: workflows } = useQuery("workflows", fetchWorkflows);
  
  // List is already filtered by API, but double-check on client
  return (
    <ul>
      {workflows?.map(wf => (
        <li key={wf.id}>
          <Link href={`/workflows/${wf.id}`}>{wf.name}</Link>
          
          {/* Only show Run button if user can run */}
          {can("run", "workflow", wf.id) && (
            <Button onClick={() => runWorkflow(wf.id)}>Run</Button>
          )}
          
          {/* Only show Edit link if user can edit */}
          {can("edit", "workflow", wf.id) && (
            <Link href={`/workflows/${wf.id}/edit`}>Edit</Link>
          )}
          
          {/* Only show Activate toggle if user can activate */}
          {can("activate", "workflow", wf.id) && (
            <Toggle checked={wf.active} onChange={() => toggleWorkflow(wf.id)} />
          )}
        </li>
      ))}
    </ul>
  );
}
```

### 3.6 Storage: Platform Tables

Following the two-data-worlds rule from .clinerules/00-architecture.md:

- **users, roles, user_roles, permissions** are PLATFORM tables (static, known schema)
- Use the ORM with full type safety
- NOT stored as JSONB in the records table

This is consistent with how entity_definitions, field_definitions, workflow_definitions are stored.

---

## 4. Vertical Slice Plan

Each slice delivers something **runnable and demoable**. Ordered by dependency and risk.

---

### Slice AC0: Auth Foundation (Users & Sessions)
**Goal:** Users can register, log in, and have authenticated sessions.

**What becomes usable:**
- User registration endpoint
- Login endpoint returning JWT
- Auth middleware that validates JWT and populates `req.authSubject`
- Current user endpoint
- Password hashing with bcrypt

**Scope:**
- `users` table migration
- `src/auth/schemas.ts` — Zod schemas for user, login, register
- `src/auth/service.ts` — registration, login, password verification
- `src/auth/middleware.ts` — JWT validation middleware
- `src/auth/routes.ts` — Express routes
- JWT secret configuration

**Data contract:**
```typescript
const registerSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).max(100),
  displayName: z.string().min(1).max(100),
});

const loginSchema = z.object({
  email: z.string().email(),
  password: z.string(),
});

const userSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  displayName: z.string(),
  isActive: z.boolean(),
  createdAt: z.date(),
});
```

**Risk:** Low. Standard auth patterns, well-trodden ground.

**This is the FOUNDATION** — without users, there are no subjects for permission checks.

---

### Slice AC1: Roles & Assignments
**Goal:** Define roles and assign users to roles.

**What becomes usable:**
- CRUD for roles (admin only)
- Assign/unassign users to roles
- Role inheritance (single parent)
- System roles that can't be deleted (e.g., "Admin", "User")
- API to list user's effective roles (including inherited)

**Scope:**
- `roles` and `user_roles` table migrations
- `src/access/roles/schemas.ts`
- `src/access/roles/service.ts`
- `src/access/roles/routes.ts`
- Seed system roles (Admin, User)
- Admin-only middleware for role management

**Data contract:**
```typescript
const roleSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(50),
  description: z.string().optional(),
  parentRoleId: z.string().uuid().nullable(),
  isSystem: z.boolean(),
  createdAt: z.date(),
});

const assignRoleSchema = z.object({
  userId: z.string().uuid(),
  roleId: z.string().uuid(),
});
```

**Risk:** Low. Standard RBAC setup.

---

### Slice AC2: Permission Grants & Core Authorization
**Goal:** Grant permissions to roles/users and check them with `can()`.

**What becomes usable:**
- `can(subject, action, resource, grants)` pure function
- `filterAccessible()` batch variant
- Grant permissions to roles (role-based grants)
- Grant permissions to specific users (user overrides)
- Permission grant CRUD API (admin only)
- Grant loader that resolves all grants for a subject

**Scope:**
- `permissions` table migration
- `src/access/policy.ts` — the core `can()` and `filterAccessible()` functions
- `src/access/grant-loader.ts` — loads and caches grants
- `src/access/permissions/schemas.ts`
- `src/access/permissions/service.ts`
- `src/access/permissions/routes.ts`
- Comprehensive unit tests for `can()` (this is critical logic)

**Data contract:**
```typescript
const permissionGrantSchema = z.object({
  id: z.string().uuid(),
  roleId: z.string().uuid().nullable(),
  userId: z.string().uuid().nullable(),
  resourceType: z.enum([...ResourceTypes]),
  resourceId: z.string().uuid().nullable(),
  action: z.string(),
  granted: z.boolean(),
  conditions: z.unknown().nullable(),
  createdAt: z.date(),
  createdBy: z.string().uuid(),
});

const grantPermissionSchema = z.object({
  roleId: z.string().uuid().optional(),
  userId: z.string().uuid().optional(),
  resourceType: z.enum([...ResourceTypes]),
  resourceId: z.string().uuid().optional(),
  action: z.string(),
}).refine(
  data => (data.roleId !== undefined) !== (data.userId !== undefined),
  "Exactly one of roleId or userId must be provided"
);
```

**Risk:** Medium-High. The `can()` function is the security foundation of the entire platform. Must be exhaustively tested.

**This is the MOST FOUNDATIONAL slice** — the `can()` function is called by every protected endpoint.

---

### Slice AC3: Entity & Record Permissions
**Goal:** Secure the schema registry and record CRUD.

**What becomes usable:**
- Entity list filtered by "view" permission
- Entity detail requires "view" permission
- Entity edit/delete requires "edit"/"delete" permission
- Record CRUD requires entity-level "create/read/update/delete" permissions
- Field-level read masking (fields user can't read are hidden/masked)
- Unauthorized entities/records return 404 (not 403)

**Scope:**
- Integration with entity platform routes
- `requirePermission()` and `filterListByPermission()` middleware
- Field masking helper
- Record field filtering for write operations
- Tests for each permission check

**Risk:** Medium. Integration with existing module; must not break existing functionality.

---

### Slice AC4: Workflow Permissions (Primary Focus)
**Goal:** Per-workflow access control with all five permission types.

**What becomes usable:**
- Workflow list shows ONLY workflows user can "enter" (others invisible)
- Workflow detail requires "enter" permission
- Manual workflow run requires "run" permission
- Workflow edit requires "edit" permission
- Workflow activate/deactivate requires "activate" permission
- Workflow run history requires "view_logs" permission
- Workflow execution permissions (what the workflow can do when running)

**Scope:**
- Integration with workflow platform routes
- Per-workflow permission grants
- Workflow execution identity model
- Execution permission configuration UI (backend)
- Tests for each workflow permission type

**Risk:** Medium-High. This is the primary focus of the brief and must be implemented correctly.

**This is the HIGHEST PRIORITY slice** — per-workflow access control is the main requirement.

---

### Slice AC5: Views & Forms Permissions
**Goal:** Secure views and forms.

**What becomes usable:**
- View list filtered by "view" permission
- View detail requires "view" permission
- Form submission requires "submit" permission
- Reference picker respects permissions (only shows accessible entities/fields/records)

**Scope:**
- Integration with views/forms platform routes
- Reference picker permission filtering
- Tests for view/form permission checks

**Risk:** Low-Medium. Straightforward integration.

---

### Slice AC6: Admin UI for Roles & Permissions
**Goal:** Visual admin interface for managing access control.

**What becomes usable:**
- User management page (list, create, deactivate users)
- Role management page (list, create, edit, delete roles)
- User-role assignment UI
- Permission grant UI:
  - Select role or user
  - Select resource type and specific resource
  - Select actions to grant
- Permission overview: see all grants for a role or user
- Only accessible to users with "admin" system permission

**Scope:**
- `src/access/admin/` React pages
- User CRUD forms
- Role CRUD forms with parent role selector
- Permission grant form with resource picker
- Permission list/table with filters
- Admin layout and navigation

**Risk:** Medium. Complex UI with many forms and selectors.

---

### Slice AC7: Per-Workflow Permission Editor
**Goal:** Dedicated UI for configuring workflow permissions.

**What becomes usable:**
- "Permissions" tab on workflow detail page
- Grant enter/run/edit/activate/view_logs to roles or users
- Quick grant form: select role → check permissions → save
- See who has access to this workflow
- Revoke access with confirmation

**Scope:**
- Workflow permissions tab component
- Permission grant form (workflow-specific)
- Permission list for workflow
- Integration with workflow detail page

**Risk:** Low-Medium. Focused UI for a specific use case.

---

### Slice AC8: Workflow Execution Permissions UI
**Goal:** Configure what a workflow can do when it runs.

**What becomes usable:**
- "Execution Permissions" section in workflow editor
- Select which entities the workflow can read/write
- Select which record operations are allowed
- Visual indicator of workflow's execution scope
- Admin can review and approve execution permissions

**Scope:**
- Execution permissions form in workflow editor
- Entity/action selector for execution scope
- Display of current execution permissions
- Validation: execution permissions can't exceed creator's permissions (or require admin approval)

**Risk:** Medium. Security-critical UI; must prevent privilege escalation.

---

### Slice AC9: Polish & Integration Testing
**Goal:** End-to-end access control flows work correctly.

**What becomes usable:**
- Complete demo: create users → assign roles → grant permissions → verify access
- Permission inheritance works correctly through role hierarchy
- Unauthorized resources are hidden (not just disabled)
- API rejects unauthorized actions regardless of UI
- E2E tests for critical permission scenarios

**Scope:**
- E2E tests for:
  - User can only see workflows they can enter
  - User can only run workflows they have run permission for
  - Field masking hides restricted fields
  - Role inheritance grants cumulative permissions
- Error handling for permission denied
- Loading states for permission checks
- Documentation

**Risk:** Low. Integration and testing work.

---

## 5. Risk Assessment

| Slice | Risk | Why |
|-------|------|-----|
| AC0 | Low | Standard auth patterns |
| AC1 | Low | Standard RBAC setup |
| **AC2** | **High** | **Core `can()` function is security foundation** |
| AC3 | Medium | Integration with existing module |
| **AC4** | **High** | **Primary focus, must be correct** |
| AC5 | Low-Medium | Straightforward integration |
| AC6 | Medium | Complex admin UI |
| AC7 | Low-Medium | Focused UI |
| AC8 | Medium | Security-critical configuration |
| AC9 | Low | Polish and testing |

**Most foundational:** Slice AC2 (Permission Grants & Core Authorization) — the `can()` function is called by every protected endpoint in the platform. If it has bugs, security is compromised.

**Highest priority:** Slice AC4 (Workflow Permissions) — this is the primary focus of the brief. Per-workflow access control with five independent permission types is the core requirement.

**Riskiest integration:** Slice AC8 (Workflow Execution Permissions) — misconfiguration here could allow privilege escalation via workflows.

---

## 6. Open Decisions Needed

Before coding, I need your input on:

1. **Q1-Q7 from Section 2** — especially user identity source (Q1), role hierarchy (Q2), and field-level permissions (Q4)
2. **Workflow execution identity** — I recommend the hybrid model (manual = user's permissions, event/scheduled = workflow service permissions). Agree?
3. **Default permissions** — Secure by default (creator-only) for new resources? Or more permissive?
4. **404 vs 403** — Return 404 for unauthorized resources (hides existence) or 403 (clearer error messages)?
5. **Permission caching** — Cache grants per-request only, or add longer-term caching with invalidation?

---

## 7. Dependencies

### On Entity Platform
- ✅ Entity CRUD API (to secure)
- ✅ Record CRUD API (to secure)
- ✅ Schema registry (for field-level permissions)
- ✅ Reference picker (to filter by permissions)

**Minimum required before AC3:** Entity Platform Slices 0-4 (through Record CRUD).

### On Workflow Platform
- ✅ Workflow CRUD API (to secure)
- ✅ Workflow run API (to secure)
- ✅ Workflow run history API (to secure)
- ✅ Workflow execution engine (for execution identity)

**Minimum required before AC4:** Workflow Platform Slices W1, W5 (definition CRUD and execution engine).

### On Views & Forms Platform
- ✅ View/Form CRUD API (to secure)
- ✅ Reference picker component (to filter)

**Minimum required before AC5:** Views & Forms Slices VF0-VF4 (basic forms and views).

---

## 8. What I'll Build First (After Approval)

Once you approve this plan and prerequisites are in place:

1. **Slice AC0** — Auth foundation (users need to exist before we can check permissions)
2. **Slice AC1** — Roles and assignments (structure for organizing permissions)
3. **Slice AC2** — Core authorization (the `can()` function that everything depends on)

Each slice will follow the `plan-slice` skill format with detailed function signatures before coding.

---

## 9. Summary: The Authorization Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Client (React)                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  usePermission() hook                                                    │
│  ├── can(action, resourceType, resourceId) → boolean                    │
│  └── filterList(items, action, resourceType) → filtered items           │
│                                                                          │
│  Navigation: hide items user can't access                               │
│  Lists: only show accessible items                                      │
│  Actions: only show buttons for permitted actions                       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ HTTP + JWT
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           API (Express)                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  authMiddleware → validates JWT, populates req.authSubject              │
│         │                                                                │
│         ▼                                                                │
│  requirePermission(action, resourceType) → checks can(), 404 if denied │
│  filterListByPermission(action, resourceType) → attaches filter fn     │
│         │                                                                │
│         ▼                                                                │
│  Service Layer                                                           │
│  ├── Uses req.permissionGrants for additional checks                   │
│  ├── Applies field masking for read restrictions                       │
│  └── Filters writable fields for write restrictions                    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      Authorization Core (Pure Functions)                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  can(subject, action, resource, grants) → boolean                       │
│  ├── Check user-specific grants                                        │
│  ├── Check role grants (including inherited roles)                     │
│  ├── Check type-level grants (resource_id = null)                      │
│  └── Default: deny                                                     │
│                                                                          │
│  filterAccessible(subject, action, resourceType, items, grants) → T[]  │
│                                                                          │
│  canTransition(subject, fromState, toState, resource, grants) → bool   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ loads
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Permission Storage                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│  │    users     │    │    roles     │    │       permissions        │  │
│  │              │    │              │    │                          │  │
│  │ id           │    │ id           │    │ role_id OR user_id       │  │
│  │ email        │    │ name         │    │ resource_type            │  │
│  │ passwordHash │    │ parentRoleId │    │ resource_id (nullable)   │  │
│  │ displayName  │    │ isSystem     │    │ action                   │  │
│  └──────────────┘    └──────────────┘    │ granted                  │  │
│         │                   │            │ conditions (JSONB)       │  │
│         │                   │            └──────────────────────────┘  │
│         └─────────┬─────────┘                       │                  │
│                   │                                  │                  │
│                   ▼                                  │                  │
│            ┌──────────────┐                          │                  │
│            │  user_roles  │◄─────────────────────────┘                  │
│            │              │                                             │
│            │ user_id      │                                             │
│            │ role_id      │                                             │
│            └──────────────┘                                             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

**The key principles:**

1. **Single source of truth:** The `can()` function in `src/access/policy.ts` is THE authorization decision maker
2. **Defense in depth:** API enforces (authoritative), UI hides (usability)
3. **Secure by default:** No permission = no access; new resources are creator-only
4. **Principle of least privilege:** Workflow execution uses minimum necessary permissions
5. **Auditability:** All permission grants track who created them and when

---

**Awaiting your review and answers to the clarifying questions.**