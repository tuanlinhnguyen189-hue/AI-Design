---
name: full-screen-designer
description: Use this skill in Phase 5, after the UI Kit is locked and the first representative screen has been explicitly approved, to design the remaining product screens in logical batches in Figma.
---

# Objective

Complete the product's remaining UI screens incrementally in batches while maintaining strict consistency with the BA document, the user-edited locked UI Kit (`00 — UI Kit`), and the approved first screen benchmark.

---

# 1. Verify Readiness (Mandatory Pre-Phase 5 Quality Gate)

Before designing any remaining screens, verify **all** prerequisites and the 6-point Approved Screen Calibration Quality Gate:

- Confirm that **Phase 2 (UI Kit Refinement and Lock)** is approved and locked (`00 — UI Kit`).
- Confirm that **Phase 3 (BA Document Analysis)** is complete.
- Confirm that **Phase 4 (First Screen Refinement and Approval)** is explicitly approved.
- **Mandatory Quality Gate (all 6 must be verified):**
  - [ ] The **latest** approved First Screen has been inspected directly in Figma (not the original AI-generated draft, old screenshots, or cached descriptions).
  - [ ] All meaningful user modifications have been identified.
  - [ ] Global design rules, reusable component rules, layout patterns, and screen-specific decisions have been distinguished.
  - [ ] The **Approved Design Baseline** document has been created.
  - [ ] Relevant reusable components modified in the approved First Screen have been updated on `01 — Components`.
  - [ ] There are no unresolved locked UI Kit / design system conflicts.
- Confirm that the target Figma file, `00 — UI Kit`, `01 — Components`, and the latest approved First Screen are accessible, and available tools can create native, editable Figma designs.

> **Hard Blocker:** If any mandatory item above is incomplete, **do not proceed to Full Screen Design**—stop immediately and explain which gate item must be completed first.

---

# 2. Identify Remaining Screens

- Review the BA requirements, roles, and end-to-end user flows.
- Identify every screen and relevant state view that still needs to be designed.
- Exclude the already-approved first screen to avoid duplication.
- Group remaining screens logically into small batches by feature, workflow, or user journey.
- Identify cross-screen dependencies (e.g., navigation links, modals, multi-step flows, shared detail views).

Present a concise **screen inventory** before beginning batch implementation.

---

# 3. Design Screens Incrementally in Batches (Enforce Approved Design Baseline)

- Work on one small, logical batch of screens at a time rather than generating the entire product in one step.
- **Before generating each screen or batch, you MUST:**
  1. Read the **Approved Design Baseline** document.
  2. Read the **latest approved First Screen** directly in Figma.
  3. Reuse the approved visual language and updated component instances from `01 — Components`.
  4. Follow all classified **global design rules** and applicable **layout patterns**.
  5. Respect screen-specific functional requirements from the **BA document** (never treating every screen as an identical copy of the First Screen).
  6. **Never revert to the original AI-generated visual style.**
- **Authority Priority:**
  - The **Approved Design Baseline** and **latest approved First Screen** take priority over the original AI-generated screen for approved visual decisions.
  - The **BA document** remains the source of truth for business requirements, user flows, roles, permissions, and functionality.
  - **Locked UI Kit (`00 — UI Kit`)** provides locked three-tier tokens (Primitive → Semantic Light/Dark → Component) and foundational styles; **Shared Component Library (`01 — Components`)** provides synced reusable component instances; **Pattern Library (`02 — Patterns`)** provides approved multi-component workflows.
- **Check `01 — Components` and `02 — Patterns` before creating UI elements:** Discover both AI-created and human-created native components/patterns first, and reuse existing approved instances rather than duplicating shared patterns across screens. Keep project-specific extensions separate from the shared Core Design System unless approved.
- **Native Text Style Binding (Mandatory Hard Gate):** Before generating each batch, retrieve all existing Text Styles (`figma.getLocalTextStylesAsync()`) from `00 — UI Kit` and map semantic text roles to exact `styleId`s. Bind every generated text layer during creation via `await textNode.setTextStyleIdAsync(styleId)` without manually recreating or overriding typography properties afterward. After generating each screen, validate every `TEXT` node to confirm `textStyleId` is applied and auto-fix any unlinked node before marking the batch complete (report any unmapped role). A visually similar but unlinked text layer is a failed implementation.
- **Auto Layout, Hug Contents & Post-Generation Layout QA (Mandatory):** Content-driven containers (Alerts, Cards, Form sections, Validation blocks) must use `layoutSizingVertical = 'HUG'` (never fixed `40px` or arbitrary heights; never call `resize()` after setting `HUG`/`AUTO`), and multi-line text must use `textAutoResize = 'HEIGHT'` + `FILL` width. After generating each batch, programmatically verify zero text overflow or vertical clipping across all screens and auto-fix any defect before completion.
- **Strict Design Token Binding (DESIGN SYSTEM FIRST):** Follow [`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md) Steps 5–6: reuse approved instances, never detach or locally override bound colors, bind any new element via the spec's mapping process, and validate `boundVariables` after each batch.
- **External Icon Library Discipline:** Reuse existing icon instances and component structures connected to the approved external icon library; keep icon instances linked (never detach or insert arbitrary SVGs unnecessarily) and preserve fixed icon dimensions.
- **Web & Mobile Responsive Discipline:** Apply the hybrid responsive strategy (shared components where behavior matches; responsive variants such as Mobile Drawer, Card List, Single-column Form, or Bottom Sheet where interaction differs)—never simply scale desktop layouts down.
- When a new shared pattern emerges across screens, create it inside its matching fixed-width category frame on `01 — Components` (growing vertically by row, with strict naming and locked `00 — UI Kit` tokens) via `component-library-manager` and instantiate it rather than creating independent visual duplicates.
- Use the same notification, feedback, form, and state components consistently across every screen.
- Cover all relevant states for each screen: loading, empty, error, success, validation, and permission/role-based variations.
- Never invent business rules, ignore manual user refinements, or overwrite user-approved Figma changes.
- Never autonomously change locked design tokens on `00 — UI Kit` or diverge from the Approved Design Baseline. If a component requires a new design-system decision, propose it via `design-system-change-manager` and wait for explicit user approval.

---

# 4. Handle Missing Information

Classify all findings and gaps encountered during screen design as:

| Classification | Usage |
| :--- | :--- |
| **Confirmed Requirement** | Explicitly defined in the BA documentation; implement directly. |
| **Assumption** | Minor, reversible inference; document explicitly for review. |
| **Needs BA Confirmation** | Ambiguous, conflicting, or missing logic that must be resolved by the BA or user. |
| **Design Recommendation** | Optional UX/UI enhancement proposed by the AI; never present as a confirmed requirement. |

- If missing information materially affects a screen's logic or structure, pause **only the affected screen** and ask focused clarification questions.
- Do not block unrelated screens when they can be designed safely from confirmed requirements.

---

# 5. Figma Requirements

- Create native, editable Figma layers, auto-layout frames, and component instances when supported—never screenshots.
- Organize screens on clearly named pages within the project's existing Figma file, separate from `00 — UI Kit` and `01 — Components`.
- Reuse locked tokens/styles from `00 — UI Kit` and shared component instances from `01 — Components`; do not recreate or detach components unnecessarily.
- Never claim to have accessed, inspected, or reused Figma components, styles, or variables unless the available tools actually executed and verified those actions.
- If direct Figma editing is unavailable or restricted, clearly explain the limitation and ask the user how to proceed.

---

# 6. Per-Batch Design QA

After completing each batch of screens, audit the batch against:

- [ ] **UI Kit consistency** — Tokens, colors, radii, borders, and shadows match the locked `00 — UI Kit`.
- [ ] **Approved Design Baseline compliance** — Global design rules, brand/logo identity, visual style, and reusable layout patterns match the Approved Design Baseline and latest approved First Screen without reverting to the original AI-generated draft.
- [ ] **Component reuse** — Approved components are reused cleanly without unnecessary detachments.
- [ ] **Design System binding** — Color properties are `BOUND` to approved Variables ([`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md) Step 6), all `TEXT` nodes have a native Text Style, and there is zero text overflow/clipping.
- [ ] **Layout and spacing** — Grids, alignment, padding, and auto-layout rules are uniform.
- [ ] **Typography hierarchy** — Headings, labels, body copy, and metadata follow consistent scale and hierarchy.
- [ ] **Relevant interaction states** — Applicable loading, empty, error, success, validation, and permission states are represented.
- [ ] **Usability and accessibility** — Contrast, legibility, target sizes, and labels meet usability standards.
- [ ] **BA requirement coverage** — All confirmed requirements for the batch are accurately represented.

Report any QA issues found along with recommended fixes.

---

# 7. Approval and Execution

- Work incrementally, batch by batch.
- Clearly show the user which screens were completed in the current batch and where they live in Figma.
- Stop after each logical batch for user review when appropriate, and transition to **Phase 6 (`ui-design-completeness-reviewer`)** once all planned product screens are built.
- Never modify the locked UI Kit or previously approved screens (including the approved first screen) without explicit permission.
- Never claim the entire project is complete until all required screens, Phase 6 completeness review & approved missing-state updates, Phase 7 Design QA, and final user review are completed.

---

# Output

For each batch cycle, provide:

1. **Screen inventory** — Full list of remaining screens grouped by feature/workflow with status (done, in progress, blocked, remaining).
2. **Screens designed in the current batch** — Screen names, target Figma page(s), and covered flows/states.
3. **Components and patterns reused** — Locked `00 — UI Kit` components/tokens and approved first-screen patterns applied.
4. **Missing information or assumptions** — Classified items (`Assumption`, `Needs BA Confirmation`, `Design Recommendation`) and any paused screens.
5. **QA findings** — Checklist results, issues identified, and recommended fixes.
6. **Recommended next batch** — The next logical batch of screens to design (or transition to Phase 6 UI Design Completeness Review if all screens are complete).
