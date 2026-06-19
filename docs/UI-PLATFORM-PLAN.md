# UI Platform (Application Shell) — Slice Plan

**Status:** DRAFT — awaiting approval  
**Created:** 2026-06-19  
**Author:** Planning session  
**Depends on:** All platform modules (Entity, Workflows, Views & Forms, Access Control)

---

## 1. Understanding Restatement

You're building the **unifying application shell** that sits atop four existing modules:

- **Schema Registry** — entity definitions, field definitions, reference picker
- **Workflows** — trigger/condition/action pipelines with execution engine
- **Views & Forms** — schema-driven rendering with unified DataSource interface
- **Access Control** — RBAC with `can()`/`canTransition()` pure functions

**The shell's job:** provide a coherent, permission-driven navigation and layout that serves two fundamentally different audiences from the same codebase:

1. **Builders** — people who construct the platform (define entities, build workflows, design views/forms, configure permissions)
2. **Users** — people who use what builders created (view records, fill forms, run workflows)

**The unique value we own:** capability-driven UI — what you see is determined by your permissions, not a hardcoded "builder" or "user" flag. A person can be a builder for some things and a plain user for others.

**Explicitly NOT:** a theming/white-label system, drag-and-drop dashboard composition, or multi-tenancy (initially).

---

## 2. Clarifying Questions

### Q1: Mode switching mechanism
Builders need to see both the builder workspace AND preview the end-user experience.

**Question:** How should mode switching work?

- (a) **Explicit toggle** — a "Build Mode / Use Mode" switch in the shell header; toggling changes the entire navigation and available actions
- (b) **Separate workspaces** — `/build/*` routes for builder tools, `/app/*` routes for end-user experience; builders can navigate between them
- (c) **Contextual** — builder tools appear inline where relevant (e.g., "Edit Schema" button on entity views); no explicit mode switch

*My recommendation: (b) — separate workspaces with clear URL distinction. This makes "preview as user" trivial (just navigate to `/app/*`), keeps builder tooling out of user URLs, and allows builders to bookmark/share both types of links. The shell chrome differs between workspaces.*

### Q2: Navigation generation source
Navigation must be dynamic, driven by schema + published views/forms + permissions.

**Question:** What determines the navigation structure?

- (a) **Entity-centric** — nav is a list of entities the user can access; each entity expands to show its views/forms
- (b) **Published items** — builders explicitly "publish" views/forms/workflows to navigation; unpublished items exist but aren't in nav
- (c) **Hybrid** — entities always appear (if accessible), plus explicitly published "apps" or "workspaces" that group multiple views

*My recommendation: (b) for v1 — explicit publishing gives builders control over what users see. An entity with 10 views doesn't need all 10 in nav; the builder chooses which are "navigation-worthy." Add entity-centric auto-nav later as an option.*

### Q3: Builder workspace organization
Builders have many tools: schema editor, workflow builder, form/view designers, access admin.

**Question:** How should builder tools be organized?

- (a) **Flat sidebar** — all tools listed in sidebar (Entities, Workflows, Views, Forms, Users, Roles, Permissions)
- (b) **Grouped by domain** — "Data Model" group (Entities, Fields, Relations), "Automation" group (Workflows, Triggers), "UI" group (Views, Forms), "Admin" group (Users, Roles, Permissions)
- (c) **Activity-based** — "Design" (schema, views, forms), "Automate" (workflows), "Manage" (users, permissions)

*My recommendation: (b) — domain grouping matches mental model and scales better as tools are added. Each domain group can have its own sub-navigation and breadcrumbs.*

### Q4: Empty state for new builders
A brand-new builder sees an empty platform.

**Question:** What's the onboarding experience?

- (a) **Guided tour** — step-by-step wizard: create first entity → add fields → create a view → invite users
- (b) **Template library** — pre-built templates (CRM, Project Management, Inventory) that bootstrap entities/workflows/views
- (c) **Empty workspace with hints** — show empty states with "Create your first entity" CTAs and links to docs

*My recommendation: (c) for v1 with (a) as enhancement. Empty states with clear CTAs are low-effort and effective. Guided tour adds complexity but can come later. Templates are a separate feature.*

### Q5: Breadcrumb and context structure
Users need to know where they are in a deep hierarchy.

**Question:** How deep can the hierarchy get, and how do we show it?

- (a) **Flat with breadcrumbs** — `/app/invoices/all` shows "Home > Invoices > All Invoices"; max 3-4 levels
- (b) **Nested sidebar** — sidebar shows hierarchy (Entity > View > Record); can be deep but sidebar gets complex
- (c) **Hybrid** — sidebar shows top 2 levels, breadcrumbs show full path

*My recommendation: (c) — sidebar stays clean (top 2 levels: workspace + domain), breadcrumbs handle depth (entity > view > record > field). This is standard SaaS pattern.*

### Q6: Route guards and unauthorized access
When a user navigates to something they can't access.

**Question:** What's the UX for unauthorized access?

- (a) **Redirect to home** — silently redirect to home page with no explanation
- (b) **403 page** — show "You don't have access to this" with option to go home
- (c) **404 page** — show "Not found" (hides existence of resource)

*My recommendation: (b) for direct navigation (typing URL), (c) for API responses. If a user clicks a link that shouldn't have been visible, that's a bug. If they type a URL, tell them it exists but they can't access it. API returns 404 to prevent enumeration.*

### Q7: State management approach
The shell needs to manage auth state, permissions, navigation, and mode.

**Question:** What state management approach?

- (a) **React Query only** — all state is server state, fetched and cached via React Query; no client state library
- (b) **React Query + Zustand** — React Query for server state, Zustand for client state (auth context, UI preferences, mode)
- (c) **React Query + Context** — React Query for server state, React Context for auth/permissions

*My recommendation: (b) — React Query for server state (entities, views, permissions), Zustand for client state (current mode, sidebar collapsed, breadcrumbs). Zustand is lighter than Redux, has good TypeScript support, and doesn't need providers. Context re-renders too aggressively for permission checks.*

---

## 3. Architectural Decisions

### 3.1 Dual Workspace Architecture

**Decision:** Two distinct workspaces with separate URL prefixes and chrome, sharing core components.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Application Shell                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────┐    ┌─────────────────────────────┐    │
│  │      Builder Workspace      │    │       User Workspace        │    │
│  │      /build/*               │    │       /app/*                │    │
│  ├─────────────────────────────┤    ├─────────────────────────────┤    │
│  │                             │    │                             │    │
│  │  • Schema Editor            │    │  • Published Views          │    │
│  │  • Workflow Builder         │    │  • Published Forms          │    │
│  │  • View/Form Designers      │    │  • Runnable Workflows       │    │
│  │  • Access Admin             │    │  • Record CRUD              │    │
│  │  • Preview Mode             │    │                             │    │
│  │                             │    │                             │    │
│  │  Chrome: tools, edit        │    │  Chrome: clean, app-like    │    │
│  │  affordances visible        │    │  no edit affordances        │    │
│  │                             │    │                             │    │
│  └─────────────────────────────┘    └─────────────────────────────┘    │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Shared Components                             │   │
│  │                                                                  │   │
│  │  • FormRenderer (edit mode vs read-only mode)                   │   │
│  │  • ViewRenderer (with/without column config)                    │   │
│  │  • ReferencePicker (builder sees config, user sees selection)   │   │
│  │  • RecordPicker (same component, different context)             │   │
│  │  • FieldRenderer (same inputs, different affordances)           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

**What differs between workspaces:**

| Aspect | Builder Workspace | User Workspace |
|--------|-------------------|----------------|
| URL prefix | `/build/*` | `/app/*` |
| Navigation | Domain-grouped tools | Published views/forms/workflows |
| Edit affordances | Visible (edit schema, configure columns) | Hidden |
| Actions | Create/edit/delete definitions | Create/edit/delete records |
| Empty states | "Create your first entity" | "No items available" |
| Preview | "Preview as user" button | N/A |

**What's shared:**
- Core rendering components (FormRenderer, ViewRenderer, FieldRenderer)
- Data fetching hooks (useEntity, useRecords, usePermissions)
- Permission checking (useCan hook wrapping `can()`)
- Design tokens and base UI components

**Tradeoffs:**
- Clear separation of concerns — builder tooling never leaks into user experience
- URL-based mode switching makes "preview as user" trivial (navigate to `/app/*`)
- Shared components reduce duplication; mode-specific behavior via props/context
- Builders can be users too — same person might build workflows and use the CRM views

### 3.2 Permission-Driven Navigation

**Decision:** Navigation is generated at runtime from published items filtered by user permissions.

```typescript
// Navigation item types
interface NavItem {
  id: string;
  label: string;
  icon?: string;
  href: string;
  children?: NavItem[];
  
  // Permission requirements (item hidden if not met)
  requiredPermission?: {
    action: PermissionAction;
    resourceType: ResourceType;
    resourceId?: string;
  };
}

// Navigation sources
interface NavigationSource {
  // Get nav items from this source
  getItems(subject: AuthSubject): Promise<NavItem[]>;
}

// Entity navigation source (builder workspace)
class EntityNavSource implements NavigationSource {
  async getItems(subject: AuthSubject): Promise<NavItem[]> {
    const entities = await this.schemaRegistry.getAll();
    return entities
      .filter(e => can(subject, 'view', 'entity_definition', e.id, grants))
      .map(e => ({
        id: e.id,
        label: e.name,
        href: `/build/entities/${e.id}`,
        requiredPermission: { action: 'view', resourceType: 'entity_definition', resourceId: e.id }
      }));
  }
}

// Published views navigation source (user workspace)
class PublishedViewsNavSource implements NavigationSource {
  async getItems(subject: AuthSubject): Promise<NavItem[]> {
    const views = await this.viewRepo.getPublished();
    return views
      .filter(v => can(subject, 'view', 'view_definition', v.id, grants))
      .map(v => ({
        id: v.id,
        label: v.name,
        href: `/app/views/${v.id}`,
        requiredPermission: { action: 'view', resourceType: 'view_definition', resourceId: v.id }
      }));
  }
}

// Navigation generator
class NavigationGenerator {
  constructor(private sources: NavigationSource[]) {}
  
  async generate(subject: AuthSubject, workspace: 'build' | 'app'): Promise<NavItem[]> {
    const relevantSources = this.sources.filter(s => s.workspace === workspace);
    const allItems = await Promise.all(relevantSources.map(s => s.getItems(subject)));
    return allItems.flat();
  }
}
```

**Key principles:**
1. **Hide, don't disable** — if user lacks permission, the nav item is absent (not grayed out)
2. **Server-authoritative** — API enforces permissions; nav hiding is UX, not security
3. **Cached per session** — nav regenerated on login and when permissions change (via React Query invalidation)
4. **Published flag** — views/forms must be explicitly published to appear in user workspace nav

### 3.3 Routing Structure

**Decision:** Hierarchical routes with workspace prefix and permission guards.

```
/                                    → Redirect based on role (builder → /build, user → /app)
/login                               → Login page
/logout                              → Logout handler

/build                               → Builder workspace root (redirect to first accessible section)
/build/entities                      → Entity list
/build/entities/:entityId            → Entity detail (fields, relations)
/build/entities/:entityId/fields     → Field management
/build/entities/:entityId/records    → Record browser (for testing)
/build/workflows                     → Workflow list
/build/workflows/:workflowId         → Workflow editor (trigger/conditions/actions)
/build/workflows/:workflowId/runs    → Workflow run history
/build/views                         → View definition list
/build/views/:viewId                 → View designer (column config, filters)
/build/forms                         → Form definition list
/build/forms/:formId                 → Form designer (field config, grouping)
/build/admin                         → Admin section
/build/admin/users                   → User management
/build/admin/roles                   → Role management
/build/admin/permissions             → Permission grants

/app                                 → User workspace root (redirect to first accessible item)
/app/views/:viewId                   → Published view (table/list)
/app/views/:viewId/:recordId         → Record detail (from view)
/app/forms/:formId                   → Published form (create/edit)
/app/forms/:formId/:recordId         → Edit form for specific record
/app/workflows/:workflowId/run       → Manual workflow input form
/app/workflows/:workflowId/status    → Workflow run status (if permitted)
```

**Route guards:**

```typescript
// Route guard component
interface RouteGuardProps {
  action: PermissionAction;
  resourceType: ResourceType;
  resourceIdParam?: string; // URL param name for resource ID
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

function RouteGuard({ action, resourceType, resourceIdParam, children, fallback }: RouteGuardProps) {
  const { resourceId } = useParams();
  const { can, isLoading } = usePermission();
  
  if (isLoading) return <LoadingSpinner />;
  
  const id = resourceIdParam ? resourceId : undefined;
  if (!can(action, resourceType, id)) {
    return fallback ?? <NotFound />; // 404 for unauthorized
  }
  
  return <>{children}</>;
}

// Usage in route config
{
  path: '/build/entities/:entityId',
  element: (
    <RouteGuard action="view" resourceType="entity_definition" resourceIdParam="entityId">
      <EntityDetailPage />
    </RouteGuard>
  )
}
```

**Tradeoffs:**
- Workspace prefix (`/build`, `/app`) makes mode explicit in URLs
- Resource IDs in URLs enable deep linking and bookmarking
- Route guards provide defense-in-depth (API also enforces)
- 404 for unauthorized prevents resource enumeration

### 3.4 Shared Components with Mode Context

**Decision:** Components accept a `mode` prop that controls edit affordances.

```typescript
// Mode context
type WorkspaceMode = 'build' | 'use';

interface ModeContextValue {
  mode: WorkspaceMode;
  isBuilder: boolean; // can access builder workspace at all
  canEdit: (resourceType: ResourceType, resourceId?: string) => boolean;
  canConfigure: (resourceType: ResourceType, resourceId?: string) => boolean;
}

const ModeContext = createContext<ModeContextValue>(/* ... */);

function useMode() {
  return useContext(ModeContext);
}

// FormRenderer with mode awareness
interface FormRendererProps {
  dataSource: DataSource;
  recordId?: string;
  onSubmit?: (data: unknown) => void;
}

function FormRenderer({ dataSource, recordId, onSubmit }: FormRendererProps) {
  const { mode, canEdit } = useMode();
  const schema = dataSource.getSchema();
  
  return (
    <form onSubmit={/* ... */}>
      {schema.map(field => (
        <FieldRenderer
          key={field.key}
          field={field}
          readOnly={mode === 'use' && !canEdit('record', recordId)}
          showConfigButton={mode === 'build'} // "Configure field" button in build mode
        />
      ))}
      {mode === 'build' && (
        <FormConfigPanel /> // Field ordering, visibility, grouping
      )}
      <SubmitButton />
    </form>
  );
}

// ViewRenderer with mode awareness
interface ViewRendererProps {
  dataSource: DataSource;
  viewDefinition?: ViewDefinition;
}

function ViewRenderer({ dataSource, viewDefinition }: ViewRendererProps) {
  const { mode, canConfigure } = useMode();
  
  return (
    <div>
      {mode === 'build' && canConfigure('view_definition', viewDefinition?.id) && (
        <ColumnConfigPanel /> // Add/remove/reorder columns
      )}
      <TableView
        columns={viewDefinition?.columns ?? defaultColumns}
        data={/* ... */}
        onRowClick={/* navigate to detail */}
      />
    </div>
  );
}
```

**What mode controls:**
- **Edit affordances** — "Edit Schema", "Configure Columns", "Add Field" buttons
- **Configuration panels** — column config, form field config, workflow editor
- **Inline actions** — "Create Entity", "Create Workflow" buttons
- **Preview capability** — "Preview as User" button in build mode

**What mode does NOT control:**
- **Data access** — always enforced by API permissions
- **Record CRUD** — users can create/edit records in "use" mode if permitted
- **Core rendering** — same FieldRenderer, same TableView, same form inputs

### 3.5 Preview as End User

**Decision:** Builders can preview the user experience by navigating to `/app/*` routes.

```typescript
// Preview button in builder workspace header
function PreviewButton() {
  const { mode } = useMode();
  
  if (mode !== 'build') return null;
  
  return (
    <Link to="/app" className="preview-button">
      <EyeIcon />
      Preview as User
    </Link>
  );
}

// The preview uses the SAME permissions as the builder
// (no special "preview mode" — just navigate to user workspace)
// If the builder has no user-facing permissions, they see empty states
// This is intentional — builders should configure their own access

// Optional: "Preview as specific role" for admins
function PreviewAsRoleButton() {
  const [previewRole, setPreviewRole] = useState<Role | null>(null);
  
  // Admin-only: temporarily view as a different role
  // Implemented by passing a different subject to permission checks
  // Stored in session, not persisted
  
  return (
    <Dropdown>
      <DropdownItem onClick={() => setPreviewRole(null)}>
        View as myself
      </DropdownItem>
      {roles.map(role => (
        <DropdownItem key={role.id} onClick={() => setPreviewRole(role)}>
          View as {role.name}
        </DropdownItem>
      ))}
    </Dropdown>
  );
}
```

**How it works:**
1. Builder clicks "Preview as User" → navigates to `/app/*`
2. Shell renders user workspace chrome (clean, no edit affordances)
3. Navigation shows only published items the builder has permission to access
4. Builder sees exactly what an end user with their permissions would see
5. "Back to Builder" button returns to `/build/*`

**Admin enhancement:** "Preview as Role" lets admins see what a specific role would see, useful for testing permission configurations.

### 3.6 State Management

**Decision:** React Query for server state, Zustand for client state.

```typescript
// Server state (React Query)
// Entities, views, forms, workflows, records, permissions

function useEntities() {
  return useQuery({
    queryKey: ['entities'],
    queryFn: () => api.get('/entities'),
  });
}

function usePermissions() {
  return useQuery({
    queryKey: ['permissions'],
    queryFn: () => api.get('/permissions/me'),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
}

// Client state (Zustand)
// UI preferences, current mode, sidebar state

interface ShellState {
  mode: 'build' | 'use';
  sidebarCollapsed: boolean;
  breadcrumbs: Breadcrumb[];
  
  setMode: (mode: 'build' | 'use') => void;
  toggleSidebar: () => void;
  setBreadcrumbs: (breadcrumbs: Breadcrumb[]) => void;
}

const useShellStore = create<ShellState>((set) => ({
  mode: 'build',
  sidebarCollapsed: false,
  breadcrumbs: [],
  
  setMode: (mode) => set({ mode }),
  toggleSidebar: () => set((state) => ({ sidebarCollapsed: !state.sidebarCollapsed })),
  setBreadcrumbs: (breadcrumbs) => set({ breadcrumbs }),
}));

// Permission hook (combines server state with pure can() function)
function useCan() {
  const { data: grants, isLoading } = usePermissions();
  
  const can = useCallback(
    (action: PermissionAction, resourceType: ResourceType, resourceId?: string) => {
      if (!grants) return false;
      return canFunction(
        { grants },
        action,
        resourceType,
        resourceId
      );
    },
    [grants]
  );
  
  return { can, isLoading };
}
```

**Tradeoffs:**
- React Query handles caching, refetching, optimistic updates for server state
- Zustand is lightweight (no providers, minimal re-renders) for client state
- Permission checks use the SAME pure `can()` function as the backend
- Grants fetched once per session, invalidated on permission changes

### 3.7 Layout and Chrome

**Decision:** Responsive shell with sidebar, topbar, and content area.

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Topbar                                                                  │
│  ┌─────────┐ ┌─────────────────────────────────────┐ ┌───────────────┐ │
│  │ Logo    │ │ Breadcrumbs: Home > Entities > Invoice │ │ User Menu   │ │
│  │         │ │                                     │ │ │ Preview Btn │ │
│  └─────────┘ └─────────────────────────────────────┘ └───────────────┘ │
├─────────────────────────────────────────────────────────────────────────┤
│  Sidebar        │  Content Area                                          │
│  ┌────────────┐ │  ┌─────────────────────────────────────────────────┐ │
│  │ Data Model │ │  │                                                 │ │
│  │  Entities  │ │  │  Page content goes here                         │ │
│  │  Fields    │ │  │                                                 │ │
│  │            │ │  │  (FormRenderer, ViewRenderer, WorkflowBuilder)  │ │
│  │ Automation │ │  │                                                 │ │
│  │  Workflows │ │  │                                                 │ │
│  │            │ │  │                                                 │ │
│  │ UI         │ │  │                                                 │ │
│  │  Views     │ │  │                                                 │ │
│  │  Forms     │ │  │                                                 │ │
│  │            │ │  │                                                 │ │
│  │ Admin      │ │  │                                                 │ │
│  │  Users     │ │  │                                                 │ │
│  │  Roles     │ │  │                                                 │ │
│  └────────────┘ │  └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

**Responsive behavior:**
- Desktop: sidebar visible, full breadcrumbs
- Tablet: sidebar collapsible to icons, breadcrumbs truncated
- Mobile: sidebar hidden (hamburger menu), simplified breadcrumbs

**Chrome differences:**

| Element | Builder Workspace | User Workspace |
|---------|-------------------|----------------|
| Sidebar | Domain-grouped tools | Published items only |
| Topbar | "Preview as User" button | Clean (no preview) |
| Page headers | "Edit", "Configure" actions | "Create", "Run" actions |
| Empty states | "Create your first..." | "No items available" |

---

## 4. Vertical Slice Plan

Each slice delivers something **runnable and demoable**. Ordered by dependency and risk.

---

### Slice UI0: Shell Foundation & Auth Integration
**Goal:** Basic shell layout with login/logout and auth state management.

**What becomes usable:**
- App shell with sidebar, topbar, content area
- Login page with email/password
- JWT token management (access + refresh)
- Auth state persisted across page reloads
- Logout clears session and redirects to login
- Protected routes redirect to login if unauthenticated

**Scope:**
- `src/shell/layout/Shell.tsx` (sidebar + topbar + content)
- `src/shell/layout/Sidebar.tsx`
- `src/shell/layout/Topbar.tsx`
- `src/shell/auth/LoginPage.tsx`
- `src/shell/auth/useAuth.ts` (auth state hook)
- `src/shell/auth/authStore.ts` (Zustand store)
- `src/shell/auth/apiClient.ts` (axios with JWT interceptors)
- Route protection wrapper

**Risk:** Low. Standard auth patterns.

---

### Slice UI1: Permission System Integration
**Goal:** Shell consumes permission grants and exposes `useCan()` hook.

**What becomes usable:**
- Permissions fetched on login and cached
- `useCan(action, resourceType, resourceId)` hook
- `usePermissionFilter(items, action, resourceType)` hook for filtering lists
- Route guard component that shows 404 for unauthorized access
- Permission invalidation on grant changes

**Scope:**
- `src/shell/permissions/useCan.ts`
- `src/shell/permissions/usePermissionFilter.ts`
- `src/shell/permissions/RouteGuard.tsx`
- `src/shell/permissions/permissionStore.ts`
- Integration with `can()` pure function from access module

**Risk:** Medium. Must correctly integrate with the pure `can()` function and handle loading states.

**This is a FOUNDATIONAL slice** — every subsequent slice depends on permission checks.

---

### Slice UI2: Dual Workspace Routing
**Goal:** Separate `/build/*` and `/app/*` workspaces with mode switching.

**What becomes usable:**
- URL-based workspace selection (`/build/*` vs `/app/*`)
- Mode context (`useMode()` hook)
- Workspace-specific chrome (sidebar content, topbar buttons)
- "Preview as User" button in builder workspace
- "Back to Builder" button when previewing
- Redirect from `/` based on user's accessible workspaces

**Scope:**
- `src/shell/workspace/WorkspaceProvider.tsx`
- `src/shell/workspace/useMode.ts`
- `src/shell/workspace/BuilderWorkspace.tsx`
- `src/shell/workspace/UserWorkspace.tsx`
- Route configuration with workspace prefixes
- Mode-aware sidebar rendering

**Risk:** Low-Medium. Routing is straightforward; mode context needs careful design.

---

### Slice UI3: Dynamic Navigation Generation
**Goal:** Navigation generated from published items filtered by permissions.

**What becomes usable:**
- Builder sidebar shows entities, workflows, views, forms the user can access
- User sidebar shows published views, forms, workflows the user can access
- Nav items hidden (not disabled) when user lacks permission
- Nav updates when permissions change (React Query invalidation)
- Active item highlighting based on current route

**Scope:**
- `src/shell/navigation/NavigationGenerator.ts`
- `src/shell/navigation/sources/EntityNavSource.ts`
- `src/shell/navigation/sources/WorkflowNavSource.ts`
- `src/shell/navigation/sources/ViewNavSource.ts`
- `src/shell/navigation/sources/FormNavSource.ts`
- `src/shell/navigation/NavigationSidebar.tsx`
- `src/shell/navigation/useNavigation.ts`

**Risk:** Medium. Multiple navigation sources with permission filtering.

---

### Slice UI4: Builder Workspace — Entity Management
**Goal:** Builder can view and manage entities through the shell.

**What becomes usable:**
- Entity list page at `/build/entities`
- Entity detail page at `/build/entities/:entityId`
- Field management within entity detail
- "Create Entity" button (if permitted)
- Navigation to entity records for testing
- Breadcrumbs: Builder > Data Model > Entities > [Entity Name]

**Scope:**
- `src/shell/pages/build/EntityListPage.tsx`
- `src/shell/pages/build/EntityDetailPage.tsx`
- Integration with existing entity platform components
- Route guards for entity management permissions

**Risk:** Low. Wrapping existing components in shell pages.

---

### Slice UI5: Builder Workspace — Workflow Management
**Goal:** Builder can view and manage workflows through the shell.

**What becomes usable:**
- Workflow list page at `/build/workflows`
- Workflow editor page at `/build/workflows/:workflowId`
- Workflow run history at `/build/workflows/:workflowId/runs`
- "Create Workflow" button (if permitted)
- Breadcrumbs: Builder > Automation > Workflows > [Workflow Name]

**Scope:**
- `src/shell/pages/build/WorkflowListPage.tsx`
- `src/shell/pages/build/WorkflowDetailPage.tsx`
- `src/shell/pages/build/WorkflowRunsPage.tsx`
- Integration with existing workflow platform components
- Route guards for workflow permissions

**Risk:** Low. Wrapping existing components.

---

### Slice UI6: Builder Workspace — View & Form Designers
**Goal:** Builder can design views and forms through the shell.

**What becomes usable:**
- View definition list at `/build/views`
- View designer at `/build/views/:viewId` (column config, filters)
- Form definition list at `/build/forms`
- Form designer at `/build/forms/:formId` (field config, grouping)
- "Publish" button to make views/forms available in user workspace
- Breadcrumbs: Builder > UI > Views > [View Name]

**Scope:**
- `src/shell/pages/build/ViewListPage.tsx`
- `src/shell/pages/build/ViewDesignerPage.tsx`
- `src/shell/pages/build/FormListPage.tsx`
- `src/shell/pages/build/FormDesignerPage.tsx`
- Publish/unpublish functionality
- Integration with existing views/forms platform components

**Risk:** Low-Medium. Publish workflow adds some complexity.

---

### Slice UI7: Builder Workspace — Access Admin
**Goal:** Builder can manage users, roles, and permissions through the shell.

**What becomes usable:**
- User management at `/build/admin/users`
- Role management at `/build/admin/roles`
- Permission grants at `/build/admin/permissions`
- Per-workflow permission editor (integration with AC7)
- Only accessible to users with admin system permission
- Breadcrumbs: Builder > Admin > Users

**Scope:**
- `src/shell/pages/build/admin/UserListPage.tsx`
- `src/shell/pages/build/admin/UserDetailPage.tsx`
- `src/shell/pages/build/admin/RoleListPage.tsx`
- `src/shell/pages/build/admin/PermissionGrantsPage.tsx`
- Integration with existing access control admin components
- Admin-only route guards

**Risk:** Low-Medium. Admin UI is complex but well-scoped.

---

### Slice UI8: User Workspace — Views & Records
**Goal:** Users can access published views and interact with records.

**What becomes usable:**
- Published view list at `/app/views` (or redirect to first view)
- Table view at `/app/views/:viewId`
- Record detail at `/app/views/:viewId/:recordId`
- Create record via published form
- Edit record via published form
- Navigation shows only published, accessible views
- Breadcrumbs: Home > [View Name] > [Record Name]

**Scope:**
- `src/shell/pages/app/ViewListPage.tsx`
- `src/shell/pages/app/TableViewPage.tsx`
- `src/shell/pages/app/RecordDetailPage.tsx`
- `src/shell/pages/app/RecordFormPage.tsx`
- Integration with existing views/forms rendering
- Route guards for view/record permissions

**Risk:** Low-Medium. Reusing existing rendering components.

**This is a KEY INTEGRATION slice** — demonstrates the user experience.

---

### Slice UI9: User Workspace — Workflow Execution
**Goal:** Users can run permitted workflows and see run status.

**What becomes usable:**
- Runnable workflow list at `/app/workflows`
- Manual workflow input form at `/app/workflows/:workflowId/run`
- Workflow run status at `/app/workflows/:workflowId/status` (if permitted)
- Only shows workflows user has "enter" permission for
- "Run" button requires "run" permission
- Run status requires "view_logs" permission

**Scope:**
- `src/shell/pages/app/WorkflowListPage.tsx`
- `src/shell/pages/app/WorkflowRunPage.tsx`
- `src/shell/pages/app/WorkflowStatusPage.tsx`
- Integration with workflow execution API
- Permission guards for enter/run/view_logs

**Risk:** Medium. Cross-module integration with fine-grained workflow permissions.

---

### Slice UI10: Preview Mode & Admin Enhancements
**Goal:** Builders can preview as specific roles; admin tools for permission testing.

**What becomes usable:**
- "Preview as Role" dropdown (admin only)
- Temporarily view app as a different role
- Permission matrix view (what each role can access)
- "Test permissions" tool (select user, see their effective permissions)
- Clear indicator when in preview mode

**Scope:**
- `src/shell/preview/PreviewAsRole.tsx`
- `src/shell/preview/previewStore.ts`
- `src/shell/pages/build/admin/PermissionMatrixPage.tsx`
- `src/shell/pages/build/admin/TestPermissionsPage.tsx`
- Preview mode indicator in topbar

**Risk:** Low-Medium. Preview mode needs careful state management to avoid confusion.

---

### Slice UI11: Empty States & Onboarding
**Goal:** Clear empty states for new builders and users with limited permissions.

**What becomes usable:**
- Builder empty state: "Create your first entity" with CTA
- User empty state: "No items available" with explanation
- Workflow empty state: "No workflows configured"
- Permission empty state: "Contact admin for access"
- Helpful hints and links to documentation
- Graceful handling of "all nav items hidden" scenario

**Scope:**
- `src/shell/empty/BuilderEmptyState.tsx`
- `src/shell/empty/UserEmptyState.tsx`
- `src/shell/empty/NoPermissionsEmptyState.tsx`
- Empty state detection logic
- CTA components

**Risk:** Low. UI polish work.

---

### Slice UI12: Responsive Design & Polish
**Goal:** Shell works well on tablet and mobile; overall polish.

**What becomes usable:**
- Responsive sidebar (collapsible on tablet, hidden on mobile)
- Mobile-friendly topbar with hamburger menu
- Touch-friendly interactions
- Loading states throughout
- Error boundaries and error pages
- Keyboard navigation
- Accessibility improvements (ARIA labels, focus management)

**Scope:**
- Responsive CSS for shell components
- Mobile sidebar toggle
- Loading skeleton components
- Error boundary components
- Accessibility audit and fixes

**Risk:** Low. Polish and responsive work.

---

## 5. Risk Assessment

| Slice | Risk | Why |
|-------|------|-----|
| UI0 | Low | Standard auth patterns |
| **UI1** | **Medium-High** | **Permission integration is foundational** |
| UI2 | Low-Medium | Mode context design |
| **UI3** | **Medium** | **Multiple nav sources with permission filtering** |
| UI4 | Low | Wrapping existing components |
| UI5 | Low | Wrapping existing components |
| UI6 | Low-Medium | Publish workflow |
| UI7 | Low-Medium | Admin UI complexity |
| **UI8** | **Medium** | **Key user experience integration** |
| **UI9** | **Medium** | **Workflow permission integration** |
| UI10 | Low-Medium | Preview state management |
| UI11 | Low | UI polish |
| UI12 | Low | Responsive polish |

**Most foundational:** Slice UI1 (Permission System Integration) — the `useCan()` hook and route guards are used by every subsequent slice. If permission checks don't work correctly, the entire shell is insecure.

**Riskiest integration:** Slice UI9 (Workflow Execution) — fine-grained workflow permissions (enter/run/view_logs) must be correctly enforced at both navigation and action levels.

**Key user experience:** Slice UI8 (User Workspace — Views & Records) — this is what end users see daily. It must be clean, fast, and intuitive.

---

## 6. Dependencies

### On Access Control Platform
- ✅ Auth infrastructure (AC0) — users, JWT, sessions
- ✅ Roles and permissions (AC1) — fixed roles, permission grants
- ✅ Policy functions (AC2) — pure `can()` function
- ✅ Access middleware (AC3) — route protection

**Minimum required before UI0:** Access Control Slices AC0-AC2.

### On Entity Platform
- ✅ Entity CRUD API (for navigation and builder workspace)
- ✅ Schema registry (for entity/field management)
- ✅ Reference picker (reused in designers)

**Minimum required before UI4:** Entity Platform Slices 1-6.

### On Workflow Platform
- ✅ Workflow CRUD API (for navigation and builder workspace)
- ✅ Workflow execution API (for user workspace)
- ✅ Run history API (for status views)

**Minimum required before UI5:** Workflow Platform Slices W1, W5.
**Minimum required before UI9:** Workflow Platform Slices W1, W5, W7, W8.

### On Views & Forms Platform
- ✅ View/Form CRUD API (for navigation and designers)
- ✅ Form/View renderers (for user workspace)
- ✅ Record picker (reused in forms)

**Minimum required before UI6:** Views & Forms Slices VF0-VF7.
**Minimum required before UI8:** Views & Forms Slices VF0-VF7.

---

## 7. Open Decisions Needed

Before coding, I need your input on:

1. **Q1-Q7 from Section 2** — especially mode switching (Q1), navigation generation (Q2), and state management (Q7)
2. **Published flag** — Should views/forms require explicit publishing to appear in user workspace? Or auto-publish on creation?
3. **Preview as role** — Is this admin-only feature needed for v1, or defer?
4. **Mobile support** — Full responsive support in v1, or desktop-first with basic mobile?
5. **Navigation depth** — Maximum breadcrumb depth before truncation? (Recommend 4 levels)

---

## 8. What I'll Build First (After Approval)

Once you approve this plan and prerequisites are in place:

1. **Slice UI0** — Shell foundation with auth (login/logout, layout)
2. **Slice UI1** — Permission integration (`useCan()`, route guards)
3. **Slice UI2** — Dual workspace routing (build vs use mode)

Each slice will follow the `plan-slice` skill format with detailed function signatures before coding.

---

## 9. Summary: The Shell Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Application Shell                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Workspace Provider                            │   │
│  │                                                                  │   │
│  │  • Mode context (build vs use)                                  │   │
│  │  • Workspace-specific chrome                                    │   │
│  │  • Preview capability                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                    │                                     │
│              ┌─────────────────────┼─────────────────────┐              │
│              │                     │                     │              │
│              ▼                     ▼                     ▼              │
│  ┌───────────────────┐ ┌───────────────────┐ ┌───────────────────┐    │
│  │   Navigation      │ │   Permissions     │ │   State           │    │
│  │   Generator       │ │   Integration     │ │   Management      │    │
│  │                   │ │                   │ │                   │    │
│  │ • Entity source   │ │ • useCan() hook   │ │ • React Query     │    │
│  │ • Workflow source │ │ • Route guards    │ │   (server state)  │    │
│  │ • View source     │ │ • List filtering  │ │ • Zustand         │    │
│  │ • Form source     │ │                   │ │   (client state)  │    │
│  └───────────────────┘ └───────────────────┘ └───────────────────┘    │
│              │                     │                     │              │
│              └─────────────────────┼─────────────────────┘              │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Shared Components                             │   │
│  │                                                                  │   │
│  │  • FormRenderer (mode-aware)                                    │   │
│  │  • ViewRenderer (mode-aware)                                    │   │
│  │  • FieldRenderer (shared inputs)                                │   │
│  │  • ReferencePicker (shared field selection)                     │   │
│  │  • RecordPicker (shared record selection)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Platform Modules                              │   │
│  │                                                                  │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐ │   │
│  │  │   Entity    │ │  Workflows  │ │ Views/Forms │ │  Access   │ │   │
│  │  │  Platform   │ │  Platform   │ │  Platform   │ │  Control  │ │   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘ └───────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

**The key principles:**

1. **Capability-driven UI** — what you see is determined by your permissions, not a hardcoded role flag
2. **Dual workspaces** — builders and users have separate URL spaces with appropriate chrome
3. **Hide, don't disable** — unauthorized items are absent, not grayed out
4. **Shared components** — same FormRenderer, ViewRenderer, FieldRenderer in both workspaces
5. **Server-authoritative** — API enforces permissions; UI hiding is UX, not security
6. **Preview capability** — builders can see exactly what users see by navigating to `/app/*`

---

**Awaiting your review and answers to the clarifying questions.**