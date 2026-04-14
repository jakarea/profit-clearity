# Common Gotchas & How to Fix Them
## Things That Will Go Wrong (And How to Fix Them)

**For:** Junior Developers who get stuck
**Read this when:** Something isn't working and you don't know why

---

## 🔴 SETUP ISSUES

### Gotcha #1: "Module not found" Error

**Error Message:**
```
Error: Cannot find module 'some-package'
```

**Cause:** You forgot to install a package

**Fix:**
```bash
npm install some-package
```

**Prevention:** Always read error messages carefully - they usually tell you what's missing.

---

### Gotcha #2: Docker "Connection Refused"

**Error Message:**
```
Error: connect ECONNREFUSED 127.0.0.1:5432
```

**Cause:** Docker Desktop isn't running

**Fix:**
1. Start Docker Desktop from your Applications
2. Wait for it to fully load (Docker icon in menu bar stops animating)
3. Run: `docker-compose up -d`

**Check:** Run `docker-compose ps` - both containers should show "Up"

---

### Gotcha #3: .env File Not Working

**Symptom:** Environment variables are undefined

**Cause:** You named the file wrong OR forgot to restart the server

**Fix:**
1. File MUST be named `.env` (with dot at front, NO extension after)
2. NOT `.env.txt` or `env`
3. After changing `.env`, restart server: `Ctrl+C` then `npm run dev`

**Check:** Try `console.log(process.env.SHOPIFY_API_KEY)` - if undefined, .env isn't loading

---

### Gotcha #4: Port Already in Use

**Error Message:**
```
Error: listen EADDRINUSE: address already in use :::3000
```

**Cause:** Another process is using port 3000

**Fix 1 (Find and stop the other process):**
```bash
# Mac/Linux:
lsof -ti:3000 | xargs kill -9

# Windows:
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

**Fix 2 (Use different port):**
```bash
PORT=3001 npm run dev
```

---

## 🔴 DATABASE ISSUES

### Gotcha #5: Prisma "Schema Not Found"

**Error Message:**
```
Error: Prisma schema not found
```

**Cause:** You didn't generate Prisma client after changing schema

**Fix:**
```bash
npx prisma generate
```

**When to run:** After ANY change to `prisma/schema.prisma`

---

### Gotcha #6: Migration Out of Sync

**Symptom:** Database structure doesn't match your schema

**Cause:** You changed schema but didn't migrate

**Fix:**
```bash
# Create new migration
npx prisma migrate dev --name description

# If really broken, reset (DEV ONLY!)
npx prisma migrate reset
```

**Warning:** `migrate reset` deletes ALL data. Only use in development!

---

### Gotcha #7: "Column does not exist"

**Error Message:**
```
Error: column "some_column" does not exist
```

**Cause:** Database is out of sync with schema

**Fix:**
```bash
# Drop and recreate database (DEV ONLY!)
npx prisma migrate reset
```

**Better Fix:** Create a proper migration instead of resetting

---

## 🔴 SHOPIFY API ISSUES

### Gotcha #8: "Invalid API Key"

**Error Message:**
```
Error: Invalid API key or access token (unrecognized)
```

**Cause:** Wrong API key in `.env`

**Fix:**
1. Go to Partner Dashboard
2. Copy API key again
3. Make sure no extra spaces in `.env`
4. Restart server

**Check:** Your `.env` should look like:
```bash
SHOPIFY_API_KEY=abc123...
# NOT: SHOPIFY_API_KEY= "abc123"  (no quotes!)
# NOT: SHOPIFY_API_KEY= abc123   (no space after =)
```

---

### Gotcha #9: Webhook Not Firing

**Symptom:** You create an order but nothing happens in your app

**Cause:** Webhook isn't registered OR ngrok tunnel is down

**Fix:**
1. Check webhooks are registered in Partner Dashboard
2. If using ngrok, check tunnel is running
3. Check server logs for errors
4. Test webhook manually: `echo '{}' | curl -X POST http://localhost:3000/webhooks -d @-`

---

### Gotcha #10: Rate Limit Error

**Error Message:**
```
Error: Exceeded 2 calls per second for API client
```

**Cause:** You're calling Shopify API too fast

**Fix:** Add delay or use batching
```typescript
// BAD: Rapid fire requests
for (const id of ids) {
  await getProduct(id);
}

// GOOD: Use batching or add delay
const products = await Promise.all(
  ids.map(id => getProduct(id))
);

// OR add delay
for (const id of ids) {
  await getProduct(id);
  await new Promise(resolve => setTimeout(resolve, 500));
}
```

---

## 🔴 REDIS ISSUES

### Gotcha #11: Redis Connection Error

**Error Message:**
```
Error: connect ECONNREFUSED 127.0.0.1:6379
```

**Cause:** Redis isn't running

**Fix:**
```bash
docker-compose up -d redis
```

**Check:** `redis-cli ping` should return "PONG"

---

### Gotcha #12: Cache Not Updating

**Symptom:** You change data but old data still shows

**Cause:** Redis cache is still holding old data

**Fix:**
```bash
# Clear all Redis cache
redis-cli FLUSHALL

# Or delete specific key
redis-cli DEL dashboard:merchant:123:30d
```

---

## 🔴 REMIX/REACT ISSUES

### Gotcha #13: "useLoaderData" Outside Route

**Error Message:**
```
Error: useLoaderData must be used within a Route
```

**Cause:** You're using `useLoaderData()` in a component that's not a route

**Fix:** Pass data as props instead

**Wrong:**
```typescript
// components/MyComponent.tsx
export function MyComponent() {
  const data = useLoaderData(); // ❌ WRONG
  return <div>{data}</div>;
}
```

**Right:**
```typescript
// app/routes/_app.something.tsx
export default function Route() {
  const data = useLoaderData();
  return <MyComponent data={data} />; // ✅ RIGHT
}

// components/MyComponent.tsx
export function MyComponent({ data }) {
  return <div>{data}</div>;
}
```

---

### Gotcha #14: Form Not Submitting

**Symptom:** Clicking submit button does nothing

**Cause:** You forgot `method="post"` on Form

**Fix:**
```typescript
import { Form } from "@remix-run/react";

// WRONG:
<Form onSubmit={handleSubmit}> // ❌

// RIGHT:
<Form method="post"> {/* ✅ */}
  <input type="text" name="field" />
  <button type="submit">Submit</button>
</Form>
```

---

### Gotcha #15: Action Not Receiving Data

**Symptom:** `action` function runs but `formData` is empty

**Cause:** Inputs don't have `name` attribute

**Fix:**
```typescript
// WRONG:
<input type="text" id="field" /> {/* ❌ */}

// RIGHT:
<input type="text" name="field" /> {/* ✅ */}
```

**Remember:** Forms use `name`, not `id`

---

## 🔴 TYPESCRIPT ISSUES

### Gotcha #16: "Property does not exist"

**Error Message:**
```
Error: Property 'someField' does not exist on type 'SomeType'
```

**Cause:** TypeScript doesn't know about that field

**Fix 1 (Add type):**
```typescript
const data: SomeType = {
  someField: 'value', // TypeScript knows this exists
};
```

**Fix 2 (Use type assertion):**
```typescript
const data = someData as SomeType;
```

**Fix 3 (Disable check temporarily):**
```typescript
// @ts-ignore
const field = someObject.someField;
```

---

### Gotcha #17: "Could not find declaration file"

**Error Message:**
```
Error: Could not find declaration file for 'some-package'
```

**Cause:** Package doesn't have TypeScript types

**Fix:**
```bash
npm install --save-dev @types/some-package
```

**If types don't exist:**
```typescript
// @ts-ignore
import somePackage from 'some-package';
```

---

## 🔴 BILLING ISSUES

### Gotcha #18: Billing Not Working in Production

**Symptom:** Billing works in dev but fails in production

**Cause:** You left `test: true` in billing config

**Fix:**
```typescript
// WRONG (production):
{
  test: true, // ❌ This won't charge real money
}

// RIGHT (production):
{
  test: false, // ✅ This charges real money
}

// RIGHT (development):
{
  test: true, // ✅ This doesn't charge
}
```

**How to handle:**
```typescript
test: process.env.NODE_ENV !== "production"
```

---

### Gotcha #19: Plan Prices Don't Match

**Symptom:** App Store review rejects you

**Cause:** Prices in listing don't match code

**Fix:**
1. Use ONE source of truth for prices
2. Copy prices from `app/utils/plans.ts` to App Store listing EXACTLY
3. Double-check: $29.00 not $29 or $29.99

---

## 🔴 PERFORMANCE ISSUES

### Gotcha #20: Page Loads Slowly

**Symptom:** Dashboard takes 10+ seconds to load

**Cause:** You're not using Redis cache

**Fix:**
```typescript
// Add caching to loader
const cacheKey = `dashboard:${merchantId}`;
const cached = await redis.get(cacheKey);

if (cached) {
  return JSON.parse(cached); // Return cached data
}

// Fetch from database
const data = await fetchFromDatabase();

// Cache for 5 minutes
await redis.set(cacheKey, JSON.stringify(data), "EX", 300);

return data;
```

---

### Gotcha #21: N+1 Query Problem

**Symptom:** Page makes 100+ database queries

**Cause:** Querying in a loop

**Wrong:**
```typescript
const orders = await prisma.order.findMany();
for (const order of orders) {
  const items = await prisma.orderItem.findMany({
    where: { orderId: order.id } // ❌ Query in loop!
  });
}
```

**Right:**
```typescript
const orders = await prisma.order.findMany({
  include: {
    lineItems: true // ✅ Eager load!
  }
});
```

---

## 🔴 DEPLOYMENT ISSUES

### Gotcha #22: Build Fails in Production

**Error Message:**
```
Error: Cannot find module './app.server'
```

**Cause:** Missing build step

**Fix:**
```bash
# Always build before running in production
npm run build
npm run start
```

---

### Gotcha #23: Environment Variables Missing

**Symptom:** App crashes on production

**Cause:** You didn't set environment variables

**Fix:**
1. Go to your hosting dashboard (Railway/Fly.io/AWS)
2. Find environment variables section
3. Add ALL variables from `.env`
4. Don't add `.env` file itself, just the variables!

**Required in production:**
- SHOPIFY_API_KEY
- SHOPIFY_API_SECRET_KEY
- DATABASE_URL
- REDIS_URL
- ENCRYPTION_KEY
- SESSION_SECRET
- NODE_ENV=production

---

## 🟢 DEBUGGING TIPS

### Tip 1: Use console.log

```typescript
console.log("Debug point 1:", someVariable);
console.log("Debug point 2:", someData);
```

**Remember to remove before committing!**

---

### Tip 2: Use VS Code Debugger

1. Click the bug icon in left sidebar
2. Click "Run and Debug"
3. Click next to line numbers to add breakpoints
4. Press F5 to start debugging

---

### Tip 3: Check Browser Console

1. Open browser DevTools (F12)
2. Click "Console" tab
3. Look for red errors
4. Error messages often tell you exactly what's wrong

---

### Tip 4: Read Error Messages Carefully

90% of the time, the error message tells you exactly what's wrong.

**Example:**
```
Error: Cannot find module 'bullmq'
```

This means: Install bullmq!

---

### Tip 5: Google the Error

Copy the error message and search for it. Someone else has probably had the same issue.

**Search query:** "shopify remix [error message]"

---

## 🆘 EMERGENCY PROCEDURES

### Everything is Broken

1. **Stop:** Take a deep breath
2. **Read:** The error message carefully
3. **Google:** The error message
4. **Check:** Did you change anything recently?
5. **Reset:** Try clearing cache and restarting
6. **Ask:** For help from a senior developer

### Database is Corrupted

**ONLY IN DEVELOPMENT:**
```bash
npx prisma migrate reset
```

**This deletes ALL data!**

### Accidentally Committed Secrets

**If you pushed `.env` to GitHub:**

1. Delete `.env` from repository
2. Add to `.gitignore`:
   ```
   .env
   .env.local
   ```
3. Commit the removal
4. Generate NEW secrets (the old ones are compromised)
5. Force push (ask for help if you don't know how)

---

## 📞 WHEN TO ASK FOR HELP

Ask for help when:
- You've been stuck for 30+ minutes
- You've tried 3+ solutions and none worked
- The error message doesn't make sense
- You're about to try something dangerous (like deleting data)

**Before asking, gather:**
1. Error message (screenshot or copy-paste)
2. What you were trying to do
3. What you've already tried
4. Your environment (Mac/Windows, Node version)

---

## END OF COMMON GOTCHAS

**Remember:** Everyone gets stuck. Even senior developers Google errors multiple times per day.

**The key:** Read error messages carefully, try simple fixes first, and don't be afraid to ask for help.
