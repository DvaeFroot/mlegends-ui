# ML CheatSheet (mlegends-ui)

A Next.js frontend for browsing **Mobile Legends: Bang Bang** champions and items, and for auditing how the
game data changes over time. Data comes from [mlegends-api](https://github.com/DvaeFroot/mlegends-api), a NestJS
service that scrapes the community wiki every day.

![Champion detail](docs/screenshots/champion.png)

## Features

- **Champions:** grid of 135+ heroes with search and role filters. Detail pages show base stats, abilities with
  highlighted numbers and damage types, and a skins gallery.
- **Items:** grouped by tier, with type and tier filters. Detail pages show bonus stats, the passive, and the build recipe.
- **Scrape history:** every ingestion run with status, records created/updated, and duration. Each run drills
  down to the per-record list of changed fields.

| Item detail | Scrape run detail |
|---|---|
| ![Item detail](docs/screenshots/item.png) | ![Scrape run](docs/screenshots/history-detail.png) |

## Stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Docker

## How it's built

- **Server-side data fetching.** Pages are React Server Components that call the API through a small typed client
  ([`lib/api.ts`](lib/api.ts)). The API secret (`RAPIDAPI_PROXY_SECRET`) stays on the server and never reaches the browser.
- **Client components only where needed:** the search/filter grids and the skins gallery.
- **Rich ability text.** [`components/RichText.tsx`](components/RichText.tsx) parses raw wiki descriptions and highlights
  numbers, scaling, damage types, and Passive/Active sections. [`lib/statMeta.ts`](lib/statMeta.ts) maps stat names to icons and colors.
- **Deployment-ready.** `output: "standalone"` with a multi-stage Dockerfile. `NEXT_PUBLIC_API_URL` is passed as a build argument.

## Running locally

Start [mlegends-api](https://github.com/DvaeFroot/mlegends-api) on port 3003 first, then:

```bash
cat > .env.local <<'EOF'
NEXT_PUBLIC_API_URL=http://localhost:3003
RAPIDAPI_PROXY_SECRET=<same value as the API>
EOF
npm ci
npm run dev   # http://localhost:3004
```

### Docker

```bash
docker build --build-arg NEXT_PUBLIC_API_URL=https://mlegends-api.fly.dev -t mlegends-ui .
docker run -p 3000:3000 -e RAPIDAPI_PROXY_SECRET=... mlegends-ui
```
