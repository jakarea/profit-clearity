# profitclearity — Development Guide
## Complete Build Manual for Developers

**Version:** 1.0
**Last Updated:** 2026-04-13
**Status:** Ready for Implementation

---

## TABLE OF CONTENTS

1. [Quick Start](#1-quick-start)
2. [Shopify App Store Approval Rules](#2-shopify-app-store-approval-rules)
3. [Implementation Guides](#3-implementation-guides)
4. [Code Patterns](#4-code-patterns)
5. [Testing & Deployment](#5-testing--deployment)
6. [Troubleshooting](#6-troubleshooting)

---

## 1. QUICK START

### 1.1 Prerequisites

```bash
# Required software
Node.js 20.x+              # Run: node --version
Docker Desktop             # For PostgreSQL + Redis
Shopify CLI                # Run: npm install -g @shopify/cli
Shopify Partner account    # Free: partners.shopify.com

# Optional but recommended
Git                        # Version control
VS Code                    # IDE with Shopify extension
```

### 1.2 Scaffolding the App

```bash
# Create app using Shopify's official Remix template
npx create-shopify-app@latest --template remix

# Follow prompts:
# App name: profit-clearity
# Build tool: TypeScript
# Database: Prisma (PostgreSQL)

# This gives you:
# - OAuth flow (working)
# - App Bridge setup (working)
# - Session management (working)
# - Webhook registration (working)
# - Prisma + PostgreSQL (configured)
# - Polaris components (installed)
```

### 1.3 Initial Setup

```bash
cd profit-clearity

# Install dependencies
npm install

# Start PostgreSQL + Redis (Docker)
docker-compose up -d

# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev --name init

# Start dev server
npm run dev
```

### 1.4 Environment Configuration

```bash
# .env.example - Copy this to .env and fill in your values

SHOPIFY_API_KEY=your_api_key_from_partner_dashboard
SHOPIFY_API_SECRET_KEY=your_api_secret_from_partner_dashboard
SCOPES=read_orders,read_products,read_transactions,read_refunds,read_shipping,read_inventory,read_customers,read_analytics,read_all_orders

DATABASE_URL=postgresql://profitclearity:devpassword@localhost:5432/profit_clearity_dev
REDIS_URL=redis://localhost:6379

# Generate with: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
ENCRYPTION_KEY=your_generated_64_char_hex_key
SESSION_SECRET=your_session_secret

NODE_ENV=development
SENTRY_DSN=your_sentry_dsn
```

### 1.5 Docker Compose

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

---

## 2. SHOPIFY APP STORE APPROVAL RULES

### 2.1 The 12 Critical Rules

#### RULE 1: Authentication & OAuth

**DO:**
- Use the Shopify Remix template — OAuth works out of the box
- Store access tokens encrypted in database (NEVER plaintext)
- Handle OAuth callback on every install (including reinstalls)
- Check if merchant already exists on callback → update token, don't duplicate
- Register `app/uninstalled` webhook

**DO NOT:**
- Never build your own login/signup
- Never store tokens in plaintext
- Never skip OAuth for returning merchants

#### RULE 2: App Bridge Embedding

**DO:**
- Keep the app fully embedded in Shopify admin
- Use the template's App Bridge provider
- Use `useAppBridge` for external links

**DO NOT:**
- Never navigate users outside the iframe
- Never use `window.open()` or `window.top.location`

#### RULE 3: Billing — #1 Rejection Reason

**DO:**
- Use Shopify Billing API ONLY (no Stripe, PayPal)
- Define pricing as constants used in both listing AND code
- Use `billing.require()` from template
- Set `"test": true` in dev, `"test": false` in production
- Offer a free tier or trial

**DO NOT:**
- Never use external payment systems
- Never hardcode different prices in listing vs code

#### RULE 4: Error Handling

**DO:**
- Catch ALL exceptions
- Show user-friendly messages
- Log to Sentry
- Handle rate limits gracefully

**DO NOT:**
- Never show raw stack traces
- Never show technical errors

#### RULE 5: Data Privacy & Security

**DO:**
- Encrypt ALL access tokens (AES-256-GCM)
- Delete merchant data within 30 days of uninstall
- Implement data export/deletion endpoints

**DO NOT:**
- Never use real customer data in dev
- Never share data between merchants

#### RULE 6: Webhook Handling

**DO:**
- Verify webhooks (template handles automatically)
- Respond within 5 seconds
- Process in background queue (BullMQ)
- Handle duplicates (idempotency)

**DO NOT:**
- Never skip HMAC verification
- Never do heavy processing in webhook handler

#### RULE 7: App Listing Accuracy

**DO:**
- Only describe FULLY WORKING features
- Use EXACT same pricing in listing and code
- Include real screenshots
- Write clear testing instructions

**DO NOT:**
- Never mention "coming soon" features
- Never use competitor names

#### RULE 8: Testing Before Submission

**Mandatory 10-Test Sequence:**

```
TEST 1: FRESH INSTALL
[ ] Install from App Store → OAuth works
[ ] App loads in Shopify admin
[ ] Dashboard shows with no errors

TEST 2: ONBOARDING
[ ] Products sync
[ ] Can enter COGS
[ ] Can connect Meta Ads
[ ] Dashboard shows profit

TEST 3: PLAN UPGRADE
[ ] Click upgrade → Shopify billing page
[ ] Approve → Features unlock

TEST 4: PLAN DOWNGRADE
[ ] Downgrade flow works
[ ] Features restricted correctly

TEST 5: DAILY USE
[ ] Dashboard loads <3s
[ ] Can switch date ranges
[ ] Can view products/orders

TEST 6: ERROR STATES
[ ] Disconnect internet → Friendly error
[ ] No stack traces shown

TEST 7: UNINSTALL
[ ] Uninstall from Shopify admin
[ ] Webhook received
[ ] Token removed

TEST 8: REINSTALL
[ ] Reinstall works
[ ] Previous data preserved

TEST 9: BILLING AFTER REINSTALL
[ ] Can upgrade after reinstall

TEST 10: EDGE CASES
[ ] 0 orders → "No data yet" (not error)
[ ] Product with no COGS → "Add COGS" prompt
[ ] Refunded order → Profit recalculates
```

### 2.2 Common Rejection Reasons

| Rejection | Frequency | Prevention |
|-----------|-----------|------------|
| Pricing mismatch (listing ≠ code) | VERY COMMON | Use same constants |
| Broken features in listing | COMMON | Only list what works |
| External billing | COMMON | Use Shopify Billing API |
| Crashes on reinstall | MODERATE | Handle existing merchant |
| No testing instructions | MODERATE | Write detailed guide |
| Missing privacy policy | MODERATE | Host before submitting |

---

## 3. IMPLEMENTATION GUIDES

### 3.1 Authentication (OAuth)

The Remix template handles OAuth automatically. Customize `shopify-server/server.ts`:

```typescript
// app/shopify-server/server.ts
import "@shopify/shopify-app-remix/server/adapters/node";
import { shopifyApp, LATEST_API_VERSION } from "@shopify/shopify-app-remix";
import { PrismaSessionStorage } from "@shopify/shopify-app-session-storage-prisma";
import { prisma } from "~/db.server";

const shopify = shopifyApp({
  apiKey: process.env.SHOPIFY_API_KEY!,
  apiSecretKey: process.env.SHOPIFY_API_SECRET_KEY!,
  scopes: [
    "read_orders",
    "read_products",
    "read_transactions",
    "read_refunds",
    "read_shipping",
    "read_inventory",
    "read_customers",
    "read_analytics",
    "read_all_orders",
  ],
  apiVersion: LATEST_API_VERSION,
  sessionStorage: new PrismaSessionStorage(prisma),
  webhooks: {
    APP_UNINSTALLED: {
      deliveryMethod: "Http",
      callbackUrl: "/webhooks",
    },
    ORDERS_CREATE: {
      deliveryMethod: "Http",
      callbackUrl: "/webhooks",
    },
    ORDERS_UPDATED: {
      deliveryMethod: "Http",
      callbackUrl: "/webhooks",
    },
    ORDERS_CANCELLED: {
      deliveryMethod: "Http",
      callbackUrl: "/webhooks",
    },
    REFUNDS_CREATE: {
      deliveryMethod: "Http",
      callbackUrl: "/webhooks",
    },
    PRODUCTS_CREATE: {
      deliveryMethod: "Http",
      callbackUrl: "/webhooks",
    },
    PRODUCTS_UPDATE: {
      deliveryMethod: "Http",
      callbackUrl: "/webhooks",
    },
    PRODUCTS_DELETE: {
      deliveryMethod: "Http",
      callbackUrl: "/webhooks",
    },
  },
  hooks: {
    afterAuth: async ({ session }) => {
      const { shop, accessToken } = session;

      // Check if merchant exists (reinstall case)
      const existing = await prisma.merchant.findUnique({
        where: { shopifyDomain: shop },
      });

      if (existing) {
        // Reinstall: Update token
        await prisma.merchant.update({
          where: { id: existing.id },
          data: {
            shopifyAccessToken: encryptToken(accessToken!),
            uninstalledAt: null,
            installedAt: new Date(),
          },
        });
      } else {
        // New install
        await prisma.merchant.create({
          data: {
            shopifyDomain: shop,
            shopifyAccessToken: encryptToken(accessToken!),
            installedAt: new Date(),
          },
        });
      }
    },
  },
});

export default shopify;
```

### 3.2 Token Encryption

```typescript
// app/utils/encryption.server.ts
import * as crypto from "crypto";

const ALGORITHM = "aes-256-gcm";
const ENCRYPTION_KEY = Buffer.from(process.env.ENCRYPTION_KEY!, "hex");

export function encryptToken(plaintext: string): string {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv(ALGORITHM, ENCRYPTION_KEY, iv);
  let encrypted = cipher.update(plaintext, "utf8", "hex");
  encrypted += cipher.final("hex");
  const authTag = cipher.getAuthTag().toString("hex");
  return `${iv.toString("hex")}:${authTag}:${encrypted}`;
}

export function decryptToken(encrypted: string): string {
  const [ivHex, authTagHex, encryptedText] = encrypted.split(":");
  const iv = Buffer.from(ivHex, "hex");
  const authTag = Buffer.from(authTagHex, "hex");
  const decipher = crypto.createDecipheriv(ALGORITHM, ENCRYPTION_KEY, iv);
  decipher.setAuthTag(authTag);
  let decrypted = decipher.update(encryptedText, "hex", "utf8");
  decrypted += decipher.final("utf8");
  return decrypted;
}
```

### 3.3 Webhook Processing

```typescript
// app/routes/webhooks.tsx
import { json } from "@remix-run/node";
import { authenticate } from "~/shopify.server";

export const action = async ({ request }) => {
  const { topic, shop, session, payload } = await authenticate.webhook(request);

  switch (topic) {
    case "APP_UNINSTALLED": {
      const merchant = await prisma.merchant.findUnique({
        where: { shopifyDomain: shop },
      });
      if (!merchant) break;

      // Remove token immediately
      await prisma.merchant.update({
        where: { id: merchant.id },
        data: {
          uninstalledAt: new Date(),
          shopifyAccessToken: null,
        },
      });

      // Cancel subscriptions
      await prisma.subscription.updateMany({
        where: { merchantId: merchant.id, status: "active" },
        data: { status: "cancelled" },
      });

      // Schedule 30-day deletion
      const { getQueue } = await import("~/workers/queue.server");
      const uninstallQueue = getQueue("uninstall");
      await uninstallQueue.add(
        "delete-merchant-data",
        { merchantId: merchant.id },
        { delay: 30 * 24 * 60 * 60 * 1000 }
      );
      break;
    }
    case "ORDERS_CREATE":
    case "ORDERS_UPDATED":
    case "ORDERS_CANCELLED": {
      const { getQueue } = await import("~/workers/queue.server");
      const orderQueue = getQueue("orders");
      await orderQueue.add("process-order", {
        shopDomain: shop,
        orderData: payload,
        topic,
      });
      break;
    }
    case "REFUNDS_CREATE": {
      const { getQueue } = await import("~/workers/queue.server");
      const orderQueue = getQueue("orders");
      await orderQueue.add("process-refund", {
        shopDomain: shop,
        refundData: payload,
      });
      break;
    }
    case "PRODUCTS_CREATE":
    case "PRODUCTS_UPDATE":
    case "PRODUCTS_DELETE": {
      const { getQueue } = await import("~/workers/queue.server");
      const productQueue = getQueue("products");
      await productQueue.add("process-product", {
        shopDomain: shop,
        productData: payload,
        topic,
      });
      break;
    }
  }

  return json({ ok: true });
};
```

### 3.4 Billing Integration

```typescript
// app/utils/plans.ts - SINGLE SOURCE OF TRUTH
export const PLANS = {
  FREE: {
    name: "Free",
    price: 0,
    orders: 100,
    adAccounts: 1,
    trialDays: 0,
  },
  STARTER: {
    name: "Starter",
    price: 29.0,
    orders: 1000,
    adAccounts: 2,
    trialDays: 14,
  },
  GROWTH: {
    name: "Growth",
    price: 59.0,
    orders: 3000,
    adAccounts: 3,
    trialDays: 14,
  },
  PRO: {
    name: "Pro",
    price: 99.0,
    orders: 10000,
    adAccounts: 5,
    trialDays: 14,
  },
  PREMIUM: {
    name: "Premium",
    price: 149.0,
    orders: -1,
    adAccounts: -1,
    trialDays: 14,
  },
} as const;

export type PlanKey = keyof typeof PLANS;

export function getBillingConfig(planKey: PlanKey) {
  const plan = PLANS[planKey];
  if (plan.price === 0) return undefined;

  return {
    [planKey]: {
      amount: plan.price,
      currencyCode: "USD" as const,
      interval: "EVERY_30_DAYS" as const,
      trialDays: plan.trialDays,
      test: process.env.NODE_ENV !== "production",
    },
  };
}
```

```typescript
// app/routes/_app.settings.billing.tsx
import { json, redirect } from "@remix-run/node";
import { useLoaderData, Form } from "@remix-run/react";
import { authenticate } from "~/shopify.server";
import { PLANS, getBillingConfig, type PlanKey } from "~/utils/plans";
import { Card, Button, DataTable } from "@shopify/polaris";

export const loader = async ({ request }) => {
  const { session } = await authenticate.admin(request);
  const merchant = await prisma.merchant.findUnique({
    where: { shopifyDomain: session.shop },
    include: { subscriptions: { where: { status: "active" }, take: 1 } },
  });

  const currentPlan = merchant?.subscriptions[0]?.plan || "FREE";
  const orderCount = await getOrderCountThisMonth(merchant!.id);

  return json({
    currentPlan,
    orderCount,
    planLimit: PLANS[currentPlan as PlanKey].orders,
    plans: PLANS,
  });
};

export const action = async ({ request }) => {
  const { session, billing } = await authenticate.admin(request);
  const formData = await request.formData();
  const planKey = formData.get("planKey") as PlanKey;
  const plan = PLANS[planKey];

  if (plan.price === 0) {
    // Downgrade to free
    await prisma.subscription.updateMany({
      where: { merchantId: merchant.id, status: "active" },
      data: { status: "cancelled" },
    });
    return redirect("/settings/billing");
  }

  // Create Shopify billing charge
  const billingConfig = getBillingConfig(planKey);
  await billing.require({
    plans: billingConfig,
    onFailure: () => redirect("/settings/billing?error=billing_failed"),
  });

  return redirect("/settings/billing?success=true");
};
```

### 3.5 Error Handling

```typescript
// app/components/ErrorBoundary.tsx
import { useRouteError, isRouteErrorResponse } from "@remix-run/react";
import { Page, Card, Button, Text } from "@shopify/polaris";
import * as Sentry from "@sentry/remix";

export function ErrorBoundary() {
  const error = useRouteError();

  // Log to Sentry
  Sentry.captureException(error);

  let message = "Something went wrong. Our team has been notified.";

  if (isRouteErrorResponse(error)) {
    message = "We couldn't process your request. Please try again.";
  }

  return (
    <Page title="Something went wrong">
      <Card sectioned>
        <Text as="p">{message}</Text>
        <Button primary onClick={() => window.location.reload()}>
          Refresh Page
        </Button>
        <Text as="p" variant="bodyMd">
          Still having issues?{" "}
          <a href="mailto:support@profitclearity.app">Contact support</a>
        </Text>
      </Card>
    </Page>
  );
}
```

---

## 4. CODE PATTERNS

### 4.1 Authenticated Route Pattern

```typescript
// All authenticated routes follow this pattern
import { json } from "@remix-run/node";
import { useLoaderData } from "@remix-run/react";
import { authenticate } from "~/shopify.server";
import { prisma } from "~/db.server";

export const loader = async ({ request }) => {
  // 1. Authenticate
  const { session, admin } = await authenticate.admin(request);

  // 2. Get merchant
  const merchant = await prisma.merchant.findUnique({
    where: { shopifyDomain: session.shop },
  });

  if (!merchant) {
    throw new Response("Merchant not found", { status: 404 });
  }

  // 3. Fetch data
  const orders = await prisma.order.findMany({
    where: { merchantId: merchant.id },
    orderBy: { orderDate: "desc" },
    take: 50,
  });

  // 4. Return
  return json({ orders });
};

export default function OrdersPage() {
  const { orders } = useLoaderData<typeof loader>();
  return (
    // Your UI
  );
}
```

### 4.2 Action Intent Pattern

```typescript
// Remix uses single action export per route
// Use intent field to handle multiple operations
export const action = async ({ request }) => {
  const { session } = await authenticate.admin(request);
  const formData = await request.formData();
  const intent = formData.get("intent") as string;

  switch (intent) {
    case "csv-import":
      return handleCSVImport(formData);
    case "ai-estimate":
      return handleAIEstimate(formData);
    case "bulk-update":
      return handleBulkUpdate(formData);
    default:
      return json({ error: "Unknown intent" }, { status: 400 });
  }
};
```

### 4.3 Redis Caching Pattern

```typescript
import Redis from "ioredis";
const redis = new Redis(process.env.REDIS_URL!);

export const loader = async ({ request }) => {
  const { session } = await authenticate.admin(request);
  const merchant = await getMerchant(session.shop);
  const url = new URL(request.url);
  const range = url.searchParams.get("range") || "30d";

  // Check cache
  const cacheKey = `dashboard:${merchant.id}:${range}`;
  const cached = await redis.get(cacheKey);
  if (cached) return json(JSON.parse(cached));

  // Query database
  const summaries = await prisma.profitSummaryDaily.findMany({
    where: {
      merchantId: merchant.id,
      summaryDate: { gte: startDate, lte: endDate },
    },
  });

  const result = { summaries, range };

  // Cache for 5 minutes
  await redis.set(cacheKey, JSON.stringify(result), "EX", 300);

  return json(result);
};
```

---

## 5. TESTING & DEPLOYMENT

### 5.1 Local Development

```bash
# Start everything
docker-compose up -d
npm run dev

# In another terminal, start worker
npm run worker

# View database
npx prisma studio

# Run tests
npm test
```

### 5.2 Pre-Submission Checklist

```
AUTH & EMBEDDING:
[ ] OAuth flow works end-to-end
[ ] App loads inside Shopify admin
[ ] Session tokens authenticate
[ ] App does NOT break out of iframe
[ ] Uninstall/reinstall works

BILLING:
[ ] All plans in app/utils/plans.ts with CORRECT prices
[ ] Listing prices match plans.ts EXACTLY
[ ] Upgrade flow works via billing.require()
[ ] Downgrade flow works
[ ] test: false in production
[ ] All billing webhooks registered

DATA & PRIVACY:
[ ] Access tokens encrypted
[ ] Privacy policy hosted
[ ] Uninstall webhook deletes token
[ ] No real customer data in dev

ERROR HANDLING:
[ ] ErrorBoundary wraps all routes
[ ] No raw stack traces visible
[ ] Sentry captures errors

PERFORMANCE:
[ ] Dashboard loads under 3 seconds
[ ] Redis caching on dashboard
[ ] Large data sets paginated

APP LISTING:
[ ] Description only mentions WORKING features
[ ] Screenshots show ACTUAL app
[ ] Pricing matches plans.ts
[ ] Testing instructions written

FINAL:
[ ] All 10 tests passed
[ ] Tested on different dev store
[ ] Another person tested it
```

### 5.3 Deployment

```bash
# Production build
npm run build

# Run migrations
npx prisma migrate deploy

# Start production server
npm run start
```

### 5.4 Hosting Options

| Provider | Pros | Cons | Cost |
|----------|------|------|------|
| Railway | Easiest setup, good DX | Less control | $20-100/mo |
| Fly.io | Fast, edge deployment | Newer, less docs | $20-80/mo |
| AWS | Most control | Complex setup | $50-200/mo |

---

## 6. TROUBLESHOOTING

### Common Issues

**Issue: Webhooks not firing**
```bash
# Check ngrok tunnel is active
# Check webhook registration in Partner Dashboard
# Check server logs for errors
```

**Issue: Billing error**
```bash
# Verify test: true in development
# Check prices match in listing and plans.ts
# Verify webhooks are registered
```

**Issue: Database connection error**
```bash
# Check PostgreSQL is running
docker-compose ps

# Check DATABASE_URL is correct
echo $DATABASE_URL
```

---

## END OF DEVELOPMENT GUIDE

For feature specifications, see: **[01-FEATURES.md](./01-FEATURES.md)**
For system architecture, see: **[00-ARCHITECTURE.md](./00-ARCHITECTURE.md)**
For go-to-market strategy, see: **[03-MARKETING-LAUNCH.md](./03-MARKETING-LAUNCH.md)**
