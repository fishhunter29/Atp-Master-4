# Andaman Trip Planner

Constraint-checked Andaman itineraries with segment-level pricing.

React + Vite. No backend — all data is static JSON under `public/data/`.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build     # outputs to dist/
npm run preview   # serve the production build locally
```

## Deploy to Vercel

The repository root **must** contain `index.html`, `package.json` and `src/`
as siblings. If they sit inside a subfolder, either move them up or set
Vercel → Settings → General → Root Directory to that subfolder.

```bash
git init
git add -A
git commit -m "ATP planner"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main --force
```

Before committing, run `git status` and confirm `src/main.jsx` appears in the
list. If it does not, nothing downstream will work.

## Structure

```
index.html              entry, references ./src/main.jsx
src/
  main.jsx              React root
  App.jsx               wizard, itinerary builder, totals
  style.css             design tokens
  engine/
    constraints.js      12 hard rules. Pure functions, no React, no I/O.
    ledger.js           segment-level cost decomposition
  components/
    PriceLedger.jsx     feasibility panel + price ledger
    LocationModal.jsx   place detail
    MobileSummaryBar.jsx
public/data/
  locations.json        29 places, with zone / duration / tide / season
  activities.json       94 activities, with ageMin / season / operatedIn
  ferries.json          16 sailings across 6 routes
  rates.json            13 zone rates, transfers, management percentage
  rules.json            hard rules as data
  location_adventures.json
```

`src/engine/` has no dependency on React or the DOM. It can be called from an
API route or a messaging handler without modification.

## Editing data without a redeploy

Files under `public/data/` are served with a 5-minute cache. Ops can correct a
rate or add a rule by editing JSON; no code change is required.

## Before quoting a real customer

Every rate in `rates.json`, `ferries.json` and the hotel table in `App.jsx` is an
indicative reconstruction, not a negotiated rate. The tide model in
`engine/constraints.js` is a deterministic approximation, not a tide table.
See `DEMO-NOTES.md`.
