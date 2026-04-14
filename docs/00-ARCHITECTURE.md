# profitclearity — System Architecture
## Technical Blueprint for Architects, Senior Developers, and CTOs

**Version:** 1.0
**Last Updated:** 2026-04-13
**Status:** Ready for Implementation

---

## TABLE OF CONTENTS

1. [Executive Summary](#1-executive-summary)
2. [System Architecture](#2-system-architecture)
3. [Database Schema](#3-database-schema)
4. [Technology Stack](#4-technology-stack)
5. [Key Design Decisions](#5-key-design-decisions)
6. [Performance Strategy](#6-performance-strategy)
7. [Security Architecture](#7-security-architecture)
8. [Scalability Considerations](#8-scalability-considerations)
9. [Deployment Architecture](#9-deployment-architecture)

---

## 1. EXECUTIVE SUMMARY

profitclearity is a **Shopify embedded app** that calculates true net profit for e-commerce merchants by combining revenue, COGS, ad spend, shipping costs, transaction fees, returns, and custom expenses.

**Architecture Highlights:**
- **Framework:** Remix (full-stack React framework, Shopify official template)
- **Database:** PostgreSQL with Prisma ORM
- **Background Jobs:** BullMQ + Redis (separate worker process)
- **UI:** Shopify Polaris (native look & feel)
- **Hosting:** Single deployment (Railway/Fly.io/AWS)

**Key Technical Differentiators:**
1. **COGS Snapshot Preservation** — Costs locked at time of order, never recalculated
2. **VAT-Aware Calculations** — Multi-currency, tax-region aware profit reporting
3. **Webhook-First Data Sync** — Real-time order processing via Shopify webhooks
4. **Pre-Aggregated Summaries** — Daily profit summaries for fast dashboard queries

---

## 2. SYSTEM ARCHITECTURE

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SHOPIFY INFRASTRUCTURE                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │ App Bridge   │  │ OAuth 2.0    │  │ Billing API  │  │  Webhooks    │   │
│  │  (iframe)    │  │  (Auth)      │  │ (Payments)   │  │ (Events)     │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
│         │                  │                  │                  │           │
└─────────┼──────────────────┼──────────────────┼──────────────────┼───────────┘
          │                  │                  │                  │
          └──────────────────┼──────────────────┼──────────────────┘
                             │                  │
┌────────────────────────────┼──────────────────┼──────────────────────────────┐
│                    YOUR INFRASTRUCTURE (Single Remix Deployment)             │
│                             │                  │                              │
│  ┌──────────────────────────▼──────────────────▼──────────────────────────┐ │
│  │                         REMIX APP                                       │ │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │ │
│  │  │  Routes         │  │  Loaders/Actions│  │  Components     │         │ │
│  │  │  (File-based)   │  │  (Data Layer)   │  │  (Polaris UI)   │         │ │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘         │ │
│  │                                                                         │ │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │ │
│  │  │  shopify.server │  │  prisma.client  │  │  redis.client   │         │ │
│  │  │  (Auth/GraphQL) │  │  (ORM)          │  │  (Cache)        │         │ │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘         │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                          │
│  ┌─────────────────────────────────┼──────────────────────────────────────┐ │
│  │         BULLMQ WORKER PROCESS    │                                      │ │
│  │  ┌──────────────────────────────▼──────────────────────────────────┐   │ │
│  │  │  Job Queue                                                   │   │ │
│  │  │  ├── order-processing          (webhooks → DB)                 │   │ │
│  │  │  ├── product-processing         (product sync)                 │   │ │
│  │  │  ├── ad-sync                    (Meta/Google/TikTok APIs)      │   │ │
│  │  │  ├── profit-calculation         (aggregate daily summaries)    │   │ │
│  │  │  ├── email-digest               (daily reports)                │   │ │
│  │  │  └── uninstall-cleanup          (30-day deletion)              │   │ │
│  │  └──────────────────────────────────────────────────────────────────┘   │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐ │
│  │  DATA LAYER                                                               │ │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐           │ │
│  │  │ PostgreSQL      │  │  Redis          │  │  External APIs  │           │ │
│  │  │  (Primary DB)   │  │  (Cache+Queue)  │  │  (Ad Platforms) │           │ │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘           │ │
│  └──────────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Data Flow

```
Shopify Order Created
     │
     ▼
Shopify Webhook (orders/create)
     │
     ▼
Remix Webhook Route (/webhooks)
     │
     ├── HMAC Verification (authenticate.webhook)
     │
     ▼
Add to BullMQ Queue ("process-order")
     │
     ▼
Worker Process (background)
     │
     ├── Fetch order details from Shopify Admin API
     ├── Fetch line items with variant IDs
     ├── Look up COGS for each variant (with snapshot)
     ├── Calculate transaction fees
     ├── Attribute ad spend (if connected)
     ├── Apply shipping rules
     ├── Store order in PostgreSQL
     └── Trigger profit recalculation
     │
     ▼
Update Daily Profit Summary (profit_summary_daily table)
     │
     ▼
Cache Dashboard Data (Redis, 5min TTL)
```

### 2.3 Component Architecture

```
app/
├── routes/                    # Remix routes (file-based routing)
│   ├── _app._index.tsx       # Dashboard (authenticated)
│   ├── _app.orders.$id.tsx   # Order detail page
│   ├── auth.$.tsx            # OAuth (handled by template)
│   └── webhooks.tsx          # Webhook handler
├── components/               # Reusable UI components
│   ├── ErrorBoundary.tsx
│   ├── ProfitChart.tsx
│   └── PlanGate.tsx
├── models/                   # Server-only data access
│   ├── order.server.ts
│   ├── product.server.ts
│   └── profit.server.ts
├── services/                 # Business logic
│   ├── profit-calculator.server.ts
│   └── ad-attribution.server.ts
├── utils/                    # Server utilities
│   ├── encryption.server.ts
│   └── currency.server.ts
└── shopify-server/           # Shopify app configuration
    └── server.ts

workers/                      # Separate process
├── worker.ts                 # BullMQ worker entry
├── processors/               # Job handlers
│   ├── order-processor.ts
│   └── ad-sync-processor.ts
└── queue.ts                  # Queue configuration
```

---

## 3. DATABASE SCHEMA

### 3.1 Entity Relationship Diagram

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│  merchants  │─────────│  products   │─────────│  variants   │
│             │ 1     N │             │ 1     N │             │
│ - id        │         │ - id        │         │ - id        │
│ - domain    │         │ - shopify_id│         │ - shopify_id│
│ - token     │         │ - merchant_id│       │ - cost      │
└─────────────┘         └─────────────┘         └─────────────┘
       │                        │                        │
       │                        │                        │
       N                        N                        N
       │                        │                        │
       ▼                        ▼                        ▼
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   orders    │         │order_items  │         │transactions │
│             │ 1     N │             │ N     1 │             │
│ - id        │◄────────│ - id        │◄────────│ - id        │
│ - shopify_id│         │ - order_id  │         │ - order_id  │
│ - merchant_id│       │ - variant_id│         │ - fee       │
│ - profit    │         │ - cost      │         └─────────────┘
└─────────────┘         │ - profit    │
       │                └─────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│                    ANALYSIS TABLES                          │
├─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────┐
│profit_daily │  │ ad_spend_   │  │  expenses   │  │shipping │
│             │  │   daily     │  │             │  │ _rules  │
│ - date      │  │ - campaign  │  │ - category  │  │          │
│ - profit    │  │ - spend     │  │ - amount    │  │ - cost   │
└─────────────┘  └─────────────┘  └─────────────┘  └─────────┘
```

### 3.2 Complete Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ============================================
// CORE MERCHANT DATA
// ============================================

model Merchant {
  id                  BigInt        @id @default(autoincrement())
  shopifyDomain       String        @unique
  shopifyAccessToken  String        @db.Text
  shopifyScope        String?       @db.Text
  shopifyPlan         String?
  currency            String        @default("USD")
  timezone            String        @default("UTC")
  vatRegion           String?       // EU, UK, US, etc.
  installedAt         DateTime      @default(now())
  uninstalledAt       DateTime?
  createdAt           DateTime      @default(now())
  updatedAt           DateTime      @updatedAt

  // Relations
  products            Product[]
  variants            Variant[]
  orders              Order[]
  subscriptions       Subscription[]
  expenses            Expense[]
  shippingRules       ShippingRule[]
  adAccounts          ConnectedAdAccount[]
  adSpendDaily        AdSpendDaily[]
  profitSummaries     ProfitSummaryDaily[]

  @@index([shopifyDomain])
  @@map("merchants")
}

// ============================================
// PRODUCTS & VARIANTS
// ============================================

model Product {
  id                  BigInt        @id @default(autoincrement())
  merchantId          BigInt
  shopifyProductId    BigInt        @db.BigInt
  title               String        @db.VarChar(500)
  vendor              String?       @db.VarChar(255)
  productType         String?       @db.VarChar(255)
  status              String        @default("active")
  createdAt           DateTime      @default(now())
  updatedAt           DateTime      @updatedAt

  // Relations
  merchant            Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)
  variants            Variant[]
  orderItems          OrderItem[]

  @@unique([merchantId, shopifyProductId])
  @@index([merchantId])
  @@map("products")
}

model Variant {
  id                  BigInt        @id @default(autoincrement())
  merchantId          BigInt
  productId           BigInt?
  shopifyVariantId    BigInt        @db.BigInt
  sku                 String?       @db.VarChar(100)
  title               String        @db.VarChar(500)
  price               Decimal       @db.Decimal(10, 2)
  cost                Decimal       @db.Decimal(10, 2)       // COGS
  costSource          String?       // shopify, manual, csv, ai, rule
  inventoryQuantity   Int           @default(0)
  weight              Decimal?      @db.Decimal(10, 2)
  weightUnit          String?       @db.VarChar(5)
  createdAt           DateTime      @default(now())
  updatedAt           DateTime      @updatedAt

  // Relations
  merchant            Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)
  product             Product?      @relation(fields: [productId], references: [id], onDelete: SetNull)
  orderItems          OrderItem[]

  @@unique([merchantId, shopifyVariantId])
  @@index([merchantId])
  @@index([sku])
  @@map("product_variants")
}

// ============================================
// ORDERS & LINE ITEMS
// ============================================

model Order {
  id                    BigInt        @id @default(autoincrement())
  merchantId            BigInt
  shopifyOrderId        BigInt        @db.BigInt
  orderNumber           String?       @db.VarChar(50)
  email                 String?       @db.VarChar(255)

  // Revenue
  totalPrice            Decimal       @db.Decimal(10, 2)
  subtotalPrice         Decimal       @db.Decimal(10, 2)
  totalTax              Decimal       @db.Decimal(10, 2)
  totalShipping         Decimal       @db.Decimal(10, 2)      // Customer paid
  totalDiscounts        Decimal       @db.Decimal(10, 2)
  totalRefunds          Decimal       @default(0) @db.Decimal(10, 2)

  // Status
  currency              String        @db.VarChar(3)
  financialStatus       String        @db.VarChar(50)
  fulfillmentStatus     String?       @db.VarChar(50)

  // Profit Calculation (pre-calculated)
  totalCogs             Decimal       @default(0) @db.Decimal(10, 2)
  totalTransactionFees  Decimal       @default(0) @db.Decimal(10, 2)
  actualShippingCost    Decimal       @default(0) @db.Decimal(10, 2)  // Merchant paid
  totalAdAttribution    Decimal       @default(0) @db.Decimal(10, 2)
  netProfit             Decimal       @default(0) @db.Decimal(10, 2)
  profitCalculatedAt    DateTime?

  orderDate             DateTime
  createdAt             DateTime      @default(now())
  updatedAt             DateTime      @updatedAt

  // Relations
  merchant              Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)
  lineItems             OrderItem[]
  transactions          Transaction[]

  @@unique([merchantId, shopifyOrderId])
  @@index([merchantId])
  @@index([orderDate])
  @@map("orders")
}

model OrderItem {
  id                    BigInt        @id @default(autoincrement())
  orderId               BigInt
  merchantId            BigInt
  shopifyLineItemId     BigInt        @db.BigInt
  productId             BigInt?
  variantId             BigInt?

  title                 String        @db.VarChar(500)
  sku                   String?       @db.VarChar(100)
  quantity              Int

  // Per-item economics (COGS SNAPSHOT PRESERVED)
  price                 Decimal       @db.Decimal(10, 2)
  cost                  Decimal       @db.Decimal(10, 2)      // Snapshot at order time
  totalPrice            Decimal       @db.Decimal(10, 2)
  totalCost             Decimal       @db.Decimal(10, 2)
  profit                Decimal       @db.Decimal(10, 2)

  createdAt             DateTime      @default(now())

  // Relations
  order                 Order         @relation(fields: [orderId], references: [id], onDelete: Cascade)
  merchant              Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)
  product               Product?      @relation(fields: [productId], references: [id], onDelete: SetNull)
  variant               Variant?      @relation(fields: [variantId], references: [id], onDelete: SetNull)

  @@unique([merchantId, shopifyLineItemId])
  @@index([orderId])
  @@index([variantId])
  @@map("order_line_items")
}

model Transaction {
  id                    BigInt        @id @default(autoincrement())
  orderId               BigInt
  merchantId            BigInt
  shopifyTransactionId  BigInt        @db.BigInt

  gateway               String        @db.VarChar(100)
  kind                  String        @db.VarChar(50)          // sale, refund, capture
  amount                Decimal       @db.Decimal(10, 2)
  fee                   Decimal       @default(0) @db.Decimal(10, 2)
  netAmount             Decimal       @db.Decimal(10, 2)
  status                String        @db.VarChar(50)
  createdAt             DateTime      @default(now())

  // Relations
  order                 Order         @relation(fields: [orderId], references: [id], onDelete: Cascade)

  @@unique([merchantId, shopifyTransactionId])
  @@index([orderId])
  @@map("transactions")
}

// ============================================
// AD PLATFORM DATA
// ============================================

model ConnectedAdAccount {
  id                    BigInt        @id @default(autoincrement())
  merchantId            BigInt
  platform              String        @db.VarChar(20)          // meta, google, tiktok
  platformAccountId     String        @db.VarChar(100)
  platformAccountName   String?       @db.VarChar(255)

  accessToken           String?       @db.Text
  refreshToken          String?       @db.Text
  tokenExpiresAt        DateTime?

  status                String        @default("active")
  connectedAt           DateTime      @default(now())

  // Relations
  merchant              Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)
  adSpendDaily          AdSpendDaily[]

  @@unique([merchantId, platform, platformAccountId])
  @@index([merchantId])
  @@map("connected_ad_accounts")
}

model AdSpendDaily {
  id                    BigInt        @id @default(autoincrement())
  merchantId            BigInt
  adAccountId           BigInt?

  platform              String        @db.VarChar(20)
  platformAccountId     String        @db.VarChar(100)
  campaignId            String        @db.VarChar(100)
  campaignName          String?       @db.VarChar(500)

  spendDate             DateTime      @db.Date
  spend                 Decimal       @db.Decimal(10, 2)
  impressions           BigInt?
  clicks                BigInt?
  conversions           Decimal?      @db.Decimal(10, 2)
  currency              String        @db.VarChar(3)

  createdAt             DateTime      @default(now())
  updatedAt             DateTime      @updatedAt

  // Relations
  merchant              Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)
  adAccount             ConnectedAdAccount? @relation(fields: [adAccountId], references: [id], onDelete: SetNull)

  @@unique([merchantId, platform, campaignId, spendDate])
  @@index([merchantId, spendDate])
  @@map("ad_spend_daily")
}

// ============================================
// CUSTOM EXPENSES & SHIPPING
// ============================================

model Expense {
  id                    BigInt        @id @default(autoincrement())
  merchantId            BigInt

  category              String        @db.VarChar(100)
  name                  String        @db.VarChar(255)
  amount                Decimal       @db.Decimal(10, 2)
  recurrence            String        @db.VarChar(20)          // one_time, daily, weekly, monthly
  startDate             DateTime      @db.Date
  endDate               DateTime?     @db.Date

  createdAt             DateTime      @default(now())

  // Relations
  merchant              Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)

  @@index([merchantId, startDate])
  @@map("expenses")
}

model ShippingRule {
  id                    BigInt        @id @default(autoincrement())
  merchantId            BigInt

  ruleType              String        @db.VarChar(50)          // flat_rate, zone_based, weight_based, per_product
  zone                  String?       @db.VarChar(100)

  minWeight             Decimal?      @db.Decimal(10, 2)
  maxWeight             Decimal?      @db.Decimal(10, 2)
  cost                  Decimal       @db.Decimal(10, 2)

  isDefault             Boolean       @default(false)
  createdAt             DateTime      @default(now())

  // Relations
  merchant              Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)

  @@index([merchantId])
  @@map("shipping_cost_rules")
}

// ============================================
// PROFIT SUMMARIES (Pre-aggregated)
// ============================================

model ProfitSummaryDaily {
  id                    BigInt        @id @default(autoincrement())
  merchantId            BigInt

  summaryDate           DateTime      @db.Date

  totalOrders           Int
  totalRevenue          Decimal       @db.Decimal(10, 2)
  totalCogs             Decimal       @db.Decimal(10, 2)
  totalShippingCosts    Decimal       @db.Decimal(10, 2)
  totalTransactionFees  Decimal       @db.Decimal(10, 2)
  totalAdSpend          Decimal       @db.Decimal(10, 2)
  totalRefunds          Decimal       @db.Decimal(10, 2)
  totalCustomCosts      Decimal       @db.Decimal(10, 2)

  netProfit             Decimal       @db.Decimal(10, 2)
  profitMargin          Decimal       @db.Decimal(5, 2)

  createdAt             DateTime      @default(now())
  updatedAt             DateTime      @updatedAt

  // Relations
  merchant              Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)

  @@unique([merchantId, summaryDate])
  @@index([merchantId, summaryDate])
  @@map("profit_summary_daily")
}

// ============================================
// BILLING
// ============================================

model Subscription {
  id                    BigInt        @id @default(autoincrement())
  merchantId            BigInt

  shopifyChargeId       BigInt?       @db.BigInt
  plan                  String        @db.VarChar(50)          // free, starter, growth, pro, premium
  status                String        @db.VarChar(50)          // active, cancelled, expired

  amount                Decimal       @db.Decimal(10, 2)
  trialEndsAt           DateTime?

  currentPeriodStart    DateTime      @default(now())
  currentPeriodEnd      DateTime?

  createdAt             DateTime      @default(now())

  // Relations
  merchant              Merchant      @relation(fields: [merchantId], references: [id], onDelete: Cascade)

  @@index([merchantId, status])
  @@map("subscriptions")
}
```

### 3.3 Key Database Indexes

```sql
-- Performance-critical indexes
CREATE INDEX idx_orders_merchant_date ON orders(merchant_id, order_date DESC);
CREATE INDEX idx_order_items_variant ON order_line_items(variant_id);
CREATE INDEX idx_profit_summaries_date ON profit_summary_daily(merchant_id, summary_date DESC);
CREATE INDEX idx_ad_spend_date ON ad_spend_daily(merchant_id, spend_date DESC);
CREATE INDEX idx_variants_sku ON product_variants(sku);
```

---

## 4. TECHNOLOGY STACK

### 4.1 Framework & Language

| Component | Technology | Version | Rationale |
|-----------|-----------|---------|-----------|
| **Framework** | Remix | Latest | Shopify's official template, built-in OAuth + App Bridge |
| **Language** | TypeScript | 5.x | Type safety, better DX |
| **Runtime** | Node.js | 20.x | LTS, required by Shopify |

### 4.2 Database & Caching

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Database** | PostgreSQL | ACID compliance, JSON support, scalable |
| **ORM** | Prisma | Type-safe queries, migrations, excellent DX |
| **Cache** | Redis | Fast reads, pub/sub for BullMQ |
| **Connection Pooling** | PgBouncer (production) | Efficient connection management |

### 4.3 Background Jobs

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Queue** | BullMQ | Redis-backed, reliable job processing |
| **Scheduler** | BullMQ | Built-in delayed jobs, cron-like scheduling |
| **Worker** | Separate Node process | Isolation from web process |

### 4.4 UI & Styling

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **UI Library** | Shopify Polaris | Native Shopify look, pre-built components |
| **Charts** | Recharts | React-friendly, customizable |
| **App Bridge** | @shopify/app-bridge-react | v4 with Web Components |

### 4.5 Integrations

| Integration | Package | Purpose |
|------------|---------|---------|
| **Shopify Admin API** | @shopify/shopify-api | GraphQL client |
| **App Bridge** | @shopify/shopify-app-remix | OAuth, sessions, billing |
| **Meta Marketing API** | facebook-nodejs-business-sdk | Ad spend data |
| **Google Ads API** | google-ads-api (wrapper) | Ad spend data |

### 4.6 Monitoring & Error Tracking

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Error Tracking** | Sentry | Real-time error alerts |
| **Logging** | Pino | Structured JSON logs |
| **Uptime** | UptimeRobot (external) | Health check monitoring |

### 4.7 Deployment

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Hosting** | Railway or Fly.io | Simple, affordable, good DX |
| **Database** | Managed PostgreSQL | Automatic backups, HA |
| **CDN** | Cloudflare | DDoS protection, edge caching |
| **CI/CD** | GitHub Actions | Automated testing + deployment |

---

## 5. KEY DESIGN DECISIONS

### 5.1 COGS Snapshot Preservation

**Problem:** Competitors recalculate historical profit when COGS change, breaking trust.

**Solution:** Store cost at time of order (`cost` field in `order_line_items`), never update it.

**Implementation:**
```typescript
// When processing order line item:
const costAtOrderTime = variant.cost; // Capture current cost
await prisma.orderLineItem.create({
  data: {
    cost: costAtOrderTime, // Preserved forever
    // ... other fields
  }
});
```

### 5.2 VAT-Aware Calculations

**Problem:** EU merchants need to separate VAT from revenue for tax reporting.

**Solution:** Detect merchant's tax region, provide VAT-aware reporting.

**Implementation:**
- Detect `vatRegion` from shop settings during install
- Store VAT separately in profit summaries
- UI toggle to show/hide VAT in reports

### 5.3 Webhook-First Data Sync

**Problem:** Polling Shopify API is slow and inefficient.

**Solution:** Use webhooks for real-time data, with daily reconciliation.

**Implementation:**
- Register webhooks on install
- Process webhooks asynchronously via BullMQ
- Daily job reconciles any missed data

### 5.4 Pre-Aggregated Summaries

**Problem:** Calculating profit on every dashboard load is slow.

**Solution:** Pre-calculate daily summaries, cache in Redis.

**Implementation:**
```typescript
// After order processed, update daily summary:
await prisma.profitSummaryDaily.upsert({
  where: { merchantId_summaryDate: { merchantId, date } },
  update: { totalRevenue: { increment }, netProfit: { increment } },
  create: { /* ... */ }
});
```

### 5.5 First-Party Ad Attribution

**Problem:** Last-click attribution doesn't reflect true ad profitability.

**Solution:** Simple first-party attribution model (configurable later).

**Implementation:**
- Match ad clicks to orders via UTM parameters + referrer
- Divide ad spend proportionally across attributed orders
- Show POAS (Profit on Ad Spend) not ROAS

---

## 6. PERFORMANCE STRATEGY

### 6.1 Caching Strategy

```typescript
// Dashboard data: Cache for 5 minutes
const cacheKey = `dashboard:${merchantId}:${range}`;
const cached = await redis.get(cacheKey);
if (cached) return JSON.parse(cached);

// ... query profit summaries ...

await redis.set(cacheKey, JSON.stringify(result), 'EX', 300);
```

### 6.2 Query Optimization

```typescript
// GOOD: Eager loading, single query
const orders = await prisma.order.findMany({
  where: { merchantId },
  include: {
    lineItems: { include: { variant: true } },
    transactions: true
  }
});

// BAD: N+1 queries
const orders = await prisma.order.findMany({ where: { merchantId } });
for (const order of orders) {
  order.lineItems = await prisma.orderLineItem.findMany({ where: { orderId: order.id } });
}
```

### 6.3 Pagination

```typescript
// Always paginate large datasets
const page = 1;
const limit = 50;
const orders = await prisma.order.findMany({
  where: { merchantId },
  skip: (page - 1) * limit,
  take: limit,
  orderBy: { orderDate: 'desc' }
});
```

---

## 7. SECURITY ARCHITECTURE

### 7.1 Token Encryption

```typescript
// app/utils/encryption.server.ts
import * as crypto from 'crypto';

const ALGORITHM = 'aes-256-gcm';
const ENCRYPTION_KEY = Buffer.from(process.env.ENCRYPTION_KEY!, 'hex');

export function encryptToken(plaintext: string): string {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv(ALGORITHM, ENCRYPTION_KEY, iv);
  let encrypted = cipher.update(plaintext, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  const authTag = cipher.getAuthTag().toString('hex');
  return `${iv.toString('hex')}:${authTag}:${encrypted}`;
}

export function decryptToken(encrypted: string): string {
  const [ivHex, authTagHex, encryptedText] = encrypted.split(':');
  const iv = Buffer.from(ivHex, 'hex');
  const authTag = Buffer.from(authTagHex, 'hex');
  const decipher = crypto.createDecipheriv(ALGORITHM, ENCRYPTION_KEY, iv);
  decipher.setAuthTag(authTag);
  let decrypted = decipher.update(encryptedText, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
}
```

### 7.2 Data Deletion (GDPR)

```typescript
// On uninstall webhook:
await prisma.merchant.update({
  where: { id: merchant.id },
  data: { shopifyAccessToken: null, uninstalledAt: new Date() }
});

// Schedule 30-day deletion:
await uninstallQueue.add('delete-merchant-data', { merchantId }, {
  delay: 30 * 24 * 60 * 60 * 1000
});
```

---

## 8. SCALABILITY CONSIDERATIONS

### 8.1 Horizontal Scaling

- **Web Process:** Stateless, can run multiple instances behind load balancer
- **Worker Process:** Multiple workers can process same queue
- **Database:** Use managed PostgreSQL with read replicas for analytics queries
- **Redis:** Use managed Redis (ElastiCache, Upstash)

### 8.2 Vertical Scaling Triggers

| Metric | Threshold | Action |
|--------|-----------|--------|
| Web process CPU | >70% sustained | Add instance |
| Worker queue lag | >1000 jobs | Add worker |
| Database connections | >80% max | Add PgBouncer |
| Redis memory | >80% max | Upgrade plan |

---

## 9. DEPLOYMENT ARCHITECTURE

### 9.1 Development Environment

```yaml
# docker-compose.yml
version: '3.8'
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: profitclearity
      POSTGRES_PASSWORD: devpassword
      POSTGRES_DB: profit_clearity_dev
    ports:
      - '5432:5432'
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - '6379:6379'

volumes:
  pgdata:
```

### 9.2 Production Environment

```
┌─────────────────────────────────────────────────────┐
│                  Railway / Fly.io                    │
│                                                     │
│  ┌─────────────┐  ┌─────────────┐                  │
│  │   Remix     │  │   Worker    │                  │
│  │  (Web)      │  │  (BullMQ)   │                  │
│  └──────┬──────┘  └──────┬──────┘                  │
│         │                │                          │
│         └────────┬───────┘                          │
│                  ▼                                  │
│  ┌─────────────────────────────────────────────┐   │
│  │  Managed PostgreSQL + Redis                │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
         │
         │ Shopify Webhooks
         ▼
┌─────────────────────────────────────────────────────┐
│                  Shopify                            │
│  (App Bridge, OAuth, Billing, Webhooks)            │
└─────────────────────────────────────────────────────┘
```

---

## END OF ARCHITECTURE DOCUMENT

For implementation details, see: **[02-DEVELOPMENT-GUIDE.md](./02-DEVELOPMENT-GUIDE.md)**
For feature specifications, see: **[01-FEATURES.md](./01-FEATURES.md)**
For go-to-market strategy, see: **[03-MARKETING-LAUNCH.md](./03-MARKETING-LAUNCH.md)**
