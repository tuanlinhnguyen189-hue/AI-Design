# KPI Stat Card (`Card / KPI Stat`) — Component Specification & Build Recipe (Reusable)

Use whenever a **KPI Stat Card / Summary Metric Card** is created, repaired, or placed in any dashboard overview (on `01 — Components / 03 — Data Display` and across product screens). This is the **default approved KPI Stat Card style** across all projects unless the user explicitly requests a different visual direction.

> Always **discover first** (`TOKEN_BINDING_SPEC.md` Steps 1–3): reuse existing Variables, Native Text Styles, Effect Styles, and external Fluent Icon Library instances where available.

---

## 1. Visual Anatomy & Proportions (Default Approved Pattern)

Every KPI Stat Card follows a clean 3-zone vertical stack separated by a delicate horizontal divider:

```text
┌─────────────────────────────────────────────┐
│  [Icon 32×32]  Metric Label                 │  ← Zone 1: Header Row (Icon Badge + Label)
│                                             │
│  1000                       +1,204 hôm nay  │  ← Zone 2: Value (Left) + Inline Delta (Right)
│  ─────────────────────────────────────────  │  ← 1px Subtle Divider
│  Trung bình 2.3 giây / CV                   │  ← Zone 3: Footer Row (Contextual Note OR Trend Pill)
└─────────────────────────────────────────────┘
```

### Exact Layout Rules
- **Card Container:**
  - `layoutMode = 'VERTICAL'`, `itemSpacing = 12` or `16` (strictly divisible by 4 — never `14` or `18`).
  - Padding: `16px 20px` or `16px` (`spacing/4`–`spacing/5`, strictly divisible by 4).
  - Fill: `color/bg/surface` (`#FFFFFF` in Light mode) placed on a slightly deeper canvas (`#F1F5F9`) so cards pop cleanly **without heavy drop shadows**.
  - Border: `1px solid` `color/border/subtle` (`#E2E8F0` / `#DCE3EE`). Keep shadows off or ultra-subtle.
  - Corner Radius: `radius/lg` (`12px`, all 4 corners bound to Variable).
  - Sizing: `FILL` horizontally inside a horizontal KPI row (`gap = 12px` or `16px`, equal-width cards), `FILL` height inside a stretch row so all sibling KPI cards match height cleanly.
- **Zone 2 — Value + Inline Delta Row (`Horizontal, SPACE_BETWEEN, BASELINE/CENTER`):**
  - **Left (Primary Metric):** Restrained, crisp `20px–22px` (`Subhead 2/Semibold`, `600`, `#0F172A`) — **never** oversized `36px+` numbers and **never** `Bold (700+)`.
  - **Right (Inline Change / Delta):** `12.5px–13px` `Inter Medium/Semi Bold`, colored `#2563EB` (brand info) or semantic green/red (`+1,204 hôm nay`, `100 CV xử lý mỗi giờ`, `+ 30 phiên hôm nay`, `90% hoàn tất onboarding`). Alternatively, a compact semantic trend pill (`▲ +8,4%`) when space is tight.

### Zone 1 — Header Row (`Icon Badge` + `Label`)
- Horizontal Auto Layout (`itemSpacing = 8` or `12`, `counterAxisAlignItems = 'CENTER'`, `layoutSizingHorizontal = 'FILL'`, `layoutSizingVertical = 'HUG'`).
- **Tinted Soft Icon Badge (`32×32px` FIXED, `cornerRadius = 8px` bound to `radius/md`):**
  - Centered `16×16px` filled icon (prefer linked External Fluent Icon instance recolored via Variable; fallback to clean vector icon if library unavailable).
  - Soft pastel semantic fill + matching crisp semantic icon color:
    - **Amber / Total / Neutral-Warm:** Soft amber tint (`warning-subtle` / `amber-50`) + amber icon (`feedback/warning`)
    - **Blue / Stable / Active:** Soft blue tint (`brand-50` / `info-subtle`) + blue icon (`interactive/primary` or `feedback/info`)
    - **Purple / AI / Attention:** Soft purple tint (`purple-50` / `#F3E8FF` if semantic accent exists) + purple icon
    - **Green / Positive / Revenue / Verified:** Soft green tint (`success-subtle`) + green icon (`feedback/success`)
    - **Red / Critical / Alert:** Soft red tint (`danger-subtle`) + red icon (`feedback/danger`)
- **Metric Label:**
  - Native Text Style: **`Body 2/Medium`** (`14px / 20px`, Inter Medium).
  - Color: `color/text/secondary` (clean sentence case — **never** loud uppercase all-caps).

### Zone 2 — Metric Value (Restrained, Normal-Sized Number)
- **CRITICAL USER PREFERENCE:** Keep the KPI number **clean, compact, and normal-sized** — do **NOT** use giant `32px–48px` display numbers.
- Native Text Style: **`Subhead 2/Semibold`** (`20px / 32px`, Inter Semibold) — or `Subhead 1/Semibold` (`24px / 36px`) only for hero single-metric cards. Default for standard 4–6 column KPI rows is **`Subhead 2/Semibold` (`20/32`)**.
- Color: `color/text/primary`.
- Examples: `1000`, `500`, `$ 33,000`, `17 - 25 triệu`, `Kinh doanh`, `12`.

### Zone 3 — Subtle Divider (`1px`)
- Full-width (`layoutSizingHorizontal = 'FILL'`, height `1px` FIXED) horizontal divider rectangle between the Value and Footer.
- Fill: `color/border/subtle` (or `color/border/default` if `subtle` does not exist — always bound to Variable).

### Zone 4 — Footer Row (2 Standard Variants)
- **Variant 1 — `Footer=Subtitle` (Plain Metadata):**
  - Single-line muted caption: **`Caption/Regular`** (`12px / 16px`), `color/text/muted`.
  - Examples: `Cập nhật ngày 12/3`, `650 tin trong 3 tháng`, `Trung bình 2.3 giây / CV`.
- **Variant 2 — `Footer=Trend` (Trend Pill + Comparison Text):**
  - Horizontal Auto Layout (`itemSpacing = 8`, `counterAxisAlignItems = 'CENTER'`, `HUG` vertically).
  - **Trend Pill:** Padding `2px 8px`, `cornerRadius = 6px` (`radius/sm`), `HUG` width & height:
    - Positive (`▲ +7,1%`): Fill `color/feedback/success-subtle`, Text `Caption/Semibold` (`12/16`) bound to `color/feedback/success`.
    - Negative (`▼ -2,4%`): Fill `color/feedback/danger-subtle`, Text `Caption/Semibold` (`12/16`) bound to `color/feedback/danger`.
    - Warning/Neutral (`• 0%` or `⚠ 3 mới`): Fill `color/feedback/warning-subtle`, Text `Caption/Semibold` bound to `color/feedback/warning`.
  - **Comparison Label:** `Caption/Regular` (`12/16`) bound to `color/text/muted` (e.g. `so với 3 tháng trước`, `so với kỳ trước`, `so với hôm qua`).

---

## 2. Component Set Structure (`01 — Components / 03 — Data Display`)

Name: **`Card / KPI Stat`**
Recommended minimal variant matrix (clean, practical, ≤ 6 variants):
- `Footer=Subtitle, Tone=Brand` (default)
- `Footer=Subtitle, Tone=Success`
- `Footer=Subtitle, Tone=Warning`
- `Footer=Trend Up, Tone=Success`
- `Footer=Trend Down, Tone=Danger`
- `Footer=Trend Up, Tone=Brand`

All text layers MUST be bound to Native `Inter` Text Styles (`Body 2/Medium`, `Subhead 2/Semibold`, `Caption/Regular`, `Caption/Semibold`). All fills, strokes, and radii MUST be bound to Figma Variables (`setBoundVariableForPaint` seeded with resolved RGB so paints never render black).

---

## 3. Validation Checklist
- [ ] Header has `32×32` soft-tinted icon badge (`radius/md`) + `Body 2/Medium` sentence-case label (`color/text/secondary`).
- [ ] Metric value uses restrained **`Subhead 2/Semibold` (`20/32`)** (never oversized `32px+` display text).
- [ ] Crisp `1px` full-width subtle divider separates Value from Footer.
- [ ] Footer cleanly supports both plain subtitle (`Caption/Regular`) and Trend Pill (`▲ +X%` / `▼ -X%` + comparison text).
- [ ] 100% Native Text Styles + 100% Variable bindings + `Shadow / SM` effect style + equal-height sibling alignment in dashboard rows.
