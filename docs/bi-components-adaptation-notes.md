# Adaptation Notes for STAXAM BI Components (Future Product Instantiation)

When instantiating `visual-support-template` into `bi-components-support` (only after owner authorization and public release readiness), use **only** verified public facts from `https://staxam.com/bi/`, `https://staxam.com/products/bi-components/`, `https://staxam.com/support/#support-bi`, and `https://staxam.com/resources/publishing/`:

---

## 1. Verified Public Identity & Current Boundaries

<p align="left">
  <img src="../assets/bi-components-icon.png" alt="STAXAM BI Components icon" width="48" height="48" />
</p>

- **Product Icon (`README.md` header):** Replace the template header's `assets/staxam-mark.svg` with the pre-staged canonical icon `assets/bi-components-icon.png` (`300x300`), while keeping `assets/staxam-mark.svg` on the **Publisher** line for **STAXAM**.
- **Suite Name:** `STAXAM BI Components`
- **Relationship to Rankora:** Separate flagship 13-component professional suite. Rankora is an independent free visual and is not one of the 13 components.
- **Current Public Status (as published on `staxam.com`):**
  - **In development** — downloads are not available on `staxam.com` yet.
  - AppSource availability, native acceptance, and Power BI certification are **not verified** yet.
  - Do **not** invent prices, paid SKUs, licensing mechanics, release dates, or certification claims.

---

## 2. Documented 13 Components (Three Groups)

*Note: **Matrix** is a mode of **Data Table**, not a 14th component.*

| Group | Components |
| --- | --- |
| **Headline & Progress (3)** | `KPI Card`, `Gauge`, `Donut Ring` |
| **Compare & Explore (7)** | `Column Chart`, `Line Chart`, `Combo Trend`, `Bar List`, `Scatter Plot`, `Radar Chart`, `Tornado Chart` |
| **Detail & Structure (3)** | `Data Table` *(includes Matrix mode)*, `Header Bar`, `Background Panel` |

---

## 3. Documented Free vs Pro Split (On `staxam.com/support/`)

- **Free foundation:** All 13 components, normal professional styling, Arabic and RTL, local appearance, supported selection and tooltips, basic KPI, and supported fixed reference foundations.
- **Pro authoring:** Eligible calculated and second references, Reference Intelligence controls, advanced KPI comparison, connected Theme Sync authoring, and eligible effects.

---

## 4. Documented Guidance to Preserve in `bi-components-support`

- **Reference Intelligence (`Line Chart`, `Column Chart`, `Combo Trend`):**
  - Calculations describe prepared visible observations; a **Reference gap** (`actual − selected reference`) is not the same as a **Band breach** (outside bounds; values on a bound count as `Inside`).
  - Largest absolute gaps rank within the active owner, never across mixed units.
  - Hover inspects temporarily; click holds analytical context while register order stays fixed; click again or press `Escape` to clear.
- **Arabic & RTL:** Logical layout, locale direction, and isolated signs/values belong to Free; a numeric `Scatter Plot` X axis still increases left to right. Native Desktop/target-host verification remains required per component before claiming acceptance.
- **Issue / Discussion Template Additions for `bi-components-support`:**
  - Add a **Component** dropdown listing all 13 components (`KPI Card`, `Column Chart`, `Line Chart`, `Combo Trend`, `Radar Chart`, `Scatter Plot`, `Tornado Chart`, `Bar List`, `Data Table / Matrix`, `Donut Ring`, `Gauge`, `Header Bar`, `Background Panel`).
  - Add an **Authoring / Viewing Context** dropdown (`Free foundation`, `Pro authoring`, `Report viewer`, `Not sure`) only once commercial editions are officially launched and documented.
