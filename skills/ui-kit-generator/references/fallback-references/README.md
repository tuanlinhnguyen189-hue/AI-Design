# Fallback Reference Library (Backup Only)

Nine reference UI screenshots supplied by the project owner. They exist **only as a backup** for `ui-kit-generator` Phase 1 — see "When to use" below. They are third-party designs: learn the **visual principles**, never copy logos, brand names, photos, copy text or exact layouts.

Hex values and font names below are **visual estimates from the images** (marked `≈` / "appears to be"), not extracted from source files. Confirm anything you depend on with the user.

## When to use (strict)

| Situation | Action |
| :--- | :--- |
| User provided **enough** references of their own | **Do not use this library.** |
| User provided **no** references (answered "no" at intake) | **Mode A — full fallback.** Tell the user you will use the built-in library, analyze all 9 images, build the UI Kit from the shared principles in §2, and say so in the Project Style Brief. |
| User provided references that **do not cover** some areas (e.g. no chart, table, calendar, modal, sidebar, auth) | **Mode B — gap fill.** Use only the images listed for the missing areas in §1. The user's references win on every conflict (color, font, radius, density). |

Always: (1) disclose in the Project Style Brief which parts came from the fallback library; (2) never let fallback images override the user's primary color or font; (3) view the images with the image-capable Read tool before relying on this summary — it is a lookup aid, not a replacement for looking.

## 1. Coverage map — which image to use for what

| # | File | Covers (use for these component / pattern families) |
| :--- | :--- | :--- |
| 01 | `01-auth-login-split-hero.png` | Auth screen (split layout, form card + gradient hero panel), text inputs with label above, focus ring on input, password field with trailing eye icon, "Forgot password" link, checkbox + inline link, primary full-width button, divider with "Or", secondary social-login buttons. |
| 02 | `02-hr-dashboard-kpi-charts-table.png` | App shell (left sidebar + page header + primary action), KPI stat cards with sparklines, area/line chart with gradient fill + tooltip + dashed gridlines + legend, select dropdowns (year/period), data table with header row, avatar + two-line cell, progress bars, semi-circle gauge, section cards with icon title. |
| 03 | `03-courses-sidebar-cards-chips.png` | Sidebar with section label (`LEARN`), "New" badges, active item as white pill, filter chips/tabs (selected = filled gray), content cards with icon tile, title, 2-line description, meta row (level • duration), thin progress bar. |
| 04 | `04-calendar-event-modal-forms.png` | Modal with soft gradient header + icon tile, tabs with icons, label-above fields, date/time/select inputs with leading icons and trailing chevron, time-range pair with arrow, toggle switch ("All day"), participant field + avatar stack, field group in a row (Platform + Link), blurred/dimmed backdrop. |
| 05 | `05-invite-modal-two-column-table.png` | Top navigation + secondary tab nav (selected = gray pill), two-column modal, input + button group (Copy / Send invite), text-link action with plus icon, QR/illustrative panel, avatar-initial list with status badges ("Invite sent" / "Invite accepted"), usage meter card with progress, filter pill with dismiss, data table with checkbox column, status pill (Enrolled), progress with %, star rating, row actions menu. |
| 06 | `06-job-board-modal-tags.png` | Hero banner with search input + button, list cards (logo tile, title, company, colored category tag chips, 2-line description, icon+label meta row), bookmark icon button, blurred background behind a centered modal. |
| 07 | `07-sidebar-menus-popovers.png` | Sidebar in **collapsed (icon rail)** and **expanded** forms, favorites list with colored dots and keyboard shortcut chips, active item (tinted row + left accent bar), nav badge ("NEW"), user/workspace switcher card, popover menus (profile menu with plan + Upgrade, workspace list with check mark), hover state rows. |
| 08 | `08-store-orders-charts-datepicker.png` | Stat tiles with delta badges (red ↓ / green ↑), selected-tile highlight, area chart with crosshair + tooltip, order summary card (line items, key–value rows, dashed divider, total, Cancel / Process buttons), table with bulk-action toolbar ("1 selected / Print / Export"), row checkboxes incl. indeterminate header, avatar + name cells, date-range picker with preset list and range highlight. |
| 09 | `09-finance-dashboard-bar-chart.png` | Sidebar with **solid primary active item**, `MENU` / `GENERAL` section labels, count badge, stat cards with delta pills and sub-text, grouped bar chart (two series: primary + light tint, rounded tops, striped highlighted bar, dark tooltip with marker), legend, period select. |

## 2. Shared visual principles (what the nine images have in common)

**Overall character:** clean, modern SaaS; calm, light, medium density; generous padding; one confident accent color on a neutral base. Content-first — decoration only in 2 of 9 (gradient mesh hero, blue banner).

**Surfaces**
- Page canvas: very light cool gray (≈ `#F1F2F5`–`#EEF0F4`); one image uses a warm light gray shell.
- Cards/panels: white, **1px hairline border** in very light gray, little or no shadow; large soft shadow only on modals/popovers.
- Card radius ≈ 12–16px; modal radius ≈ 20–24px; inputs/buttons ≈ 8–10px; pills/badges fully rounded or ≈ 6px.
- Backdrop for overlays: blurred and/or dimmed page behind a centered white modal.

**Color**
- Neutral ramp: cool slate (text ≈ `#111827`–`#1F2937`, secondary ≈ `#6B7280`, borders ≈ `#E5E7EB`, subtle fills ≈ `#F3F4F6`/`#F8FAFC`).
- Primary accent families seen: violet (≈ `#6D4AFF`–`#7C3AED`), indigo (≈ `#3B33D9`–`#4F46E5`), royal blue (≈ `#2563EB`–`#3B7BF6`). All sit in the **blue → violet** range; use a single primary per project.
- Semantic: green and red as tinted pills (light tinted background + darker text, e.g. ≈ `#E8F7EE`/`#16A34A`, `#FDECEC`/`#DC2626`); category tags use tinted orange / pink / blue chips.
- Charts: primary line/bars + a light sky/cyan secondary series; area fill = soft vertical gradient of the primary at low opacity; dashed light-gray gridlines.

**Typography** (appears to be Inter or a close geometric/neo-grotesque sans such as DM Sans / Plus Jakarta Sans / Work Sans — **default to Inter** unless the user specifies)
- Page titles ≈ 24–32px, medium weight (not heavy); card titles ≈ 16–18px medium/semibold; body ≈ 14px; captions/meta ≈ 12px in secondary gray.
- Big numbers (KPIs) ≈ 28–36px, medium weight; section labels uppercase ≈ 11–12px with letter-spacing (`MENU`, `LEARN`, `FAVORITES`).
- Strong hierarchy through size and gray levels more than through bold weight.

**Controls**
- Inputs ≈ 40–44px high, 1px light border, radius ≈ 8px, gray placeholder; label above the field (≈ 13px, secondary gray); leading icon and/or trailing chevron/eye; focus = 1.5–2px primary (or dark) border.
- Buttons: primary solid (accent), secondary white with 1px border, text/link buttons in accent; ≈ 36–44px high, radius ≈ 8–10px; icon + label common.
- Checkbox: rounded square ≈ 16–20px, primary fill with white tick when checked, dash when indeterminate (table header).
- Toggle switch, tabs (selected = filled gray pill or underline), filter chips, avatars (circle 32–40px, stacked groups), progress bars (6–8px, rounded, primary on light-gray track), badges/pills, tooltips (white card with shadow, or dark).
- Icons: outline style, ≈ 1.5px stroke, ≈ 20px, muted gray; occasional illustrated/3D icon tiles for content cards.

**Navigation / layout**
- Sidebar ≈ 230–260px wide (icon rail ≈ 60–70px when collapsed): icon + 14px label rows, active = light-gray/tinted pill, left accent bar, or solid primary fill; uppercase section labels; user/workspace card at the bottom; top bar with search and primary action.
- Page header = title + one-line description + primary action on the right; KPI row of 3–4 cards, then chart card(s), then table/list card(s).
- Spacing on a 4px grid; card padding ≈ 16–24px; row height in tables ≈ 56–64px with hairline separators; table header row on a light-gray fill.

## 3. Using it to build the UI Kit (Mode A)
1. View all nine images; list the component families you can see (use §1) and the principles in §2.
2. Primary color: if the user gave none, propose a royal-blue / indigo-violet from the observed range and flag it as an **Assumption**. Font: default Inter (verify with `listAvailableFontsAsync`).
3. Build tokens (11-shade ramps, semantic Light/Dark, component tokens, scopes per `SKILL.md` §3.D), typography, radius/shadow/spacing scales from §2, then the component inventory — covering the families in §1 (Actions, Forms incl. checkbox/toggle/select/date picker, Data Display incl. cards/KPI/badges/progress/table, Navigation incl. sidebar/tabs, Feedback incl. tooltip, Overlays incl. modal/popover, Data Visualization incl. line/area/bar/gauge).
4. Present the Project Style Brief (clearly marked **Source: built-in fallback library**), then stop at the Phase 2 lock gate as usual.

## 4. Licensing / originality note
The screenshots are third-party design work (brand names, logos, photos, copy). Use them as inspiration for system-level decisions only. Do not reproduce brand marks, partner logos, people photos, or product copy in any deliverable.
