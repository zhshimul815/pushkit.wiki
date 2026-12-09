# Deployment

PushKit is a self-hosted web push platform that runs entirely in your own Cloudflare account. This page covers deploying it from scratch. The full, step-by-step guide is also on the **/deploy** page of a running install and in `docs/LAUNCH.md` in the repository.

## Prerequisites

- **Node.js 20+**
- A **Cloudflare account** (free tier is enough)
- A **Resend account** (free tier is enough) — used to email login codes

## 1. Clone and install

```bash
git clone https://github.com/zhshimul815/pushkit.git
cd pushkit
npm install
```

## 2. Log in to Cloudflare

```bash
npx wrangler login
```

## 3. Create the Cloudflare resources

```bash
npx wrangler d1 create pushkit-db
npm run db:migrate:remote
npx wrangler r2 bucket create pushkit-media
npx wrangler queues create pushkit-send
npx wrangler queues create pushkit-dlq
```

- `pushkit-db` — D1 database holding sites, subscribers, and campaigns.
- `pushkit-media` — R2 bucket for campaign images.
- `pushkit-send` — queue that delivers pushes in batches.
- `pushkit-dlq` — dead-letter queue for failed deliveries.

## 4. Configure variables

In `wrangler.toml`, under `[vars]`, set:

```toml
NEXT_PUBLIC_APP_URL = "https://push.yourdomain.com"
OWNER_EMAIL = "you@example.com"
EMAIL_FROM = "PushKit <noreply@yourdomain.com>"
VAPID_SUBJECT = "mailto:you@example.com"
```

Replace the example values with your own domain and email addresses.

## 5. Set secrets — before the first deploy

Set these secrets **before** you deploy for the first time. The first login code is emailed, so PushKit cannot log you in without them:

```bash
npx wrangler secret put RESEND_API_KEY
npx wrangler secret put SESSION_SECRET
```

- `RESEND_API_KEY` — your Resend API key.
- `SESSION_SECRET` — a long random secret for signing sessions.

Your `EMAIL_FROM` domain must also be verified in Resend, or login emails will not arrive.

## 6. Deploy

```bash
npm run deploy
```

## 7. First login

Open your install and go to `/login`. The first login creates the owner account — the email address must match `OWNER_EMAIL`. A login code is emailed to you; enter it to sign in.

## Cost and capacity

- **$0/month** on the Cloudflare Free Tier.
- About **130,000 pushes per day**, or about **4,000,000 pushes per month**.
- **1,000,000+ subscribers** fit in the 500 MB D1 database.
- Sending is batched, and delivery can take a few minutes at large volumes.

## See also

- [VAPID-Keys](VAPID-Keys) — per-site keys, rotation, and migration
- [Configuration](Configuration) — VAPID keys, email (Resend), and site settings
- [Troubleshooting](Troubleshooting) — first login code never arrives, and other common problems
- [FAQ](FAQ) — cost, migration, limits, and common questions

---

Project page: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)
