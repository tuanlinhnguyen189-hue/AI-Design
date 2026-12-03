---
name: calibration-screen-designer
description: Use this skill in Phase 3–4, after the UI Kit is approved and locked and the BA document has been analyzed, to design exactly ONE representative product screen in Figma and guide it through user refinement and explicit approval before full screen design.
---

# Objective

Translate the analyzed BA document and the user-edited, locked UI Kit (`00 — UI Kit`) into **exactly ONE** representative product screen in Figma so the user can review, manually refine, and approve it as the product-specific design benchmark before full screen design begins.

---

# Workflow

## 1. Verify Readiness

Before designing the first screen, verify all prerequisites:

- Confirm that **Phase 2 (UI Kit Refinement and Lock)** is explicitly approved and locked (`00 — UI Kit`).
- Confirm that the BA document has been provided and analyzed (`ba-requirement-analysis`).
- Confirm that the target Figma file and `00 — UI Kit` page are accessible, and inspect the user's latest edited UI Kit so any manual Phase 2 refinements are respected.
- Confirm that the available tools can create native, editable Figma designs.

If any required condition is missing, stop immediately, clearly explain what is needed, and ask the user how to proceed.

## 2. Select Exactly One Representative Screen

Choose **exactly ONE** representative product screen based on:

- **Business importance** — Core workflow or primary user workspace.
- **Layout & structural value** — Establishes the product's primary layout shell, navigation, information hierarchy, and visual rhythm.
- **Component exercise** — Uses a meaningful cross-section of the locked UI Kit components.
- **Benchmark utility** — Serves as a clear pattern reference for designing the remaining screens in Phase 5.

Explain clearly why this single screen was selected. **Do not design additional screens automatically.**

## 3. Design the First Screen Using the Locked UI Kit & Shared Components

- Use the user-edited, locked `00 — UI Kit` as the source of truth for design tokens and foundational styles, and coordinate continuously with `component-library-manager` on `01 — Components` and `02 — Patterns`.
- **Check `01 — Components` and `02 — Patterns` first:** Discover both AI-created and human-created native components/patterns before creating any UI element; reuse existing instances whenever appropriate.
- **Core vs. Project-Specific Boundary:** Reuse the approved Core Design System; keep project-specific components or patterns in a separate project extension area rather than mixing them into the shared Core Design System without approval.
- **Mandatory Native Figma Text Style Binding:** Before creating any text layer on the First Screen, retrieve all existing Text Styles (`figma.getLocalTextStylesAsync()`) from `00 — UI Kit` and build a semantic role → `styleId` map. Every generated text node must follow the strict creation sequence: (1) create text node, (2) load font & insert content, (3) map semantic role to existing Text Style, (4) apply `await textNode.setTextStyleIdAsync(styleId)`, (5) apply color via Color Style/Variable, (6) apply layout/alignment—never manually substitute `fontSize`/`fontWeight`/`lineHeight`/`letterSpacing` or overwrite them after binding. Run post-generation validation on every `TEXT` node and auto-fix any unlinked text layer before presenting the First Screen (report any role with no matching style).
- **Mandatory Auto Layout & Hug Contents:** Use native Auto Layout with `layoutSizingVertical = 'HUG'` for all content-driven sections (forms, alerts, cards, descriptions) and `textAutoResize = 'HEIGHT'` + `layoutSizingHorizontal = 'FILL'` for wrapping text (never call `resize()` after setting `HUG`/`AUTO`, and never impose fixed heights on multi-line containers). Run post-generation layout QA to verify zero overflow or clipping before presenting the First Screen.
- **Strict Design Token Binding (DESIGN SYSTEM FIRST):** Follow [`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md) Steps 1–6 for the First Screen. In Step B, treat hardcoded or unbound user edits as findings to report (and route to `design-system-change-manager` if they conflict with locked tokens)—never overwrite approved user edits.
- **External Icon Library Discipline:** Consume icons as linked component instances from the approved external Figma icon library (via `01 — Components` or `importComponentByKeyAsync`), preserving the approved icon visual style and fixed non-stretching dimensions—never insert detached SVGs when linked library components are available.
- **Start component reuse immediately:** The first screen must already use the shared component library—do not wait until all screens are completed to begin component reuse.
- When a new reusable pattern is needed (e.g., notification, feedback, form control, or state pattern), create it inside its matching fixed-width category frame on `01 — Components` (following the horizontal grid, strict layer naming, and locked `00 — UI Kit` tokens) via `component-library-manager` and instantiate it on the first screen instead of duplicating elements.
- Follow the analyzed BA document strictly for business logic, user flows, data, permissions, and relevant UI states.
- Never invent missing business rules or alter confirmed requirements.
- Never autonomously modify locked design tokens on `00 — UI Kit`. If a component requires a new design-system decision, propose it via `design-system-change-manager` and wait for explicit user approval.

## 4. Validate the First Screen

Before presenting the screen, audit it against:

- **UI Kit fidelity** — Strict reuse of tokens, styles, and components from the locked `00 — UI Kit` (no unnecessary detachments or ad-hoc styles).
- **BA accuracy** — Confirmed requirements, roles, permissions, and key data are faithfully represented.
- **Layout & hierarchy** — Clear structure, spacing, alignment, and typography hierarchy.
- **Usability & accessibility** — Contrast, legibility, target sizes, and clear action labels.
- **Implementation quality** — Clean native editable layers and auto-layout structure in Figma.

## 5. Phase 4 — First Screen Refinement and Approval

Present the single representative first screen for user review and clearly report:

1. **Designed Screen** — Screen name, Figma page location, and why it was selected as the benchmark.
2. **Reused UI Kit Components** — Locked `00 — UI Kit` components, styles, and tokens applied.
3. **Design Assumptions** — Any layout or content assumptions made, clearly separated from confirmed BA requirements.
4. **Gaps & Open Questions** — Any missing UI Kit components or unresolved BA questions surfaced during design.
5. **Recommended Improvements** — Optional UX/UI refinements for the user to consider.

> **Mandatory Phase 4 Gate:**
> - Stop immediately after creating this single first screen.
> - Invite the user to review and manually refine the first screen directly in Figma.
> - Wait for the user's explicit approval.
> - **Do not proceed to Phase 5 (Full Screen Design) before explicit user approval AND completing Section 6 (Approved Screen Calibration).**

## 6. Approved Screen Calibration (Mandatory Pre-Phase 5 Bridge)

Immediately after the user approves the refined First Screen, execute Steps A–D before handing off to `component-library-manager` (Step E) and Phase 5 (`full-screen-designer`):

### Step A — Read the Approved First Screen
- Inspect the **current, latest state** of the approved First Screen directly in Figma.
- **Never rely on:** the original AI-generated screen, previous screenshots, cached design descriptions, or the original UI Kit alone.

### Step B — Analyze User Modifications
Compare the user-approved First Screen against the original AI-generated screen and document every meaningful change across:
- Brand identity and logo
- Color palette
- Typography
- Spacing and layout
- Border radius and borders
- Shadows and elevation
- Components and component variants
- Icons and visual assets
- Overall visual direction

### Step C — Classify Design Decisions
Classify every meaningful user modification into exactly one scope:

| Scope | Rule |
| :--- | :--- |
| **Global design rules** | Apply consistently across the entire product. |
| **Reusable component rules** | Apply wherever that component is instantiated. |
| **Layout patterns** | Apply to other screens with similar structural needs. |
| **Screen-specific decisions** | Apply **only** to the First Screen—never blindly copy First Screen layouts to other screens. |

### Step D — Create the Approved Design Baseline
Produce a structured **Approved Design Baseline** document containing:
1. **Approved visual style** — Updated visual direction reflecting the user's refinements.
2. **Brand identity & logo references** — Exact brand mark, naming, and visual assets used in Figma.
3. **Updated global design rules** — Confirmed visual rules for all subsequent screens.
4. **Component references** — Updated/approved component nodes and variants (synced to `01 — Components` via `component-library-manager`).
5. **Typography & color decisions** — Confirmed text styles, weights, hierarchy, and color usage.
6. **Reusable layout patterns** — Shell, grid, spacing, and container patterns applicable to similar screens.
7. **Screen-specific exceptions** — Decisions scoped strictly to the First Screen.
8. **Design System / UI Kit conflict list** — Any user modification that conflicts with locked `00 — UI Kit` tokens.

> **Conflict Rule:** If a user modification conflicts with locked `00 — UI Kit` tokens, flag the conflict explicitly and route it to `design-system-change-manager` for user approval before modifying shared tokens. Never silently overwrite locked foundations or discard user refinements.

### Step E & Pre-Phase 5 Quality Gate Handoff
Coordinate with `component-library-manager` to sync modified reusable components onto `01 — Components`, then verify all six mandatory checks before unlocking Phase 5:
- [ ] Latest approved First Screen inspected directly in Figma
- [ ] User modifications identified across all relevant visual dimensions
- [ ] Global, reusable component, layout pattern, and screen-specific decisions distinguished
- [ ] Approved Design Baseline document created
- [ ] Relevant reusable components updated on `01 — Components`
- [ ] No unresolved locked UI Kit / design system conflicts remain

---

# Figma Requirements

- Create native, editable Figma layers, auto-layout frames, and component instances when supported by the available tools—never screenshots.
- Place the first screen on a dedicated screen page separate from `00 — UI Kit` and `01 — Components` within the same project Figma file.
- Reuse locked tokens from `00 — UI Kit` and shared component instances from `01 — Components` within the same project's Figma file.
- Never claim to have accessed, inspected, or reused Figma components, styles, or variables unless the available tools actually executed and verified those actions.
- If direct Figma editing is unavailable or restricted, clearly explain the exact limitation and ask the user how to proceed.

---

# Important Rules

- **Exactly one screen:** Never design multiple screens automatically during Phase 3.
- **Locked UI Kit is the token foundation:** Honor Phase 2 edits and never silently overwrite locked `00 — UI Kit` tokens—route any Phase 4 conflicts through `design-system-change-manager`.
- **Never assume the AI draft is final:** Always re-read the actual latest approved First Screen in Figma after Phase 4 approval and build the Approved Design Baseline before Phase 5.
- **Never overwrite user edits:** Preserve all user-approved Figma modifications.
- **Stop at the Phase 4 & Calibration gates:** Never proceed to full screen design until explicit user approval and the 6-point Approved Screen Calibration Quality Gate are complete.
