# Event Access Portal

Digital entry passes for a private event. Each guest receives a personal link (`/access/HT-001`). It opens an animated pass showing their name, category (e.g. VVIP) and table, with a scannable-style barcode. Ushers check the pass at the door, and guests can open the event menu from the same site.

Used for a live event with 130+ guests, deployed on Cloudflare.

## Features

- **Personal pass per guest**: the pass ID in the URL is matched against the guest list, case-insensitively. Unknown or missing IDs show a clear "invalid pass" screen.
- **Seating built in**: each pass shows the guest's table, so ushers don't need a printed list.
- **Deterministic barcode**: generated from the pass ID, so the same guest always gets the same bars.
- **3D tilt card** that follows the pointer, with animations that switch off for users who prefer reduced motion.
- **Event menu page** at `/menu`.
- **Spreadsheet to site**: `src/build-guests.mjs` converts the organiser's Excel guest list into `src/guests.js`. Phone numbers are deliberately left out, because everything in that file ships in the public JavaScript bundle.

## Stack

React 19 · React Router 7 · Tailwind CSS v4 · Framer Motion · Lucide icons · Vite · Oxlint · Cloudflare Workers (static assets, SPA fallback)

## Run it locally

```bash
npm install
npm run dev
```

Open `http://localhost:5173/access/HT-001`

## Update the guest list

```bash
npm i -D xlsx
node src/build-guests.mjs guests.xlsx src/guests.js
```

The spreadsheet needs these columns: `S/N`, `Name`, `Category`, `Table`.

## Deploy

```bash
npm run build
npx wrangler deploy
```

`wrangler.toml` serves `dist/` with single-page-app fallback, so deep links like `/access/HT-042` work.

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
