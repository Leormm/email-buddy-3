# email buddy

An SDR's sending sidekick. Personalize cold outreach from an Apollo CSV, draft follow-ups from call recordings, and have everything sound like you wrote it.

## Stack

- **Vite + React 18** — fast dev server, minimal config
- **lucide-react** — icons
- **localStorage** — voice profile persistence (no backend needed for v0.1)

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:5173.

## Build for production

```bash
npm run build
npm run preview   # to test the production build locally
```

The static site builds to `dist/`.

## Deploy to Vercel

### One-time setup

1. Push this repo to GitHub (see steps below).
2. Go to https://vercel.com/new and import the GitHub repo.
3. Vercel detects Vite automatically. Defaults are correct:
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
   - **Install Command:** `npm install`
4. Click **Deploy**. Done.

Every push to `main` redeploys automatically. PRs get preview URLs.

## Push to GitHub

From this directory:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/email-buddy.git
git push -u origin main
```

## Architecture notes

This is a **client-only** prototype. All "Claude does X" steps in the UI are mocked with deterministic functions (`mockResearch`, `mockVoiceAnalysis`, `mockFollowUp` near the bottom of `src/SDRApp.jsx`). To make it real:

1. **Add an Anthropic API proxy.** Don't call the Anthropic API directly from the browser — your API key would be exposed. Add a serverless function (e.g. `api/generate.js`) that the frontend posts to. Vercel runs these for free under `/api`.
2. **Replace the mock functions** with `fetch("/api/generate", { method: "POST", body: ... })`.
3. **Add `ANTHROPIC_API_KEY`** as an environment variable in Vercel project settings.

The mock functions all return data in the same shape the real API responses would, so swapping them is a one-file change.

## File map

```
email-buddy/
├── index.html              Vite entry (loads main.jsx)
├── package.json
├── vite.config.js
├── public/
│   └── favicon.svg         Buddy logo as favicon
├── src/
│   ├── main.jsx            Mounts <SDRApp />
│   └── SDRApp.jsx          The whole app (single file by design)
└── .gitignore
```

## Voice profile storage

Voice samples and the analyzed profile persist in `localStorage` under keys `voice:samples` and `voice:profile`. They survive reloads but are scoped per-browser — clearing site data resets them.

When you wire up a real backend, swap these `localStorage` calls for an authenticated API.
