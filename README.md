# VERITAS — Real-Time AI Fact Checker

A production-ready fact-checking web app powered by Claude AI + live web search.

## Project Structure

```
veritas/
├── server.js          # Express proxy server (keeps API key secret)
├── railway.json       # Railway deploy config (zero setup needed)
├── package.json
├── .env.example       # Copy to .env with your API key
├── .gitignore
└── public/
    └── index.html     # Frontend (served by Express)
```

---

## Local Development

```bash
# 1. Install dependencies
npm install

# 2. Set up environment
cp .env.example .env
# Edit .env — paste your ANTHROPIC_API_KEY from console.anthropic.com

# 3. Run locally
npm run dev
# Open http://localhost:3000
```

---

## Deploy to Railway

Railway is always-on, gives you a free $5/month credit, and deploys in under 2 minutes.

### Option A — CLI (fastest)

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Init project (run from inside the veritas/ folder)
railway init

# Set your API key
railway variables set ANTHROPIC_API_KEY=sk-ant-your-key-here

# Deploy
railway up
```

Railway prints your live URL when done:
`https://veritas-production.up.railway.app`

---

### Option B — GitHub + Dashboard (auto-deploy on every push)

**Step 1 — Push to GitHub**
```bash
git init
git add .
git commit -m "initial commit"
gh repo create veritas-fact-checker --public --push
```

**Step 2 — Connect to Railway**
1. Go to [railway.app](https://railway.app) → **New Project**
2. Click **Deploy from GitHub repo**
3. Select your `veritas-fact-checker` repo
4. Railway auto-detects Node.js and deploys immediately

**Step 3 — Add your API key**
1. Railway dashboard → your service → **Variables** tab
2. Add:
   ```
   ANTHROPIC_API_KEY = sk-ant-your-key-here
   ```
3. Railway redeploys automatically

**Step 4 — Get your URL**
Dashboard → your service → **Settings** → **Networking** → copy the public URL.

> Every future `git push` to `main` triggers an automatic redeploy.

---

## Custom Domain

```bash
railway domain
# Prints a CNAME — add it in your DNS provider
```

Or via dashboard: **Settings** → **Networking** → **Custom Domain**.

---

## Production Hardening

Lock CORS to your domain — in Railway Variables:
```
ALLOWED_ORIGIN = https://yourdomain.com
```

Set a spend cap: [console.anthropic.com](https://console.anthropic.com) → Billing → Usage Limits → $10/month is a safe start.

---

## Cost

| Traffic | Anthropic API | Railway |
|---------|--------------|---------|
| 10,000 analyses | ~$0.20 | free ($5 credit) |
| 100,000 analyses | ~$2.00 | ~$5/mo (Hobby) |
