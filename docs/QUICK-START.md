# profitclearity — Quick Start Guide
## From Zero to Running App: Every Single Step

**For:** Junior Developers
**Time to Complete:** 2-3 hours
**Goal:** Have a working Shopify app on your computer

---

## 📋 BEFORE YOU START

### Things You Need:

1. **A computer** with macOS, Windows, or Linux
2. **Internet connection**
3. **A code editor** (VS Code recommended)
4. **A GitHub account** (free)

### Check Your System:

Open your terminal (Command Prompt on Windows, Terminal on Mac/Linux) and run:

```bash
# Check if you have Node.js installed
node --version

# If you see an error, install Node.js from: https://nodejs.org
# Download the LTS version (20.x or higher)
```

---

## STEP 1: Install Required Software (30 minutes)

### 1.1 Install Node.js

1. Go to https://nodejs.org
2. Download "LTS" version (20.x or higher)
3. Run the installer
4. When done, open terminal and run: `node --version`
5. You should see something like: `v20.x.x`

### 1.2 Install Docker Desktop

1. Go to https://www.docker.com/products/docker-desktop
2. Download Docker Desktop for your OS
3. Install and start Docker Desktop
4. Open terminal and run: `docker --version`
5. You should see something like: `Docker version 24.x.x`

**Leave Docker Desktop running** - we need it for PostgreSQL and Redis.

### 1.3 Install Git (if you don't have it)

1. Check: `git --version`
2. If you see an error, install from https://git-scm.com
3. Install with default options

### 1.4 Install VS Code (Recommended)

1. Go to https://code.visualstudio.com
2. Download and install
3. Open VS Code
4. Click Extensions (left sidebar, square icon)
5. Search for "Shopify" and install the Shopify CLI extension

---

## STEP 2: Create Shopify Partner Account (15 minutes)

### 2.1 Sign Up

1. Go to https://partners.shopify.com
2. Click "Sign up"
3. Use your email (or create new account)
4. Fill in your information
5. Verify your email

### 2.2 Create a Development Store

1. After logging in, click "Stores" in left menu
2. Click "Add store" → "Development store"
3. Fill in:
   - Store name: `profitclearity Test Store` (or any name)
   - Store URL: pick something unique
   - Purpose: "Testing an app"
4. Click "Save"
5. Your store is now ready!

**Keep this browser tab open** - we'll need it soon.

---

## STEP 3: Create the App (30 minutes)

### 3.1 Open Your Terminal

1. Open VS Code
2. Open terminal in VS Code: Terminal → New Terminal (or press Ctrl+`)
3. Navigate to where you want to create the project:

```bash
# On Mac/Linux:
cd ~/Documents

# On Windows:
cd C:\Users\YourName\Documents

# Or create a projects folder first:
mkdir projects
cd projects
```

### 3.2 Create the Shopify App

Copy and paste this exact command:

```bash
npx create-shopify-app@latest --template remix
```

**You'll see prompts. Answer exactly like this:**

```
? App name: profit-clearity
? Build tool: TypeScript
? Database: Prisma (PostgreSQL)
```

**Wait for it to finish** (this takes 2-5 minutes). You'll see lots of text scrolling.

### 3.3 Navigate to Your Project

```bash
cd profit-clearity
```

You should now be in the project folder.

### 3.4 Install Extra Dependencies

```bash
npm install bullmq ioredis @sentry/remix graphql-tag
```

---

## STEP 4: Set Up Database (20 minutes)

### 4.1 Create docker-compose.yml File

In VS Code, create a new file named `docker-compose.yml` in the root folder (next to package.json).

**Copy this EXACT content into the file:**

```yaml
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

**Save the file.**

### 4.2 Start Docker Containers

In your terminal, run:

```bash
docker-compose up -d
```

You should see:
```
[+] Running 2/2
 ✔ Network profit-clearity_default      Created
 ✔ Container profit-clearity-redis-1    Started
 ✔ Container profit-clearity-postgres-1 Started
```

**Verify they're running:**
```bash
docker-compose ps
```

Both should show "Up" in the State column.

---

## STEP 5: Configure Environment Variables (20 minutes)

### 5.1 Get Shopify API Keys

1. Go back to your browser (Shopify Partners dashboard)
2. Click "Apps" in left menu
3. Click "Create app" → "Create app manually"
4. Fill in:
   - App name: `profitclearity`
   - App URL: `http://localhost:3000`
5. Click "Create app"
6. On the next page, under "Client credentials", you'll see:
   - API key
   - API secret key
7. **Copy both** - we'll use them in a moment

### 5.2 Create .env File

In VS Code, look for a file named `.env.example` in your project.

1. Right-click `.env.example`
2. Click "Copy"
3. Right-click in empty space
4. Click "Paste"
5. Rename the copy to `.env` (remove `.example`, keep the dot!)

### 5.3 Fill in .env Values

Open `.env` and fill in the values:

```bash
# Replace with your actual values from Partner Dashboard
SHOPIFY_API_KEY=your_api_key_here
SHOPIFY_API_SECRET_KEY=your_api_secret_here

# Keep these as-is
SCOPES=read_orders,read_products,read_transactions,read_refunds,read_shipping,read_inventory,read_customers,read_analytics,read_all_orders
DATABASE_URL=postgresql://profitclearity:devpassword@localhost:5432/profit_clearity_dev
REDIS_URL=redis://localhost:6379

# Generate these with the commands below:
ENCRYPTION_KEY=generate_with_command_below
SESSION_SECRET=generate_with_command_below

NODE_ENV=development

# Leave blank for now, add later if needed
SENTRY_DSN=
```

### 5.4 Generate Encryption Keys

In your terminal (one command at a time):

```bash
# Generate ENCRYPTION_KEY (run this):
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Copy the output, paste it after ENCRYPTION_KEY=
# You should get 64 random characters like: a1b2c3d4e5f6...

# Generate SESSION_SECRET (run this):
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"

# Copy the output, paste it after SESSION_SECRET=
# You should get ~44 random characters
```

Your `.env` file should now look like:

```bash
SHOPIFY_API_KEY=abc123... (your actual key)
SHOPIFY_API_SECRET_KEY=xyz789... (your actual secret)
SCOPES=read_orders,read_products,read_transactions,read_refunds,read_shipping,read_inventory,read_customers,read_analytics,read_all_orders
DATABASE_URL=postgresql://profitclearity:localhost:5432/profit_clearity_dev
REDIS_URL=redis://localhost:6379
ENCRYPTION_KEY=1a2b3c4d5e6f... (64 hex characters)
SESSION_SECRET=AbCdEf123456... (base64 characters)
NODE_ENV=development
SENTRY_DSN=
```

**Save the file.**

---

## STEP 6: Set Up Database Schema (15 minutes)

### 6.1 Copy the Database Schema

1. Open `prisma/schema.prisma` in VS Code
2. **Delete everything in it**
3. Copy the schema from `docs/00-ARCHITECTURE.md` (search for "model Merchant")
4. Paste it into `schema.prisma`
5. Save

**OR** use this link to get the schema: [docs/00-ARCHITECTURE.md](../00-ARCHITECTURE.md#database-schema)

### 6.2 Generate Prisma Client

In terminal:

```bash
npx prisma generate
```

You should see: `Prisma Client is generated in node_modules/@prisma/client`

### 6.3 Run Database Migrations

```bash
npx prisma migrate dev --name init
```

You should see:
```
The following migration(s) have been created and applied from new schema changes:

migrations/
  └─ 20240413xxxxx_init/
    └─ migration.sql

✔ Generated Prisma Client
```

---

## STEP 7: Start the App (10 minutes)

### 7.1 Run Development Server

In terminal:

```bash
npm run dev
```

You should see:
```
✨ built in 234ms
◇ Server started at http://localhost:3000
```

**IMPORTANT:** Keep this terminal window open. The server must keep running.

### 7.2 Install Your App on Test Store

1. Open your browser
2. Go to: http://localhost:3000
3. You'll see a Shopify login screen
4. Login with your Shopify Partner account
5. You'll see "Install profitclearity on Test Store"
6. Click "Install app"
7. You might be asked to approve scopes - click "Approve"
8. The app will load!

**🎉 Congratulations! Your app is running!**

---

## STEP 8: Verify Everything Works (5 minutes)

### 8.1 Check the App Loads

You should see the default Shopify app template with:
- A welcome screen
- Some example products
- Navigation sidebar

### 8.2 Check Database

Open a NEW terminal window (keep the first one running):

```bash
cd profit-clearity
npx prisma studio
```

This opens a database viewer in your browser at http://localhost:5555

You should see tables like:
- Session
- Merchant (empty for now)

### 8.3 Stop the Server

When you're done:
1. Go back to the terminal running `npm run dev`
2. Press `Ctrl+C` to stop the server

To start it again later, just run `npm run dev`

---

## 🎯 YOU DID IT!

Your development environment is now set up. You have:
- ✅ Node.js and required tools installed
- ✅ Shopify Partner account and dev store
- ✅ A working Remix app
- ✅ PostgreSQL and Redis running
- ✅ Database schema created
- ✅ App installed on test store

---

## ❓ TROUBLESHOOTING

### "Command not found: npx"

**Fix:** Node.js isn't installed correctly. Reinstall from nodejs.org and restart your terminal.

### "Port 3000 is already in use"

**Fix:** Something else is using port 3000. Either:
- Stop the other app using port 3000, OR
- Run: `PORT=3001 npm run dev`

### "Database connection refused"

**Fix:** Docker isn't running. Start Docker Desktop and wait for it to fully load, then run `docker-compose up -d` again.

### "Prisma schema not found"

**Fix:** Make sure you copied the schema to `prisma/schema.prisma` and ran `npx prisma generate`

### "API key invalid"

**Fix:** Double-check your `.env` file has the correct API key and secret from Partner Dashboard. Make sure there are no extra spaces.

---

## 🚀 NEXT STEPS

Now that your app is running:

1. **Read** [04-TASK-BREAKDOWN.md](./04-TASK-BREAKDOWN.md) to start building features
2. **Reference** [02-DEVELOPMENT-GUIDE.md](./02-DEVELOPMENT-GUIDE.md) when you need code examples
3. **Check** [01-FEATURES.md](./01-FEATURES.md) to understand what you're building

---

## 📞 Need Help?

If you're stuck:
1. Check the error message carefully
2. Look at the troubleshooting section above
3. Search for the error on Google
4. Ask a senior developer for help

---

**Happy Coding! 🎉**
