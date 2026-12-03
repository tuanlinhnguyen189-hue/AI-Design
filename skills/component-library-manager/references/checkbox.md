# Checkbox — Component Specification (Reusable)

Use this whenever a Checkbox is created, repaired or reviewed on `01 — Components / 02 — Forms`. Token names are **illustrative**: map to the project's actual approved Variables first (`TOKEN_BINDING_SPEC.md` Steps 1–3). Missing token → `MISSING TOKEN`, never hex.

## 1. What a correct Checkbox must have
A bare white box next to a solid blue square is **not** a complete Checkbox. Required:
1. **A visible checkmark** in the Checked state (Fluent `Checkmark` icon, linked instance) and a **dash** in Indeterminate. A solid fill alone is not a checked state.
2. **All behavior states** (below), not just Unchecked/Checked.
3. **A label variant** (`Checkbox / With Label`) with optional helper text.
4. **Equal outer size** for every state: Unchecked must not look larger/smaller than Checked (account for stroke: use inside-aligned stroke, never change layer size between states).
5. **Sufficient contrast** of the unchecked border (≥ 3:1 against its background, WCAG 1.4.11), visible focus ring, and target size.
6. All color properties bound to Variables; all label text bound to native Text Styles; Auto Layout throughout.

## 2. Component structure
```text
Checkbox                      (COMPONENT_SET)
  Properties: Size, Checked, State (+ boolean/text props on the label variant)
Checkbox / With Label         (COMPONENT_SET or variant)
  Properties: Size, Checked, State, Label (text), Helper text (text, optional), Show helper (boolean)
```
- **Layer tree (box):** `Checkbox` (Auto Layout, hit area) → `Box` (fixed size, radius, fill, inside stroke) → `Icon` (INSTANCE_SWAP, fixed size, centered, hidden when Unchecked). Focus ring is a separate outside-aligned stroke/effect layer or `Focus` ring effect style, not a size change.
- **Property values**
  - `Checked`: `Unchecked`, `Checked`, `Indeterminate`
  - `State`: `Default`, `Hover`, `Focus`, `Disabled`, `Error`
  - `Size`: `SM`, `MD` (default), `LG`, `XL`
- Do not create invalid combinations as separate noise (e.g. Disabled+Focus). Keep Disabled+Checked/Unchecked/Indeterminate; Focus is keyboard-only and applies to all three `Checked` values.
- Do not name layers `Frame 123`; use `Box`, `Icon`, `Label`, `Helper text`, `Focus ring`.

## 3. Sizes (design-system-defined dimensions — fixed)

| Size | Box | Radius | Stroke | Icon (check/dash) | Gap box→label | Label Text Style | Row min-height | Min hit area |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SM** | 16×16 | 4 | 1.5 | 12 | 8 | `Body / Small` | 24 | 24×24 |
| **MD** (default) | 20×20 | 4 | 1.5 | 14 | 8 | `Body / Regular` | 24 | 24×24 |
| **LG** | 24×24 | 6 | 2 | 18 | 10 | `Body / Large` | 32 | 32×32 |
| **XL** | 28×28 | 6 | 2 | 20 | 12 | `Body / Large` | 36 | 36×36 |

Rules:
- Box and icon are `FIXED` size and centered—never `FILL`/`HUG`. The label area is `FILL` width with `textAutoResize = 'HEIGHT'`, so long labels wrap and the row hugs vertically (`layoutSizingVertical = 'HUG'`; row height above is only a minimum).
- **Alignment:** the box aligns to the **first line** of the label (top-aligned with the first line's center), not the vertical center of a multi-line label.
- **Larger custom sizes:** scale proportionally — box = N; radius ≈ N × 0.2 (min 4); icon ≈ N × 0.7 (round to even); stroke 2 for N ≥ 24; gap ≈ N × 0.4 (round to 2); hit area ≥ max(24, N). Add it as a new `Size` value to the existing set (needs approval if it extends the locked set), never as a separate one-off component.
- **Touch target:** on mobile variants the interactive area must be ≥ 44×44. Extend it with transparent padding on the hit-area wrapper; do not enlarge the visible box.
- Web minimum target ≥ 24×24 (WCAG 2.2 AA 2.5.8).

## 4. State × Checked matrix (token mapping — illustrative names)

| State | Box fill | Box stroke | Icon | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Unchecked / Default | `bg-surface` | `border-strong` (≥3:1) | hidden | |
| Unchecked / Hover | `bg-surface-subtle` | `border-strong` (darker step) | hidden | |
| Checked / Default | `interactive-primary` | `interactive-primary` | `text-inverse` (check) | |
| Checked / Hover | `interactive-primary-hover` | same | `text-inverse` | |
| Indeterminate | same as Checked | same as Checked | `text-inverse` (dash) | |
| Focus (any) | as its Default | as its Default | as its Default | + 2px `border-focus` ring, 2px offset, outside, no size change |
| Error (any) | Unchecked: `bg-surface`; Checked: `feedback-danger` | `feedback-danger` | `text-inverse` | + error helper text with `feedback-danger` text token |
| Disabled (any) | `interactive-primary-disabled` / disabled surface | disabled border | `text-disabled` | label uses `text-disabled`; no hover; cursor not applicable in Figma |

Pressed (optional): use `interactive-primary-pressed`. Add only if the product needs it.

## 5. Label variant
- Label: Text Style per size table, color `text-primary` (Disabled: `text-disabled`).
- Helper text (optional): `Caption` or `Body / Small`, `text-secondary`; Error: `feedback-danger`. Left edge aligns with the label, not the box.
- Whole row (box + label) is the click target.

## 6. Display on `01 — Components` (documentation frame)
- Fixed-width category frame `02 — Forms` (1360px); never grow horizontally.
- Layout: grid with **Checked** (Unchecked / Checked / Indeterminate) as columns and **State** as rows, with text labels for each; one grid for `MD` and a compact row per other size. Do not leave the default purple dashed component-set outline as the only presentation.
- Include a short usage note: when to use checkbox vs. switch vs. radio, and a Do/Don't.

## 7. Validation before finishing (all must pass)
- [ ] Checked shows a real check icon; Indeterminate shows a dash.
- [ ] Every state in the matrix exists; outer size identical across states.
- [ ] Fill, Stroke, icon color and label color are `BOUND` (inspect `boundVariables`).
- [ ] Label text has a native Text Style; long label wraps with no clipping.
- [ ] Icon is a linked Fluent instance with `INSTANCE_SWAP`, fixed size, centered.
- [ ] Hit area meets 24×24 (web) / 44×44 (mobile); focus ring visible; unchecked border ≥ 3:1.
- [ ] Existing user-created checkbox assets preserved (repair in place; keep node IDs and instances).
