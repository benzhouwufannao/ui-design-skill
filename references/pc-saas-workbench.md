# PC SaaS & Admin Workbench Guide

Read this reference when designing, redesigning, or reviewing desktop PC SaaS admin panels, B2B distributor/merchant portals, operational consoles, or desktop analytics dashboards.

## 1. Navigation & Information Architecture (IA)

- **Preserve existing primary navigation first**: when extending an existing backend system, inspect its live screenshots or current menu before drawing. Keep the primary menu structure and item order consistent across sibling screens unless the brief explicitly asks for an IA overhaul.
- **Justify every new secondary entry**: never place a new feature arbitrarily. Assign new pages to secondary menus by user mental model and document a 1-sentence rationale ready for stakeholder review:
  - *Monitoring / daily reports / progress dashboards* → **Dashboard / 经营中心**
  - *Entity profiles / tags / segmentation / tiers* → **客户管理 / 会员管理** (who the user is)
  - *Campaigns / coupons / points ratio / incentives* → **营销管理** (how to incentivize them)
  - *Settlement / balance / payout / billing* → **财务 / 余额管理**
- **Reuse existing tabs before adding menu bloat**: when a new capability upgrades an existing configuration (e.g., tier-based points ratio upgrading base points settings), embed it as a new Tab inside the existing page instead of inventing a redundant submenu item.
- **Dual-column sidebar alignment**: for classic dark-primary + white-secondary navigation:
  - Keep the top header of the secondary column (`e.g., 52px`) **strictly equal in height** to the right-side main Topbar, connected by a continuous 1px bottom hairline.
  - Display the active primary module title cleanly in the secondary header; avoid leaving a blank white void above submenu items.
  - Keep the primary dark rail clean—place the official brand logo at the top without cluttering it with unrequested role badges unless multi-tenant switching requires one.

## 2. Desktop Viewport, Layout & Clipping Prevention

- **Standard validation viewport**: validate primary desktop screens at **1440×900** (or the product's actual target width) before expanding to remaining screens.
- **Explicit column-width budgeting**: calculate `availableTableWidth = viewportWidth - primaryNav - secondaryNav - horizontalPadding`. Ensure the sum of table column widths and gaps fits comfortably inside `availableTableWidth` so rightmost status/action columns are never clipped.
- **KPI numbers never wrap**: keep headline KPI figures (e.g., `¥ 2,486,500`, `128,600 分`) on a single line (`WIDTH_AND_HEIGHT` / `white-space: nowrap`), sized clearly above supporting labels.
- **Hierarchy of a workbench screen**:
  1. **Topbar** (`52px`): breadcrumb path + global scope/status tag + user identity.
  2. **Page Header**: concise page title + 1-line value subtitle + primary/secondary actions on the right.
  3. **Filter / Control Strip**: compact horizontal bar for time range, region/org drill-down, status, and search.
  4. **Summary KPI Row**: 3–4 scannable cards max, each showing value + delta/benchmark/status cue.
  5. **Primary Workspace**: hierarchical drill-down table, review queue, dual-column profile, or rule matrix + live calculator preview.

## 3. High-Contrast Brand Color & Token Hygiene

- **Avoid low-readability dark-bg + neon-text combinations**: for high-luminance brand accents (e.g., neon green, bright yellow), default to **bright brand fill + dark ink bold text** (`亮底黑字`) on active nav items, primary buttons, selected tabs, and highlight pills.
- **Semantic Chinese naming for team libraries**: when building or organizing local Figma color variables and text styles for Chinese product teams, group them by semantic Chinese paths (e.g., `品牌色/品牌主绿`, `中性色/主文字`, `状态色/警示橙底`, `标题/页面主标题`, `数据/KPI大数字`) while keeping the original English token name and hex in the `description` field for developer handoff.
- **Bind variables and styles, never raw duplicates**: set explicit variable `scopes` (`TEXT_FILL`, `FRAME_FILL`, `STROKE_COLOR`) so property pickers stay clean. In-place renaming preserves variable IDs without breaking existing bindings.

## 4. Icons & Brand Assets

- **Official brand logo**: reuse the project's exact vector logo asset (cloned from the file or brand kit) rather than approximating it with plain text.
- **Local vector icon libraries first**: when a local icon MCP such as **`shitu`（拾图）** is connected, pull a single consistent line-icon family (e.g., `Lucide` 16×16, `stroke-width="1.8"`) for all sidebar and utility icons. Replace `currentColor` with explicit high-contrast hex values matching active/inactive states.

## 5. Review-Ready Handoff Artifacts (B2B / Enterprise)

- **Keep production UI clean of spec clutter**: never place release-milestone pills (e.g., `2027.02 NI 上线范围`), parenthetical spec notes (e.g., `（平台端）`, `（二期新增）`, `（支持逐级展开）`), or long explanatory subtitles inside the actual UI frame. Move all requirement context, release timing, and business footnotes into the companion specification card so the UI frame looks like a real shipped product.
- **Side-by-side feature introduction cards**: for multi-screen B2B/SaaS requirement reviews in Figma, optionally pair each `1440×900` UI screen with a companion `420×900` specification card on its right covering:
  - Requirement IDs & module code
  - Target roles & release milestone
  - Data sources & upstream/downstream system integrations
  - Core interactions & business rules
  - Open questions / compliance or integration risks
- **Visual inspection gate**: capture and inspect rendered screenshots after composition and after any layout/navigation change—specifically checking for default opaque fills on helper auto-layout wrappers, Topbar full-width stretch, multi-line text height clipping, and rightmost table column overflow.
