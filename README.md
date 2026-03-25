# Personal Assistant — Free Tier (OpenRouter)

A professional AI personal assistant built with Next.js, powered by OpenRouter's free tier. No credit card required to get started.

## Features
- Writing & drafting, Planning & scheduling, Research & Q&A, Brainstorming
- Full session history
- Light & dark mode
- Free to use via OpenRouter

---

## Step 1 — Get your FREE OpenRouter API Key

1. Go to [openrouter.ai](https://openrouter.ai) and sign up (free, no credit card needed)
2. Go to **Keys** → **Create Key**
3. Copy your key — it starts with `sk-or-...`

The free tier includes access to models like `mistralai/mistral-7b-instruct:free` and others. Rate limits apply but are sufficient for personal use.

---

## Step 2 — Deploy to Vercel

### Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) → sign in with GitHub
2. Click **Add New Project** → import your repo → **Deploy**
3. Go to **Settings → Environment Variables** and add:
   - `OPENROUTER_API_KEY` → your key from Step 1
   - `NEXT_PUBLIC_SITE_URL` → your Vercel app URL (e.g. `https://my-assistant.vercel.app`)
4. **Redeploy** — you're live!

---

## Run Locally

```bash
npm install
cp .env.example .env.local
# Edit .env.local with your OPENROUTER_API_KEY
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Upgrading Later

When you want to switch to Claude (Anthropic API):
- Replace the model in `pages/api/chat.js` with `anthropic/claude-sonnet-4`
- Swap to `ANTHROPIC_API_KEY` and update the fetch URL to `https://api.anthropic.com/v1/messages`
- Or simply use the included `personal-assistant` (non-OpenRouter) version

---

## Free Models Available on OpenRouter

| Model | Notes |
|---|---|
| `mistralai/mistral-7b-instruct:free` | Fast, capable, good for most tasks |
| `meta-llama/llama-3-8b-instruct:free` | Strong reasoning |
| `google/gemma-7b-it:free` | Google's open model |

You can change the model in `pages/api/chat.js` at any time.
