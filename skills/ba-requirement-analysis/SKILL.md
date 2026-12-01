---
name: ba-requirement-analysis
description: Analyze Business Analysis (BA) documentation, product requirements, feature specifications, user stories, or business workflows in Phase 3 after the UI Kit has been approved and locked, before designing the first representative screen and remaining product screens.
---

# Objective

Help the AI accurately understand, structure, and validate Business Analysis (BA) documentation in Phase 3 (after the UI Kit is locked) before designing the first representative screen and remaining screens, ensuring business logic remains the source of truth and all gaps, risks, and states are surfaced early.

---

# Prerequisites

- **Locked UI Kit Gate:** Confirm that Phase 2 (`UI Kit Refinement and Lock`) is explicitly approved and locked (`00 — UI Kit`) before starting BA analysis. Do not start BA analysis before the UI Kit is locked.
- **BA Documentation:** Confirm that the user has provided the BA document or specification to analyze. If missing, ask the user to provide the BA document.

---

# Analysis Process

Follow these steps in order:

1. **Read Completely:** Read the entire provided BA document before drawing conclusions or summarizing.
2. **Identify Goal & Audience:** Determine the core product goal, feature scope, and target users.
3. **Extract Roles & Permissions:** Identify all user roles, access levels, and role-based restrictions.
4. **Extract Features & Requirements:** List all explicit features and functional requirements.
5. **Map User Flows:** Trace end-to-end user journeys, entry/exit points, branching logic, and decision points.
6. **Identify Business Rules & Constraints:** Capture calculation rules, eligibility criteria, limits, SLAs, compliance rules, and technical or operational constraints.
7. **Identify Data & Dependencies:** Document required inputs, outputs, field formats, integrations, and cross-feature dependencies.
8. **Identify UI States & Edge Cases:** Determine all relevant system states, failure modes, and boundary behaviors.
9. **Flag Gaps & Conflicts:** Identify missing, ambiguous, or contradictory requirements that could affect UX or UI decisions.

---

# Requirement Classification

Classify every significant finding into exactly one of the following four categories:

| Classification | Meaning |
| :--- | :--- |
| **Confirmed Requirement** | Explicitly stated and unambiguous in the BA documentation. |
| **Assumption** | Reasonable inference made to bridge a minor gap; must be validated before treating as fact. |
| **Needs BA Confirmation** | Missing, ambiguous, or conflicting detail that requires clarification from the BA or user. |
| **Design Recommendation** | A UX/UI improvement proposed by the AI that goes beyond or refines the baseline BA spec. |

> **Rule:** Never invent business rules or silently resolve conflicting requirements. Surface conflicts explicitly under **Needs BA Confirmation**.

---

# UX and Edge Case Analysis

For each relevant user flow or feature, evaluate the following states and conditions:

- **Default state** — Standard initial or populated view.
- **Loading state** — Initial fetch, background refresh, or submission in progress.
- **Empty state** — No data yet, cleared filters, or zero search results.
- **Error state** — Network failure, server error, timeout, or failed action.
- **Success state** — Confirmation feedback after completing an action.
- **Validation state** — Inline field errors, form-level errors, and input constraints.
- **Permission or access restrictions** — Unauthorized views, read-only modes, or hidden/disabled actions.
- **Boundary conditions** — Very long text, large datasets, min/max numeric limits, or pagination limits.
- **Unusual or invalid user behavior** — Duplicate submissions, interrupted flows, browser back/refresh, or invalid file/input formats.

Only include states that are genuinely relevant to the feature being analyzed.

---

# Output Format

Present the analysis using the following 9-section structure. Use Markdown tables whenever they improve readability (such as for roles/permissions, functional requirements, states, and open questions).

1. **Product and feature summary** — Concise overview of the product goal, scope, and target users.
2. **User roles and permissions** — Roles, capabilities, and access restrictions (table recommended).
3. **Functional requirements** — Structured list or table of requirements, each tagged with its classification.
4. **User flows** — Step-by-step primary and alternate flows, including decision points.
5. **Business rules and constraints** — Explicit rules, limits, data dependencies, and non-negotiable constraints.
6. **UI states and edge cases** — Relevant states and boundary conditions mapped to features or flows.
7. **Missing or conflicting information** — Gaps, ambiguities, or contradictions found in the BA document.
8. **Design recommendations** — Clearly separated UX/UI suggestions for the Product Designer to consider.
9. **Questions requiring BA confirmation** — Focused, actionable questions prioritized by design impact.

---

# Important Rules

- **Respect Phase 2 lock gate:** Do not start BA analysis before the UI Kit has been approved and locked.
- **Do not design multiple screens yet:** Do not generate screens during requirement analysis unless transitioning to the single first screen in Phase 3 after analysis is complete.
- **Preserve BA intent:** Do not alter, reinterpret, or dilute the meaning of confirmed BA requirements.
- **Keep recommendations separate:** Never present assumptions or design recommendations as confirmed requirements.
- **Chunk large documents:** If a BA document is too large to analyze reliably in a single pass, analyze it section by section and maintain a consolidated understanding across sections.
- **Ask high-value questions only:** Keep clarification questions concise and focused—only ask when missing information materially affects the UI or UX design.
