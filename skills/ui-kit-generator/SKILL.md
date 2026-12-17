---
name: ui-kit-generator
description: Use this skill in Phase 1–2 to analyze visual reference images and generate a reusable, native, editable UI Kit directly in Figma before BA analysis or screen design begins.
---

# Objective

Analyze visual reference images and generate a coherent, reusable, native, editable Figma UI Kit (`00 — UI Kit`) that establishes the visual system before the user refines and locks it as the project's design source of truth.

---

# 0. Intake Questionnaire (Ask First — Before Any Analysis or Generation)

When Phase 1 starts (the user opens this project, says "start", or asks for a UI Kit), **do not begin analyzing or generating yet**. First send **one single message** with the questions below (in the user's language), so the user can supply everything at once and the UI Kit comes out better. Do not ask them one by one, and do not ask for BA documents.

| # | Question (ask in the user's language) | Why it matters / how the answer is used |
| :--- | :--- | :--- |
| 1 | **Do you have reference UI designs?** Ideally about **3** (screenshots or Figma links). | Primary source for visual style, density, radius, spacing, component look. 3 varied references give a more reliable direction than 1; 1–2 are acceptable. |
| 2 | **What is your primary (brand) color?** (HEX, or "pick it from the references") | Becomes the Brand primitive ramp (`500` anchor). If not given, derive it from the references and record it as an **Assumption** for the user to confirm. |
| 3 | **Which font do you want, or should I follow the text in the references?** | Sets the typography family. If "follow the references", identify the closest font; confirm it is available in Figma (`listAvailableFontsAsync`) and propose a close alternative if not. |
| 4 | **Do you have a sample UI / product I should analyze and learn the style from?** (Figma link, website URL, screenshots) — may be the same as question 1. | Analyzed for reusable principles (structure, hierarchy, tone). Learn the style; never copy it literally. |

**Vietnamese wording (use when the user writes Vietnamese):**
1. Bạn có bản UI tham khảo nào không? Khoảng 3 bản thì càng tốt (ảnh hoặc link Figma).
2. Màu primary của bạn là gì? (mã HEX, hoặc "lấy theo ảnh tham khảo")
3. Bạn muốn dùng font chữ nào, hay muốn theo font/text trong ảnh?
4. Bạn có UI mẫu nào để tôi phân tích và học theo style không? (link Figma, website, ảnh — có thể trùng với câu 1)

**Intake rules**
- **Ask first, then wait.** Do not generate the UI Kit until the user has answered or explicitly said to proceed without something.
- **Every answer is optional.** If the user skips an item: (1)/(4) no references → ask once more; if the user still has none, tell them you will use the **built-in Fallback Reference Library** (Mode A below) and continue after they agree; (2) derive from references and flag as Assumption; (3) default to "follow the references", else a neutral sans-serif (e.g. Inter) flagged as Assumption.
- **Do not re-ask what is already provided** in the conversation, attached images, or existing brand files.
- **Reading references:** for images, view them; for Figma links, read them with the available Figma tools (screenshot, design context, variables) and never claim to have inspected anything the tools did not return. If a link is inaccessible, say so and ask for screenshots.
- **Playback before building:** after receiving answers, summarize them as a short **Project Style Brief** (references used, primary color + source, font + source, style principles learned, assumptions) and let the user correct it. Then continue to Section 1.
- **Fallback Reference Library (backup only):** `references/fallback-references/` holds 9 curated reference UIs plus `README.md` (coverage map, shared style principles, usage rules). **Mode A (full fallback):** the user has no references → analyze all nine and build the whole UI Kit from them. **Mode B (gap fill):** the user's references miss some areas (e.g. charts, tables, calendar/date picker, modals, sidebar, auth) → use only the matching images from the README coverage map for those areas. **If the user's own references are sufficient, do not use the library at all.** The user's references, primary color and font always win on conflict. Always state in the Project Style Brief which parts came from the fallback library. Learn principles only — never copy logos, brand names, photos or copy.
- Keep the intake lean: it asks only these four things. Other optional inputs (brand guidelines, existing design system, constraints) are covered under Inputs below.

---

# Inputs

Required input:

- **Visual reference images** — Source of truth for visual direction, styling, and design inspiration.

Optional inputs (use only if provided):

- Existing brand guidelines
- Existing design system
- Project-specific visual constraints

> **Phase 1 Input Rules:**
> - **Do not require BA documents at this stage.** The UI Kit is generated from visual references, not BA documentation.
> - If visual reference images are missing, stop and ask the user (if they truly have none, use the Fallback Reference Library per §0) to provide them before generating the UI Kit (the Intake Questionnaire above is the first step and covers this).
> - Do not assume optional materials exist if they have not been provided.

---

# Workflow

## 1. Analyze Visual References

Inspect all provided reference images systematically for:

- **Visual style** — Overall aesthetic, surface treatment, contrast, and polish level.
- **Colors** — Brand accents, neutrals, backgrounds, surfaces, borders, text hierarchy, and feedback tones.
- **Typography** — Font families, type scale, weights, line heights, and hierarchy conventions.
- **Spacing** — Grid rhythm, container padding, vertical cadence, and density.
- **Layout patterns** — Structural framing, card/panel rhythm, and alignment patterns.
- **Borders & radius** — Stroke weights, dividers, and corner radius conventions.
- **Component appearance** — Visual styling of buttons, inputs, controls, badges, navigation, cards, tables, and overlays.

> **Rule:** Do not copy reference images directly. Extract reusable visual principles and translate them into native, editable Figma elements and components.

## 2. Define the Visual Direction

Summarize the extracted visual direction concisely:

- Overall design style and visual personality
- Density and layout approach
- Color direction
- Typography direction
- Borders, radius, elevation, and component styling direction

Tie each decision directly back to the provided reference images.

## 3. Generate Design Tokens

Define a clean, purposeful token system covering relevant categories:

### A. Color Palette — Three-Tier Tokens (Primitives 50–950, Semantic Light & Dark, Component Tokens)
- **Level 1 — Primitive Tokens (11-Shade Scale `50`–`950`):** For every applicable family (Primary/Brand, Secondary, Neutral, Accent, Success, Warning, Danger, Info—derived from the approved visual direction, not blindly generated), generate all 11 shades (`50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950`) with unique HEX values and `500` as core.
- **Level 2 — Semantic Tokens (Light & Dark Modes):** Always generate **both Light and Dark foundation modes** sharing the same semantic token structure:
  - **Text:** `text-primary`, `text-secondary`, `text-tertiary`, `text-disabled`, `text-inverse`, `text-link`
  - **Background:** `bg-canvas`, `bg-surface`, `bg-surface-subtle`, `bg-surface-elevated`, `bg-overlay`
  - **Border:** `border-default`, `border-subtle`, `border-strong`, `border-focus`
  - **Interactive:** `interactive-primary`, `interactive-primary-hover`, `interactive-primary-pressed`, `interactive-primary-focus`, `interactive-primary-disabled`
  - **Feedback:** `feedback-success`, `feedback-warning`, `feedback-danger`, `feedback-info`
  - Never simply invert colors for Dark Mode—verify contrast, surfaces, borders, and interactive states independently. Generate full Dark Mode component showcases only when required by the project.
  - Alias every semantic token to a Primitive variable (`VARIABLE_ALIAS`) rather than duplicating raw HEX values.
- **Level 3 — Component Tokens:** Create component-specific tokens where they add meaningful control (`button-primary-bg`, `button-primary-bg-hover`, `button-primary-text`, `input-border-default`, `input-border-focus`, `input-border-error`, `card-background`, `card-border`, `modal-overlay`) referencing Semantic tokens via aliases.

### B. Typography — Standard 13-Level × 3-Weight Native Figma Text Style Scale (Default)
Unless the user explicitly requests a different type system, generate the following **39 native Figma Text Styles** grouped cleanly by semantic level (`<Level>/<Weight>`, with `Regular`, `Medium`, and `Semibold` in every group — default typeface `Inter` when no other font is specified):

| Group Name | Size / Line-Height (`px`) | Letter Spacing (`px`) | Weights Generated |
| :--- | :--- | :--- | :--- |
| **`Caption`** | `12 / 16` | `0` | `Caption/Regular`, `Caption/Medium`, `Caption/Semibold` |
| **`Body 2`** | `14 / 20` | `0` | `Body 2/Regular`, `Body 2/Medium`, `Body 2/Semibold` |
| **`Body 1`** | `16 / 24` | `0` | `Body 1/Regular`, `Body 1/Medium`, `Body 1/Semibold` |
| **`Subhead 3`** | `18 / 28` | `-0.1` | `Subhead 3/Regular`, `Subhead 3/Medium`, `Subhead 3/Semibold` |
| **`Subhead 2`** | `20 / 32` | `-0.2` | `Subhead 2/Regular`, `Subhead 2/Medium`, `Subhead 2/Semibold` |
| **`Subhead 1`** | `24 / 36` | `-0.3` | `Subhead 1/Regular`, `Subhead 1/Medium`, `Subhead 1/Semibold` |
| **`Heading 5`** | `28 / 36` | `-0.4` | `Heading 5/Regular`, `Heading 5/Medium`, `Heading 5/Semibold` |
| **`Heading 4`** | `32 / 40` | `-0.5` | `Heading 4/Regular`, `Heading 4/Medium`, `Heading 4/Semibold` |
| **`Heading 3`** | `36 / 44` | `-0.6` | `Heading 3/Regular`, `Heading 3/Medium`, `Heading 3/Semibold` |
| **`Heading 2`** | `40 / 52` | `-0.8` | `Heading 2/Regular`, `Heading 2/Medium`, `Heading 2/Semibold` |
| **`Heading 1`** | `48 / 64` | `-1.0` | `Heading 1/Regular`, `Heading 1/Medium`, `Heading 1/Semibold` |
| **`Large 2`** | `60 / 72` | `-1.2` | `Large 2/Regular`, `Large 2/Medium`, `Large 2/Semibold` |
| **`Large 1`** | `72 / 88` | `-1.5` | `Large 1/Regular`, `Large 1/Medium`, `Large 1/Semibold` |

- **HARD RULE — NEVER USE BOLD (`700+`), MAX WEIGHT IS `SemiBold (600)`:** **Never** use `Bold` (`700`), `ExtraBold` (`800`), or `Black` (`900`) anywhere in UI Kits, Figma screens, or web prototypes (not on headings, not on KPI numbers, not on table titles, not on buttons or badges). The maximum permitted font weight is **`Semi Bold` (`600`)** (`Regular 400`, `Medium 500`, `Semi Bold 600` only) because `Bold` looks overly heavy and degrades clean SaaS visual hierarchy.
- **Figma Style Naming Rule:** Always use `<Group>/<Weight>` (e.g., `Caption/Regular`, `Body 2/Medium`, `Subhead 1/Semibold`, `Heading 1/Semibold`, `Large 1/Semibold`) so Figma's Text Styles picker displays clean, scannable collapsible folders (`Caption`, `Body 2`, `Body 1`, `Subhead 3..1`, `Heading 5..1`, `Large 2..1`).
- **Native Text Styles Mandatory:** Always create actual Figma Text Styles (`figma.createTextStyle()`) and bind every showcase specimen and generated UI text layer via `await textNode.setTextStyleIdAsync(styleId)`—never visual text samples alone.
- **Additional Roles (only when needed):** Add `Code/Mono` or dedicated Mobile overrides only when a project explicitly requires them; otherwise map Web and Mobile layouts cleanly across the 13-level scale.

### C. Spacing, Responsive Layout, Radius, Borders, Shadows, Iconography, Motion & Accessibility
- **HARD RULE — STRICT 4px / 8px SPACING GRID (DIVISIBLE BY 4 ONLY):** **Every** `padding` (`paddingTop/Right/Bottom/Left`), `gap` / `itemSpacing`, `margin`, and layout spacing value across UI Kits, Figma screens, components, and web prototypes **MUST be divisible by 4** (`4, 8, 12, 16, 20, 24, 28, 32, 40, 48, 56, 64...` — preferring the 8px rhythm `8, 16, 24, 32` for major layout/card spacing and `4, 8, 12` for compact internal spacing). **NEVER** use arbitrary non-4px numbers like `5, 6, 7, 9, 10, 11, 14, 15, 18, 22, 26`.
- **Spacing & Responsive Layout:** Strict 4px/8px-based spacing scale, page margins, container widths, column grids, gutters, vertical rhythm, and configurable **Desktop, Tablet, and Mobile** layout specifications.
- **Radius, Borders & Shadows:** Complete token scales for border radius, border width, elevation shadows (`Shadow / SM, MD, LG`), and accessibility focus rings.
- **Iconography (External Figma Icon Library):** Document the approved external icon library reference (**Primary:** *Microsoft Fluent System Iconography* — `https://www.figma.com/community/file/836835755999342788/microsoft-fluent-system-iconography`), sizing scale (`16/20/24px`), stroke weight, optical alignment, icon-text spacing, and the workspace library connection/publish requirements. **Do not** bulk-generate or copy the entire icon library inside `00 — UI Kit`; show only usage rules and representative linked specimens when the external library is connected.
- **Motion System (`08 — Motion System`):** Reusable duration tokens (`instant`, `fast`, `normal`, `moderate`, `slow`), easing curves, interaction feedback, entrance/exit patterns, and `prefers-reduced-motion` guidance (avoid decorative bloat).
- **Accessibility Foundations (`09 — Accessibility Foundations`):** Target **WCAG 2.2 AA** (color contrast ratios, focus indicators, keyboard navigation, touch target minimums `≥44×44px` mobile / `≥24×24px` web, semantic roles, accessible labels, error associations, reduced motion, screen-reader considerations). Never treat visual appearance alone as proof of compliance.

### D. Variable Scopes, Picker Visibility & Complete Ramps (Mandatory)
Figma only lists a Variable in a picker when its `scopes` match the property being edited (Fill, Stroke, Text, Radius, Gap…). A Variable with `scopes = []` is **hidden from every picker**—the designer sees only the one currently applied, which looks like "only a few colors exist". Never leave `[]` on tokens a designer must be able to choose.

| Token layer | Scopes to set |
| :--- | :--- |
| **Primitive colors** (every shade of every family) | `["ALL_FILLS", "STROKE_COLOR", "EFFECT_COLOR"]` — so the full ramp (e.g. brand 50–950, pink 50–950) is selectable for fill, stroke and effects. *Project override of the generic "hide primitives" advice.* |
| Semantic `bg/*` | `["FRAME_FILL", "SHAPE_FILL"]` (`canvas` may be frame-only) |
| Semantic `text/*` | `["TEXT_FILL"]` |
| Semantic `border/*` | `["STROKE_COLOR"]` |
| Semantic `icon/*` | `["SHAPE_FILL", "STROKE_COLOR"]` |
| Component color tokens | By role: fill → `FRAME_FILL` / `SHAPE_FILL`, text → `TEXT_FILL`, border → `STROKE_COLOR` |
| Spacing / gap | `["GAP", "WIDTH_HEIGHT"]`; radius → `["CORNER_RADIUS"]` |
| Raw numeric primitives (spacing/radius scale) | May stay `[]` — designers use the semantic numeric tokens |

Rules:
- Never use `ALL_SCOPES` as a shortcut; list scopes explicitly. Keep `hiddenFromPublishing = false` on all three collections so libraries stay usable in other files.
- **Complete ramps:** every color family must contain the full 11 shades (`50, 100 … 900, 950`; Neutral also `0`). Do not leave partial ramps (e.g. only 50/200/500/600) unless the user asked for a sparse family; if a family is intentionally partial, say so in the report.
- Selectable primitives are for exploration, documentation swatches and approved exceptions. Components and screens still bind **Semantic/Component tokens first** (`TOKEN_BINDING_SPEC.md`); a direct primitive binding on a component is reported as `INCORRECT BINDING` unless approved.
- **Validate after creation:** read `scopes` back for every variable and report counts per collection; confirm each family has 11 shades; then ask the user to open the picker (Fill → Libraries) and confirm they can see the whole ramp. Applied-variable display is not proof of visibility.

Use semantic token names where appropriate. Avoid bloated or unnecessary tokens—every token must have a clear purpose.

## 4. Define Reusable Components

Build a practical, reusable foundational component set informed by the visual references (e.g., buttons, text inputs, selects, checkboxes/radios/toggles, badges/tags, alerts/toasts, cards, tabs/navigation primitives, table primitives, modals/drawers).

For each component, define:

- **Component name** — Clear, consistent naming.
- **Purpose** — General UI role.
- **Variants** — Visual or functional variations (e.g., primary, secondary, ghost, destructive).
- **Sizes** — Relevant size options (e.g., sm, md, lg) only where needed.
- **Anatomy & content rules** — Key slots (label, icon, helper text, actions) and wrapping/truncation rules.
- **Component states** — Relevant interactive states:
  - Default
  - Hover
  - Active / Pressed
  - Focus (visible accessibility focus ring)
  - Disabled
  - Loading
  - Error / Validation
  - Selected / Checked (for selectable controls)
- **Accessibility & usability notes** — Contrast, minimum target size, labeling, and focus clarity.

Keep the kit lean and reusable—do not speculate on product-specific business flows before Phase 3.

## 5. Generate the UI Kit Directly in Figma

- Place all foundational tokens and styles on a dedicated page named **`00 — UI Kit`** (shared reusable product components live on `01 — Components` managed by `component-library-manager`).
- Generate **native, editable Figma elements**—auto-layout frames, styles, and variables—never screenshots or flattened placeholders.
- **Fixed-Width Grouped Category Frames & Functional Navigation Index:** Organize `00 — UI Kit` into separate, consistent fixed-width category frames (e.g., `1360px` wide) stacked vertically with balanced spacing (growing vertically by row, never expanding horizontally):
  0. **`00 — Navigation Index`** — Compact functional index at the top using native Figma internal node links (`hyperlink: { type: 'NODE', value: frameId }`) jumping directly to each foundation category (never decorative non-functional links).
  1. **`01 — Color System`** — Color families grouped horizontally with shades `50` to `950` in ascending order, consistent swatch dimensions, exact HEX & token names, plus a separate Semantic Color Mappings subsection referencing the scales.
  2. **`02 — Typography`** — Grouped by semantic hierarchy from `12px` captions up to `48px` Display/Hero, showing style name, size, weight, line height, letter spacing, and live text samples.
  3. **`03 — Spacing & Layout`** — Spacing tokens in ascending order with names and numerical values alongside desktop grid/layout rules.
  4. **`04 — Border Radius`** — Radius tokens ordered smallest to largest with clear visual previews and consistent labels.
  5. **`05 — Shadows & Elevation`** — Elevation tokens and focus ring previews ordered smallest to largest.
  6. **`06 — Iconography`** — Icon style, stroke weight, sizing, optical alignment, and reusable vector icon grid.
  7. **`07 — Data Visualization & Charts`** *(when applicable)* — Multi-series chart palette, axes, gridlines, and trend tones.
  8. **`08 — Motion System`** — Duration scale (`instant`–`slow`), easing curves, interaction transitions, and reduced-motion rules.
  9. **`09 — Accessibility Foundations`** — WCAG 2.2 AA contrast targets, focus rings, keyboard behavior, touch target minimums, and screen-reader rules.
- **Strict Layer Naming & Preservation:** Use numbered category frames and descriptive names (avoid generic `Frame 123` / `Group 456`). Never alter approved token values just to make the canvas look cleaner.
- Bind visual properties to the defined semantic variables and local text/effect styles wherever supported. Generate **actual** Figma Variable collections (`01 Primitives` → `02 Semantic Tokens` Light/Dark → `03 Component Tokens`) with real aliases—not visual swatches alone—and verify collections/modes match documentation, per [`TOKEN_BINDING_SPEC.md`](../../TOKEN_BINDING_SPEC.md).
- **Honest Tool Reporting:** Never claim to have created, inspected, or updated Figma variables, styles, or components unless the available tools actually executed and verified those actions. If Figma editing is unavailable, clearly explain the limitation, deliver the structured UI Kit specification, and ask the user how to proceed.

## 6. Phase 2 — User Refinement, Approval, and Lock

- **Mandatory Stop Gate:** Stop immediately after generating the initial UI Kit in Figma.
- **Invite Manual Editing:** Let the user review and manually edit/refine the UI Kit directly in Figma.
- **Wait for Explicit Lock:** Do not request BA documents, run BA analysis, or design any product screen until the user explicitly approves and locks the UI Kit.
- **User-Edited Source of Truth:** After approval, treat the user's edited `00 — UI Kit` as the project's immutable design source of truth.
- **No Autonomous Changes:** Never autonomously modify the locked UI Kit. Any later changes must go through `design-system-change-manager` with explicit user approval.

---

# Output Format

Present the Phase 1 deliverable in a concise, structured format using Markdown tables where helpful:

1. **Reference Analysis Summary** — Visual style, colors, typography, spacing, layout patterns, borders, radius, and component appearance extracted from the references.
2. **Visual Direction** — Concise design rationale grounded in the references.
3. **Design Tokens** — Structured tables for full 50–950 Color Scales (with HEX values), Semantic Color Mappings (referencing the scales), Expanded Typography Scale (12px–48px), Spacing, Layout, Radius, Borders, Shadows, and Iconography.
4. **Component Inventory** — Reusable components, variants, sizes, and relevant states created.
5. **Figma `00 — UI Kit` Status** — Page structure and verified Figma creation status (or tool limitations, if any).
6. **Phase 2 Approval & Lock Request** — Clear invitation for the user to review and manually edit `00 — UI Kit` in Figma, and explicitly approve/lock it before moving to Phase 3 (BA Document to First Screen).

---

# Important Rules

- **No BA documents required:** Never block Phase 1 waiting for BA documentation.
- **Do not copy references literally:** Extract visual principles and build native, editable Figma components.
- **Do not design product screens yet:** Stop at Phase 2 until the user explicitly approves and locks the UI Kit.
- **Keep the kit lean and usable:** Prioritize clarity, contrast, accessibility, and maintainability over decorative styling.
- **Work incrementally:** Generate the initial UI Kit cleanly and wait at the Phase 2 lock gate.
