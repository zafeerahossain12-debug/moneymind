# MoneyMind 🧠💸

> Know your brain, grow your wealth.

A neurofinance web app that reveals the psychological bias behind your money decisions, roasts you with AI, then shows you what fixing it is worth over time.

Built with: Vanilla HTML/CSS/JS · Chart.js · Claude API · Vercel

---

## Deploy in 5 minutes

### 1. Get an Anthropic API key
Go to https://console.anthropic.com → API Keys → Create key. Free credits included.

### 2. Push to GitHub
```bash
git init
git add .
git commit -m "launch moneymind"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/moneymind.git
git push -u origin main
```

### 3. Deploy on Vercel
1. Go to https://vercel.com and sign up (free)
2. Click "Add New Project" → Import your GitHub repo
3. Go to Settings → Environment Variables
4. Add: `ANTHROPIC_API_KEY` = your key from step 1
5. Hit Deploy — done. You'll get a live URL instantly.

---

## Project structure

```
moneymind/
├── index.html      ← entire frontend (quiz + results + visualizer)
├── api/
│   └── roast.js    ← serverless function (keeps API key secret)
└── vercel.json     ← deployment config
```

---

## Features
- 8-question neurofinance quiz → 5 bias profiles
- AI-powered money roast (Claude API)
- Interactive compound interest visualizer with bias drag
- Fully responsive, dark theme
- Zero dependencies to install — just deploy
