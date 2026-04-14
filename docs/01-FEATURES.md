# profitclearity — Complete Feature Specification
## Every Page, Route, Feature, and UI Component

**Version:** 1.0
**Last Updated:** 2026-04-13
**Status:** Ready for Development

---

## TABLE OF CONTENTS

1. [Product Overview](#1-product-overview)
2. [Competitor Analysis](#2-competitor-analysis)
3. [Page Index](#3-page-index)
4. [Feature Specifications](#4-feature-specifications)
5. [User Flows](#5-user-flows)
6. [UI Components Library](#6-ui-components-library)

---

## 1. PRODUCT OVERVIEW

### 1.1 Vision Statement

profitclearity is a Shopify app that answers the single most important question for e-commerce merchants: **"Am I actually making money?"**

Unlike competitors that show vanity metrics (ROAS, total revenue), ProfitTrader shows **true net profit** after ALL costs: COGS, shipping, transaction fees, ad spend, returns, and custom expenses.

### 1.2 Target User

**Primary Persona:** Shopify store owner doing $10K-500K/month revenue

- Pain: "I see revenue in Shopify, but how much am I actually keeping?"
- Pain: "My ads show 4x ROAS, but I'm still cash-flow negative"
- Pain: "TrueProfit exists, but users complain about bugs and trust issues"
- Pain: "I need to know which products are actually profitable, not just which sell"

**Secondary Persona:** E-commerce CFO/accountant

- Needs: Tax-ready P&L reports
- Needs: VAT-aware reporting (EU merchants)
- Needs: Export data for accounting software

### 1.3 Core Value Proposition

| What We Do | Why It Matters |
|-----------|----------------|
| **One trustworthy number** | Merchants don't need 50 metrics—they need to know if they're profitable |
| **COGS snapshot preservation** | When supplier prices change, historical profit doesn't break |
| **VAT-aware reporting** | EU merchants see numbers that match their bank deposits |
| **POAS, not just ROAS** | Shows actual profit from ads after ALL costs |
| **Flat-rate pricing** | Don't punish merchants for growing |

### 1.4 Killer Differentiators

1. **COGS Snapshot Preservation** — No competitor does this correctly. TrueProfit recalculates historical data when costs change = broken trust.

2. **"Am I Making Money?" Focus** — Every page leads with ONE number. Competitors show dashboards with 50 metrics.

3. **VAT-Aware Profit** — Detect merchant's tax region, separate VAT from revenue. Numbers match bank deposits.

4. **Smart COGS Onboarding** — AI estimates COGS from product category + price. No competitor does this.

5. **Profit Timeline** — Visual timeline showing exactly when and WHY profit changed. No competitor has this.

6. **CSV Bulk Import** — COGS, shipping costs, expenses. TrueProfit doesn't support this.

7. **Returns & RTO Tracking** — Track how reverse logistics destroys profit. No competitor does this.

---

## 2. COMPETITOR ANALYSIS

### 2.1 TrueProfit ($35-200/mo, 70K installs)

| Strengths | Weaknesses (Our Opportunities) |
|-----------|-------------------------------|
| Real-time profit, clean dashboard | Trustpilot 2.9/5 — trust issues |
| Mobile app (iOS + Android) | Bugs reported frequently |
| NPAS metric (profit on ad spend) | No VAT handling — EU merchants can't trust numbers |
| First-party attribution | Mobile app "really limited" |
| 7 ad platform integrations | Recalculates historical COGS when price changes |
| 6 shipping integrations | No QuickBooks / accounting sync |
| P&L reports | No CSV bulk import for expenses |
| | Per-order pricing model (penalizes growth) |
| | Complicated setup for beginners |

### 2.2 Polar Analytics ($300-1,020/mo)

| Strengths | Weaknesses |
|-----------|-----------|
| Multi-touch attribution | WAY too expensive for sub-$500K merchants |
| Multi-channel (Shopify + Amazon) | Complex — built for analysts, not merchants |
| Data warehouse export | Overkill for most merchants |
| Advanced cohort analysis | Slow onboarding (weeks, not minutes) |

### 2.3 BeProfit (REMOVED from App Store)

| Strengths | Why It Died |
|-----------|-------------|
| Was a Shopify Staff Pick | "Too expensive and sometimes not precise" |
| Good feature set | $79/mo excluded beginners |
| | Accuracy issues lost trust |

### 2.4 New Entrants (ProfitHelm $19/mo, ProfitSprint, ProfitOne)

| What They Do | What They Lack |
|-------------|---------------|
| Cheaper pricing | Still early stage, single founders |
| POAS focus | Limited integrations |
| | No proven traction |

---

## 3. PAGE INDEX

| # | Page | Route | Access | Priority | Key Differentiator |
|---|------|-------|--------|----------|-------------------|
| 1 | Onboarding Wizard | `/onboarding` | New installs | P0 | AI COGS estimation, 3-min setup |
| 2 | Dashboard | `/` | All | P0 | "Am I making money?" hero number |
| 3 | Profit Timeline | `/profit-timeline` | All | P0 | Unique — no competitor has this |
| 4 | Profit Detail | `/profit/:dateRange` | Paid | P0 | VAT-aware breakdown |
| 5 | Orders | `/orders` | All | P0 | Per-order profit with COGS snapshot |
| 6 | Order Detail | `/orders/:id` | All | P0 | "Show me the math" breakdown |
| 7 | Products | `/products` | All | P0 | Profit/loss per product ranking |
| 8 | Product Detail | `/products/:id` | All | P0 | Per-variant profitability |
| 9 | COGS Manager | `/cogs` | All | P0 | AI estimates + CSV + snapshot history |
| 10 | Ad Accounts | `/ad-accounts` | All | P0 | POAS-focused connection flow |
| 11 | Ad Performance | `/ad-performance` | Paid | P1 | POAS per campaign/platform |
| 12 | Expenses | `/expenses` | All | P1 | CSV bulk import |
| 13 | Shipping Rules | `/shipping-rules` | Paid | P1 | CSV import + smart suggestion |
| 14 | Returns & RTO | `/returns` | Paid | P1 | Unique — no competitor tracks this |
| 15 | P&L Reports | `/reports` | Paid | P1 | Tax-ready, accountant-friendly |
| 16 | Settings | `/settings` | All | P0 | Preferences |
| 17 | Billing & Plan | `/settings/billing` | All | P0 | Flat-rate pricing |
| 18 | Notifications | `/settings/notifications` | Paid | P1 | Smart profit alerts |
| 19 | Data Export | `/settings/export` | All | P1 | CSV + JSON + tax-ready export |
| 20 | Plan Limit | `/plan-limit` | Shown when limit hit | P0 | Upgrade prompt |

---

## 4. FEATURE SPECIFICATIONS

### Page 1: Onboarding Wizard

**Route:** `/onboarding`
**Access:** New installs only
**Remix File:** `app/routes/_app.onboarding.tsx`

#### Purpose
Get merchant from install to first trustworthy profit number in under 3 minutes.

#### Steps

**Step 1: Welcome + Store Scan (10 seconds, automatic)**
- Pull store info: plan, currency, timezone, tax region
- Count orders from last 90 days
- Count products + variants
- Check if Shopify already has COGS data on variants
- Detect VAT region (EU, UK, US, etc.)

**Display:**
```
┌─────────────────────────────────────────────┐
│  Welcome to profitclearity! 🎉              │
│                                             │
│  We found your store:                       │
│  mystore.myshopify.com                      │
│                                             │
│  Store scan complete:                       │
│  • 47 products, 128 variants                │
│  • 234 orders in last 90 days               │
│  • 12 variants already have costs           │
│  • VAT region: EU (detected)                │
│                                             │
│  [ Let's Track Your Profit ]                │
└─────────────────────────────────────────────┘
```

**Step 2: Smart COGS Setup**
THREE ways to set COGS (all in onboarding):

1. **Import from Shopify** (auto-detected): If `inventory_item.cost` exists, one-click import
2. **AI COGS Estimation** (unique): Estimates based on category + price + industry benchmarks
3. **Quick Manual Entry**: Inline editable table, Tab to next row

**Display:**
```
┌───────────────────────────────────────────────────────────────┐
│  Set Your Product Costs                                      │
│                                                               │
│  These costs determine your profit accuracy.                 │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Product        Variant    Price    COGS    Margin      │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │  Widget Pro     Blue       $19.99   [8.50]  57.4%       │ │
│  │  Widget Pro     Red        $19.99   [8.50]  57.4%       │ │
│  │  T-Shirt        Large      $29.99   [12.00] 60.0%       │ │
│  │  (AI estimated)                      ↑                  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  💡 Tip: We estimated some costs. Adjust as needed.          │
│                                                               │
│  [ Upload CSV ]  [ AI Estimate Missing ]  [ Save & Continue ]│
└───────────────────────────────────────────────────────────────┘
```

**Step 3: Connect Ad Account**
- Platform cards with POAS preview
- OAuth flow for Meta (primary)
- Skip option

**Step 4: Your Profit Number**
- Celebration state with THE NUMBER
- "Your estimated profit last month: $4,230"
- Quick breakdown card

#### Components
`Card`, `Button`, `ProgressBar`, `TextField`, `InlineGrid`, `Badge`, `Spinner`, `DropZone`

---

### Page 2: Dashboard

**Route:** `/`
**Access:** All users
**Remix File:** `app/routes/_app._index.tsx`

#### Purpose
Answer one question — "Am I making money?"

#### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  NET PROFIT                              +12.3% vs last 30d │
│  $4,230.50                                                  │
│  ████████████████████████████████████████  23.4% margin    │
│                                                             │
│  You made $141/day in profit this month                    │
├─────────────────────────────────────────────────────────────┤
│  [Daily] [Weekly] [Monthly]  [vs last period ▼]            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Cost Breakdown (March)                            │   │
│  │  Revenue $18,050                                   │   │
│  │  ████████████████████████████████████████████████  │   │
│  │  COGS    $5,400  ████████████████                  │   │
│  │  Ads     $4,200  ████████████                      │   │
│  │  Shipping $1,890 ██████                            │   │
│  │  Fees      $525  ██                                │   │
│  │  Refunds   $680  ██                                │   │
│  │  Expenses $1,125 ████                               │   │
│  │  PROFIT   $4,230 ████████████████ (23.4%)          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Profit Trend                     [7D|30D|90D|Custom]│   │
│  │  (Area chart showing daily profit)                  │   │
│  │                                       ● ● ●          │   │
│  │  $5K █                           ● ● ● ● ● ● ●       │   │
│  │  $4K █                       ● ● ●                   │   │
│  │  $3K █                   ● ● ●                       │   │
│  │       └─────────────────────────────────────────     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Recent Orders | Action Alerts                              │
│  ┌─────────────────┐ ┌─────────────────────────────────┐   │
│  │ #1023  $45.20   │ │ ⚠️ 3 products have no COGS      │   │
│  │ #1022  $12.80   │ │ ⚠️ Meta token expires in 5 days │   │
│  │ #1021  -$8.50   │ │ ⚠️ Margin on Blue Widget -20%   │   │
│  └─────────────────┘ └─────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- Hero number: Net profit with trend
- Profit Health Bar: Green/yellow/red with actionable tip
- Cost Breakdown Mini-Chart: Click any bar → navigate to detail
- Profit Trend Chart: Anomaly markers clickable
- Recent Orders Preview: 5 most recent
- Action Alerts: Clickable cards to fix issues

#### Components
`Card`, `Text`, `Button`, `Select`, `DatePicker`, `DataTable`, `Badge`, `Tooltip`, `Banner`
`Recharts` (AreaChart)

---

### Page 3: Profit Timeline (UNIQUE DIFFERENTIATOR)

**Route:** `/profit-timeline`
**Access:** All users
**Remix File:** `app/routes/_app.profit-timeline.tsx`

#### Purpose
Visual timeline showing WHY profit changed — what caused the shift.

#### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Profit Timeline — March 2026                               │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  Mar 28: Best day ever                             │     │
│  │  📈 45 orders, $1,800 profit                        │     │
│  │  Impact: +$340                                      │     │
│  │                                                      │     │
│  │  Mar 25: Supplier price change                      │     │
│  │  ⚠️  COGS up 15% on Product X                       │     │
│  │  Impact: -$420                                      │     │
│  │                                                      │     │
│  │  Mar 22: Shipping rate increase                     │     │
│  │  📦 New carrier contract: $2/order more             │     │
│  │  Impact: -$180                                      │     │
│  │                                                      │     │
│  │  Mar 20: Refund wave                                │     │
│  │  ↩️ 12 refunds processed                             │     │
│  │  Impact: -$890                                      │     │
│  │                                                      │     │
│  │  Mar 18: New product launched                       │     │
│  │  🎉 "Blue Widget Pro" released                      │     │
│  │  Impact: +$340                                      │     │
│  │                                                      │     │
│  │  Mar 15: Ad spend spike                             │     │
│  │  📈 Campaign "Spring Sale" budget doubled           │     │
│  │  Impact: -$1,200 (profit dropped 40%)               │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  What Changed Your Profit This Month:              │     │
│  │                                                     │     │
│  │  + More orders (20% increase)            +$3,400    │     │
│  │  + New product launch (Product X)       +$1,200    │     │
│  │  - Higher ad spend (Meta campaign)      -$2,800    │     │
│  │  - COGS increase (Supplier Y)           -$900     │     │
│  │  - More refunds (12 vs 5 last month)    -$680     │     │
│  │  - Shipping rate increase               -$420     │     │
│  │  ─────────────────────────────────────            │     │
│  │  NET CHANGE                                   -$200│     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- Vertical timeline with event cards
- Each event: Icon, impact amount, explanation
- Click event → drill down
- Profit Impact Analysis: Bar chart of positive/negative impacts
- Trend Comparison: Side-by-side metrics

#### Components
`Card`, `Text`, `Badge`, `DataTable`, `Tooltip`, `Button`, `Divider`
`Recharts` (BarChart)

---

### Page 4: Profit Detail

**Route:** `/profit/:dateRange`
**Access:** Paid plans
**Remix File:** `app/routes/_app.profit.$dateRange.tsx`

#### Purpose
Complete cost breakdown with VAT awareness.

#### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Profit Detail — March 2026                [Export P&L ▼]   │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  PROFIT & LOSS STATEMENT                           │     │
│  │                                                     │     │
│  │  REVENUE                                            │     │
│  │    Product Revenue                   $18,050.00    │     │
│  │    Shipping Revenue                   $1,890.00    │     │
│  │    Less: Discounts                    -$2,100.00   │     │
│  │    Less: VAT Collected (EU)           -$3,610.00   │     │
│  │  ─────────────────────────────────────────────────│     │
│  │    NET REVENUE                        $14,230.00   │     │
│  │                                                     │     │
│  │  COST OF GOODS SOLD                                │     │
│  │    Product Costs (COGS)               $5,400.00    │     │
│  │  ─────────────────────────────────────────────────│     │
│  │    GROSS PROFIT                       $8,830.00    │     │
│  │    Gross Margin                          62.1%     │     │
│  │                                                     │     │
│  │  OPERATING EXPENSES                                │     │
│  │    Ad Spend (Meta)                   $3,100.00    │     │
│  │    Ad Spend (Google)                  $1,100.00    │     │
│  │    Shipping Costs                      $1,890.00  │     │
│  │    Transaction Fees                      $524.00  │     │
│  │    Custom Expenses                       $915.00  │     │
│  │    Return Processing                      $340.00  │     │
│  │  ─────────────────────────────────────────────────│     │
│  │    TOTAL EXPENSES                     $7,869.00    │     │
│  │                                                     │     │
│  │  ─────────────────────────────────────────────────│     │
│  │    NET PROFIT                         $961.00     │     │
│  │    NET MARGIN                            6.8%      │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- VAT-aware breakdown (toggle show/hide)
- "Matches my bank" indicator
- Drill-down: month → week → day → order
- Export: PDF, CSV, tax-ready format

#### Components
`Card`, `DataTable`, `Text`, `Badge`, `Tooltip`, `Button`, `Toggle`

---

### Page 5-6: Orders

**Route:** `/orders` and `/orders/:id`
**Access:** All users
**Remix Files:** `app/routes/_app.orders._index.tsx`, `app/routes/_app.orders.$id.tsx`

#### Orders List

```
┌─────────────────────────────────────────────────────────────────┐
│  Orders                                    [50 per page ▼]       │
│                                                                   │
│  Filters: [Date Range ▼] [All Status ▼] [All Profit ▼]         │
│  Search: [Order #, product, SKU...]                              │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Order #  │Date │Products      │Revenue │COGS   │Profit ││   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │ #1023    │Mar 28│Widget Pro... │$45.20  │$18.00 │+$12.27││   │
│  │          │      │🔒 Snapshot   │        │       │ 27.5% ││   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │ #1022    │Mar 28│T-Shirt L     │$29.99  │$12.00 │+$8.50 ││   │
│  │          │      │🔒 Snapshot   │        │       │ 28.3% ││   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │ #1021    │Mar 27│Widget Pro... │$67.80  │$36.00 │-$4.20 ││   │
│  │          │      │⚠️ No COGS    │        │       │  -6.2%││   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
│  Previous | 1 | 2 | 3 | Next                                     │
└─────────────────────────────────────────────────────────────────┘
```

#### Order Detail ("Show Me The Math")

```
┌─────────────────────────────────────────────────────────────┐
│  Order #1023                              Financial: Paid   │
│  March 28, 2026                          Fulfillment: Fulfilled│
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  HOW WE CALCULATED YOUR PROFIT:                       │  │
│  │                                                       │  │
│  │  Subtotal (products):                    $45.00      │  │
│  │  + Shipping (customer paid):                $5.99    │  │
│  │  + Tax:                                     $3.60    │  │
│  │  - Discount:                              -$10.00    │  │
│  │  ─────────────────────────────────────────────────   │  │
│  │  GROSS REVENUE:                           $44.59     │  │
│  │                                                       │  │
│  │  - COGS (3 items):                         -$18.00   │  │
│  │    · Widget Pro ×2 @ $5.00   = $10.00 [🔒 Mar 15]  │  │
│  │    · Blue Shirt ×1 @ $8.00    = $8.00  [🔒 Mar 15]  │  │
│  │                                                       │  │
│  │  - Shipping (actual):                      -$4.50    │  │
│  │    Rule: Domestic flat rate = $4.50              │  │
│  │                                                       │  │
│  │  - Transaction Fee:                        -$1.32    │  │
│  │    Shopify Payments: 2.9% + 30¢ on $44.59           │  │
│  │                                                       │  │
│  │  - Ad Attribution:                         -$8.50    │  │
│  │    Meta Campaign "Spring Sale": $8.50 attributed    │  │
│  │                                                       │  │
│  │  ─────────────────────────────────────────────────   │  │
│  │  NET PROFIT:                              $12.27    │  │
│  │  MARGIN:                                   27.5%    │  │
│  │  POAS:                                      1.44x   │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                               │
│  [Line Items]  [Transactions]  [Refunds]                      │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- COGS Snapshot badge: Shows cost was locked at time of order
- Profit filter: All | Profitable | Losing | No COGS
- POAS column: Profit on Ad Spend per order
- Inline "Add COGS" for missing costs
- Click any line in "Show me the math" → see source

---

### Page 7-8: Products

**Route:** `/products` and `/products/:id`
**Access:** All users
**Remix Files:** `app/routes/_app.products._index.tsx`, `app/routes/_app.products.$id.tsx`

#### Products List

```
┌─────────────────────────────────────────────────────────────────┐
│  Products                                       [Fix Missing COGS]│
│                                                                   │
│  47 tracked | 12 profitable | 5 losing | 30 no COGS             │
│                                                                   │
│  Filter: [All Products ▼]  Search: [name, SKU...]               │
│  Sort: [Profit ▼]                                                │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Product      │SKU   │COGS     │Revenue   │Profit   │Margin││  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │Widget Pro   │WP-001│✓ Set   │$4,230    │+$1,840  │43.5% ││  │
│  │             │      │Shopify  │          │         │      ││  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │Blue Shirt   │BS-002│🤖 AI Est│$2,100    │+$620    │29.5% ││  │
│  │             │      │±$1.50   │          │         │      ││  │
│  ├───────────────────────────────────────────────────────────┤  │
│  │Red Widget   │RW-003│⚠️ Missin│$890      │-$120    │-13.5%││  │
│  │             │      │         │          │         │      ││  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
│  [Import CSV]  [AI Estimate Missing]  [Sync from Shopify]        │
└─────────────────────────────────────────────────────────────────┘
```

#### Product Detail

```
┌─────────────────────────────────────────────────────────────┐
│  Widget Pro                                                   │
│  [Image]  SKU: WP-001  Vendor: Acme Co   Type: Widgets      │
│                                                               │
│  Total Profit: +$1,840  Margin: 43.5%  Orders: 128  POAS: 2.1x│
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Variants                                             │  │
│  │  Variant      │SKU   │Price │COGS    │Margin │Source  ││  │
│  ├───────────────────────────────────────────────────────┤  │
│  │  Blue        │WP-B  │$19.99│$8.50   │57.4%  │Shopify ││  │
│  │  Red         │WP-R  │$19.99│$8.50   │57.4%  │Manual  ││  │
│  │  Green       │WP-G  │$19.99│$9.00   │55.0%  │AI Est  ││  │
│  └───────────────────────────────────────────────────────┘  │
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  COGS History (Snapshot Preserved)                    │  │
│  │                                                       │  │
│  │  Mar 01: $8.50 (supplier increase, manually updated) │  │
│  │  Jan 15: $5.00 (manual entry)                         │  │
│  │  All orders before Mar 01 keep $5.00 cost            │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                               │
│  [Profit Over Time Chart]  [Related Orders]                  │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- Profit health dot: green/yellow/red
- COGS source badge: Shopify/Manual/AI/CSV/Rule
- Inline COGS edit: Click cell → edit → save
- COGS History timeline: Shows cost changes over time
- "All orders before X keep original cost" confirmation

---

### Page 9: COGS Manager

**Route:** `/cogs`
**Access:** All users
**Remix File:** `app/routes/_app.cogs.tsx`

#### Purpose
Manage all costs in one place — the page merchants spend most time on.

#### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  COGS Manager                              [Fix All Missing] │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  COGS Health                                         │    │
│  │                                                     │    │
│  │  128 variants total                                  │    │
│  │  42 have COGS (33%)  ✅                              │    │
│  │  86 missing COGS  ⚠️  Orders show $0 profit          │    │
│  │                                                     │    │
│  │  Of the 42 set:                                      │    │
│  │  • 12 from Shopify (imported)                       │    │
│  │  • 18 manual entry                                   │    │
│  │  • 7 AI estimated                                    │    │
│  │  • 5 CSV import                                      │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Product       │Variant │SKU   │Cost  │Margin│Source││    │
│  ├─────────────────────────────────────────────────────┤    │
│  │  Widget Pro   │Blue    │WP-B  │[8.50]│57.4% │Shopify││    │
│  │  Widget Pro   │Red     │WP-R  │[8.50]│57.4% │Manual ││    │
│  │  Blue Shirt   │Large   │BS-L  │[   ] │  -  │Missing││    │
│  │  Red Widget   │Small   │RW-S  │[9.00]│55.0% │AI Est││    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  [Upload CSV]  [AI Estimate Missing]  [Create Cost Rule]     │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- Inline editable table: Click → edit → Tab → auto-save
- Bulk select → "Set same cost"
- CSV Bulk Import: Drag-drop, preview matches
- AI COGS Estimation: Estimates based on category + price
- Cost Rules Engine: "All products in Collection X have 40% margin"
- COGS Change History: Every change logged

---

### Page 10-11: Ad Accounts & Performance

**Routes:** `/ad-accounts`, `/ad-performance`
**Access:** All (accounts), Paid (performance)
**Remix Files:** `app/routes/_app.ad-accounts.tsx`, `app/routes/_app.ad-performance.tsx`

#### Ad Accounts

```
┌─────────────────────────────────────────────────────────────┐
│  Connected Ad Accounts                  [Connect New Platform]│
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Meta Ads                                           │    │
│  │  Account: My Store Ads (act_123456789)             │    │
│  │  Status: ✅ Active  Last synced: 2 hours ago        │    │
│  │  Your Meta POAS this month: 2.3x                   │    │
│  │  [Sync Now]  [Reconnect]  [Disconnect]             │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  Available to Connect:                                       │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐            │
│  │Meta (1)     │ │Google       │ │TikTok       │            │
│  │Connected    │ │Connect →   │ │(Growth+)    │            │
│  │             │ │Track Google│ │             │            │
│  │See POAS     │ │Ads profit  │ │Coming soon  │            │
│  └─────────────┘ └─────────────┘ └─────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

#### Ad Performance (POAS Dashboard)

```
┌─────────────────────────────────────────────────────────────┐
│  Ad Performance — March 2026                                 │
│                                                               │
│  YOUR OVERALL POAS: 2.3x                                    │
│  For every $1 spent on ads, you keep $2.30 in profit        │
│  after ALL costs                                             │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Platform Comparison                                 │    │
│  │                                                     │    │
│  │  Meta   │ Spend: $4,200 │ ROAS: 4.5x │ POAS: 2.3x │    │
│  │         │ Your real profit is much lower than ROAS │    │
│  │  ├─────────────────────────────────────────────────│    │
│  │  Google │ Spend: $1,100 │ ROAS: 3.2x │ POAS: 1.8x │    │
│  │         │ Barely profitable after all costs        │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Campaigns (Sorted by POAS)                          │    │
│  │                                                     │    │
│  │  Campaign            │Spend  │ROAS  │POAS  │Profit │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │  Spring Sale         │$2,400 │5.2x  │2.8x  │+$4,320│    │
│  │  Retargeting         │$1,200 │3.8x  │2.1x  │+$1,320│    │
│  │  Brand Awareness    │$800   │1.2x  │0.6x  │-$320  │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- POAS as primary metric (not ROAS)
- Platform comparison: "Real profit is much lower than ROAS suggests"
- Campaign table: Sort by POAS
- Ad sync custom rules: Include/exclude campaigns

---

### Page 12: Expenses

**Route:** `/expenses`
**Access:** All users
**Remix File:** `app/routes/_app.expenses.tsx`

#### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Custom Expenses                                             │
│                                                               │
│  Monthly: $1,125 across 5 categories                         │
│  Impact: Expenses reduce your profit by 6.2% of revenue     │
│                                                               │
│  [Apps: $350] [Labor: $400] [Warehouse: $200] ...           │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Name          │Category   │Amount │Recurrence   │Status││    │
│  ├─────────────────────────────────────────────────────┤    │
│  │  Shopify Plan  │Apps       │$39.00 │Monthly      │Active││    │
│  │  Klaviyo       │Apps       │$35.00 │Monthly      │Active││    │
│  │  Warehouse     │Warehousing│$200.00│Monthly      │Active││    │
│  │  Freelancer    │Labor      │$400.00│Monthly      │Active││    │
│  │  QuickBooks    │Software   │$25.00 │Monthly      │Active││    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  [+ Add Expense]  [Upload CSV]                                │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- Presets: "Shopify Plan", "Common Apps"
- Recurrence: one_time, daily, weekly, monthly
- CSV Bulk Import
- Pause/Resume functionality

---

### Page 13: Shipping Rules

**Route:** `/shipping-rules`
**Access:** Paid plans
**Remix File:** `app/routes/_app.shipping-rules.tsx`

#### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Shipping Cost Rules                                         │
│                                                               │
│  Shipping last month: $1,890 (10.5% of revenue)              │
│  Average cost per order: $5.83                               │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Smart Suggestion                                   │    │
│  │  Based on your last 100 orders: avg cost is $5.83   │    │
│  │  80% domestic, 20% international                    │    │
│  │  [Use $5.83 as flat rate]                           │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  Current Rules:                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Type         │Details              │Cost     │Action││    │
│  ├─────────────────────────────────────────────────────┤    │
│  │  Flat Rate   │All orders           │$5.83   │Edit  ││    │
│  │  Zone-Based  │Domestic            │$4.50   │Edit  ││    │
│  │              │International       │$12.00  │Edit  ││    │
│  │  Weight-Based │0-500g             │$3.00   │Edit  ││    │
│  │              │500g-1kg           │$5.00   │Edit  ││    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  [+ Add Rule]  [Upload CSV]  [Sync Shopify Shipping]         │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- Smart Suggestion: Auto-calculated from recent orders
- Rule types: Flat rate, zone-based, weight-based, per-product, per-collection
- CSV Bulk Import: SKU × Zone → Cost
- Shopify Shipping Sync: Auto-sync actual label costs

---

### Page 14: Returns & RTO (UNIQUE)

**Route:** `/returns`
**Access:** Paid plans
**Remix File:** `app/routes/_app.returns.tsx`

#### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Returns & RTO Tracking                                       │
│                                                               │
│  Return rate: 8.2%                                           │
│  Return cost this month: $1,240 (products + shipping + restock)│
│  Impact: Returns reduced your profit by 6.8%                 │
│  Trend: Return rate UP 2% vs last month ⚠️                   │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Returns Table                                      │    │
│  │                                                     │    │
│  │  Order # │Returned │Refund   │Ship Cost│Profit After││    │
│  │          │Date     │Amount   │         │Return      ││    │
│  ├─────────────────────────────────────────────────────┤    │
│  │  #1018   │Mar 27   │$45.20   │$8.50    │-$15.70    ││    │
│  │  #1015   │Mar 25   │$29.99   │$6.20    │-$8.50     ││    │
│  │  #1012   │Mar 23   │$67.80   │$12.00   │-$22.40    ││    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  RTO Analysis (Return to Origin)                    │    │
│  │                                                     │    │
│  │  High RTO Products:                                 │    │
│  │  • Red Widget: 25% RTO rate (losing $3.20/order)   │    │
│  │  • Blue Shirt XL: 18% RTO rate (losing $4.10/order)│    │
│  │                                                     │    │
│  │  Regional RTO Rates:                                │    │
│  │  • Pin Code 400XXX: 15% RTO                        │    │
│  │  • Pin Code 500XXX: 22% RTO                        │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  Your ads look profitable at 4.5x ROAS, but after 8.2% returns,│
│  effective POAS drops to 2.1x                                 │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- Return impact on profit calculation
- RTO rate by product and region
- "Your effective POAS after returns" insight

---

### Page 15: P&L Reports

**Route:** `/reports`
**Access:** Paid plans
**Remix File:** `app/routes/_app.reports.tsx`

#### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  P&L Reports                                                 │
│                                                               │
│  [Monthly] [Quarterly] [Annual] [Product] [Channel] [Custom] │
│                                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  PROFIT & LOSS STATEMENT                              │  │
│  │  Store: mystore.myshopify.com                         │  │
│  │  Period: March 2026                                   │  │
│  │                                                       │  │
│  │  REVENUE                                              │  │
│  │    Product Revenue                  $18,050.00       │  │
│  │    Shipping Revenue                  $1,890.00       │  │
│  │    Less: Discounts                   -$2,100.00      │  │
│  │    Less: Refunds                      -$1,240.00     │  │
│  │  ─────────────────────────────────────────────────   │  │
│  │    NET REVENUE                       $16,600.00      │  │
│  │                                                       │  │
│  │  COST OF GOODS SOLD                                   │  │
│  │    Product Costs (COGS)              $5,400.00       │  │
│  │  ─────────────────────────────────────────────────   │  │
│  │    GROSS PROFIT                      $11,200.00      │  │
│  │    Gross Margin                         67.5%        │  │
│  │                                                       │  │
│  │  OPERATING EXPENSES                                   │  │
│  │    Ad Spend (Meta)                   $3,100.00       │  │
│  │    Ad Spend (Google)                  $1,100.00      │  │
│  │    Shipping Costs                     $1,890.00      │  │
│  │    Transaction Fees                    $524.00       │  │
│  │    Custom Expenses                     $915.00       │  │
│  │    Return Processing                   $340.00       │  │
│  │  ─────────────────────────────────────────────────   │  │
│  │    TOTAL EXPENSES                    $7,869.00       │  │
│  │                                                       │  │
│  │    NET PROFIT                        $3,331.00       │  │
│  │    NET MARGIN                           20.1%        │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                               │
│  [Export PDF] [Export CSV] [Email to Accountant]             │
└─────────────────────────────────────────────────────────────┘
```

#### Key Features
- Tax-ready format
- Accountant-friendly layout
- Export: PDF (professional), CSV (raw data), QuickBooks-ready
- Email scheduling: Auto-send monthly to accountant

---

### Page 16-19: Settings, Billing, Notifications, Export

**Routes:** `/settings`, `/settings/billing`, `/settings/notifications`, `/settings/export`
**Access:** Varies
**Remix Files:** Various `app/routes/_app.settings.*.tsx`

#### Settings

```
┌─────────────────────────────────────────────────────────────┐
│  Settings                                                     │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Store Information                                   │    │
│  │  Store: mystore.myshopify.com                        │    │
│  │  Plan: Shopify Basic                                 │    │
│  │  Currency: USD (VAT region: EU detected)             │    │
│  │  Timezone: America/New_York                          │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Preferences                                         │    │
│  │                                                     │    │
│  │  Currency display: [Store currency ▼]               │    │
│  │  Date format: [MM/DD/YYYY ▼]                        │    │
│  │  Week start: [Sunday ▼]                             │    │
│  │  Default dashboard range: [30D ▼]                   │    │
│  │  VAT handling: [Exclude from revenue ▼]             │    │
│  │  Number format: [$1,234.56 ▼]                       │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Data Management                                     │    │
│  │  [Export all data (JSON)]  [Delete all my data]     │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

#### Billing & Plans

```
┌─────────────────────────────────────────────────────────────┐
│  Billing & Plans                                              │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Current Plan: Starter                              │    │
│  │  $29/month • Flat rate • No per-order charges       │    │
│  │                                                     │    │
│  │  Usage this month: 234 / 1,000 orders               │    │
│  │  ███████░░░░░░░░░░░░░░░                              │    │
│  │  Trial ends in 12 days                               │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Plan Comparison                                     │    │
│  │                                                     │    │
│  │  Feature        │Free │Starter│Growth│Pro  │Premium││    │
│  │  Orders/mo      │50   │1,000  │3,000 │10K  │Unlim  ││    │
│  │  Ad accounts    │1    │2/ch   │3/ch  │5/ch │Unlim  ││    │
│  │  Platforms      │Meta │+Google│+TikTok│All │All   ││    │
│  │  COGS methods   │Man  │+CSV+Ru│+AI   │+Hist│All   ││    │
│  │  Shipping rules │-    │Flat   │+Zone │+CSV │+Sync ││    │
│  │  P&L Reports    │-    │Month  │+Qtr  │+Annl│Custom││    │
│  │  Returns        │-    │-      │Yes   │Yes  │Yes   ││    │
│  │  Price          │$0   │$29    │$59   │$99  │$149  ││    │
│  │                │     │[Current│[Upgr.]│[Upgr.]│[Upgr.]││    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

#### Notifications

```
┌─────────────────────────────────────────────────────────────┐
│  Notifications                                               │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Daily Profit Digest                                 │    │
│  │  [☑ Enabled]  Delivery: [Morning ▼]                  │    │
│  │  Content: Yesterday's profit, top product, ads       │    │
│  │  [Preview Email]                                     │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Smart Profit Alerts (UNIQUE)                       │    │
│  │                                                     │    │
│  │  [☑] Margin alert           When below [15]%        │    │
│  │  [☑] Ad spend alert        When exceeds [$200]/day  │    │
│  │  [☑] Product alert         When profit drops [20]%  │    │
│  │  [☑] Return alert          When rate exceeds [10]%  │    │
│  │  [☑] Shipping alert        When costs exceed [12]%  │    │
│  │  [☑] COGS change alert     When supplier price chgs │    │
│  │                                                     │    │
│  │  Delivery: [Email + In-app ▼]                        │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

#### Data Export

```
┌─────────────────────────────────────────────────────────────┐
│  Data Export                                                  │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Export Options                                      │    │
│  │                                                     │    │
│  │  [Profit Summary]         CSV  [Download]           │    │
│  │  [Orders with Profit]     CSV  [Download]           │    │
│  │  [Products with COGS]     CSV  [Download]           │    │
│  │  [Ad Spend]               CSV  [Download]           │    │
│  │  [P&L Statement]          PDF  [Download]           │    │
│  │  [Full Data Export]       JSON [Download]           │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  GDPR Data Deletion                                 │    │
│  │  [Delete all my data] → Confirmation → 30-day delay │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. USER FLOWS

### Flow 1: First-Time Install

```
1. Merchant clicks "Install" from App Store
2. Shopify OAuth consent screen (scopes)
3. Redirect to app → Onboarding Wizard
4. Store scan (automatic, 10s)
5. Smart COGS setup (import from Shopify OR AI estimate OR manual)
6. Connect Meta Ads (optional)
7. See profit number immediately
8. Redirect to Dashboard
```

### Flow 2: Plan Upgrade

```
1. User hits order limit → Plan Limit modal
2. Click "See all plans" → Billing page
3. Compare plans → Click "Upgrade to Growth"
4. Shopify Billing confirmation page
5. Approve charge → Redirect back to app
6. Features unlocked immediately
```

### Flow 3: Adding COGS

```
Path A: Quick Add (Inline)
1. Go to Products → Click product
2. Click variant COGS cell → Type amount → Tab → Auto-save

Path B: CSV Import
1. Go to COGS Manager → Upload CSV
2. Preview matches → Confirm → Bulk update

Path C: AI Estimate
1. Go to COGS Manager → "AI Estimate Missing"
2. Review estimates → Accept/Adjust → Save
```

### Flow 4: Connecting Ads

```
1. Go to Ad Accounts → Click "Connect Meta"
2. Facebook OAuth → Select ad account
3. Campaign preview → Confirm
4. Initial sync begins → Progress indicator
5. POAS appears on dashboard
```

---

## 6. UI COMPONENTS LIBRARY

### Global Components

```typescript
// app/components/PlanGate.tsx
// Wraps content, shows upgrade prompt if plan insufficient
<PlanGate plan="growth">
  <AdPerformanceDashboard />
</PlanGate>

// app/components/DateRangePicker.tsx
// Reusable 7D/30D/90D/Custom selector
<DateRangePicker value={range} onChange={setRange} />

// app/components/ProfitHealthBadge.tsx
// Green/yellow/red profitability indicator
<ProfitHealthBadge margin={23.4} /> // Shows green "Healthy"

// app/components/COGSSnapshotBadge.tsx
// Shows cost was locked at time of order
<COGSSnapshotBadge date="2026-03-15" /> // "🔒 Mar 15"

// app/components/VATAwareDisplay.tsx
// Shows/hides VAT rows based on merchant region
<VATAwareDisplay showVAT={isEUMerchant} revenue={18200} vat={3610} />
```

### Navigation Structure

```
Navigation Sidebar:
1. 🏠 Dashboard
2. 🕐 Profit Timeline
3. 📦 Orders
4. 🏷️ Products
5. 📊 Ad Performance
6. 💰 COGS Manager
7. 💳 Ad Accounts
8. 📉 Expenses
9. 🚚 Shipping Rules
10. ↩️ Returns & RTO
11. 📄 P&L Reports
12. ⚙️ Settings
    ├── Billing
    ├── Notifications
    └── Export
```

---

## END OF FEATURE SPECIFICATION

For technical implementation, see: **[02-DEVELOPMENT-GUIDE.md](./02-DEVELOPMENT-GUIDE.md)**
For system architecture, see: **[00-ARCHITECTURE.md](./00-ARCHITECTURE.md)**
For go-to-market strategy, see: **[03-MARKETING-LAUNCH.md](./03-MARKETING-LAUNCH.md)**
