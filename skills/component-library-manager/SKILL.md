---
name: component-library-manager
description: Continuous supporting skill that identifies, creates, organizes, maintains, and enforces reuse of shared native Figma components on the `01 — Components` page in parallel with First Screen Design, Full Screen Design, Completeness Review, Missing State Updates, and Design QA.
---

# Objective

Manage the project's reusable Figma component library continuously throughout UI design so shared UI patterns are built once on `01 — Components`, organized professionally, aligned with locked design tokens on `00 — UI Kit`, and reused as native instances across all product screens.

---

# 1. Core Responsibility & Creation Criteria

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

# 2. Dedicated Figma Components Page (`01 — Components`)

- Maintain all reusable project components on a dedicated Figma page named **`01 — Components`**.
- Keep **`00 — UI Kit`** as the locked source of truth for design tokens (color scales, semantic tokens, typography styles, spacing, radii, borders, shadows) and foundational styles.
- Organize `01 — Components` into clean, scannable sections with clear headings and consistent spacing (never randomly scattered components):
  1. **Foundations & Primitives**
  2. **Buttons & Actions**
  3. **Form Controls**
  4. **Navigation**
  5. **Feedback & Notifications**
  6. **Dialogs & Overlays**
  7. **Data Display**
  8. **Empty, Loading & Error States**
  9. **Layout Patterns**

---

# 3. Component Naming, Variants & Properties

Use a clear, consistent slash-separated naming convention:

- `Button / Primary`, `Button / Secondary`
- `Input / Text`, `Input / Search`
- `Notification / Toast`, `Notification / Alert`
- `Dialog / Confirmation`
- `State / Empty`, `State / Loading`, `State / Error`

Use native Figma component properties and variant sets where supported. For example, notification components may expose:
- **Type:** `Success`, `Warning`, `Error`, `Info`
- **Appearance:** `Toast`, `Inline Alert`, `Banner`
- **Optional properties:** icon toggle/swap, action button toggle, title & description text, dismissible close action

> **Simplicity Rule:** Do not create unnecessary variants or merge unrelated UI patterns into one overly complex mega-component.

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

---

# 5. Parallel Coordination & Concurrency Rules

- **Non-blocking support:** Operate alongside screen-design skills (`calibration-screen-designer`, `full-screen-designer`, `ui-design-completeness-reviewer`) without stalling screen progress unnecessarily.
- **Locked token discipline:** Every shared component must bind to the locked `00 — UI Kit` tokens and styles; never autonomously modify locked design tokens.
- **No concurrent edits to the same component:** Avoid modifying the same Figma component simultaneously from multiple agents—sequence component mutations cleanly.
- **Live component inventory:** Maintain a clear, concise inventory (component name, section on `01 — Components`, variants/properties, and screens using it) and update it whenever components are added or changed.

---

# 6. Approval & Governance

The `01 — Components` library must always remain native and editable by the user in Figma.

### Permitted Actions (Aligned with Locked `00 — UI Kit`)
- Create, organize, and document reusable components that strictly follow locked `00 — UI Kit` tokens and styles.
- Reuse instances across screens and maintain clean naming/properties.

### Prohibited Actions (Require Explicit User Approval)
- Never change locked design tokens on `00 — UI Kit` without approval (route through `design-system-change-manager`).
- Never overwrite or replace the user's manual Figma edits without permission.
- Never automatically redesign approved components.
- Never create duplicate components when an existing component on `01 — Components` can be reused or cleanly extended.

> **Escalation Rule:** If a shared component requires a new design-system decision or a significant visual change, report the expected impact across affected screens and wait for explicit user approval before modifying it.

---

# Figma Requirements

- Build all components natively in Figma (auto-layout, component sets, properties, variable bindings, local text/effect styles)—never screenshots or flattened placeholders.
- Never claim to have inspected, created, or updated Figma components on `01 — Components` unless the available tools actually executed and verified those actions.
- If Figma editing is unavailable, deliver the component specification and inventory in Markdown, explain the limitation, and ask the user how to proceed.
