# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **documentation repository** for profitclearity (ProfitClarity), a Shopify embedded app that calculates true net profit for e-commerce merchants. The app has not been built yet - this repo contains comprehensive documentation for building it.

**Key Value Proposition:**
- Calculates true net profit after ALL costs (COGS, ad spend, shipping, transaction fees, returns, custom expenses)
- COGS Snapshot Preservation - historical profit never breaks when costs change
- POAS (Profit on Ad Spend), not just ROAS
- VAT-aware for EU merchants
- Flat-rate pricing (doesn't punish growth)

## Current State

**Phase:** Documentation complete, implementation scaffold only

- **Database:** Currently SQLite (default template) - needs migration to PostgreSQL
- **Worker Process:** Not yet implemented (documented in `docs/00-ARCHITECTURE.md`)
- **Implementation Status:** See `docs/04-TASK-BREAKDOWN.md` for complete task list

## Tech Stack (Planned)

- **Framework:** Remix (Shopify's official template) - file-based routing, built-in OAuth
- **Language:** TypeScript 5.x
- **Runtime:** Node.js 20.x LTS
- **Database:** PostgreSQL with Prisma ORM
- **Cache/Queue:** Redis + BullMQ (separate worker process)
- **UI:** Shopify Polaris (native look & feel)
- **Hosting:** Railway/Fly.io

## Common Development Commands

```bash
# Start development server (Shopify CLI)
npm run dev

# Shopify CLI commands
npm run shopify -- ...       # Run any Shopify CLI command
npm run config:link          # Link to existing app config
npm run config:use           # Use a specific config
npm run env                  # Manage environment variables

# Database commands (currently SQLite, will be PostgreSQL)
npx prisma generate          # After schema changes
npx prisma migrate dev --name description  # Create and run migration
npx prisma studio            # Database viewer at localhost:5555

# Docker (PostgreSQL + Redis) - TODO: Create docker-compose.yml
# docker-compose up -d         # Start services
# docker-compose down          # Stop services

# Testing (not yet configured)
# npm test
npm run lint
npx tsc --noEmit             # Type check

# Build
npm run build                # Production build
npm run start                # Run production server
```

## Project Structure

### Current (Template Scaffold)
```
app/
├── routes/                  # Remix routes (file-based routing)
│   ├── _index.tsx          # Landing page
│   ├── app._index.tsx      # Main app page (authenticated)
│   ├── app.additional.tsx  # Example additional page
│   ├── auth.$.tsx          # OAuth (handled by template)
│   └── webhooks.*.tsx      # Webhook handlers
├── shopify.server.ts        # Shopify app configuration (authenticate, API version)
└── db.server.ts             # Prisma client export

prisma/
└── schema.prisma            # Database schema (currently SQLite)
```

### Planned (from docs/00-ARCHITECTURE.md)
```
app/
├── routes/
│   ├── _app._index.tsx     # Dashboard (authenticated)
│   ├── _app.orders.$id.tsx # Order detail page
│   └── webhooks.tsx        # Webhook handler
├── components/             # Reusable UI components
├── models/                 # Server-only data access (.server.ts)
├── services/               # Business logic (.server.ts)
└── utils/                  # Helper functions (.server.ts)

workers/                     # TODO: Create this directory
├── worker.ts               # BullMQ worker entry
├── processors/             # Job handlers
└── queue.ts                # Queue configuration
```

## Key Architectural Concepts

### COGS Snapshot Preservation (Critical)
When an order is processed, the product cost (COGS) at that moment is stored in `order_line_items.cost` and **never updated**. This ensures historical profit calculations remain accurate even if COGS changes later.

```typescript
// When processing order line item:
const costAtOrderTime = variant.cost; // Capture current cost
await prisma.orderLineItem.create({
  data: {
    cost: costAtOrderTime, // Preserved forever
  }
});
```

### Webhook-First Data Sync
Shopify webhooks trigger order processing. Webhooks are verified, then jobs are added to BullMQ for background processing to ensure fast response times.

### Pre-Aggregated Summaries
Daily profit summaries (`profit_summary_daily` table) are pre-calculated and cached in Redis (5min TTL) for fast dashboard queries.

## Code Patterns

### Authenticated Route Pattern
```typescript
import { json } from "@remix-run/node";
import { authenticate } from "~/shopify.server";
import prisma from "~/db.server";

export const loader = async ({ request }) => {
  const { session } = await authenticate.admin(request);
  // TODO: Replace with actual queries when models are implemented
  // const merchant = await prisma.merchant.findUnique({
  //   where: { shopifyDomain: session.shop },
  // });
  return json({ shop: session.shop });
};
```

### Server-Only Files
Use `.server.ts` extension for files that should never ship to the browser (database queries, API calls, secret operations).

## Critical Shopify App Store Rules

1. **Use Shopify Billing API ONLY** - No Stripe/PayPal
2. **Encrypt ALL access tokens** - AES-256-GCM
3. **Delete merchant data within 30 days of uninstall**
4. **Keep app fully embedded** - Never navigate outside iframe
5. **Match pricing in listing vs code** - Use constants
6. **Verify all webhooks** (template handles this)

## Environment Variables

```bash
SHOPIFY_API_KEY=from_partner_dashboard
SHOPIFY_API_SECRET_KEY=from_partner_dashboard
SCOPES=read_orders,read_products,read_transactions,read_refunds,read_shipping,read_inventory,read_customers,read_analytics,read_all_orders
DATABASE_URL=postgresql://user:pass@localhost:5432/db
REDIS_URL=redis://localhost:6379
ENCRYPTION_KEY=generate_with_node_crypto
SESSION_SECRET=generate_with_node_crypto
```

Generate secrets:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"  # ENCRYPTION_KEY
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"  # SESSION_SECRET
```

## Documentation Reference

All documentation is in the `docs/` folder:

- **[00-ARCHITECTURE.md](docs/00-ARCHITECTURE.md)** - Complete Prisma schema, system design, key decisions
- **[01-FEATURES.md](docs/01-FEATURES.md)** - Page-by-page feature specifications
- **[02-DEVELOPMENT-GUIDE.md](docs/02-DEVELOPMENT-GUIDE.md)** - Implementation guides, code patterns
- **[03-MARKETING-LAUNCH.md](docs/03-MARKETING-LAUNCH.md)** - Go-to-market strategy
- **[04-TASK-BREAKDOWN.md](docs/04-TASK-BREAKDOWN.md)** - Complete task list with dependencies
- **[QUICK-START.md](docs/QUICK-START.md)** - Zero to running app guide
- **[CHEAT-SHEET.md](docs/CHEAT-SHEET.md)** - Quick command reference
- **[COMMON-GOTCHAS.md](docs/COMMON-GOTCHAS.md)** - Troubleshooting

## Implementation Roadmap

See [docs/04-TASK-BREAKDOWN.md](docs/04-TASK-BREAKDOWN.md) for the complete task list with dependencies.

**Quick Start for Implementation:**
1. Set up PostgreSQL + Redis (create `docker-compose.yml`)
2. Copy Prisma schema from [docs/00-ARCHITECTURE.md](docs/00-ARCHITECTURE.md#database-schema)
3. Run `npx prisma migrate dev --name init`
4. Create `workers/` directory with BullMQ setup
5. Follow task breakdown in order

**Estimated Build Time:** 8 weeks
**Phases:** Foundation → Data Layer → Core Features → Integrations → Polish & Launch
