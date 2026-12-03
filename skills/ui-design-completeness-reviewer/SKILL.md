---
name: ui-design-completeness-reviewer
description: Use this skill in Phase 6, AFTER all planned product screens have been designed in Phase 5 and BEFORE Design QA (Phase 7), to inspect completed Figma screens and identify missing UI states, edge cases, unhappy paths, and failure scenarios.
---

# Objective

Perform a UI design completeness review across completed product screens in Figma to identify missing UI states, edge cases, unhappy paths, and failure scenarios that were not covered during initial screen design—before Design QA begins.

> **Scope Boundary:** This is a **UI design completeness review only**. Never treat it as backend QA or business logic validation, and never invent business rules or system behavior.

---

# 1. Skill Scope

Inspect completed product screens in Figma and identify missing or incomplete UI scenarios that are **relevant to the actual product features and user flows**, including:

- **Empty states** (first-time use, zero records, cleared filters, zero search results)
- **Loading states** (initial load, pagination/refresh, in-flight submissions)
- **Error states** (network failure, server errors, timeouts, partial failures)
- **Failed actions** (save, submit, upload, delete, payment, or sync failures)
- **Validation errors** (inline field errors, cross-field constraints, form-level errors)
- **Invalid or missing input** (malformed formats, required fields omitted, unsupported files)
- **Boundary and limit cases** (long text overflow, large lists, min/max numeric limits, rate limits/lockouts)
- **Permission-denied states** (unauthorized access, role-restricted actions, read-only views)
- **Conflict and duplicate scenarios** (duplicate email/record, concurrent edits, already-completed actions)
- **Unavailable, deleted, or outdated data** (expired tokens/links, deleted items, stale state)
- **Interrupted or cancelled actions** (unsaved changes, abandoned multi-step flows, session timeout)
- **Retry and recovery states** (retry action, resend code, fallback path, recovery link)
- **Unsuccessful form submissions** (preserving valid input while surfacing actionable errors)
- **Unexpected user interactions affecting the UI** (double clicks, rapid repeat submits, back/refresh navigation)

> **Relevance Rule:** Only identify scenarios genuinely relevant to the actual features and user flows. Do not assume every screen needs every possible state.

---

# 2. Review Inputs

Use the following authoritative sources:

- **Completed product screens in Figma** — Primary subject of the review.
- **BA document and user flows** — Source of truth for confirmed business requirements and business logic.
- **Locked UI Kit (`00 — UI Kit`)** — Source of truth for design tokens and foundational styles.
- **Shared Component Library (`01 — Components`) & Pattern Library (`02 — Patterns`)** — Central libraries of reusable components (AI-created and human-created) and multi-component interaction patterns managed by `component-library-manager`.
- **Approved first screen** — Product-specific visual, layout, and hierarchy benchmark.
- **Existing UI states and interactions already designed** — Avoid flagging scenarios already covered.

If any required source is missing or Figma inspection is unavailable, state the limitation clearly before proceeding.

---

# 3. Review Process

For each relevant feature, user flow, and screen:

1. **Identify the happy path:** Confirm the primary intended user flow.
2. **Identify blockers:** Determine what could prevent the user from completing that flow.
3. **Identify relevant scenarios:** Surface applicable failure, empty, validation, permission, boundary, and unusual user scenarios.
4. **Audit current Figma coverage:** Check whether the existing Figma screens already handle each scenario.
5. **Flag missing or incomplete UI states:** Record every uncovered or partially handled scenario.
6. **Recommend the right UI treatment & component reuse:** Propose the most appropriate, lean UI pattern for each missing case:
   - Empty state
   - Inline validation
   - Error message
   - Alert or confirmation dialog
   - Toast or notification
   - Disabled state
   - Loading indicator
   - Retry action
   - Recovery flow
   - Alternative screen state
7. **Audit Component Library Opportunities (`01 — Components`):**
   - Identify duplicated UI patterns across screens that should be consolidated into shared components inside the proper fixed-width category frame on `01 — Components`.
   - Identify screens using inconsistent versions of the same component.
   - Check whether missing UI states (e.g., alerts, toasts, empty/loading/error states) can reuse existing components in `05 — Feedback` or other `01 — Components` categories before proposing new ones.

> **Pattern Discipline:** Do not automatically propose a separate full screen for every scenario. Reuse existing components, variants, and patterns from `01 — Components` and the locked `00 — UI Kit` whenever appropriate.

---

# 4. Missing Cases Report

Produce a structured **Missing Cases Report** (Markdown table recommended) containing these 8 required fields for every finding:

| Field | Details |
| :--- | :--- |
| **Feature or user flow** | Feature or end-to-end journey affected |
| **Related screen** | Exact Figma screen name / page / node reference |
| **Missing scenario** | Clear description of the uncovered edge case or failure scenario |
| **Trigger or condition** | What causes this scenario to occur |
| **Expected user-facing behavior** | Confirmed behavior from BA (or explicitly marked unclear) |
| **Recommended UI state or treatment** | Specific lean UI treatment reusing `00 — UI Kit` |
| **Severity** | `Critical`, `High`, `Medium`, or `Low` |
| **Requirement status** | `Confirmed`, `Assumption`, or `Needs BA Confirmation` |

### Prioritization Criteria
Prioritize findings that could:
- Block users from completing important tasks
- Cause data loss or incorrect user actions
- Create confusion about whether an action succeeded
- Leave users unable to recover from an error
- Cause important business flows to fail without clear feedback

> **No Invented Logic:** Never invent business rules or system behavior. Whenever expected behavior is unclear or missing from the BA document, mark Requirement status as **`Needs BA Confirmation`** and explain specifically what needs clarification.

---

# 5. Phase 6 Sub-States, Approval Gates, and Figma Changes

Phase 6 **cannot** be marked complete merely because the Missing Cases Report has been generated. Track and complete all four states in strict order:

1. **Review report generated:** Inspect the existing Figma designs and present the complete **Missing Cases Report** without modifying any Figma designs yet.
2. **Report approved by user *(Approval Gate 1)*:** Stop and wait for the user to review the report and explicitly approve which missing UI states should be implemented.
   - Keep every case marked **`Needs BA Confirmation`** explicitly unresolved. Never invent business behavior—let the user decide whether those items must be clarified before proceeding.
3. **Approved missing UI states implemented in Figma:** Implement **only** the user-approved missing UI states natively in Figma:
   - Reuse the locked `00 — UI Kit` strictly (propose any missing UI Kit component via `design-system-change-manager` first).
   - Preserve consistency with the approved first screen benchmark.
   - Keep all Figma output native and editable (auto-layout, component instances, Fill/Stroke/Text bound to real Variables per [`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md) (never hex-only), **native Figma Text Style bindings via `setTextStyleIdAsync`**, and **content-aware `HUG` Auto Layout with `textAutoResize = 'HEIGHT'`**—never screenshots, unlinked manual typography, or fixed `40px` heights on multi-line alerts/validation containers). Validate both `textStyleId` binding and zero text overflow/clipping post-generation.
4. **Completed missing-state updates approved by user *(Approval Gate 2)*:** Present the implemented missing-state updates (along with any still-unresolved `Needs BA Confirmation` items) and stop for explicit user approval.

> **Phase 7 Handoff Gate:** Only after all four states above are satisfied may the workflow proceed to **Phase 7 (`design-qa-reviewer`)**, passing the completeness report, approved updates, and any unresolved `Needs BA Confirmation` items as inputs.

---

# Figma Requirements

- Inspect actual Figma screens only when available tools support Figma access.
- Never claim to have inspected or updated Figma nodes, components, styles, or variables unless the tools actually executed and verified those actions.
- If Figma access or editing is unavailable, clearly explain the limitation and ask the user how to proceed.

---

# Important Rules

- **Runs after Phase 5, before Phase 7:** Confirm all planned product screens from Full Screen Design are complete before running this review; never allow Design QA to start until this review is completed and approved.
- **Report before editing:** Never modify Figma screens autonomously before the user reviews and approves the Missing Cases Report.
- **Stay strictly in UI scope:** Focus on user-facing states, feedback, and recovery—not backend QA or invented business logic.
- **Keep responsibilities distinct:** This skill discovers and closes missing UI scenarios; `design-qa-reviewer` audits overall visual quality, consistency, usability, accessibility, and final completeness.
