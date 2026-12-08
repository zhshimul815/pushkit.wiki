# PushKit

**Free, open-source, self-hosted web push notification platform.** Send browser push notifications from your own Cloudflare account — unlimited subscribers, unlimited sites, no per-subscriber billing, full data ownership. Total running cost on the Cloudflare Free Tier: **$0/month**.

PushKit is the self-hosted alternative to OneSignal, PushEngage, VWO Engage, and LaraPush: the same composer, segmentation, auto-push, and analytics — running in your Cloudflare account, with every subscriber record in your own D1 database.

- **Project page:** https://meetblogging.tech/open-source/pushkit/
- **Repository:** https://github.com/zhshimul815/pushkit
- **Live demo:** https://pushkit.infy.workers.dev
- **License:** MIT

## What it does

- **Campaign composer** — build notifications with Open Graph auto-fill, UTM builder, up to two action buttons, and live previews in Android Chrome, Windows, and macOS styles. Send now, schedule, or save as a template.
- **Audience targeting** — all subscribers, or filter by country, device, browser, or custom tags set from your own pages.
- **Delivery analytics** — subscribers, CTR, top countries/devices/browsers, and per-campaign delivery breakdowns (delivered vs endpoint-gone vs other errors).
- **Auto-push** — RSS/Atom polling every 5 minutes and a publish webhook (Ghost post.published supported natively) so new posts notify subscribers automatically.
- **Engagement protection** — engaged-subscribers-only audiences, per-subscriber pacing caps, and health warnings, built around Chrome's permission-revocation rules for high-volume sites.
- **Multi-site, one install** — each site gets its own VAPID key pair, opt-in prompt, subscriber list, feed, and webhook secret.
- **Free-tier capacity** — about 130,000 pushes per day and 1,000,000+ stored subscribers inside Cloudflare's free limits.

## Wiki contents

- [[Installation]] — deploy your own instance on Cloudflare
- [[Configuration]] — VAPID keys, email (Resend), and site settings
- [[Sending your first push]] — add a site, install the snippet, send a campaign
- [[API Reference]] — public endpoints, publish webhook, admin API
- [[FAQ]] — cost, migration, limits, and common questions

## Standards

PushKit implements the Web Push standard: payload encryption per RFC 8291 (aes128gcm) and VAPID authentication per RFC 8292, using Web Crypto only. One install serves your own sites only — there is no public sign-up; one owner account, plus staff the owner invites.