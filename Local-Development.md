# Local Development

This page is for contributors and self-hosters who want to run PushKit from source. PushKit is a single Cloudflare Worker (Hono + TypeScript) with a React dashboard, using D1 for storage, Queues for delivery fan-out, and Cron Triggers for scheduled work. The project home is [meetblogging.tech/open-source/pushkit](https://meetblogging.tech/open-source/pushkit/).

## Prerequisites

- Node.js 20 or newer
- A Cloudflare account (the free plan is enough)
- Wrangler, installed as a dev dependency of the project

## Clone and install

```bash
git clone https://github.com/zhshimul815/pushkit.git
cd pushkit
npm install
```

## Configure your environment

Copy the example variables file and fill in your own values:

```bash
cp .dev.vars.example .dev.vars
```

`.dev.vars` holds local secrets such as `JWT_SECRET` and `ADMIN_PASSWORD`. Never commit it — it is gitignored. For production these values are set as Worker secrets with `wrangler secret put`; see [[Configuration]] and [[Security]].

The `wrangler.jsonc` file declares the bindings the Worker expects: the D1 database, the delivery queue (producer and consumer), and the cron schedule that drives scheduled campaigns and RSS auto-push checks. When you create your own D1 database and queue, update the IDs in this file to match your account; [[Deployment]] walks through the production version of this.

## Database migrations

Schema changes live as numbered SQL files in the `migrations/` folder and are applied with Wrangler:

```bash
npx wrangler d1 migrations apply pushkit-db --local   # local dev database
npx wrangler d1 migrations apply pushkit-db --remote  # production database
```

Apply local migrations before first run so the dashboard has tables to read. When you add a schema change, add a new numbered migration rather than editing an applied one.

## Run it locally

```bash
npm run dev
```

This starts the Worker with Wrangler's local runtime, including a local D1 database and queue simulation. Sign in to the dashboard with the admin credentials from your `.dev.vars`, add a test site, and use the generated embed on a local test page to subscribe a real browser. Note that web push requires a secure context: `localhost` counts as one in Chrome and Firefox, so local subscription testing works without deploying.

## Build and checks

```bash
npm run build       # build the dashboard and Worker bundle
npm run typecheck   # TypeScript checks
npm run lint        # linting
```

Run typecheck and lint before opening a pull request. The dashboard is a React + Vite app whose build output is served as static assets by the same Worker, so a single deploy ships both.

## Project layout

- `src/` — Worker entry point, API routes, queue consumer, cron handler, and push delivery logic
- `dashboard/` — React admin UI (sites, campaigns, subscribers, stats)
- `sdk/` — the browser embed script and service worker served to subscriber sites
- `migrations/` — D1 schema migrations
- `wrangler.jsonc` — bindings, queue, and cron configuration

## Deploying your build

Once local changes look right:

```bash
npm run deploy
```

Apply remote migrations first if your change included schema updates. See [[Deployment]] for the full production checklist and [[Updating PushKit]] considerations such as backing up D1 before an upgrade — in short, export first, migrate second, deploy third.

## Related pages

- [[Installation]] — the one-click and manual install paths
- [[Configuration]] — environment variables and site settings
- [[API Reference]] — endpoints you will be calling while testing
- [[Troubleshooting]] — common local and production issues
