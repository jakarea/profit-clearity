# profitclearity — Developer Cheat Sheet
## All Commands, Code Snippets, and File Locations in One Place

**For:** Quick Reference While Coding
**Print this out or keep it open in a separate tab**

---

## 🚀 COMMON COMMANDS

### Starting the App

```bash
# Start development server
npm run dev

# Start BullMQ worker (separate terminal)
npm run worker

# Start both (if you have npm script)
npm run dev:all
```

### Database Commands

```bash
# Generate Prisma client (after schema changes)
npx prisma generate

# Create and run migration
npx prisma migrate dev --name description_here

# Reset database (DEV ONLY - deletes all data)
npx prisma migrate reset

# Open database viewer
npx prisma studio

# Format Prisma schema
npx prisma format
```

### Docker Commands

```bash
# Start PostgreSQL and Redis
docker-compose up -d

# Stop containers
docker-compose down

# View running containers
docker-compose ps

# View logs
docker-compose logs -f

# Restart containers
docker-compose restart
```

### Testing Commands

```bash
# Run tests
npm test

# Run tests in watch mode
npm test -- --watch

# Run tests with coverage
npm test -- --coverage

# Run linting
npm run lint
```

### Build Commands

```bash
# Create production build
npm run build

# Start production server
npm run start

# Type check
npx tsc --noEmit
```

---

## 📁 IMPORTANT FILE LOCATIONS

### Configuration Files

```
profit-clearity/
├── .env                    # Environment variables (NEVER COMMIT)
├── docker-compose.yml      # PostgreSQL + Redis config
├── package.json           # Dependencies and scripts
├── tsconfig.json          # TypeScript config
├── remix.config.js        # Remix framework config
└── prisma/
    └── schema.prisma      # Database schema
```

### Source Code Structure

```
app/
├── routes/                # Remix routes (file-based routing)
│   ├── _app._index.tsx           # Dashboard (main page)
│   ├── _app.onboarding.tsx       # Onboarding wizard
│   ├── _app.orders.$id.tsx       # Order detail page
│   └── webhooks.tsx              # Webhook handler
├── components/            # Reusable React components
├── models/                # Server-only data access (.server.ts)
├── services/              # Business logic (.server.ts)
├── utils/                 # Helper functions (.server.ts)
└── shopify-server/
    └── server.ts          # Shopify app configuration

workers/
├── worker.ts              # BullMQ worker entry point
└── processors/            # Job handlers
    ├── order-processor.ts
    └── product-processor.ts
```

---

## 🔐 GENERATING SECRETS

### Encryption Key (for tokens)

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
# Output: 64 hex characters
```

### Session Secret

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
# Output: ~44 base64 characters
```

---

## 📝 COMMON CODE PATTERNS

### Pattern 1: Authenticated Route

```typescript
import { json } from "@remix-run/node";
import { useLoaderData } from "@remix-run/react";
import { authenticate } from "~/shopify.server";
import { prisma } from "~/db.server";

export const loader = async ({ request }) => {
  // 1. Authenticate
  const { session } = await authenticate.admin(request);

  // 2. Get merchant
  const merchant = await prisma.merchant.findUnique({
    where: { shopifyDomain: session.shop },
  });

  if (!merchant) {
    throw new Response("Merchant not found", { status: 404 });
  }

  // 3. Return data
  return json({ merchant });
};

export default function Page() {
  const { merchant } = useLoaderData<typeof loader>();
  return <div>Your component</div>;
}
```

### Pattern 2: Action with Multiple Intents

```typescript
export const action = async ({ request }) => {
  const { session } = await authenticate.admin(request);
  const formData = await request.formData();
  const intent = formData.get("intent") as string;

  switch (intent) {
    case "create":
      return handleCreate(formData);
    case "update":
      return handleUpdate(formData);
    case "delete":
      return handleDelete(formData);
    default:
      return json({ error: "Unknown intent" }, { status: 400 });
  }
};
```

### Pattern 3: Redis Caching

```typescript
import Redis from "ioredis";
const redis = new Redis(process.env.REDIS_URL!);

export const loader = async ({ request }) => {
  const cacheKey = "data:key";
  const cached = await redis.get(cacheKey);

  if (cached) {
    return json(JSON.parse(cached));
  }

  // Fetch from database
  const data = await fetchData();

  // Cache for 5 minutes (300 seconds)
  await redis.set(cacheKey, JSON.stringify(data), "EX", 300);

  return json(data);
};
```

### Pattern 4: Error Handling

```typescript
export const loader = async ({ request }) => {
  try {
    const { session } = await authenticate.admin(request);
    const data = await fetchData();
    return json(data);
  } catch (error) {
    console.error("Error:", error);
    // Log to Sentry here
    throw new Response("Something went wrong", { status: 500 });
  }
};
```

---

## 🔧 PRISMA QUERIES

### Create

```typescript
await prisma.merchant.create({
  data: {
    shopifyDomain: "mystore.myshopify.com",
    shopifyAccessToken: encryptToken("token"),
    installedAt: new Date(),
  },
});
```

### Read

```typescript
// Find unique
const merchant = await prisma.merchant.findUnique({
  where: { shopifyDomain: "mystore.myshopify.com" },
});

// Find many
const orders = await prisma.order.findMany({
  where: { merchantId: merchant.id },
  orderBy: { orderDate: "desc" },
  take: 50,
});

// With relations
const orders = await prisma.order.findMany({
  where: { merchantId: merchant.id },
  include: {
    lineItems: {
      include: {
        variant: true,
      },
    },
  },
});
```

### Update

```typescript
await prisma.merchant.update({
  where: { id: merchantId },
  data: {
    shopifyAccessToken: encryptToken(newToken),
  },
});
```

### Upsert (Create or Update)

```typescript
await prisma.order.upsert({
  where: {
    merchantId_shopifyOrderId: {
      merchantId: merchant.id,
      shopifyOrderId: "12345",
    },
  },
  create: {
    merchantId: merchant.id,
    shopifyOrderId: "12345",
    totalPrice: 100.00,
  },
  update: {
    totalPrice: 100.00,
  },
});
```

### Delete

```typescript
await prisma.subscription.deleteMany({
  where: {
    merchantId: merchant.id,
    status: "cancelled",
  },
});
```

---

## 🎨 POLARIS COMPONENTS

### Common Imports

```typescript
import {
  Page,
  Card,
  Button,
  Text,
  DataTable,
  Badge,
  TextField,
  Select,
  Stack,
  InlineStack,
  BlockStack,
  Banner,
} from "@shopify/polaris";
```

### Page Layout

```typescript
export default function Page() {
  return (
    <Page title="Page Title">
      <Card sectioned>
        <Text as="p">Content here</Text>
      </Card>
    </Page>
  );
}
```

### DataTable

```typescript
const rows = [
  ['Order 1', '$100.00', '$20.00'],
  ['Order 2', '$150.00', '$30.00'],
];

return (
  <DataTable
    columnContentTypes={['text', 'numeric', 'numeric']}
    headings={['Order', 'Revenue', 'Profit']}
    rows={rows}
  />
);
```

### Button with Loading State

```typescript
const [isLoading, setIsLoading] = useState(false);

const handleClick = async () => {
  setIsLoading(true);
  try {
    await doSomething();
  } finally {
    setIsLoading(false);
  }
};

return <Button onClick={handleClick} loading={isLoading}>Submit</Button>;
```

---

## 📡 WEBHOOK TOPICS

### Required Webhooks

```typescript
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
}
```

---

## 💰 BILLING CONSTANTS

```typescript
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
    orders: -1,      // unlimited
    adAccounts: -1,   // unlimited
    trialDays: 14,
  },
} as const;
```

---

## 🐛 COMMON ERROR MESSAGES

### "Session not found"

**Cause:** User's session expired
**Fix:** User needs to reinstall the app or refresh session

### "Invalid API key"

**Cause:** Wrong SHOPIFY_API_KEY in .env
**Fix:** Copy correct key from Partner Dashboard

### "Database connection refused"

**Cause:** PostgreSQL not running
**Fix:** Run `docker-compose up -d`

### "Port already in use"

**Cause:** Another process using port 3000
**Fix:** Stop other process or use `PORT=3001 npm run dev`

### "Prisma Client not generated"

**Cause:** Haven't run prisma generate
**Fix:** Run `npx prisma generate`

---

## 🔗 USEFUL URLS

### Local Development
- App: http://localhost:3000
- Database viewer: http://localhost:5555 (with `npx prisma studio`)

### Shopify
- Partner Dashboard: https://partners.shopify.com
- App SDK docs: https://shopify.dev/docs/apps/tools/app-bridge
- Polaris docs: https://polaris.shopify.com

### Documentation (Internal)
- Architecture: [00-ARCHITECTURE.md](./00-ARCHITECTURE.md)
- Features: [01-FEATURES.md](./01-FEATURES.md)
- Development: [02-DEVELOPMENT-GUIDE.md](./02-DEVELOPMENT-GUIDE.md)
- Marketing: [03-MARKETING-LAUNCH.md](./03-MARKETING-LAUNCH.md)
- Tasks: [04-TASK-BREAKDOWN.md](./04-TASK-BREAKDOWN.md)

---

## 📝 FILE NAMING CONVENTIONS

### Remix Routes

| File Path | URL | Purpose |
|-----------|-----|---------|
| `app/routes/_app._index.tsx` | `/` | Dashboard (authenticated) |
| `app/routes/_app.orders._index.tsx` | `/orders` | Orders list |
| `app/routes/_app.orders.$id.tsx` | `/orders/:id` | Order detail |
| `app/routes/auth.$.tsx` | `/auth` | OAuth (handled by template) |
| `app/routes/webhooks.tsx` | `/webhooks` | Webhook handler |

### Server-Only Files

- Add `.server.ts` extension → Never shipped to browser
- Example: `app/utils/helper.server.ts`
- Use for: Database queries, API calls, secret operations

---

## ⌨️ VS CODE SHORTCUTS

| Command | Mac | Windows/Linux |
|---------|-----|---------------|
| Command Palette | `Cmd+Shift+P` | `Ctrl+Shift+P` |
| Toggle Terminal | `Ctrl+\`` | `Ctrl+\`` |
| Quick Open File | `Cmd+P` | `Ctrl+P` |
| Format Document | `Shift+Alt+F` | `Shift+Alt+F` |
| Toggle Sidebar | `Cmd+B` | `Ctrl+B` |

---

## 🧪 TESTING CHECKLIST

Before committing, check:

- [ ] Code runs without errors
- [ ] TypeScript compiles (`npx tsc --noEmit`)
- [ ] Linting passes (`npm run lint`)
- [ ] Tests pass (`npm test`)
- [ ] Database migrations run correctly
- [ ] No hardcoded secrets in code
- [ ] Error handling in place
- [ ] Console.log statements removed (or kept for debugging)

---

## 🚨 EMERGENCY COMMANDS

### Reset Everything (DEV ONLY!)

```bash
# ⚠️ WARNING: This deletes all data!

# Stop containers
docker-compose down -v

# Delete database
rm -rf prisma/migrations

# Re-migrate
npx prisma migrate dev --name init

# Restart containers
docker-compose up -d
```

### Clear All Caches

```bash
# Clear Node modules
rm -rf node_modules package-lock.json
npm install

# Clear Prisma
rm -rf node_modules/.prisma
npx prisma generate

# Clear Redis
redis-cli FLUSHALL
```

---

**END OF CHEAT SHEET**

For detailed explanations, see the other documentation files.
