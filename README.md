![Side Hustle Hub](banner.svg)

# Side Hustle Hub

**An Arabic RTL, offline-first PWA that filters 30 Egypt/GCC side-hustle ideas by the only things that matter when you have no budget and almost no time: start cost, minutes per day, and speed to first income.**

![Side Hustle Hub demo preview](docs/screenshot.svg)

*Demo preview with synthetic filter settings; the numbers shown are from a real run of the scoring logic (labels translated — the app UI itself is Arabic). Live demo: https://side-hustle-hub-six.vercel.app*

## What it does

- Presents 30 scored side-hustle ideas for Egypt/GCC, 26 of them with genuinely zero start cost.
- Filters by minutes available per day (30 / 60 / 120), skill, maximum days to first income, zero-cost-only, category, and free-text search.
- Ranks every match with a transparent score out of 100 and shows the four reasons behind it — no black box.
- Generates a copy-ready 7-day starter plan for any idea, including its honest risk warning.
- Works fully offline after first load (installable PWA), with a share button and a copy-ready "custom plan" request.

## The problem

People with a baby, a phone, and no budget do not need another list of 100 generic "make money online" ideas. Most lists ignore start cost, assume a laptop and hours of free time, and promise income with no timeline. The real question is narrower: *what can I actually start this week, in 30–60 minutes a day, for zero money, and how soon could the first payment realistically arrive?*

## How it works

1. **Curated data** (`data.js`) — each of the 30 ideas carries category, market (Egypt/GCC), minutes/day, required skill, start cost in EGP, a realistic first-income window in days, three concrete first steps, sales channels, and a risk note.
2. **Filtering** (`logic.js`, pure and testable in Node and the browser) — hard filters for time, skill, speed, cost, category, and search text.
3. **Transparent scoring** — speed to first income (35) + zero cost (20) + time fit (20) + skill fit (25) = 100, with a written reason for each component.
4. **7-day plan** — the idea's three first steps become days 1–3; days 4–7 cover follow-up, first delivery, asking for a review, and an honest numbers review. The plan text is copy-ready for sharing.
5. **Offline PWA shell** (`index.html`, `app.js`, `styles.css`, `sw.js`, `manifest.webmanifest`) — vanilla JS, Arabic RTL, zero external requests/CDN, so it runs on a phone with no connection.

## Quick start

No install, no build step, no dependencies.

```bash
# run the tests (Node only)
node tests/test.js

# serve it locally
python3 -m http.server 8766
# then open http://127.0.0.1:8766/index.html
```

Or just open `index.html` in a browser, or use the live demo: https://side-hustle-hub-six.vercel.app

## Example output

Real run of the filter logic (60 min/day, zero cost, first income within 30 days → **22 of 30 ideas match**; top of the ranking):

```text
1  85/100  clinic-social      60 min/day · first income 7–14 days
2  85/100  whatsapp-bookings  60 min/day · first income 7–14 days
3  85/100  canva-posts        30 min/day · first income 7–14 days
4  85/100  reels-edit         60 min/day · first income 7–21 days
5  85/100  product-photo      60 min/day · first income 7–14 days
```

Each score breaks down into its four reasons, e.g. for `whatsapp-bookings`: speed 30/35 + zero cost 20/20 + time fit 20/20 + skill (unspecified, neutral) 15/25. The generated 7-day plan for that idea starts with preparing booking reply scripts (day 1), offering a trial week to five clinics/salons (day 2), and setting up a follow-up sheet (day 3) — and ends with the warning that client data must never be kept or shared after the work ends. Income windows are labelled estimates, never promises.

## Features

- 30 complete ideas across 8 categories (business services, writing, design, tech, commerce, digital products, teaching, content); every idea has 3 first steps and a risk note — enforced by tests.
- Filters that respect real constraints: time, skill, cost, speed.
- Explainable /100 scoring with per-component reasons.
- Copy-ready 7-day plan per idea.
- Arabic RTL UI, installable PWA, fully offline, zero external requests.
- Share button + copy-ready custom-plan request (the free tool is the lead magnet; a personalised plan is the paid offer).

## Tech stack

Vanilla JavaScript (no framework, no bundler), HTML/CSS with RTL layout, PWA service worker + web manifest, Node for tests, Vercel free tier for the live demo.

## Tests

Verified by actually running them:

```bash
node tests/test.js
# النتيجة: 21 ناجح، 0 فاشل   (21 passed, 0 failed)
```

**21/21 passing** — data completeness for all 30 ideas, unique IDs, filter correctness (time/cost/skill/search, including the empty-result case), ranking order, score bounds with 4 reasons, 7-day plan completeness for every idea, RTL markup, zero external URLs (offline guarantee), OG/share markup, and PWA manifest validity. Local serving also verified (`python3 -m http.server` → HTTP 200).

## Original vs ready-made

The idea dataset, scoring model, filter/plan logic, and UI are original work in vanilla JS — no libraries at all. Ready-made alternatives exist (generic idea-list blogs, Notion template galleries, marketplace gig catalogues), but none of them filter by *zero budget + minutes per day + days to first income* for the Egypt/GCC phone-only reality, and none work offline in Arabic. A framework or a CMS would add hosting cost and weight for what is deliberately a single static, zero-cost tool; the lightweight version is the point.

## Where it sits in the portfolio

This is an audience product, not part of the B2B leads pipeline (GCC prospect qualification → ReachPilot list cleaning → LeadPro pipeline → JARVIS/ZA clinic follow-up). It sits at the top of a different funnel: free public tool → share → paid personalised plan. Several ideas inside it (clinic social media, WhatsApp bookings) are the same services the ZA Media / JARVIS kits deliver, so it doubles as market education for those offers.

## Status (honest)

Working product, publicly deployed on Vercel's free tier and verified live. Pre-revenue: not yet promoted at scale, no sales claimed. Idea income windows are estimates based on daily execution, not guarantees.

## Privacy note

This repository contains no client data, no prospect lists, no credentials and no personal contact details. Demo/sample data is synthetic. The app stores nothing server-side; it runs entirely in the visitor's browser.

---
Part of the portfolio of **Enjy Alkady** — AI operations & automation for small businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design
