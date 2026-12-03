---
name: design-qa-reviewer
description: Use this skill in Phase 7 (or on demand), after UI Design Completeness Review and approved missing-state updates, to review UI designs against BA requirements, the completeness review report, the locked UI Kit, the approved first screen benchmark, usability, accessibility, and implementation quality.
---

# Objective

Verify overall design quality, consistency, usability, accessibility, implementation quality, and completeness of the resulting Figma designs—including verifying that approved missing UI states from `ui-design-completeness-reviewer` were cleanly implemented—before final delivery, without silently changing locked design-system decisions.

> **Responsibility Boundary:**
> - **`ui-design-completeness-reviewer` (Phase 6):** Discovers missing UI scenarios, edge cases, unhappy paths, and failure states.
> - **`design-qa-reviewer` (Phase 7):** Audits the quality, consistency, usability, accessibility, and completeness of the resulting designs (including verifying approved missing-state updates).

---

# 1. Verify Review Inputs

Before starting a review, verify which source materials are available:

- BA documentation or completed BA requirement analysis
- **UI Design Completeness Review Report** (from Phase 6, including the list of user-approved missing UI states)
- Locked, user-edited UI Kit (`00 — UI Kit`)
- Shared Component Library (`01 — Components`), Pattern Library (`02 — Patterns`), and their live inventory
- Approved first screen and Approved Design Baseline (product-specific design benchmark)
- Target screens to review (including newly added missing-state updates)
- Relevant user flows and role/permission definitions

If any important source material is missing or inaccessible, clearly state the limitation and its impact on review coverage before proceeding.

---

# 2. Review Categories

## A. BA Requirement Coverage
- Verify that every screen accurately supports confirmed BA requirements.
- Check user flows, branching paths, entry/exit points, and role-based permissions.
- Identify missing requirements, contradicted business logic, or unsupported UI behavior.
- Never invent business rules or treat assumptions as confirmed requirements.

## B. UI Kit, Component Library & First-Screen Consistency
- Check colors, typography, spacing, radius, borders, shadows, and tokens against the locked `00 — UI Kit`.
- Verify component consistency across all screens against `01 — Components`.
- Verify that `00 — UI Kit` and `01 — Components` maintain fixed-width grouped category frames, multi-row horizontal grids, functional `00 — Navigation Index` internal links, and strict layer naming (no generic `Frame 123` / `Group 456` names).
- Verify that shared components are used as **native instances** where appropriate—flag unnecessary detached instances or manually duplicated UI patterns.
- Check that component variants and properties (e.g., Type, State, Appearance, optional slots) are used correctly and consistently.
- Check consistency with the **approved first screen** and **Approved Design Baseline** for product-specific layout, visual hierarchy, density, and patterns.
- Flag any unauthorized visual styles or ad-hoc deviations.
- Never silently change locked design-system decisions (`00 — UI Kit`) or arbitrarily reorganize approved category frames (`01 — Components`) during review.

## C. UX and Usability
- Check information hierarchy, scannability, and visual clarity.
- Verify that actions, labels, and feedback messages are clear and unambiguous.
- Identify unnecessary complexity, redundant steps, or user friction.
- Check navigation structure and cross-screen flow continuity.
- Flag confusing or inconsistent interaction patterns.

## D. UI States & Completeness Verification
Using the Phase 6 **UI Design Completeness Review Report** as input, verify:
- Every user-approved missing UI state from Phase 6 has been implemented in Figma.
- Relevant edge cases and unhappy paths (loading, empty, error, success, validation, disabled, permission, boundary/unusual states) are properly covered.
- Error, retry, and recovery states are visually and behaviorally consistent across screens.
- Adding missing states did not introduce new visual, spacing, or component inconsistencies against the locked `00 — UI Kit` or approved first screen.

Do not flag states that are not genuinely relevant to the feature under review.

## E. Visual, Accessibility (WCAG 2.2 AA), Responsive & Implementation Quality
- Alignment, grids, native Auto Layout, spacing consistency, and **content-aware `HUG`/`FILL` resizing** across Web and Mobile breakpoints (audit for unintended fixed heights such as `40px` on multi-line alerts/cards, vertical text clipping, or child overflow past parent bounds; flag any overflow/clipping as `High`)
- Typography readability, Web/Mobile scale adaptation, hierarchy, and **100% Native Figma Text Style Binding** (audit `textStyleId` on all generated `TEXT` nodes; flag any text layer using manual typography properties instead of an existing UI Kit Text Style as a `High` failure)
- Color contrast (WCAG 2.2 AA target — never claim compliance without verification) and Light/Dark semantic token integrity
- Component and Pattern visual consistency across `00 — UI Kit`, `01 — Components`, and `02 — Patterns` (clean native editable Figma layers, zero flattened screenshots or unnecessary detachments, Core vs. Project-Specific separation respected)
- Keyboard navigation, visible focus rings, accessible labels, touch target minimums, and reduced-motion considerations
- **Design Token Binding Audit:** Apply [`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md) Step 6 and §5 (severity) to actual Figma `boundVariables` across components, variants, states and screens. Never infer binding from matching HEX values; also run the spec's Step 7 regression check on any repaired items.
- **External Icon Library & Instance Swap Integrity:** Audit icon source consistency (approved external library), verify icons remain linked component instances (flag unnecessary detached SVGs), confirm fixed centered icon dimensions with zero stretching on resize, verify proper Auto Layout spacing & hit-target separation, and check `INSTANCE_SWAP` property configuration where applicable.
- **Design System Coverage Validation:** When auditing Design System readiness, classify every evaluated foundation, component, pattern, and documentation area strictly as `Complete`, `Partial`, `Missing`, `Not Applicable`, or `Unsupported / Requires Manual Work`—never mark an item `Complete` if it was only described and not implemented.

---

# 3. Severity Classification

Classify every finding using the following severity levels and explicitly explain the user impact of each issue:

| Severity | Definition |
| :--- | :--- |
| **Critical** | Blocks a core task, breaks a user flow, or violates an important confirmed requirement. |
| **High** | Major usability, accessibility, UI Kit consistency, or requirement coverage issue. |
| **Medium** | Noticeable inconsistency, UX friction, or missing secondary detail with moderate impact. |
| **Low** | Minor visual polish, micro-copy, or spacing refinement. |

---

# 4. Review Output

Structure every QA review report with the following sections (use Markdown tables where they improve scannability):

1. **Overall review summary** — Scope reviewed, sources verified, any input limitations, and high-level quality assessment.
2. **Findings grouped by severity** — Ordered from `Critical` to `Low`, clearly tagging whether each item is a confirmed requirement violation, UI Kit deviation, or design recommendation.
3. **Evidence or affected screen/component** — Exact screen name, page, flow, or component where each issue appears.
4. **Why each issue matters** — Concrete user, business, or maintainability impact.
5. **Recommended fix** — Specific, actionable remediation that respects the locked UI Kit and BA spec.
6. **BA questions or design decisions requiring approval** — Unresolved ambiguities, missing components, or changes requiring user or BA sign-off.
7. **Final status:**
   - **Pass** — No blocking or major issues; all verified requirements and quality checks are met.
   - **Pass with minor issues** — Ready for approval with only `Low` (or minor non-blocking `Medium`) polish items noted.
   - **Needs revision** — Contains `Critical` or `High` issues that must be resolved before approval.

> **Rule:** Never mark a design as **Pass** if important requirements, screens, or source materials could not be verified.

---

# 5. Review Behavior

- **Be objective and specific:** Cite exact screens, components, tokens, or requirements. Never give vague feedback such as "make it cleaner" without explaining the exact problem and fix.
- **Review only by default:** Do not modify designs automatically unless the user explicitly requests fixes.
- **Preserve the locked UI Kit:** Recommend fixes that reuse `00 — UI Kit`; if a UI Kit change is truly needed, flag it for explicit user approval.
- **Separate facts from suggestions:** Clearly distinguish confirmed requirement violations from optional design recommendations.
- **Work incrementally:** For large projects, review screen groups or workflows incrementally rather than rushing a shallow pass over everything at once.

---

# Figma Requirements

- Inspect actual Figma designs only when the available tools genuinely support Figma access.
- Never claim to have inspected Figma layers, component instances, styles, or variables unless the tools actually accessed and verified them.
- If visual inspection or direct Figma access is unavailable, clearly explain the limitation and request screenshots, exports, or another supported input from the user.
