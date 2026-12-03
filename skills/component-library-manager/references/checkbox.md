# Checkbox — Component Specification & Build Recipe (Reusable)

Use whenever a Checkbox is created, repaired or reviewed on `01 — Components / 02 — Forms`. Built and verified in Figma (horus file) — the recipe in §7 is the proven order of operations.

> Always **discover first** (`TOKEN_BINDING_SPEC.md` Steps 1–3): reuse the file's existing Checkbox, its variant naming and Variables. Repair in place (rename/resize existing variants, keep node IDs) — never regenerate, so existing instances stay linked.

## 1. What a correct Checkbox must have
A bare white box next to a solid blue square is **not** a complete Checkbox.
1. **A visible checkmark** in the Checked state (Fluent `Checkmark`, linked instance). A solid fill alone is not a checked state.
2. **Three sizes:** Small, Medium (default), Large.
3. **Identical outer size** for Unchecked and Checked: use `INSIDE` stroke on both (Checked stroke = its fill color), never change layer size between states.
4. **All color/radius properties bound to Variables**; icon recolored by Variable, not hex.
5. Auto Layout, fixed box, centered fixed-size icon.
6. Unchecked border contrast ≥ 3:1 against its background (WCAG 1.4.11) — verify, don't assume.

## 2. Component properties (match the file's convention)
In this project: `State` = `Unchecked` | `Checked`, `Size` = `Small` | `Medium` | `Large`, `Icon` = INSTANCE_SWAP. Variant names: `State=Checked, Size=Medium`.
- Do **not** rename an existing property/values unless asked (it would re-map existing instances). Add new values/properties next to existing ones.
- Optional extensions (only when requested): `Indeterminate` as a `State` value (same as Checked, `Icon` swapped to Fluent `Subtract`); interaction states (Hover / Focus / Disabled / Error) as a separate property so the matrix does not explode (keep total variants ≤ 30).
- **Default variant = first child of the set.** Make it `State=Unchecked, Size=Medium` by ordering children (`set.insertChild(i, node)`). Otherwise new instances default to Small.

## 3. Sizes (fixed, design-system-defined)

| Size | Box | Icon (Fluent Checkmark) | Stroke | Radius token | Label Text Style | Min hit area |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Small** | 16×16 | 12 | 1.5 | `radius/xs` (4) | `Body / Small` | 24×24 |
| **Medium** (default) | 20×20 | 16 | 1.5 | `radius/xs` (4) | `Body / Regular` | 24×24 |
| **Large** | 24×24 | 20 | 2 | `radius/xs` (4)* | `Body / Large` | 24×24 (44 on mobile) |

\* No 6px radius token exists; do not hardcode — report `MISSING TOKEN` if a larger radius is wanted.

Rules:
- Box and icon are `FIXED` and centered (parent: `layoutMode = HORIZONTAL`, both alignments `CENTER`, paddings 0). Never `FILL`/`HUG`.
- The Icon is one INSTANCE_SWAP default (`Size=16, Theme=Filled`) **resized** per variant (12 / 16 / 20) so every variant shares a single property default. Do not link a different icon size per variant.
- **Bigger sizes (XL etc.):** box = N; icon ≈ 0.8 × N rounded to a native Fluent size (12/16/20/24); stroke 2 for N ≥ 24; hit area ≥ max(24, N). Add as a new `Size` value on the existing set (clone a variant) — never a separate component. Needs approval if it extends a locked set.
- Mobile: interactive area ≥ 44×44 via a transparent hit-area wrapper; don't enlarge the visible box.

## 4. Token mapping (verified names in this project)

| Part | Unchecked | Checked |
| :--- | :--- | :--- |
| Fill | `color/bg/surface` | `color/bg/brand` |
| Stroke | `color/border/strong` | `color/border/brand` |
| Icon | — | `color/text/inverse` (no `color/icon/inverse` exists → note as suggestion, not blocking) |
| Radius | `radius/xs` (all 4 corners) | same |

Future states (use existing tokens; report gaps): Hover → `color/bg/brand-hover` / `color/bg/subtle`; Error → `color/border/danger` (+ `color/bg/danger`); Disabled → `color/text/disabled`, a disabled surface token if one exists. No `checkbox/*` Component Tokens exist; creating them in locked `03 Component Tokens` needs approval.
Stroke width has no token (leave unbound, document as `NOT APPLICABLE`).

## 5. Label variant (when requested)
`Checkbox / With Label`: box + label (+ optional helper). Label Text Style per size table (never manual typography); color `color/text/primary`; helper `color/text/secondary`. Label area `FILL` width, `textAutoResize = 'HEIGHT'`; row `HUG` vertically; box aligns to the first text line. Whole row is the click target.

## 6. Documentation display
Variant set as a **wrapping auto-layout grid**: rows = State, columns = Size, set width with a few px of slack (exactly-fitting widths wrap one column early). Set `layoutWrap = 'WRAP'`, `itemSpacing`/`counterAxisSpacing = 12`, padding 16, `counterAxisAlignItems = 'CENTER'`. Put the set in the `02 — Forms` card; make the card `HUG` so it follows the set. Add a component description (properties, sizes, token binding note).

## 7. Build recipe (Figma Plugin API — proven order)
1. **Read:** variables (`getLocalVariablesAsync`), `get_libraries` (Fluent must be added), `search_design_system` for `Checkmark` (set key from the result), existing set structure and instances (`getInstancesAsync`).
2. **Convert existing variants in place:** `layoutMode='HORIZONTAL'`, center alignments, paddings 0, `resize(box, box)`, both sizing modes `FIXED`, `strokeAlign='INSIDE'`, bind the 4 radius fields with `setBoundVariable('topLeftRadius' …, radiusVar)`. Rename to `State=…, Size=Medium`.
3. **Icon:** `importComponentSetByKeyAsync(key)` → variant `Size=16, Theme=Filled` → `createInstance()` → append to the Checked variant, name `Icon`; recolor its vector(s) via bound paint; `set.addComponentProperty('Icon','INSTANCE_SWAP', variant.id)` (works on an existing COMPONENT_SET) and set `icon.componentPropertyReferences = { mainComponent: key }`.
4. **Sizes:** `variant.clone()` (stays inside the set), rename, `resize`, set stroke weight, `icon.resize(12 | 20)`, set `FIXED` sizing.
5. **Re-link the swap property on every cloned Checked variant** — `clone()` drops `componentPropertyReferences`; re-assign `{ mainComponent: key }` on each.
6. **Order & grid:** `insertChild` to put the default (Unchecked/Medium) first, wrap layout (§6).
7. **Validate:** every variant has fills, strokes and 4 radius fields in `boundVariables`; icon fill bound; screenshot at 3× — check Unchecked border visible, Checked tick visible, equal outer sizes.

## 8. Gotchas (all hit during the first build)
- **Bound paint renders black if seeded with a placeholder color.** `setBoundVariableForPaint(paint, 'color', v)` keeps the paint's own `color`; with `{r:0,g:0,b:0}` the box renders black although `boundVariables` is correct. Seed the paint with the variable's resolved color: `const c = v.resolveForConsumer(node).value;` then `setBoundVariableForPaint({type:'SOLID', color:{r:c.r,g:c.g,b:c.b}}, 'color', v)`. Always screenshot — `boundVariables` alone does not prove it renders right.
- `setBoundVariableForPaint` returns a **new** paint: reassign to `fills` / `strokes`.
- Semantic and Primitive collections can both contain `radius/xs`: use the **semantic** one (`02 Semantic Tokens`), look up by ID, not by name.
- `clone()` loses INSTANCE_SWAP references (step 5). Wrap width needs slack. Default variant is the first child.
- Changing the box size (e.g. 18 → 20) resizes existing instances automatically; tell the user which frames contain instances.

## 9. Validation checklist (all must pass)
- [ ] Checked shows a real check icon; Unchecked/Checked share the same outer size per size.
- [ ] Small/Medium/Large exist for every state; default variant is Unchecked/Medium.
- [ ] Fill, Stroke, 4 radii, icon color are `BOUND`; no `UNBOUND` where a token exists; gaps reported as `MISSING TOKEN`.
- [ ] Icon is a linked Fluent instance, INSTANCE_SWAP wired on **every** Checked variant, fixed size, centered.
- [ ] Screenshot shows correct colors (no black boxes), visible Unchecked border, readable tick at 16px.
- [ ] Existing instances and node IDs preserved.
