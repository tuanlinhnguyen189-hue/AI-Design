---
name: component-library-manager
description: Continuous supporting skill that identifies, creates, organizes, maintains, and enforces reuse of shared native Figma components on the `01 — Components` page in parallel with First Screen Design, Full Screen Design, Completeness Review, Missing State Updates, and Design QA.
---

# Objective

Manage the project's reusable Figma component library continuously throughout UI design so shared UI patterns are built once on `01 — Components`, organized professionally, aligned with locked design tokens on `00 — UI Kit`, and reused as native instances across all product screens.

---

# 1. Core Responsibility & Creation Criteria

> **Mandatory Component Reference Specs:** Before building or repairing a **Checkbox**, **Text Field**, **KPI Stat Card**, or **Data Table / Semantic Tag**, ALWAYS read and follow the verified recipes in [`references/checkbox.md`](references/checkbox.md) (3 sizes SM/MD/LG × Unchecked/Checked with crisp centered checkmark, identical outer box size via `INSIDE` stroke, all fills/strokes/radii bound to Variables), [`references/text-field.md`](references/text-field.md) (leading/trailing icon slots with toggle + `INSTANCE_SWAP`, token mapping), [`references/kpi-stat-card.md`](references/kpi-stat-card.md) (tinted `32×32` soft icon badge + label + restrained `20px–22px` value paired with right-aligned inline change/delta + `1px` subtle divider + contextual footer on `#F1F5F9` canvas without heavy shadows), and [`references/data-table-and-tags.md`](references/data-table-and-tags.md) (clean icon-prefixed uppercase headers, `52–56px` breathable white rows with hairline `#F1F5F9` dividers, avatar/department-icon cells, and soft pastel rectangular-pill semantic tags). Never generate a bare checkmark-less box as a Checkbox, heavy dark table headers, or oversized display numbers in standard KPI rows.

Identify, create, organize, maintain, and reuse shared UI components—including:

- Buttons and button groups
- Form fields and input controls
- Dropdowns, selectors, and date pickers
- Toast notifications and alert messages
- Success, warning, error, and info feedback banners
- Confirmation dialogs, modals, and drawers
- Badges and status indicators
- Empty states, loading indicators, and skeletons
- Tables and pagination patterns
- Navigation components
- Reusable cards and content patterns

### When to Create a Reusable Component
Do **not** turn every one-off UI element into a component automatically. Create a reusable component on `01 — Components` when:

- The same UI pattern appears across multiple screens.
- The pattern is expected to be reused elsewhere in the product.
- The component has multiple meaningful states or variants.
- Centralized editing materially improves consistency and maintainability.

---

# 2. Dedicated Figma Pages (`01 — Components` & `02 — Patterns`)

- Maintain all reusable Core components on **`01 — Components`** and multi-component reusable workflows on **`02 — Patterns`**.
- Keep **`00 — UI Kit`** strictly for design foundations/tokens (never mix foundations, components, and patterns).
- **Core vs. Project-Specific Extensions:** Only shared reusable components and patterns belong in `01 — Components` and `02 — Patterns`. Project-specific extensions derived from a single project's BA document must stay in that project's extension area/page unless explicitly approved for promotion into the shared Core Design System.
- **Fixed-Width Grouped Category Frames (`01 — Components` — 8 Categories, `1360px` wide):**
  1. **`01 — Actions`** (Buttons XS–XL & variants Primary/Secondary/Tertiary/Outline/Ghost/Destructive/Link, Icon Buttons, Button Groups, Split/Dropdown Buttons, Links)
  2. **`02 — Forms`** (Text Input, Search Input, Textarea, Select, Multi-select, Checkbox, Radio, Switch, Slider, Date/Time Picker, File Upload, OTP Input)
  3. **`03 — Data Display`** (Cards, KPI Cards, Badges, Status Indicators, Avatars, Lists, Progress Bars, Tables, Dividers, Data Summaries)
  4. **`04 — Navigation`** (Sidebar, Navbar, Tabs, Segmented Controls, Breadcrumbs, Pagination, Menus, Stepper, Mobile Navigation)
  5. **`05 — Feedback`** (Alerts, Toasts, Tooltips, Popovers, Empty States, Skeletons, Loading Indicators, Success/Error Feedback)
  6. **`06 — Layout`** (Containers, Grid, Stack, App Shell, Page Header, Content Sections, Responsive Layout Structures)
  7. **`07 — Overlays`** (Modal, Drawer, Mobile Bottom Sheet, Confirmation Dialog, Destructive Confirmation, Command Palette, Context Menu)
  8. **`08 — Data Visualization`** (Line, Area, Vertical/Horizontal Bar, Pie, Donut, Scatter, KPI Visualization, Chart Tooltips & Legends, Loading/Empty/Error chart states)
- **Fixed-Width Pattern Families (`02 — Patterns` — 8 Families, `1360px` wide):**
  1. **`01 — Dashboard Patterns`** (KPI Overview, Analytics Dashboard, Activity Overview, Data Summary)
  2. **`02 — Data Management`** (Data Table with Filters, Bulk Selection & Actions, Searchable Data List, Detail Panel, CRUD)
  3. **`03 — Search & Filtering`** (Advanced Search, Filter Builder, Filter Chips, Saved Views, Search Suggestions)
  4. **`04 — Onboarding`** (Welcome Flow, Setup Wizard, Progressive Disclosure, First-use Empty State)
  5. **`05 — Multi-step Forms`** (Stepper Form, Validation Flow, Review & Confirmation, Submission Success)
  6. **`06 — Approval Workflows`** (Review Request, Approve/Reject, Pending Approval, Status Tracking)
  7. **`07 — Empty & Error Experiences`** (Empty States, Inline/Banner Errors, Recovery & Retry Flows)
  8. **`08 — Complex Interactions`** (Command Palette, Split Views, Mobile Responsive Transformations)
- **Functional Navigation Index (`00 — Navigation Index`):** Both `01 — Components` and `02 — Patterns` must begin with a compact, functional Navigation Index using native Figma internal node links (`hyperlink: { type: 'NODE', value: frameId }`) pointing to every category/family frame. Update the index whenever an approved category is added.
- **Detailed Component References:** When creating, repairing or reviewing a component that has a reference spec, follow it in full (states, sizes, token mapping, validation). Available: [`references/text-field.md`](references/text-field.md) (Text Field — leading/trailing icon toggle + swap slots, state tokens, build recipe), [`references/checkbox.md`](references/checkbox.md) (Checkbox — Small/Medium/Large, Fluent tick, token mapping, proven Figma build recipe and gotchas), [`references/kpi-stat-card.md`](references/kpi-stat-card.md) (KPI Stat Card — soft tinted `32×32` icon badge + sentence-case label + restrained `20/32` value + `1px` divider + Subtitle / Trend Pill footer). Add further component references in the same folder rather than inflating this file.
- **Component State Governance:** Generate states based on actual component interaction behavior—never force every state onto every component (e.g., Button: `Default, Hover, Focus, Pressed, Disabled, Loading`; Input: `Default, Focus, Filled, Error, Disabled, Read-only`; Table: `Default, Sorting, Filtering, Selected, Loading, Empty, Error`).
- **Web & Mobile Hybrid Responsive Strategy:** Reuse shared components when structure and behavior match; create dedicated responsive variants/patterns when interaction differs meaningfully (Desktop Sidebar → Mobile Navigation Drawer, Desktop Table → Mobile Card List, Desktop Modal → Mobile Bottom Sheet, Multi-column Form → Single-column Form). Never simply scale desktop components down.
- **Concise Documentation & Microcopy:** Document significant components and patterns compactly (Purpose, When to use / not use, Variants, Sizes, Properties, Interaction states, Responsive behavior, WCAG 2.2 AA Accessibility notes, realistic Content/Microcopy examples, Do/Don't) without bloating the canvas.
- **Fixed-Width Growth Rule:** Never expand a category frame horizontally when new components/patterns are added—wrap onto new rows underneath and let frame height grow vertically.

---

# 2.5 Human-Created Component Discovery & Reuse Before Creation

Both AI-created and human-created components are first-class reusable assets. Before creating or using any component:
1. **Inspect the live Figma library** (never rely solely on screenshots or visual similarity).
2. **Discover all native `COMPONENT` and `COMPONENT_SET` nodes** across `01 — Components` (and relevant user library frames), recording exact node IDs, names, variants, and properties.
3. **Preserve human-created assets:** Record newly discovered human-created components in the live inventory; propose a clear name/category only if unclear; **never** silently rename, move, overwrite, or replace user-created components—ask the user whenever classification is ambiguous.
4. **Reuse before creation:** Always check for an existing equivalent component or compatible variant first; create a new component only when genuinely needed.

---

# 3. Component Naming, Ordering & Strict Layer Hierarchy

Use a strict, predictable numbered category and family hierarchy:

```text
01 — Components
  00 — Navigation Index
  01 — Actions
    Button
      Button / Primary
      Button / Secondary
  02 — Forms
    Input
    Select / Filter
    Checkbox
  03 — Data Display
    Badge / Status
    Card / KPI Stat
```

- **Component Ordering Within Each Family:** (1) Basic components → (2) Common variants → (3) Advanced variants → (4) Interaction states. Keep related variants and states together inside their parent component family.
- **No Generic Names:** Avoid `Frame 123`, `Group 456`, or `Component 01`; use descriptive names and native Figma component/variant structures without unnecessary nesting.
- **Component Previews:** Preserve actual component proportions—never distort components to fit a grid.
- **Properties & Variants:** Use native Figma component properties and variant sets where supported (e.g., Notification: `Type`, `Appearance`, optional icon/action, title/description, dismissible). Do not create unnecessary variants or merge unrelated components into one overly complex component.

---

# 4. Continuous Reuse Workflow (Active Across Phases 3–7)

This skill runs **continuously in parallel** with UI design—not only after all screens are finished. It is active during:

- **Phase 3:** First Screen Design
- **Phase 4:** First Screen Refinement
- **Phase 5:** Full Screen Design
- **Phase 6:** UI Design Completeness Review & Approved Missing State Updates
- **Phase 7:** Design QA

Whenever any screen needs a reusable UI pattern, follow this 6-step loop:

1. **Check `01 — Components` first:** Verify whether a suitable component already exists.
2. **Reuse if it exists:** Insert an instance of that component into the screen (configuring variants/properties rather than detaching).
3. **Create or propose if missing:** If it does not exist and meets the reuse criteria, create it aligned with the locked `00 — UI Kit` tokens (or propose it first if it introduces a new design-system decision).
4. **Add to `01 — Components`:** Place the new component in its proper section on `01 — Components` with clean naming, variants, and properties.
5. **Instantiate on the screen:** Use an instance of the newly added component in the product screen.
6. **Maintain inventory:** Update the live component inventory whenever a component is created, extended, or updated.

> **No Duplication Rule:** Never build visually duplicated UI patterns independently across multiple screens when a shared component can be created and instantiated.

### Approved First Screen Calibration Sync (Step E — Mandatory Before Phase 5)
Immediately after the user approves the manually refined First Screen and the **Approved Design Baseline** is created (before Phase 5 starts):

1. Inspect existing components on `01 — Components` alongside the latest approved First Screen.
2. Identify every reusable component or pattern that the user modified on the approved First Screen.
3. Update existing components (or create new reusable components where appropriate) on `01 — Components` so all Phase 5 screens instantiate the user-approved versions directly.
4. Preserve all existing user modifications—never overwrite user-approved Figma edits with older AI defaults.
5. If a component update conflicts with locked `00 — UI Kit` tokens, pause the token change and route it through `design-system-change-manager` for explicit user approval.
6. Update the live component inventory to record all synced components and variants.

---

# 5. Parallel Coordination & Concurrency Rules

- **Non-blocking support:** Operate alongside screen-design skills (`calibration-screen-designer`, `full-screen-designer`, `ui-design-completeness-reviewer`) without stalling screen progress unnecessarily.
- **Locked token discipline:** Every shared component must bind to the locked `00 — UI Kit` tokens and styles; never autonomously modify locked design tokens.
- **No concurrent edits to the same component:** Avoid modifying the same Figma component simultaneously from multiple agents—sequence component mutations cleanly.
- **Live component inventory:** Maintain a clear, concise inventory (component name, section on `01 — Components`, variants/properties, and screens using it) and update it whenever components are added or changed.

---

# 6. Approval & Governance

The `01 — Components` library must always remain native and editable by the user in Figma.

### Permitted Actions (Controlled Organization Policy)
- Create, organize, and document newly generated reusable components strictly following locked `00 — UI Kit` tokens and the fixed-width category grid.
- Move new components into appropriate existing categories, adjust vertical frame heights, align/distribute components, and maintain grid spacing.
- Reorganize existing assets by **moving** them (preserving exact node IDs, variants, properties, and live instances) rather than regenerating them.

### Prohibited Actions (Require Explicit User Approval)
- Never change locked design tokens on `00 — UI Kit` without approval (route through `design-system-change-manager`).
- Never overwrite or replace the user's manual Figma edits without permission.
- Never delete assets simply because they appear unused or inconveniently positioned—inspect unclear assets first.
- Never arbitrarily reorganize entire approved category frames or create new categories without explicit user approval.
- Never automatically redesign approved components or create duplicate components when an existing one can be reused.

> **Escalation Rule:** If a shared component requires a new design-system decision or a significant visual change, report the expected impact across affected screens and wait for explicit user approval before modifying it.

---

# Figma Requirements

- Build all components natively in Figma (auto-layout, component sets, properties, variable bindings, local text/effect styles)—never screenshots or flattened placeholders.
- **Mandatory Native Text Style Binding:** Retrieve existing Text Styles from `00 — UI Kit` (`figma.getLocalTextStylesAsync()`) before creating any component or pattern, and bind every text node during creation via `await textNode.setTextStyleIdAsync(styleId)`. Never manually substitute `fontSize`/`fontWeight`/`lineHeight`/`letterSpacing` or overwrite them after applying the style. Validate all `TEXT` nodes post-creation and auto-fix any unlinked layer (report missing style roles rather than leaving text unlinked).
- **Mandatory Auto Layout & Content-Aware Resizing:** Every content-driven component (Alerts, Notifications, Cards, Empty States, Dialogs) **must** use native Auto Layout with `layoutSizingVertical = 'HUG'` (call `resize()` **before** setting `HUG`/`AUTO`, never after!) and wrapping text (`textAutoResize = 'HEIGHT'` + `layoutSizingHorizontal = 'FILL'`). Never impose an arbitrary `40px` fixed height on Alerts or multi-line containers; preserve design-system fixed heights only on controls whose spec defines them (Buttons, Inputs, Selects, Icons, OTP boxes). Verify zero text overflow or vertical clipping on every created component before finishing.
- **Strict Design Token Variable Binding (DESIGN SYSTEM FIRST — NEVER HEX FIRST):** Follow [`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md) for every component, variant and state, and run its Step 6 validation before finishing. Repair existing unbound components in place (preserving node IDs, variants and user edits) rather than regenerating them; report `MISSING TOKEN` instead of inventing colors.
- **External Figma Icon Library & Instance Swap:** Before creating any icon-bearing component, verify connected libraries via `get_libraries` and import icons as linked remote instances (`importComponentByKeyAsync`) from the approved external icon library (**Primary:** *Microsoft Fluent System Iconography* once duplicated and published to the workspace)—never bulk-copy the entire icon library or insert arbitrary detached SVGs when a linked library component is available. Expose native `INSTANCE_SWAP` properties (`addComponentProperty(..., 'INSTANCE_SWAP', ...)`) for interchangeable icon slots. Keep icon dimensions strictly `FIXED` and centered (never `FILL`), separate clickable hit areas from visual icon bounds, and let adjacent text/content areas use `FILL` container without stretching icons when resized.
- Never claim to have inspected, created, or updated Figma components on `01 — Components` unless the available tools actually executed and verified those actions.
- If Figma editing is unavailable, deliver the component specification and inventory in Markdown, explain the limitation, and ask the user how to proceed.
