# TrackBite — Deploy Guide

## Project structure
```
trackbite/
├── index.html      ← the full app
├── vercel.json     ← Vercel config
├── api/
│   └── chat.js     ← Edge Function (API key proxy)
└── README.md
```

## Deploy in 5 minutes

### Step 1 — Push to GitHub
```bash
cd trackbite
git init
git add .
git commit -m "initial commit"
```
Then go to github.com → New repository → name it `trackbite` → push:
```bash
git remote add origin https://github.com/YOUR_USERNAME/trackbite.git
git branch -M main
git push -u origin main
```

### Step 2 — Deploy on Vercel
1. Go to vercel.com and sign in (free account)
2. Click **Add New Project**
3. Import your `trackbite` GitHub repo
4. Click **Deploy** — no build settings needed

### Step 3 — Add your Anthropic API key
1. In Vercel dashboard → your project → **Settings** → **Environment Variables**
2. Add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your key from console.anthropic.com
   - **Environment:** Production (and Preview if you want)
3. Click **Save**
4. Go to **Deployments** → click the three dots on your latest deploy → **Redeploy**

Your app is now live at `https://trackbite.vercel.app` (or similar).

### Step 4 — Add to iPhone home screen
1. Open your Vercel URL in **Safari** on iPhone
2. Tap the **Share** button (box with arrow)
3. Tap **Add to Home Screen**
4. Tap **Add**

It now looks and behaves like a native app.

## Getting your Anthropic API key
1. Go to console.anthropic.com
2. Sign up / sign in
3. Go to **API Keys** → **Create Key**
4. Copy it — you only see it once, paste it into Vercel immediately

## Costs
- Vercel free tier: more than enough for personal use
- Anthropic API: claude-sonnet-4-6 costs ~$0.003 per AI call (meal suggestions, food lookups)
  - Typical daily use: ~10-20 calls = a few cents/day
  - Week plan generation: ~1 call = ~$0.01

## Custom domain (optional)
In Vercel → your project → **Domains** → add your own domain for free.
