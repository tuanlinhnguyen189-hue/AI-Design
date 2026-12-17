# Data Table & Semantic Soft Tags (`Table / Standard` + `Tag / Soft Pill`) — Component Specification & Build Recipe

Use whenever a **Data Table** (employee directory, portfolio table, operations list, audit log, high-turnover table) or **Status / Category Tag** is designed in Figma or web prototypes. This is the **default approved Data Table & Tag visual standard**.

> Always **discover first** (`TOKEN_BINDING_SPEC.md` Steps 1–3): reuse existing Variables, Native Text Styles, and linked icon library instances (`Horus LUME` / Fluent / Lucide) before drawing primitives.

---

## 1. Clean Data Table Anatomy

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│  [ico] EMPLOYEES       [ico] CODE    [ico] JOB TITLE    [ico] DEPT      [ico] OFFER   [ico] STATUS   │ ← Header Row (44px, clean white/subtle, 1px bottom border)
├────────────────────────────────────────────────────────────────────────────────────────┤
│  (av) Maximilian Weber  M0012346     Financial Manager  [ico] Finance   [Full-Time]   [Active]   ••• │ ← Data Row (52–56px, #FFFFFF, 1px #F1F5F9 bottom border)
│  (av) Anna Schmidt      M0012347     Accountant         [ico] Finance   [Full-Time]   [Active]   ••• │
│  (av) Antoine Leclerc   M0012348     Financial Analyst  [ico] Finance   [Full-Time]   [Probation]••• │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Exact Table Rules
- **Container:**
  - Pure white `#FFFFFF` (`color/bg/surface`), `cornerRadius = 12px` or `16px`, crisp `1px` border `#E2E8F0` (`#DCE3EE` on `#F1F5F9` canvas). **Avoid heavy drop shadows.**
  - **No vertical column borders** and **no alternating zebra row fills** — rely on generous row height and subtle horizontal hairline dividers (`1px`, `#F1F5F9`).
- **Header Row (`44px` or `48px` height):**
  - Background: `#FFFFFF` or ultra-light `#F8FAFC` (never heavy dark solid blue/gray header bars!).
  - Bottom border: `1px solid #E2E8F0`.
  - Column labels: `12px`, `Inter Semi Bold`, **UPPERCASE**, letter-spacing `+0.04em`, color `#94A3B8` (`color/text/muted`).
  - **Leading Column Icon:** Pair each column header with a subtle `12px` or `16px` outline icon (`#94A3B8`) spaced `8px` from the label for instant visual scanning.
- **Data Rows (`52px` or `56px` height):**
  - Padding: `12px` or `16px` vertical, `16px` or `20px` horizontal (strictly divisible by 4).
  - Hover state: soft brand tint `#EFF4FF` (`rgba(62, 101, 252, 0.04)`).
  - **Primary Entity Cell:** `32px` circular avatar (`border-radius: 99px`) + `14px` `Inter Medium/Semi Bold` `#0F172A` (`gap = 12px`).
  - **Structured Text / Code Cell:** `14px` `Inter Medium` `#1E293B` (tabular numerals for codes, dates, and numbers).
  - **Category / Department Cell:** `16px` subtle outline icon (`#475569`) + `14px` `Inter Regular/Medium` `#334155` (`gap = 8px`).
  - **Trailing Action Cell:** Clean horizontal ellipsis `•••` (`#94A3B8`, hover `#0F172A`), right-aligned.

---

## 2. Soft Tinted Semantic Tags (`Tag / Soft Pill`)

Never use harsh solid saturated badges for standard table statuses or categories. Always use **soft pastel fill + harmonious darker text**:

| Semantic Role | Examples | Fill (Light Mode) | Text Color | Radius | Padding |
|---|---|---|---|---|---|
| **Brand / Info** | `Full-Time`, `UA`, `Mới` | `#EEF2FF` | `#4F46E5` / `#3E65FC` | `8px` | `4px 12px` |
| **Success / Active** | `Active`, `Ổn định`, `Đạt` | `#ECFDF5` | `#059669` | `8px` | `4px 12px` |
| **Warning / Pending** | `Part-Time`, `Probation`, `Cần chú ý` | `#FEF9C3` / `#FFFBEB` | `#B45309` | `8px` | `4px 12px` |
| **Danger / Inactive** | `Not Active`, `Cao`, `Đặc biệt theo dõi` | `#FEF2F2` | `#DC2626` | `8px` | `4px 12px` |
| **Neutral** | `Chưa khai`, `Khác` | `#F1F5F9` | `#475569` | `8px` | `4px 12px` |

- Typography: `12px`, `Inter Semi Bold`, `line-height: 16px`, `white-space: nowrap`.
- Always `HUG` horizontally and vertically (`layoutSizingHorizontal = 'HUG'`, `layoutSizingVertical = 'HUG'`).
