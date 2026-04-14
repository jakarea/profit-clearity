# profitclearity — Complete Task Breakdown
## From App Install to Production: Every Task, Every Dependency

**Version:** 1.0
**Last Updated:** 2026-04-13
**Status:** Ready for Execution

---

## HOW TO USE THIS DOCUMENT

**Prerequisites must be completed before starting dependent tasks.**

Tasks are organized by phase. Each task includes:
- **Task ID** (for tracking)
- **Description**
- **Prerequisites** (tasks that must be done first)
- **Estimated Time**
- **Acceptance Criteria**

**Legend:**
- 🔴 = Critical Path (blocks other tasks)
- 🟡 = Important but not blocking
- 🟢 = Nice to have

---

## PHASE 0: ENVIRONMENT SETUP (Day 0)

### Task 0.1: Create Development Environment
**ID:** ENV-001 | **Priority:** 🔴 | **Time:** 1 hour

**Prerequisites:** None

**Steps:**
1. Install Node.js 20.x
2. Install Docker Desktop
3. Install Shopify CLI: `npm install -g @shopify/cli`
4. Create Shopify Partner account (free)
5. Create development store

**Acceptance Criteria:**
- [ ] `node --version` returns 20.x+
- [ ] `docker --version` works
- [ ] `shopify version` works
- [ ] Partner account is active
- [ ] Development store is created

---

### Task 0.2: Scaffold Remix App
**ID:** ENV-002 | **Priority:** 🔴 | **Time:** 30 minutes

**Prerequisites:** ENV-001

**Steps:**
1. Run: `npx create-shopify-app@latest --template remix`
2. Answer prompts:
   - App name: profit-clearity
   - Build tool: TypeScript
   - Database: Prisma (PostgreSQL)
3. Navigate to project: `cd profit-clearity`
4. Install dependencies: `npm install`

**Acceptance Criteria:**
- [ ] Project scaffolded successfully
- [ ] `npm run dev` starts without errors
- [ ] App loads in browser at localhost

---

### Task 0.3: Configure Docker Compose
**ID:** ENV-003 | **Priority:** 🔴 | **Time:** 15 minutes

**Prerequisites:** ENV-002

**Steps:**
1. Create `docker-compose.yml` with PostgreSQL + Redis
2. Start containers: `docker-compose up -d`
3. Verify both services are running

**Acceptance Criteria:**
- [ ] PostgreSQL is accessible on port 5432
- [ ] Redis is accessible on port 6379
- [ ] `docker-compose ps` shows both services as "Up"

---

### Task 0.4: Generate Environment Variables
**ID:** ENV-004 | **Priority:** 🔴 | **Time:** 30 minutes

**Prerequisites:** ENV-002, ENV-003

**Steps:**
1. Copy `.env.example` to `.env`
2. Generate Shopify API keys from Partner Dashboard
3. Generate encryption key: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`
4. Generate session secret
5. Fill in all required values

**Acceptance Criteria:**
- [ ] `.env` file exists with all values filled
- [ ] `SHOPIFY_API_KEY` is set
- [ ] `ENCRYPTION_KEY` is 64 hex characters
- [ ] `DATABASE_URL` points to Docker PostgreSQL
- [ ] `REDIS_URL` points to Docker Redis

---

### Task 0.5: Initialize Prisma
**ID:** ENV-005 | **Priority:** 🔴 | **Time:** 30 minutes

**Prerequisites:** ENV-004

**Steps:**
1. Copy database schema from [00-ARCHITECTURE.md](./00-ARCHITECTURE.md)
2. Paste into `prisma/schema.prisma`
3. Run: `npx prisma generate`
4. Run: `npx prisma migrate dev --name init`
5. Create `app/db.server.ts` with Prisma client export

**Acceptance Criteria:**
- [ ] `prisma/schema.prisma` contains all tables
- [ ] Migration runs successfully
- [ ] All tables exist in database
- [ ] `npx prisma studio` shows database UI

---

## PHASE 1: FOUNDATION (Week 1)

### Task 1.1: Implement Token Encryption
**ID:** FND-001 | **Priority:** 🔴 | **Time:** 1 hour

**Prerequisites:** ENV-005

**Steps:**
1. Create `app/utils/encryption.server.ts`
2. Implement `encryptToken()` function
3. Implement `decryptToken()` function
4. Write unit tests

**Acceptance Criteria:**
- [ ] Token encrypts to different string
- [ ] Encrypted token decrypts back to original
- [ ] Tests pass

---

### Task 1.2: Customize Shopify Server Configuration
**ID:** FND-002 | **Priority:** 🔴 | **Time:** 2 hours

**Prerequisites:** FND-001

**Steps:**
1. Open `app/shopify-server/server.ts`
2. Add all required scopes
3. Add all webhook registrations
4. Implement `afterAuth` hook with merchant creation/update logic
5. Test OAuth flow

**Acceptance Criteria:**
- [ ] OAuth flow completes successfully
- [ ] Merchant is created in database on install
- [ ] Reinstall updates existing merchant (doesn't duplicate)
- [ ] Access token is encrypted in database

---

### Task 1.3: Create Error Boundary
**ID:** FND-003 | **Priority:** 🔴 | **Time:** 1 hour

**Prerequisites:** None

**Steps:**
1. Create `app/components/ErrorBoundary.tsx`
2. Implement friendly error UI
3. Add Sentry integration
4. Export from root route

**Acceptance Criteria:**
- [ ] Errors show friendly message
- [ ] No stack traces visible to users
- [ ] "Refresh page" button works
- [ ] Errors are logged to Sentry

---

### Task 1.4: Set up BullMQ Worker
**ID:** FND-004 | **Priority:** 🔴 | **Time:** 3 hours

**Prerequisites:** ENV-005

**Steps:**
1. Install BullMQ: `npm install bullmq ioredis`
2. Create `workers/worker.ts` (entry point)
3. Create `workers/queue.ts` (queue configuration)
4. Create `workers/processors/` directory
5. Test queue with hello-world job

**Acceptance Criteria:**
- [ ] Worker starts without errors
- [ ] Can add job to queue
- [ ] Worker processes job successfully
- [ ] Can run worker in separate terminal with `npm run worker`

---

### Task 1.5: Implement Webhook Handler
**ID:** FND-005 | **Priority:** 🔴 | **Time:** 2 hours

**Prerequisites:** FND-002, FND-004

**Steps:**
1. Create `app/routes/webhooks.tsx`
2. Implement `action` export with `authenticate.webhook()`
3. Add switch case for all webhook topics
4. Dispatch webhooks to BullMQ queues
5. Test with sample webhook

**Acceptance Criteria:**
- [ ] Webhook receives payload
- [ ] HMAC verification passes
- [ ] Job is added to queue
- [ ] Returns 200 OK within 5 seconds

---

### Task 1.6: Create Base Layout
**ID:** FND-006 | **Priority:** 🟡 | **Time:** 2 hours

**Prerequisites:** FND-002

**Steps:**
1. Customize `app/root.tsx`
2. Set up App Bridge provider
3. Set up Polaris provider
4. Create navigation sidebar component
5. Add authenticated route layout

**Acceptance Criteria:**
- [ ] App loads in Shopify admin iframe
- [ ] Navigation sidebar is visible
- [ ] App doesn't break out of iframe
- [ ] All routes use authenticated layout

---

## PHASE 2: DATA LAYER (Week 2)

### Task 2.1: Create Order Processor
**ID:** DAT-001 | **Priority:** 🔴 | **Time:** 4 hours

**Prerequisites:** FND-005

**Steps:**
1. Create `workers/processors/order-processor.ts`
2. Implement `processOrder()` function
3. Handle orders/create, orders/update, orders/cancelled
4. Implement COGS snapshot logic
5. Implement profit calculation
6. Test with real order data

**Acceptance Criteria:**
- [ ] Order is created in database
- [ ] Line items include COGS snapshot
- [ ] Profit is calculated correctly
- [ ] Idempotent (duplicate webhooks don't create duplicates)

---

### Task 2.2: Create Product Processor
**ID:** DAT-002 | **Priority:** 🔴 | **Time:** 3 hours

**Prerequisites:** FND-005

**Steps:**
1. Create `workers/processors/product-processor.ts`
2. Implement `processProduct()` function
3. Handle products/create, products/update, products/delete
4. Sync variants with costs
5. Test with real product data

**Acceptance Criteria:**
- [ ] Product is created in database
- [ ] Variants are created with costs
- [ ] Product updates reflect in database
- [ ] Deleted products are marked deleted

---

### Task 2.3: Create Profit Calculation Service
**ID:** DAT-003 | **Priority:** 🔴 | **Time:** 4 hours

**Prerequisites:** DAT-001

**Steps:**
1. Create `app/services/profit-calculator.server.ts`
2. Implement order profit calculation
3. Implement daily profit summary aggregation
4. Create or update `profit_summary_daily` records
5. Test calculations manually

**Acceptance Criteria:**
- [ ] Order profit calculates correctly
- [ ] Daily summaries aggregate correctly
- [ ] Recalculating order updates daily summary
- [ ] Formula: Revenue - COGS - Fees - Shipping - Ads - Refunds - Expenses

---

### Task 2.4: Implement Redis Caching
**ID:** DAT-004 | **Priority:** 🟡 | **Time:** 2 hours

**Prerequisites:** DAT-003

**Steps:**
1. Create Redis client singleton
2. Implement cache helper functions
3. Add caching to dashboard loader
4. Set appropriate TTLs (5min for dashboard)
5. Test cache hits/misses

**Acceptance Criteria:**
- [ ] Dashboard data is cached
- [ ] Cache expires after TTL
- [ ] Cache invalidates on new order
- [ ] Second load is faster (cache hit)

---

### Task 2.5: Create Data Access Models
**ID:** DAT-005 | **Priority:** 🔴 | **Time:** 3 hours

**Prerequisites:** DAT-003

**Steps:**
1. Create `app/models/merchant.server.ts`
2. Create `app/models/order.server.ts`
3. Create `app/models/product.server.ts`
4. Create `app/models/profit.server.ts`
5. Add common queries (getMerchant, getOrders, etc.)

**Acceptance Criteria:**
- [ ] Can fetch merchant by domain
- [ ] Can fetch orders with pagination
- [ ] Can fetch products with variants
- [ ] Can fetch profit summaries by date range

---

## PHASE 3: CORE FEATURES (Weeks 3-4)

### Task 3.1: Build Dashboard
**ID:** FEAT-001 | **Priority:** 🔴 | **Time:** 6 hours

**Prerequisites:** DAT-005, FND-006

**Steps:**
1. Create `app/routes/_app._index.tsx`
2. Implement loader with dashboard data
3. Create hero profit number component
4. Create cost breakdown chart
5. Create profit trend chart
6. Add action alerts sidebar
7. Test with sample data

**Acceptance Criteria:**
- [ ] Dashboard loads <3 seconds
- [ ] Hero number shows correct profit
- [ ] Cost breakdown bar visualizes correctly
- [ ] Trend chart displays daily profit
- [ ] Action alerts link to correct pages

---

### Task 3.2: Build Onboarding Wizard
**ID:** FEAT-002 | **Priority:** 🔴 | **Time:** 8 hours

**Prerequisites:** FEAT-001, DAT-002

**Steps:**
1. Create `app/routes/_app.onboarding.tsx`
2. Implement step 1: Store scan
3. Implement step 2: COGS setup with inline editing
4. Implement step 3: Ad account connection
5. Implement step 4: Profit number reveal
6. Test complete flow

**Acceptance Criteria:**
- [ ] Store scan completes in <10 seconds
- [ ] Can import COGS from Shopify
- [ ] Can manually edit COGS inline
- [ ] Meta OAuth flow works
- [ ] Ends at dashboard with profit number

---

### Task 3.3: Build Orders List
**ID:** FEAT-003 | **Priority:** 🔴 | **Time:** 4 hours

**Prerequisites:** DAT-005

**Steps:**
1. Create `app/routes/_app.orders._index.tsx`
2. Implement loader with pagination
3. Create orders table with filters
4. Add profit filter (All/Profitable/Losing)
5. Add sort by profit/margin
6. Test with 100+ orders

**Acceptance Criteria:**
- [ ] Shows 50 orders per page
- [ ] Pagination works correctly
- [ ] Filters work (date, status, profitability)
- [ ] Sort works by all columns
- [ ] Clicking order navigates to detail

---

### Task 3.4: Build Order Detail
**ID:** FEAT-004 | **Priority:** 🔴 | **Time:** 4 hours

**Prerequisites:** FEAT-003

**Steps:**
1. Create `app/routes/_app.orders.$id.tsx`
2. Implement loader with order data
3. Create "Show me the math" breakdown card
4. Add COGS snapshot badge
5. Add line items table
6. Add transactions table
7. Test with profitable and unprofitable orders

**Acceptance Criteria:**
- [ ] Shows complete profit calculation
- [ ] COGS snapshot shows date locked
- [ ] Click any line → see source
- [ ] Line items show per-item profit
- [ ] Transactions show fees

---

### Task 3.5: Build Products List
**ID:** FEAT-005 | **Priority:** 🔴 | **Time:** 4 hours

**Prerequisites:** DAT-005

**Steps:**
1. Create `app/routes/_app.products._index.tsx`
2. Implement loader with product data
3. Create products table
4. Add profit health indicator
5. Add COGS status badge
6. Add "Fix missing COGS" bulk action
7. Test with products without COGS

**Acceptance Criteria:**
- [ ] Shows all products
- [ ] Profit health dot is color-coded
- [ ] COGS badge shows source
- [ ] Can filter by COGS status
- [ ] Sort by profit works

---

### Task 3.6: Build Product Detail
**ID:** FEAT-006 | **Priority:** 🔴 | **Time:** 3 hours

**Prerequisites:** FEAT-005

**Steps:**
1. Create `app/routes/_app.products.$id.tsx`
2. Implement loader with product + variants
3. Create variants table with inline edit
4. Add COGS history timeline
5. Add profit over time chart
6. Test inline COGS edit

**Acceptance Criteria:**
- [ ] Shows all variants with costs
- [ ] Click COGS cell → inline edit
- [ ] COGS history shows cost changes
- [ ] Profit chart displays correctly
- [ ] Inline edit saves immediately

---

### Task 3.7: Build COGS Manager
**ID:** FEAT-007 | **Priority:** 🔴 | **Time:** 6 hours

**Prerequisites:** FEAT-006

**Steps:**
1. Create `app/routes/_app.cogs.tsx`
2. Implement COGS health dashboard
3. Create inline editable table
4. Implement CSV import with preview
5. Implement AI estimation (mock for now)
6. Implement cost rules engine
7. Test with CSV upload

**Acceptance Criteria:**
- [ ] COGS health percentage is accurate
- [ ] Inline edit works and saves
- [ ] CSV import shows preview
- [ ] CSV import updates correct variants
- [ ] Cost rules apply correctly

---

### Task 3.8: Build Profit Timeline
**ID:** FEAT-008 | **Priority:** 🟡 | **Time:** 6 hours

**Prerequisites:** FEAT-001

**Steps:**
1. Create `app/routes/_app.profit-timeline.tsx`
2. Implement event detection logic
3. Create vertical timeline component
4. Add profit impact analysis chart
5. Add trend comparison table
6. Test with sample events

**Acceptance Criteria:**
- [ ] Timeline shows profit-changing events
- [ ] Each event shows impact amount
- [ ] Click event → drill down
- [ ] Impact chart shows positive/negative
- [ ] Comparison table is accurate

---

## PHASE 4: INTEGRATIONS (Weeks 5-6)

### Task 4.1: Implement Shopify Billing
**ID:** INT-001 | **Priority:** 🔴 | **Time:** 4 hours

**Prerequisites:** FND-002

**Steps:**
1. Create `app/utils/plans.ts` with pricing constants
2. Create billing page route
3. Implement upgrade flow with `billing.require()`
4. Implement downgrade flow
5. Test billing in development (`test: true`)

**Acceptance Criteria:**
- [ ] Current plan displays correctly
- [ ] Upgrade triggers Shopify billing
- [ ] Downgrade works
- [ ] Free plan has no billing
- [ ] Usage bar shows orders used

---

### Task 4.2: Build Settings Pages
**ID:** INT-002 | **Priority:** 🟡 | **Time:** 3 hours

**Prerequisites:** FEAT-001

**Steps:**
1. Create settings route
2. Add store information display
3. Add preferences form
4. Implement data export
5. Implement data deletion request
6. Test all settings

**Acceptance Criteria:**
- [ ] Store info displays correctly
- [ ] Preferences save and persist
- [ ] Data export downloads JSON
- [ ] Data deletion schedules 30-day cleanup
- [ ] VAT detection works

---

### Task 4.3: Implement Meta Ads Integration
**ID:** INT-003 | **Priority:** 🔴 | **Time:** 8 hours

**Prerequisites:** FND-005

**Steps:**
1. Create ad accounts table in database
2. Implement Meta OAuth flow
3. Create ad sync processor
4. Pull campaign spend data
5. Implement first-party attribution
6. Test with real Meta account

**Acceptance Criteria:**
- [ ] Meta OAuth completes successfully
- [ ] Ad account is saved to database
- [ ] Campaign spend syncs correctly
- [ ] Ad spend is attributed to orders
- [ ] POAS calculates correctly

---

### Task 4.4: Build Ad Performance Dashboard
**ID:** INT-004 | **Priority:** 🟡 | **Time:** 4 hours

**Prerequisites:** INT-003

**Steps:**
1. Create ad performance route
2. Show POAS per platform
3. Create campaigns table (sorted by POAS)
4. Add spend vs profit chart
5. Test with real ad data

**Acceptance Criteria:**
- [ ] POAS displays for each platform
- [ ] Campaigns sorted by POAS (not ROAS)
- [ ] Chart shows spend vs profit
- [ ] Click campaign → see attributed orders

---

## PHASE 5: POLISH & LAUNCH (Weeks 7-8)

### Task 5.1: Create App Store Assets
**ID:** POL-001 | **Priority:** 🔴 | **Time:** 4 hours

**Prerequisites:** All core features complete

**Steps:**
1. Create app icon (512x512 PNG)
2. Create 5 screenshots (1280x800 PNG)
3. Record video preview (60-90 seconds)
4. Write app listing copy
5. Write testing instructions
6. Create privacy policy page

**Acceptance Criteria:**
- [ ] App icon meets specs
- [ ] Screenshots show actual app
- [ ] Video is <100MB
- [ ] Description is <10,000 chars
- [ ] Privacy policy covers all requirements

---

### Task 5.2: Run 10-Test Sequence
**ID:** POL-002 | **Priority:** 🔴 | **Time:** 4 hours

**Prerequisites:** POL-001

**Steps:**
1. Perform all 10 tests from [02-DEVELOPMENT-GUIDE.md](./02-DEVELOPMENT-GUIDE.md)
2. Document results
3. Fix any failures
4. Re-test until all pass
5. Test on different dev store

**Acceptance Criteria:**
- [ ] All 10 tests pass
- [ ] Tested on 2 different dev stores
- [ ] Another person has tested
- [ ] No critical bugs remain

---

### Task 5.3: Configure Production Environment
**ID:** POL-003 | **Priority:** 🔴 | **Time:** 2 hours

**Prerequisites:** POL-002

**Steps:**
1. Set up hosting (Railway/Fly.io/AWS)
2. Configure production database
3. Configure production Redis
4. Set `NODE_ENV=production`
5. Set `test=false` in billing
6. Configure Sentry DSN
7. Set up custom domain

**Acceptance Criteria:**
- [ ] App is accessible via HTTPS
- [ ] Database connection works
- [ ] Redis connection works
- [ ] Sentry captures errors
- [ ] Custom domain resolves

---

### Task 5.4: Deploy to Production
**ID:** POL-004 | **Priority:** 🔴 | **Time:** 2 hours

**Prerequisites:** POL-003

**Steps:**
1. Run production build
2. Deploy to hosting
3. Run database migrations
4. Start worker process
5. Verify all services running
6. Test OAuth flow in production

**Acceptance Criteria:**
- [ ] App loads without errors
- [ ] OAuth works
- [ ] Webhooks receive events
- [ ] Worker processes jobs
- [ ] Billing works

---

### Task 5.5: Submit to App Store
**ID:** POL-005 | **Priority:** 🔴 | **Time:** 2 hours

**Prerequisites:** POL-004

**Steps:**
1. Complete Partner Dashboard listing
2. Upload all assets
3. Fill in all required fields
4. Submit for review
5. Note submission date

**Acceptance Criteria:**
- [ ] All fields completed
- [ ] Assets uploaded successfully
- [ ] Submission confirmed
- [ ] Review period started (5-14 days)

---

### Task 5.6: Launch Day Preparation
**ID:** POL-006 | **Priority:** 🟡 | **Time:** 2 hours

**Prerequisites:** POL-005 (approval expected)

**Steps:**
1. Prepare launch announcement
2. Set up review monitoring
3. Prepare support templates
4. Test final install flow
5. Set up analytics tracking

**Acceptance Criteria:**
- [ ] Launch tweet/post drafted
- [ ] Reviews are monitored
- [ ] Support email is ready
- [ ] Analytics events track
- [ ] Ready for first installs

---

## PHASE 6: POST-LAUNCH (Weeks 9+)

### Task 6.1: Monitor First 100 Installs
**ID:** POST-001 | **Priority:** 🔴 | **Time:** Ongoing

**Prerequisites:** POL-006

**Steps:**
1. Monitor Sentry for errors
2. Respond to support emails
3. Collect user feedback
4. Fix critical bugs immediately
5. Track activation rate

**Acceptance Criteria:**
- [ ] Critical bugs fixed <24 hours
- [ ] Support emails answered <48 hours
- [ ] Error rate <5%
- [ ] Activation rate >60%

---

### Task 6.2: Collect Initial Reviews
**ID:** POST-002 | **Priority:** 🔴 | **Time:** Ongoing

**Prerequisites:** POST-001

**Steps:**
1. Implement in-app review prompt
2. Prompt after positive moments
3. Respond to every review
4. Aim for 5.0 rating

**Acceptance Criteria:**
- [ ] Review prompt triggers correctly
- [ ] Rating is 4.5+ stars
- [ ] All reviews have response
- [ ] At least 10 reviews in first month

---

### Task 6.3: Optimize App Listing
**ID:** POST-003 | **Priority:** 🟡 | **Time:** 4 hours

**Prerequisites:** POST-002

**Steps:**
1. Analyze App Store analytics
2. Test different app names
3. A/B test screenshots
4. Update keywords based on search
5. Iterate on description

**Acceptance Criteria:**
- [ ] Listing views increase
- [ ] Install rate improves
- [ ] Ranking for target keywords

---

## TASK DEPENDENCY GRAPH

```
Phase 0 (Environment Setup)
├── ENV-001 → ENV-002 → ENV-003 → ENV-004 → ENV-005
│
Phase 1 (Foundation)
├── FND-001 (requires ENV-005)
├── FND-002 (requires FND-001)
├── FND-003 (parallel)
├── FND-004 (requires ENV-005)
└── FND-005 (requires FND-002, FND-004)
    └── FND-006 (requires FND-002)
│
Phase 2 (Data Layer)
├── DAT-001 (requires FND-005)
├── DAT-002 (requires FND-005)
├── DAT-003 (requires DAT-001)
├── DAT-004 (requires DAT-003)
└── DAT-005 (requires DAT-003)
│
Phase 3 (Core Features)
├── FEAT-001 (requires DAT-005, FND-006) ────┐
├── FEAT-002 (requires FEAT-001, DAT-002)   │
├── FEAT-003 (requires DAT-005)              │ Critical Path
├── FEAT-004 (requires FEAT-003)             │ (Must complete for MVP)
├── FEAT-005 (requires DAT-005)              │
├── FEAT-006 (requires FEAT-005)             │
├── FEAT-007 (requires FEAT-006)              │
└── FEAT-008 (requires FEAT-001) ─────────────┘
│
Phase 4 (Integrations)
├── INT-001 (requires FND-002)
├── INT-002 (requires FEAT-001)
├── INT-003 (requires FND-005)
└── INT-004 (requires INT-003)
│
Phase 5 (Polish & Launch)
├── POL-001 (requires all features)
├── POL-002 (requires POL-001)
├── POL-003 (requires POL-002)
├── POL-004 (requires POL-003)
├── POL-005 (requires POL-004)
└── POL-006 (requires POL-005)
│
Phase 6 (Post-Launch)
├── POST-001 (requires POL-006)
├── POST-002 (requires POST-001)
└── POST-003 (requires POST-002)
```

---

## CRITICAL PATH TO MVP

**Minimum tasks for functional app:**

1. Phase 0: ENV-001 → ENV-002 → ENV-003 → ENV-004 → ENV-005 (Day 0)
2. Phase 1: FND-001 → FND-002 → FND-005 (Week 1)
3. Phase 2: DAT-001 → DAT-003 → DAT-005 (Week 2)
4. Phase 3: FEAT-001 → FEAT-003 → FEAT-004 (Week 3)
5. Phase 4: INT-001 (Week 5)
6. Phase 5: POL-001 → POL-002 → POL-003 → POL-004 → POL-005 (Weeks 7-8)

**Total Time:** 8 weeks to submission

---

## END OF TASK BREAKDOWN

For feature specifications, see: **[01-FEATURES.md](./01-FEATURES.md)**
For technical implementation, see: **[02-DEVELOPMENT-GUIDE.md](./02-DEVELOPMENT-GUIDE.md)**
For system architecture, see: **[00-ARCHITECTURE.md](./00-ARCHITECTURE.md)**
For go-to-market strategy, see: **[03-MARKETING-LAUNCH.md](./03-MARKETING-LAUNCH.md)**
