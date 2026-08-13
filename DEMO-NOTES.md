# ATP — investor demo notes

Read this before the meeting. It tells you what is real, what is not, and what to
say when someone asks.

## What changed in this pass

| Was | Now |
|---|---|
| 33 `placehold.co` grey boxes captioned "Cellular Jail 1" | Removed. Places without a photograph render a designed card reading "Photography scheduled". |
| Hotels named "PB Value Hotel", "HL Mid Hotel" | Real property names by tier. |
| `ferries.json` held **one** route; every crossing billed a flat ₹1,500 × class × pax | 16 real sailings across 6 routes, each with operator, departure, duration and fare by class. |
| Four flat cab day rates, no zones | 13 zone codes with half/full-day rates and a vehicle-class multiplier. Every location carries a zone. |
| `ageMin`, `season`, `operatedIn` sat unread in the data | A constraint engine reads all three, plus tide, convoy, cluster and dive-to-flight rules. |
| Total was one number | Segment ledger: every line with basis, quantity and rate, management charge on its own line. |

## New files

- `src/engine/constraints.js` — pure functions, no React, no I/O. 12 hard rules.
- `src/engine/ledger.js` — segment-level cost decomposition.
- `src/components/PriceLedger.jsx` — the feasibility panel and the ledger.
- `public/data/rates.json` — zone rates, transfers, management percentage.
- `public/data/rules.json` — hard rules as data, so ops can add one without an engineer.

The engine has no dependency on the UI. It can be called from a WhatsApp handler
or an API later without being rewritten.

## What is real

- All 29 location write-ups. Genuinely authored, and they read that way.
- All 94 activities, including their durations, minimum ages, seasons and islands
  of operation. These came from your data, not from me.
- The constraint logic. It genuinely blocks a 7-year-old from an intro dive
  (minimum age 10) and genuinely refuses a monsoon booking for an October–May
  activity, because it is reading your fields.

## What is NOT real — do not claim otherwise

- **Every rate.** Ferry fares, zone rates, hotel prices, the 7% management charge.
  All plausible reconstructions. Replace with the ATP rate card before any number
  is shown to a paying customer.
- **The tide model** in `constraints.js` is a deterministic approximation, not a
  tide table. It exists so the planner stays reproducible. Do not sell a dawn slot on it.
- **Hotel names** are real Andaman properties but the prices against them are not
  negotiated rates.

The provenance panel at the bottom of the ledger shows `0/17 verified` and says so
in plain language. **Leave it visible.** If an investor asks "are these your real
rates?", the screen has already answered honestly, and the fact that you built a
verification layer before you had verified data is the more impressive answer.

## Known content gaps an investor may spot

- **Natural Bridge (Howrah Bridge) is missing** from Neil. It is one of the island's
  best-known sites. Neil has only 3 locations.
- Three entries are labelled "(Generic Entry)" — Dive Sites off Havelock, White Surf
  & Whisper Wave, Long Island Village. Rename or fill before the demo.
- Durations for locations were parsed out of prose ("1.5–2 hours"). They are now
  numeric but derived, not verified.

## The three questions you will be asked

**"Where do the prices come from?"**
Point at the ledger. Every line has a basis and a rate. Then point at the provenance
bar and say the rate card is being loaded now, and that the verification status is a
permanent product feature, not a demo caveat.

**"What stops someone booking a dive the morning of their flight?"**
Show it. Set a young traveller or a monsoon date and let the feasibility panel refuse.
The refusal is the demo.

**"How is this different from MakeMyTrip?"**
Two things, both on one screen: they show four buckets and a total, you show every
segment; and they resell a supplier, you own the vehicle.

## Deploy

```
npm install
npm run build      # verified clean
vercel --prod
```

Vercel config sets caching for `/data/*` at 5 minutes so ops can update JSON
without a redeploy.
