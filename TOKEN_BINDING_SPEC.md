# Design Token Binding Specification (Single Source of Truth)

**DESIGN SYSTEM FIRST — VARIABLE BINDING IS MANDATORY.**

This is the one shared specification for binding Figma Variables. `ENGINE_SPEC.md` and every skill **reference** this file and only state their own role-specific responsibility. Do not copy or re-word the procedure into individual skills.

A matching HEX value does **not** mean a property is connected to the Design System. A component or screen that only *looks* like the UI Kit is **not compliant**.

---

## 1. Scope

Applies to every color-bearing property (Fill, Stroke, Text color, effect color) on every component, variant, state, pattern and screen, in all 7 phases. Typography (`setTextStyleIdAsync`), spacing, radius and layout sizing follow `ENGINE_SPEC.md` §6; where spacing/radius/size Variables exist they must be bound the same way.

## 2. Required Workflow

### Step 1 — Read the Design System
Before generating or updating any UI, inspect the live Figma file (never documentation or screenshots alone):
1. Variable collections and their modes (Light/Dark where applicable) — `figma.variables.getLocalVariableCollectionsAsync()`.
2. Primitive, Semantic and Component tokens — `figma.variables.getLocalVariablesAsync()`.
3. Existing component properties and current bindings.
4. Approved component variants and states.

Documented token names do not prove a Figma Variable exists. Never create duplicate variables.

### Step 2 — Understand the UI requirement
Identify the **semantic role** of each property (e.g. Primary Button: background → primary interactive; text → inverse text; hover → primary hover; disabled → disabled bg/text). Choose tokens by meaning, never by visual similarity.

### Step 3 — Map properties to existing Variables
Build an internal map `UI property → actual approved Variable` (e.g. `Input Border → border-default`). Prefer **Component Tokens** where they exist, then **Semantic Tokens**; use **Primitives** directly only when no semantic/component token fits and the user has approved it.
Use the real names from the project, not the illustrative ones in this document.
If no suitable Variable exists → classify as `MISSING TOKEN`, report it, and stop for that property. Never silently introduce a color.

### Step 4 — Generate with real bindings
Apply structure, Auto Layout, text styles, spacing and radius first, then bind colors. API notes (common failure points):
- `figma.variables.setBoundVariableForPaint(paint, 'color', variable)` **returns a new paint**; it does not mutate the input. Assign the result back (`node.fills = [boundPaint]`, `node.strokes = [boundPaint]`). Calling it without re-assigning leaves the layer unbound.
- **Seed the paint with the variable's resolved color.** A paint created from a placeholder color (e.g. black) keeps that stored color and can render wrong even though `boundVariables` is correct. Use `const c = variable.resolveForConsumer(node).value` and build the paint from `c.r/c.g/c.b` before binding. Always take a screenshot as proof; `boundVariables` alone is not enough.
- Bind per variant and per state, not only the default variant.
- Bind in the correct mode context; verify Light and Dark resolve correctly.
- Do not apply a Variable's resolved HEX as a fallback.

### Step 5 — Screens inherit through components
1. Reuse approved component instances; keep their bindings.
2. Do not detach instances; avoid local color overrides.
3. Never re-apply hardcoded HEX on instances.
4. New elements not covered by a component go through Steps 1–4.

### Step 6 — Validate actual bindings
Inspect real `boundVariables` (never infer from HEX). Classify every relevant property:

| Status | Meaning |
| :--- | :--- |
| `BOUND` | Connected to the correct approved Variable. |
| `UNBOUND` | Hardcoded value although a suitable Variable exists. |
| `INCORRECT BINDING` | Connected to a semantically wrong Variable. |
| `MISSING TOKEN` | No suitable approved Variable exists. |
| `NOT APPLICABLE` | Binding not required. |

Fix `UNBOUND` / `INCORRECT BINDING` where permitted (your own generated content, or content the user asked you to repair). Report `MISSING TOKEN` and anything locked for user approval.

### Step 7 — Regression check after fixes
Confirm: appearance unchanged, dimensions unchanged, Auto Layout intact, text styles preserved, variants/states still work, Light/Dark work, and no manually approved design was overwritten. The goal is compliance without damaging the approved UI.

## 3. Governance

1. Reuse existing approved Variables before proposing new ones.
2. Never modify locked Variables without user approval (`design-system-change-manager`).
3. **Component tokens:** a new component that needs a token that does not exist is a `MISSING TOKEN`. Creating it inside the locked `03 Component Tokens` collection is a design-system change and needs approval; it is not a silent part of component creation.
4. Hardcoded HEX is not acceptable when an appropriate approved Variable exists.
5. Preserve user-created assets and manually approved designs; repair bindings in place rather than regenerating.
6. Do not restructure the 7-phase workflow.
7. **Scopes & selectability:** Primitive color variables must be selectable in pickers (explicit scopes, never `[]`) so designers can choose any shade; selectable does not mean preferred — components and screens still bind Semantic/Component tokens first, and a direct primitive binding there is `INCORRECT BINDING` unless approved. Full rules: `skills/ui-kit-generator/SKILL.md` §3.D.
8. **Precedence when rules conflict:** locked tokens & user-approved edits > this spec > reuse-before-creation > speed/convenience. When unresolved, stop and ask.

## 4. Responsibilities by skill

| Skill | Responsibility |
| :--- | :--- |
| `ui-kit-generator` | Create and maintain **actual** Variable collections (`01 Primitives` → `02 Semantic Tokens` Light/Dark → `03 Component Tokens`) with aliases; verify collections/modes match documentation. |
| `component-library-manager` | Generate components/variants/states with real bindings; run Step 6 before finishing; repair existing components in place. |
| `calibration-screen-designer` | Follow Steps 1–6 for the First Screen; during Step B treat unbound/hardcoded user edits as findings, not errors to overwrite. |
| `full-screen-designer` | Reuse components, preserve bindings, run Step 6 per batch. |
| `ui-design-completeness-reviewer` | Apply Steps 1–6 to every missing state it implements. |
| `design-system-change-manager` | Protect locked Variables; govern `MISSING TOKEN` and token changes. |
| `design-qa-reviewer` | Audit actual bindings (Step 6) and report violations by severity. |
| `design-workflow-orchestrator` | Enforce this spec at every phase; never treat a phase as complete with unresolved `UNBOUND` / `INCORRECT BINDING`. |

## 5. QA severity
- `UNBOUND` or `INCORRECT BINDING` where an approved Variable exists → **High**.
- `MISSING TOKEN` not reported to the user → **High**; reported and awaiting approval → **Medium** (tracked).
- A component claimed compliant on the basis of HEX match only → **High**.

## 6. Honest tooling & limitations
Never claim bindings were inspected, created or fixed unless the tools actually executed and verified it. If the available Figma integration cannot read or write Variable bindings (e.g. cannot read `boundVariables` or call `setBoundVariableForPaint`), state the limitation explicitly, mark the affected items `Unsupported / Requires Manual Work`, and give the exact manual steps (select layer → Fill → apply Variable from the library). Never report a hex-only result as compliant.

## 7. Definition of Done
- Existing approved Variables discovered and reused.
- Relevant properties bound (verified via `boundVariables`).
- Screens preserve component bindings.
- Hardcoded values identified and corrected where permitted.
- Missing tokens reported.
- Changing a Variable value updates dependent components and screens (verified by an actual token-change test, restored afterwards or run on a copy; never on locked tokens without approval).
- The workflow prevents recurrence (this spec referenced from all skills; QA audits it).

## 8. Worked example — OTP authentication screen (initial test case)

| Element | Property | Expected binding |
| :--- | :--- | :--- |
| Primary Button "Gửi mã OTP" | Fill | approved primary interactive Variable (currently hardcoded `#3E65FC` → rebind, do not create a new token) |
| Primary Button | Text color | approved inverse text Variable |
| Primary Button | Radius / padding / height | approved radius & spacing tokens / component sizing rule |
| Secondary Button "Quay lại đăng nhập" | Fill / Stroke / Text | approved secondary-button or border/text Variables |
| Email Input | Fill / Stroke / Focus stroke / Placeholder / Text | input surface / `border-default` / `border-focus` / secondary text / primary text |

Names above are illustrative; use the actual approved Variable names after Step 1.
