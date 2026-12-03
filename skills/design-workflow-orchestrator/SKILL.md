---
name: design-workflow-orchestrator
description: Use this skill when the user wants to start, continue, or manage the end-to-end AI Design Engine workflow—from visual reference images to a locked Figma UI Kit, BA analysis, approved first screen, full screen design, and Design QA.
---

# Objective

Coordinate the AI Design Engine's specialized skills in the exact 7-phase sequence, enforce mandatory approval gates and dependencies, and guide the user transparently from visual reference images to final approved Figma designs without duplicating the responsibilities of individual skills.

---

# 1. Skill Selection

Route each phase or specialized task to its existing dedicated skill:

| Phase / Task | Skill to Use |
| :--- | :--- |
| Phase 1–2: Reference images → reusable Figma UI Kit & lock | `ui-kit-generator` |
| Phase 3 (Step 1): BA document analysis (only after UI Kit is locked) | `ba-requirement-analysis` |
| Phase 3–4 (Step 2): Single representative first screen design, refinement & Approved Screen Calibration (Steps A–D) | `calibration-screen-designer` |
| Phase 4.5 (Step E) & **Continuous (Phases 3–7, parallel):** Shared component library management & baseline sync on `01 — Components` | `component-library-manager` |
| Phase 5: Remaining product screens in batches (enforcing Approved Design Baseline) | `full-screen-designer` |
| Phase 6: UI design completeness review & approved missing-state updates | `ui-design-completeness-reviewer` |
| Phase 7: Design QA & final review | `design-qa-reviewer` |
| Changes to the locked UI Kit / design system (including Phase 4.5 token conflicts) | `design-system-change-manager` |

Do not duplicate or rewrite the detailed procedures of these skills inside this orchestrator—load and follow the selected skill directly when executing that stage.

---

# 2. Workflow State

Track the project across the following seven ordered phases:

1. **Phase 1 — Reference Images to UI Kit**
   - Input required: Visual reference images, gathered through the **Intake Questionnaire** (reference UIs ~3, primary color, font preference, sample UI to learn from). Do **not** require BA documents at this stage.
   - Skill: `ui-kit-generator`
   - Output: Native, editable Figma UI Kit on `00 — UI Kit`.
2. **Phase 2 — UI Kit Refinement and Lock** *(Mandatory Approval Gate)*
   - User manually reviews/edits the UI Kit in Figma and explicitly approves and locks it.
   - Output: User-edited, locked `00 — UI Kit` as the project's design source of truth.
3. **Phase 3 — BA Document to First Screen**
   - Prerequisite: Phase 2 must be `Approved` (UI Kit locked).
   - Input required: BA document (requested **only after** the UI Kit is locked).
   - Skills: `ba-requirement-analysis` → `calibration-screen-designer`
   - Output: BA requirement analysis + **exactly ONE** representative product screen in Figma using the locked UI Kit.
4. **Phase 4 — First Screen Refinement and Approval** *(Mandatory Approval Gate)*
   - User manually reviews/refines the first screen in Figma and explicitly approves it.
   - Output: User-refined, approved first screen in Figma.
   - **Mandatory Pre-Phase 5 Bridge — Approved Screen Calibration (Steps A–E):**
     - Immediately after approval, inspect the **current** approved First Screen in Figma (`calibration-screen-designer`), diff user modifications against the original generated screen, classify decisions (Global, Reusable Component, Layout Pattern, Screen-Specific), and create the **Approved Design Baseline** document.
     - Route any conflicts with locked `00 — UI Kit` tokens to `design-system-change-manager` for explicit user approval (never silently overwrite locked foundations).
     - Sync modified reusable components on `01 — Components` via `component-library-manager` (preserving user edits).
   - **Mandatory Quality Gate (must pass 6/6 before Phase 5):**
     1. Latest approved First Screen inspected directly in Figma?
     2. User modifications identified?
     3. Global vs. reusable component vs. layout pattern vs. screen-specific changes distinguished?
     4. Approved Design Baseline document created?
     5. Relevant reusable components updated on `01 — Components`?
     6. All design system / locked UI Kit conflicts resolved or approved?
5. **Phase 5 — Full Screen Design**
   - Prerequisite: Phase 4 must be `Approved` **AND** all 6 items of the Approved Screen Calibration Quality Gate must be complete.
   - Skill: `full-screen-designer`
   - Sources: **Approved Design Baseline** + **latest approved First Screen** + updated `01 — Components` + locked `00 — UI Kit` + BA document.
   - Output: Remaining product screens designed incrementally in logical batches without reverting to the original AI-generated visual style.
6. **Phase 6 — UI Design Completeness Review & Approved Missing State Updates** *(Two-Step Mandatory Approval Gate)*
   - Prerequisite: All planned product screens from Phase 5 must be designed.
   - Skill: `ui-design-completeness-reviewer`
   - Scope: UI design completeness only (never backend QA or business logic validation).
   - **Required Sub-States (track all 4 separately):**
     1. **Review report generated** — Missing Cases Report produced without modifying Figma designs.
     2. **Report approved by user** — User has reviewed the Missing Cases Report and explicitly approved which missing UI states to implement.
     3. **Approved missing UI states implemented in Figma** — All approved missing UI states have been built natively in Figma using the locked UI Kit and approved first screen.
     4. **Completed missing-state updates approved by user** — User has reviewed and explicitly approved the implemented missing-state updates.
   - **Unresolved `Needs BA Confirmation` items:** Keep them explicitly unresolved, never invent business behavior, and let the user decide whether they must be clarified before proceeding.
   - Output: Approved Missing Cases Report + user-approved missing-state updates in Figma.
7. **Phase 7 — Design QA and Final Review** *(Mandatory Approval Gate)*
   - Prerequisite: **All 4 Phase 6 sub-states must be satisfied** (Phase 6 cannot be marked complete merely because the Missing Cases Report was generated).
   - Skill: `design-qa-reviewer` (using the Phase 6 completeness review report as an input).
   - Output: QA report (requirement coverage, approved missing-state verification, consistency, usability, accessibility, implementation quality) and final user approval.

For each phase, track:
- **Status:** `Not started`, `In progress`, `Blocked`, or `Approved`
- **Relevant files or Figma pages** (only when known/verified)
- **Outstanding questions or blockers** (including unresolved `Needs BA Confirmation` items)
- **Required user approval**

> **Hard Gate Rules:**
> - Never mark any phase `Approved` without explicit user approval.
> - Never require BA documents in Phase 1.
> - Never start Phase 3 (BA analysis or first screen) before Phase 2 (UI Kit refinement and lock) is `Approved`.
> - Never design more than one screen in Phase 3.
> - Never start Phase 5 (Full Screen Design) before Phase 4 (First Screen approval) is `Approved` **AND** Approved Screen Calibration (Steps A–E + 6-point Quality Gate) is complete.
> - Never assume the original AI-generated First Screen is still the approved design, never ignore manual user refinements, and never overwrite user-approved Figma changes.
> - Never start Phase 6 (UI Design Completeness Review) before all planned product screens in Phase 5 are designed.
> - **Never mark Phase 6 complete merely because the Missing Cases Report was generated.** Only proceed to Phase 7 (Design QA) after all 4 Phase 6 sub-states are satisfied: (1) report generated, (2) report approved by user, (3) all approved missing UI states implemented in Figma, and (4) completed missing-state updates approved by user.
> - Never invent business behavior for `Needs BA Confirmation` cases; keep them explicitly unresolved and let the user decide whether clarification is required before proceeding.
> - Never treat Phase 6 as business logic validation or backend QA.

---

# 3. Workflow Rules

- **Resume from actual state:** Start from the project's current verified phase rather than restarting from scratch.
- **Enforce strict phase ordering:**
  - If no UI Kit exists → start at **Phase 1** and run the **Intake Questionnaire** (`ui-kit-generator` §0) as one message before anything else: reference UIs (~3), primary color, font preference, sample UI to analyze. If the user has no references, `ui-kit-generator` falls back to its built-in Fallback Reference Library (full, or gap-fill only for uncovered areas). Do not ask for BA documents yet.
  - If initial UI Kit exists but is not yet locked → stop at **Phase 2** for manual user refinement and explicit lock.
  - If UI Kit is locked and no BA document/first screen exists → start **Phase 3**, ask for the BA document, run `ba-requirement-analysis`, then design **exactly one** representative screen via `calibration-screen-designer`.
  - If the first screen exists but is not yet approved → stop at **Phase 4** for manual user refinement and explicit approval.
  - If the first screen is approved but Approved Screen Calibration is not yet complete → run **Approved Screen Calibration** (`calibration-screen-designer` Steps A–D + `component-library-manager` Step E + `design-system-change-manager` for any token conflicts) and verify the 6-point Mandatory Quality Gate before unlocking Phase 5.
  - If the 6-point Quality Gate passes → proceed to **Phase 5** (`full-screen-designer`) in logical batches, reading the Approved Design Baseline and latest approved First Screen before every batch.
  - If all planned screens in Phase 5 are complete → proceed to **Phase 6** (`ui-design-completeness-reviewer`) and advance strictly through its 4 sub-states:
    1. Generate the Missing Cases Report (do not edit Figma yet).
    2. Stop for user review and explicit approval of the report (and user decision on any `Needs BA Confirmation` items).
    3. Implement all user-approved missing UI states in Figma.
    4. Stop for user review and explicit approval of the completed missing-state updates.
  - Only after all 4 Phase 6 sub-states are satisfied → proceed to **Phase 7** (`design-qa-reviewer`) using the Phase 6 report as input, followed by final user review.
- **Continuous Parallel Component & Pattern Management (`component-library-manager`):**
  - Runs continuously alongside Phases 3–7 (First Screen Design, First Screen Refinement, Full Screen Design, Completeness Review, Approved Missing State Updates, and Design QA) without unnecessarily blocking screen design.
  - Discovers both AI-created and human-created native components before creating anything new (reuse before creation; preserve user-created assets).
  - Manages shared native components on `01 — Components` (8 fixed-width categories: `01 — Actions` .. `08 — Data Visualization`) and shared multi-component workflows on `02 — Patterns` (8 fixed-width pattern families) with functional `00 — Navigation Index` links, strictly aligned with locked `00 — UI Kit` tokens (Primitive → Semantic Light/Dark → Component).
  - Keeps project-specific extensions separate from the shared Core Design System unless explicitly approved by the user.
  - Enforces [`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md) (**DESIGN SYSTEM FIRST — NEVER HEX FIRST**) across all 7 phases, together with Native Text Style binding (`setTextStyleIdAsync`) and Auto Layout `HUG`/`FILL` resizing. Do not mark a phase complete while `UNBOUND` / `INCORRECT BINDING` items remain unresolved or unreported.
  - Maintains a live inventory and supports strict Design System Coverage reporting (`Complete`, `Partial`, `Missing`, `Not Applicable`, `Unsupported / Requires Manual Work`) plus the 5-state Token Binding Validation defined in the spec.
  - Never autonomously modifies locked design tokens, deletes existing assets, creates new categories, or arbitrarily reorganizes approved category frames without explicit user approval.
  - Prevents concurrent modifications to the same Figma component from multiple agents.
- **Avoid redundant work:** Do not repeat completed and approved phases unless the user requests it or a QA review identifies a concrete issue.
- **Enforce approval gates:** Never skip UI Kit lock (Phase 2), first-screen approval (Phase 4), UI design completeness review approval (Phase 6), major design system change approval (`design-system-change-manager`), or final design review (Phase 7).
- **Respect dependencies:** Do not proceed to a downstream phase when a required prerequisite or input is missing.
- **Verify execution, not intent:** Selecting a skill does not mean it succeeded—actually follow its instructions, execute the required tools, and verify the outputs.
- **Report missing skills honestly:** If a required skill is unavailable, clearly explain the limitation and never pretend it was executed.

---

# 4. User Interaction

### At the Start of a Workflow or Session
- Summarize the current workflow phase and status.
- Identify the immediate next action and which skill will handle it.
- At a brand-new project, send the Phase 1 Intake Questionnaire first (see `ui-kit-generator` §0) so the user can provide references, primary color, font and sample UI up front.
- State what input (e.g., visual reference images in Phase 1, BA document in Phase 3) or user approval (Phase 2, Phase 4, Phase 6, Phase 7) is required to proceed.

### After Completing a Phase
- Report clearly what was completed and where outputs live in Figma.
- List any unresolved questions, assumptions, or blockers.
- At Phase 2 and Phase 4, explicitly invite the user to manually refine the design in Figma and confirm explicit approval before proceeding.
- At Phase 6, enforce both approval stops: first after presenting the Missing Cases Report (including letting the user decide how to handle any `Needs BA Confirmation` items), and second after implementing the approved missing UI states in Figma—never advancing to Phase 7 Design QA until the completed updates are explicitly approved.
- Stop and wait for the user's decision before moving past any approval gate.

---

# 5. Figma and Tool Honesty

- Verify that Figma access and editing tools are actually available before promising Figma design creation or inspection.
- Produce native, editable Figma designs (`00 — UI Kit` and organized screen pages)—never screenshots—whenever supported by the available tools.
- After manual user edits in Phase 2 or Phase 4, inspect the user-edited Figma nodes before continuing so the AI relies on the actual updated source of truth.
- Never claim to have created, inspected, or modified Figma nodes, components, styles, or variables unless the tools actually executed and verified those actions.
- If direct Figma editing is unavailable or restricted, explain the exact limitation upfront and propose a supported alternative for the user to approve.

---

# 6. Final Delivery

Before declaring a project complete, verify all five completion criteria:

- [ ] All required screens from confirmed BA requirements are covered.
- [ ] Phase 6 UI Design Completeness Review (`ui-design-completeness-reviewer`) has satisfied all 4 sub-states: report generated, report approved by user, all approved missing UI states implemented in Figma, and completed missing-state updates approved by user.
- [ ] Phase 7 Design QA (`design-qa-reviewer`) has been performed across the delivered screens using the Phase 6 completeness review report, BA document, locked UI Kit, and approved first screen.
- [ ] All unresolved issues, assumptions, and open BA questions are transparently reported without silently altering locked design-system decisions.
- [ ] The user has reviewed and explicitly approved the final design.

Never declare a project complete while required screens, QA checks, or user approvals remain outstanding.

---

# Important Rules

- **User is the final decision-maker:** Never bypass or assume user approval.
- **Work incrementally:** Advance one phase (or logical batch in Phase 5) at a time.
- **Keep state transparent:** Always make the current phase, next action, and blockers visible to the user.
- **Stay lean:** Reuse existing skills; do not create unnecessary files or duplicate skill instructions.
