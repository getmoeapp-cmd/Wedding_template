# Halcyon Point

Fictional luxury wedding venue — the demo/template property for venue pitches.
Everything is static, single-file HTML. No build step, no dependencies.

## Files

- `index.html` — the luxury homepage. Live at the root URL. Working date checker
  (open / taken / weekday branches), all-in estimate math, next-open-Saturdays list,
  capture points wired to toasts.
- `full-demo.html` — the v1 full build: empty/dressed room studio, guest-count and
  lighting switchers, price calculator, open-dates log with saved-dates drawer,
  tour booking, FAQ, operator inbox panel. Cannibalize sections from here as pages
  get built out.
- `vercel.json` — clean URLs only (`/full-demo` instead of `/full-demo.html`).

## Swapping in real photography

Open `index.html`, find the `IMG` block at the top of the `<script>` — six lines.
Paste licensed photo URLs (Unsplash / Pexels, free commercial license) and commit.
Empty values keep the designed placeholder frames, so the site demos fine without them.

Slots: hero (terrace golden hour) · waterline (candlelit ballroom) ·
conservatory (glasshouse dinner) · anchorage (long table, firelight) ·
t1–t4 (lawn set · terrace cocktails · sunset through glass · last dance).

## Deploy

Vercel → New Project → import this repo → framework preset **Other** → Deploy.
Zero config. Edits committed on GitHub redeploy automatically.

## Reskinning for a real venue

Copy the repo, then change: venue name/address in nav + footer, the three ROOMS
arrays (names, capacities, prices) in both files, the copy blocks, and the IMG URLs.
The availability engine, calculator, and capture logic carry over untouched.
