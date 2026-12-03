# Text Field — Component Specification & Build Recipe (Reusable)

Use whenever a Text Field / Input is created, repaired or reviewed on `01 — Components / 02 — Forms`. Built and verified in Figma (horus file). Follow `TOKEN_BINDING_SPEC.md`; discover existing structure first and **repair in place** (keep node IDs, variants and existing instances).

## 1. What a correct Text Field must have
1. **Leading and trailing icon slots**, each with a **visibility toggle** and an **icon swap** — as native component properties, not detached or per-icon variants.
2. **Icons default OFF** when the component already has instances in use, so existing screens do not change. Examples showing them ON live in a separate examples row.
3. States: `Default`, `Focus`, `Error` (extend with Filled / Disabled / Read-only only when requested).
4. Every color, radius and gap bound to Variables; text bound to a native Text Style; text truncates instead of overflowing.
5. Auto Layout: fixed design-system height, text area `FILL`, icon slots fixed size.

## 2. Component properties
Existing variant axes stay as they are (here `Variant=Text Field`, `State=Default|Focus|Error`; variant name `Variant=Text Field, State=Focus`). Add:

| Property | Type | Default | Linked to |
| :--- | :--- | :--- | :--- |
| `Show Leading Icon` | BOOLEAN | `false` | `visible` of `Leading Slot` |
| `Leading Icon` | INSTANCE_SWAP | Fluent `Mail` (20, Regular) | `mainComponent` of the icon instance inside `Leading Slot` |
| `Show Trailing Icon` | BOOLEAN | `false` | `visible` of `Trailing Slot` |
| `Trailing Icon` | INSTANCE_SWAP | Fluent `Dismiss` (20, Regular) | `mainComponent` of the icon instance inside `Trailing Slot` |

Naming: `Show <Position> Icon` for the toggle, `<Position> Icon` for the swap — keep it identical across all form components (Select, Search, Textarea).
Never add a variant per icon. Add properties with `set.addComponentProperty(...)` on the COMPONENT_SET (works on an existing set).

## 3. Structure (per variant)
```text
Variant=Text Field, State=…       COMPONENT  HORIZONTAL, 260×42 FIXED, padding L/R 14, counter-align CENTER
  Leading Slot                    FRAME      HORIZONTAL, 24×24 FIXED, centered, no fill   [visible ← Show Leading Icon]
    Icon                          INSTANCE   Fluent icon 20×20 FIXED                         [mainComponent ← Leading Icon]
  <text>                          TEXT       Body / Regular, FILL width, textAutoResize HEIGHT, truncation ENDING, maxLines 1
  Trailing Slot                   FRAME      same as Leading Slot                           [visible ← Show Trailing Icon]
    Icon                          INSTANCE                                                  [mainComponent ← Trailing Icon]
```
- **Slot = 24×24 wrapper around a 20×20 icon.** The wrapper is the hit area (WCAG 2.5.8 ≥ 24×24) and keeps the visual icon fixed and centered when the trailing icon becomes a button (clear, reveal password). Never `FILL` an icon.
- Hidden slots take no space in Auto Layout, so the layout of old instances is unchanged.
- Text: set `textAutoResize='HEIGHT'`, then `layoutSizingHorizontal='FILL'` (after it is inside the auto-layout parent), `textTruncation='ENDING'`, `maxLines=1`. Long values end in `…`.
- Gap between slots and text: `itemSpacing` bound to `spacing/sm` (semantic). Horizontal padding 14 has no token → leave, report as `NOT APPLICABLE` / suggest a token.

## 4. Token mapping (verified names in this project)

| Part | Default | Focus | Error |
| :--- | :--- | :--- | :--- |
| Fill | `input/bg` | `input/bg` | `input/bg` |
| Stroke (inside) | `input/border-default`, 1 | `input/border-focus`, 1.5 | `input/border-error`, 1.5 |
| Text | `color/text/muted` (placeholder) | `color/text/primary` | `color/text/danger` |
| Icons | `color/icon/muted` | `color/icon/primary` | `color/text/danger`* |
| Radius (4 corners) | `radius/sm` (8) | same | same |
| Gap | `spacing/sm` | same | same |

\* No `color/icon/danger` exists — use the closest semantic token and report `MISSING TOKEN` as a suggestion. Do not create tokens in the locked collections without approval. Use **semantic** `radius/*` / `spacing/*` (collection `02 Semantic Tokens`), not the same-named primitives.

Typography: `Body / Regular` text style via `setTextStyleIdAsync` (never manual size/weight).

## 5. Showing the icons — examples row
Do **not** switch icons on in the main variants (it would alter existing instances). Add one auto-layout row under the set, named `Input / With icons (examples)`: one instance per state with both toggles ON, and the Error trailing icon swapped to Fluent `Error Circle` to demonstrate swap. Add a short caption (`Caption / XS`, `color/text/secondary`) explaining the four properties. Card hugs its content.

## 6. Build recipe (proven order)
1. **Read:** set structure & properties, `getInstancesAsync()` (note which pages use it), Variables, Text Styles, `get_libraries`, `search_design_system` for each icon (take `componentSetKey`).
2. **Guard:** abort if the variant structure is not the expected one (idempotency).
3. Import icon sets with `importComponentSetByKeyAsync(key)`; take variant `Size=20, Theme=Regular`.
4. `addComponentProperty` ×4 on the set; keep returned keys.
5. Per variant: bind `itemSpacing` and 4 radius fields; build each slot (`createAutoLayout`, fixed 24×24, `fills=[]`, append the icon instance, recolor its vector with a **resolved-color bound paint**); **insert the slot into the component first**, only then set `componentPropertyReferences` (`visible` on the slot, `mainComponent` on the icon) — doing it before insertion throws *"Can only set component property references on symbol sublayer"*; finally `slot.visible = false`.
6. Text: HEIGHT + FILL + truncation (§3).
7. Add the examples row; instances configured with `inst.setProperties({ [toggleKey]: true, [swapKey]: iconComponent.id })`.
8. **Validate** (§8) and screenshot.

## 7. Gotchas (hit during the first build)
- **Script errors roll back the whole `use_figma` call** — nothing is saved. Still re-read the canvas before retrying (`safeToRetryWithoutCanvasRead`).
- `componentPropertyReferences` only on nodes already inside the component (see step 5).
- A bound paint seeded with a placeholder color renders wrong: seed with `variable.resolveForConsumer(node).value` (see `TOKEN_BINDING_SPEC.md` Step 4). Screenshot to confirm.
- Property-key suffixes (`#2952:16`) are generated; look keys up by prefix (`k.startsWith('Show Leading Icon#')`), never hardcode.
- Instance-swap values are component node IDs (`variant.id`) — also for imported library variants.
- Adding properties does not change existing instances: they inherit defaults (toggles `false`).

## 8. Validation checklist
- [ ] Every variant: Fill, Stroke, 4 radii, `itemSpacing`, text fill, both icon fills `BOUND`; text has a Text Style; gaps reported as `MISSING TOKEN` / `NOT APPLICABLE`.
- [ ] 4 properties exist; toggle refs on both slots and swap refs on both icons in **every** variant.
- [ ] Slots 24×24, icons 20×20 fixed; hidden by default.
- [ ] Examples row shows icons on both sides, a swapped icon, and an ellipsis on long text; no black/missing colors.
- [ ] All pre-existing instances unchanged (size, text, hidden slots) — report the count and pages.

## 9. Recommended follow-ups (only when requested)
`Label` + `Helper text` (TEXT / BOOLEAN properties), `Filled`, `Disabled`, `Read-only` states, `Size` (SM/MD/LG), a TEXT property for the value/placeholder, `color/icon/danger` and `color/icon/inverse` tokens, a horizontal-padding token.
