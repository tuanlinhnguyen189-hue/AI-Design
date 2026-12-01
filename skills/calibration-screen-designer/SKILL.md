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

- Use the user-edited, locked `00 — UI Kit` as the source of truth for design tokens and foundational styles, and coordinate continuously with `component-library-manager` on the `01 — Components` page.
- **Check `01 — Components` first:** Before creating any UI element, check whether a reusable component already exists on `01 — Components` and reuse its instance whenever appropriate.
- **Start component reuse immediately:** The first screen must already use the shared component library—do not wait until all screens are completed to begin component reuse.
- When a new reusable pattern is needed (e.g., notification, feedback, form control, or state pattern), create it on `01 — Components` aligned with locked `00 — UI Kit` tokens and instantiate it on the first screen instead of duplicating elements.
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
> - Once approved, treat the user-refined first screen as the **product-specific design benchmark** for Phase 5.
> - **Do not proceed to Phase 5 (Full Screen Design) before explicit user approval.**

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
- **Locked UI Kit is the source of truth:** Always honor the user's Phase 2 edits and never modify `00 — UI Kit` autonomously.
- **First screen becomes the benchmark:** After Phase 4 manual refinement and approval, the approved first screen sets the product-specific layout, hierarchy, and pattern benchmark for Phase 5.
- **Stop at the Phase 4 gate:** Never proceed to full screen design until explicit user approval is given.
