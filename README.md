# FinPro Website

Bilingual (EN/HE) website for FinPro — CFO as a Service & Financial Modeling.

## Quick Start (Local Development)

```bash
npm install
npm run dev
```

## Deploy to Netlify

### Option A: Via GitHub (Recommended)

1. **Create a GitHub account** at github.com (if you don't have one)
2. **Create a new repository** — click "New" on github.com
3. **Upload this entire folder** — drag & drop all files into the repo
4. **Go to netlify.com** — sign up with your GitHub account
5. **Click "Add new site" → "Import an existing project"**
6. **Select your GitHub repo** — Netlify will auto-detect the build settings
7. **Click "Deploy site"** — your site will be live in ~1 minute!

### Option B: Manual Deploy (Drag & Drop)

1. Run `npm install && npm run build` locally
2. Go to app.netlify.com
3. Drag the `dist` folder into the Netlify dashboard

### Connect Your Domain

1. In Netlify dashboard, go to **Domain settings**
2. Click **Add custom domain**
3. Enter your domain (e.g., finpro.co.il)
4. Update DNS records at your domain registrar as instructed

## Tech Stack

- React 18
- Vite 5
- Hosted on Netlify

## Structure

```
finpro-website/
├── public/
│   ├── favicon.svg
│   └── logos/          # Client logos
├── src/
│   ├── App.jsx         # Main website component
│   └── main.jsx        # Entry point
├── index.html          # HTML template (with SEO meta tags)
├── netlify.toml        # Netlify config
├── package.json
├── vite.config.js
└── README.md
```
