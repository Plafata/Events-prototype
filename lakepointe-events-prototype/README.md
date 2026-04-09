# Lakepointe Events Widget — Prototype

Interactive prototype demonstrating how the custom events widget pulls data from Rock RMS and renders it on a Webflow-hosted website.

## What This Is

This is a **front-end prototype** with simulated Rock RMS API data. It demonstrates:

- Event cards populated from Rock RMS `EventItemOccurrences` API
- Campus filtering (all 9 Lakepointe campuses)
- Category filtering (10 ministry categories)
- Date range quick-toggle (This Week / This Month / Next 3 Months / All)
- Client-side search with debounce
- Featured events hero section
- Responsive grid (3 → 2 → 1 columns)
- Loading skeleton states
- API call logging panel (expand at bottom of page)

## Architecture Preview

In production, the data flow will be:

```
Webflow Page → Custom JS Widget → Vercel Middleware → Rock RMS REST API
```

This prototype simulates the middleware response with mock data so stakeholders can evaluate the UX before any backend work begins.

## Deploy to Vercel

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import the GitHub repo
4. Deploy — no configuration needed

Or use the CLI:

```bash
npx vercel --prod
```

## Local Development

```bash
npx serve .
```

Open `http://localhost:3000` in your browser.

## Tech Stack

- Vanilla HTML/CSS/JavaScript (zero dependencies)
- CSS Grid for responsive layout
- CSS Custom Properties for brand theming
- Simulated REST API with realistic latency

## Next Steps

See the full technical specification document for the production build plan, Rock RMS API setup, middleware architecture, and phased implementation timeline.
