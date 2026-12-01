---
name: ui-kit-generator
description: Use this skill in Phase 1–2 to analyze visual reference images and generate a reusable, native, editable UI Kit directly in Figma before BA analysis or screen design begins.
---

# Objective

Analyze visual reference images and generate a coherent, reusable, native, editable Figma UI Kit (`00 — UI Kit`) that establishes the visual system before the user refines and locks it as the project's design source of truth.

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
> - If visual reference images are missing, stop and ask the user to provide them before generating the UI Kit.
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

### A. Color Palette — Full 50–950 Scales & Semantic Mappings
- **11-Shade Scale:** For every main color family, generate all 11 shades: `50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950`.
- **Required Color Families:**
  - **Neutral / Gray**
  - **Primary / Brand**
  - **Additional Brand or Accent Colors** identified from the reference images
- **Semantic Color Scales** (generate full or applicable scales):
  - **Success**
  - **Warning**
  - **Danger / Error**
  - **Info**
- **Color Scale Rules:**
  - Derive the intended brand hue and visual direction directly from the reference images.
  - Build coherent, perceptually balanced light-to-dark steps where `500` represents the core color of each family.
  - Use lighter shades (`50–200`) for subtle backgrounds/tints and darker shades (`700–950`) for stronger emphasis and high-contrast text.
  - Never repeat the same HEX value across multiple shade steps.
  - Maintain accessible contrast for text, icons, borders, and interactive states.
  - Provide clear naming and exact HEX values for every shade.
  - **Semantic Mapping Rule:** Keep semantic tokens (such as `text-primary`, `surface`, `border`, `success`, `warning`, `danger`, `info`) mapped/aliased directly to the generated 50–950 color scale variables rather than defining isolated raw color values.
  - Generate scales and semantic mappings as native, editable Figma variables or color styles wherever supported.

### B. Typography — Full Scale (Up to 48px)
- Build a sensible, complete typography hierarchy covering:
  - Small text & captions
  - Labels
  - Body text
  - Headings
  - Large headings
  - Display / Hero text
- **Minimum Size Coverage:** Include suitable text styles covering at least `12, 14, 16, 18, 20, 24, 28, 32, 36, 40, and 48px` (avoiding arbitrary sizes).
- For every typography style, explicitly define:
  - Font family
  - Font size
  - Font weight
  - Line height
  - Letter spacing (where appropriate)
  - Semantic style name
- Create native, editable Figma text styles wherever supported.

### C. Spacing, Layout, Radius, Borders, Shadows & Iconography
- **Spacing:** Consistent spacing scale (e.g., 4px base grid)
- **Layout:** Page margins, content widths, grid, and responsive behavior
- **Radius:** Corner radius scale
- **Borders:** Stroke widths and styles
- **Shadows:** Elevation levels (only where needed)
- **Iconography:** Icon style, stroke weight, and standard sizes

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

- Place the entire UI Kit on a dedicated page named `00 — UI Kit`.
- Generate **native, editable Figma elements**—auto-layout frames, components, variant sets, styles, and variables—never screenshots or flattened placeholders.
- Organize `00 — UI Kit` into clean, structured, easy-to-edit sections:
  1. **Foundations / Tokens:**
     - **Color Scales Section:** Group each color family separately (Neutral/Gray, Primary/Brand, Accents, Success, Warning, Danger/Error, Info), displaying every shade from `50` to `950` with shade number, color name, and HEX value.
     - **Semantic Color Mappings Section:** Keep semantic color tokens (`text-primary`, `surface`, `border`, `success`, `warning`, `danger`, etc.) displayed in a separate subsection clearly referencing their underlying scale shades.
     - **Typography Section:** Display the full type scale from small text (`12px`) through Display/Hero (`48px`), showing each semantic style name, size, weight, line height, and a visual text sample.
     - **Spacing, Layout, Radius, Borders, Shadows & Iconography:** Visual specimens for spacing steps, corner radii, borders, elevation shadows, and icon sizing.
  2. **Core Components** — Reusable base components (buttons, inputs, controls, badges, avatars, icons).
  3. **Composite Patterns** — Navigation primitives, form groups, cards, table primitives, modals, and feedback patterns.
- Bind component properties to the defined semantic variables and text/effect styles wherever supported.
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
