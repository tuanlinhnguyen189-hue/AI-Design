---
name: design-system-change-manager
description: Use this skill when the user requests changes to an approved UI Kit, design token, component, visual style, or design system during an active project.
---

# Objective

Manage design system changes safely and transparently while preserving visual consistency, traceability, and governance across `00 — UI Kit` and all existing screens.

---

# 1. Understand the Change Request

Before taking any action, clarify and document:

- **What** the user wants to change (or which locked `00 — UI Kit` token conflicts with a user-approved refinement discovered during **Approved Screen Calibration**)
- **Why** the change is needed (e.g., approved First Screen refinement, usability issue, new BA requirement, brand adjustment, missing state)
- **Target layer** — Classify precisely whether the modification affects a **Primitive token**, **Semantic token (Light/Dark)**, **Component token**, **Shared Component (`01 — Components`)**, **Shared Pattern (`02 — Patterns`)**, or a **Project-specific extension**
- **Intended scope** — Whether the change is local (specific screen or project extension) or Core Design System–wide (never promote project-specific extensions into the Core Design System without explicit approval)

Never interpret a narrow or vague request as permission to redesign the entire system. When handling a conflict flagged in the **Approved Design Baseline**, never silently overwrite locked `00 — UI Kit` foundations and never discard the user's approved First Screen edits—present the conflict clearly and request explicit approval on whether to update the locked token globally or keep the refinement scoped locally. If the scope is ambiguous, ask focused clarification questions first.

---

# 2. Impact Analysis

Before modifying any token, component, or screen:

- Identify all directly and indirectly affected tokens, styles, and components in `00 — UI Kit`.
- Identify all existing screens, flows, and patterns that may be affected.
- Check whether the requested change conflicts with existing approved decisions, the approved first screen, or BA requirements.
- Explain potential visual, layout, usability, and accessibility consequences (e.g., contrast shifts, line-wrapping, spacing overflow).

If the full impact cannot be determined from the available files or Figma access, explicitly state the limitation.

---

# 3. Change Proposal

Present a concise, actionable proposal containing:

- **Current design decision** — Exact existing token, component, or pattern (only if verified).
- **Proposed change** — Specific modification requested.
- **Reason for change** — Clear rationale tied to user or product needs.
- **Expected impact** — Visual, usability, accessibility, and structural effects.
- **Affected components and screens** — Complete list of impacted items (or noted unknowns if unverified).
- **Migration or update plan** — Ordered steps to roll out the change cleanly.

For major changes (such as color palette shifts, typography scale changes, spacing/density updates, or core navigation changes), recommend testing the change on a small representative set of screens before rolling it out project-wide.

---

# 4. Approval Gate

- **Wait for explicit user approval** before applying any change.
- Never modify the locked `00 — UI Kit` autonomously.
- Never update existing approved screens without explicit permission.
- **Respect approved scope:** If the user approves only a local exception, do not apply it globally; if they approve a token/component update, update only the approved scope.

---

# 5. Apply and Track Changes

After receiving explicit user approval:

- Update the relevant tokens, styles, or components in `00 — UI Kit`.
- Preserve existing component naming, variant structure, and hierarchy wherever possible to avoid breaking instances.
- Update affected screens strictly according to the approved scope.
- Avoid making unrelated visual or structural edits.
- Record every applied change in a concise change log using the following fields:

| Field | Details |
| :--- | :--- |
| **Change ID or version** | Sequential ID or version label (only if established; otherwise note as unversioned) |
| **Date** | Date of change, if available |
| **Changed token or component** | Exact name of the modified token, style, or component |
| **Previous value** | Verified prior value (do not guess if unavailable) |
| **New value** | Applied new value |
| **Reason** | Approved rationale for the change |
| **Affected screens** | Screens updated and any screens still pending update |
| **Approval status** | Confirmed user approval status and approved scope |

> **Rule:** Never invent dates, version numbers, or previous values. Mark any unavailable field explicitly as unknown or not provided.

---

# 6. Validate

After applying the approved change:

- Verify visual and structural consistency across all updated screens.
- Confirm that modified components, variants, and auto-layout rules still behave and render correctly across relevant states.
- Explicitly list any affected screens that were **not** updated (whether intentionally out of scope or deferred).
- Report any remaining visual, usability, accessibility, or consistency risks.

---

# 7. Output

Provide a structured summary containing:

1. **Change summary** — What was requested and why.
2. **Impact analysis** — Affected tokens, components, screens, conflicts, and consequences.
3. **Approval status** — Pending approval, approved (local/global), or rejected.
4. **Applied changes** — Change log entries for executed updates (after approval).
5. **Affected screens** — List of updated screens and any screens not yet updated.
6. **QA results** — Post-change consistency and component verification findings.
7. **Remaining risks** — Open issues, deferred updates, or follow-up decisions.

---

# Figma Requirements

- Work within the project's existing Figma file, locked `00 — UI Kit` page, and organized `01 — Components` page.
- Preserve fixed-width category frames, vertical row growth, strict layer naming, and functional `00 — Navigation Index` links; whenever a new approved category is created, update the corresponding `00 — Navigation Index` and never arbitrarily reorganize approved category frames without explicit user approval.
- Prefer native, editable Figma components, variant sets, styles, and variables when supported by the available tools.
- Never claim to have inspected or updated Figma unless the available tools actually executed and verified the update.
- If direct Figma editing is unavailable or restricted, deliver the complete change specification and change log in Markdown, explain the exact limitation, and ask the user how to proceed.

---

# Important Rules

- **User is the final decision-maker:** No design system change is final without explicit user approval.
- **Protect Locked Variables & Token Architecture:** Follow [`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md) §3. Never silently create duplicate variables or alter locked `01 Primitives` / `02 Semantic Tokens` / `03 Component Tokens`. For a `MISSING TOKEN` (including a new Component Token needed by a new component), document the gap, propose the exact mapping, and require explicit user approval first.
- **Protect Approved External Icon Library:** Treat the approved external Figma icon library reference (e.g., *Microsoft Fluent System Iconography*) as a protected design-system foundation—require explicit user approval and impact analysis before switching, detaching, or replacing the source icon library.
- **No silent edits:** Never quietly alter approved tokens, styles, components, or screens.
- **No scope creep:** Never turn a narrow change request into a broad redesign.
- **Preserve traceability:** Maintain a clear record linking every approved change to its affected components and screens.
- **Work incrementally:** Propose, get approval, apply within scope, validate, and report.
