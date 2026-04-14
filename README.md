# ProfitClarity

> **The Shopify profit tracking app that answers one question: "Am I actually making money?"**

A Shopify embedded app that calculates true net profit for e-commerce merchants after **ALL** costs: COGS, ad spend, shipping, transaction fees, returns, and custom expenses.

## 🎯 Key Differentiators

| Feature | Why It Matters |
|---------|----------------|
| **COGS Snapshot Preservation** | Historical profit never breaks when supplier costs change |
| **POAS, not just ROAS** | Shows actual profit from ads after all costs |
| **VAT-Aware Reporting** | EU merchants see numbers that match their bank deposits |
| **Profit Timeline** | Visual timeline showing exactly WHEN and WHY profit changed |
| **Flat-Rate Pricing** | Doesn't punish merchants for growing |
| **AI COGS Estimation** | Estimates costs from category + price + industry benchmarks |

## ✨ Features

### Dashboard & Analytics

- **Hero Profit Number** — One trustworthy number with trend indicator
- **Profit Health Bar** — Visual green/yellow/red indicator with actionable tips
- **Cost Breakdown** — Visual breakdown of revenue, COGS, ads, shipping, fees, refunds
- **Profit Trend Charts** — Daily/weekly/monthly views with anomaly markers
- **Date Range Comparison** — Compare any period vs previous period

### Order Management

- **Per-Order Profit** — See profit on every order with full cost breakdown
- **"Show Me The Math"** — Click any order to see exactly how profit was calculated
- **COGS Snapshot** — Historical orders preserve costs at time of purchase
- **Refund Tracking** — Automatically recalculates profit when orders are refunded

### Product Profitability

- **Product Ranking** — See which products make the most profit (not just revenue)
- **Per-Variant Analysis** — Profit breakdown by size, color, or variant
- **Margin Indicators** — Quick visual reference for product health
- **Batch COGS Import** — CSV bulk upload for product costs

### COGS Management

- **3-Minute Onboarding** — AI estimates COGS from product category + price
- **Shopify Import** — One-click import if costs already exist in Shopify
- **CSV Bulk Import** — Upload hundreds of costs at once
- **Inline Editing** — Tab-through editable table for quick updates
- **Cost History** — See how COGS changed over time (snapshots preserved)

### Ad Platform Integration

- **Meta (Facebook/Instagram) Ads** — OAuth connection with POAS tracking
- **Google Ads** — Campaign-level spend tracking
- **TikTok Ads** — Native integration support
- **POAS Focus** — Profit on Ad Spend, not just Return on Ad Spend
- **Multi-Account Support** — Connect multiple ad accounts per platform

### Advanced Features

- **Profit Timeline** — Visual timeline showing exactly WHY profit changed (unique!)
- **Returns & RTO Tracking** — Track how reverse logistics destroys profit
- **Shipping Cost Rules** — Zone-based, weight-based, or flat-rate shipping costs
- **Custom Expenses** — Recurring or one-time expenses (software, rent, etc.)
- **VAT-Aware Reports** — Separate VAT from revenue for EU merchants
- **P&L Reports** — Tax-ready, accountant-friendly exports
- **Smart Alerts** — Get notified when profit drops or products need attention

### Data & Exports

- **CSV Export** — Export orders, products, profit summaries
- **JSON API Export** — For accounting software integration
- **Tax-Ready Reports** — P&L statements formatted for accountants
- **Custom Date Ranges** — Export any period you need

## 💰 Pricing

| Plan | Price | Orders/Month | Ad Accounts |
|------|-------|--------------|--------------|
| **Free** | $0 | 100 | 1 |
| **Starter** | $29/mo | 1,000 | 2 |
| **Growth** | $59/mo | 3,000 | 3 |
| **Pro** | $99/mo | 10,000 | 5 |
| **Premium** | $149/mo | Unlimited | Unlimited |

*14-day free trial on paid plans*

## 🛠 Tech Stack

- **Framework:** Remix (Shopify's official template)
- **Language:** TypeScript 5.x
- **Database:** PostgreSQL + Prisma ORM
- **Queue:** BullMQ + Redis
- **UI:** Shopify Polaris components
- **Hosting:** Railway/Fly.io

## 📚 Documentation

This repository contains comprehensive documentation for building ProfitClarity:

- **[ARCHITECTURE](docs/00-ARCHITECTURE.md)** — System design, database schema, key decisions
- **[FEATURES](docs/01-FEATURES.md)** — Complete page-by-page feature specifications
- **[DEVELOPMENT GUIDE](docs/02-DEVELOPMENT-GUIDE.md)** — Implementation guides, code patterns
- **[MARKETING & LAUNCH](docs/03-MARKETING-LAUNCH.md)** — Go-to-market strategy
- **[TASK BREAKDOWN](docs/04-TASK-BREAKDOWN.md)** — Complete task list with dependencies
- **[QUICK START](docs/QUICK-START.md)** — Zero to running app guide
- **[CHEAT SHEET](docs/CHEAT-SHEET.md)** — Quick command reference

## 🚀 Getting Started

```bash
# Create the app
npx create-shopify-app@latest --template remix

# Navigate to project
cd profit-clearity

# Install dependencies
npm install

# Start PostgreSQL and Redis (Docker)
docker-compose up -d

# Run database migrations
npx prisma migrate dev

# Start development server
npm run dev
```

For detailed setup instructions, see [QUICK-START.md](docs/QUICK-START.md).

## 📊 Project Status

- **Current Phase:** Documentation Complete
- **Estimated Build Time:** 8 weeks
- **Planned Features:** 20 pages across 6 feature areas

---

**Made for Shopify merchants who need to know their true net profit.**
