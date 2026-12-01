---
name: full-screen-designer
description: Use this skill in Phase 5, after the UI Kit is locked and the first representative screen has been explicitly approved, to design the remaining product screens in logical batches in Figma.
---

# Objective

Complete the product's remaining UI screens incrementally in batches while maintaining strict consistency with the BA document, the user-edited locked UI Kit (`00 — UI Kit`), and the approved first screen benchmark.

---

# 1. Verify Readiness

Before designing any remaining screens, verify all prerequisites:

- Confirm that **Phase 2 (UI Kit Refinement and Lock)** is approved and locked (`00 — UI Kit`).
- Confirm that **Phase 3 (BA Document Analysis)** is complete.
- Confirm that **Phase 4 (First Screen Refinement and Approval)** is explicitly approved.
- Confirm that the target Figma file, `00 — UI Kit`, and the approved first screen are accessible, and inspect the user's latest approved first screen so any manual Phase 4 refinements are captured.
- Confirm that available tools can create native, editable Figma designs.

If any required condition is missing—especially if the first screen has not been explicitly approved—stop immediately, explain what is needed, and do not begin full screen design.

---

# 2. Identify Remaining Screens

- Review the BA requirements, roles, and end-to-end user flows.
- Identify every screen and relevant state view that still needs to be designed.
- Exclude the already-approved first screen to avoid duplication.
- Group remaining screens logically into small batches by feature, workflow, or user journey.
- Identify cross-screen dependencies (e.g., navigation links, modals, multi-step flows, shared detail views).

Present a concise **screen inventory** before beginning batch implementation.

---

# 3. Design Screens Incrementally in Batches

- Work on one small, logical batch of screens at a time rather than generating the entire product in one step.
- Combine all authoritative sources consistently while coordinating continuously with `component-library-manager`:
  1. **BA document** — Business requirements, user flows, roles, permissions, data, and product logic.
  2. **Locked UI Kit (`00 — UI Kit`)** — Design tokens and foundational styles.
  3. **Shared Component Library (`01 — Components`)** — Reusable native component instances (buttons, form controls, notifications, feedback banners, dialogs, empty/loading/error states, cards, navigation).
  4. **Approved first screen** — Product-specific layout, visual hierarchy, density, and design patterns.
- **Check `01 — Components` before creating UI elements:** Always reuse existing component instances rather than duplicating shared patterns across screens.
- When a new shared pattern emerges across screens, create it on `01 — Components` (aligned with locked `00 — UI Kit` tokens) via `component-library-manager` and instantiate it rather than creating independent visual duplicates.
- Use the same notification, feedback, form, and state components consistently across every screen.
- Cover all relevant states for each screen: loading, empty, error, success, validation, and permission/role-based variations.
- Never invent business rules or alter confirmed BA requirements.
- Never autonomously change locked design tokens on `00 — UI Kit` or diverge from the approved first screen's visual patterns. If a component requires a new design-system decision, propose it via `design-system-change-manager` and wait for explicit user approval.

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
- [ ] **First-screen benchmark consistency** — Product-specific layout, visual hierarchy, density, and patterns match the approved first screen.
- [ ] **Component reuse** — Approved components are reused cleanly without unnecessary detachments.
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
