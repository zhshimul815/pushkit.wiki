# Architecture

PushKit runs as one Cloudflare Worker on the free tier, with a Next.js app (via OpenNext) for the landing page, deploy guide, login, dashboard, and API.

## Components
- **sdk.js and sw.js on your websites.** The SDK fetches the site's public config (VAPID public key and opt-in prompt settings), registers the service worker on your site's origin, and subscribes the reader through the browser PushManager.
- **D1 database** — subscribers, sites, campaigns, sessions, and settings. Each site is a database row with its own VAPID key pair, so sites are unlimited.
- **Queues consumer** — campaign audiences are chunked into 40 subscriber IDs per queue message, one message per consumer invocation, staying under the free tier's subrequest limit.
- **Cron triggers** — every 5 minutes for due scheduled campaigns and RSS polling; daily at 03:00 UTC to purge subscribers not seen in 180 days.
- **R2 storage** — icons, badges, and hero images for uploaded media.
- **Resend** — delivers login codes, magic links, and staff invites only.

## Delivery engine
Payload encryption per subscriber follows RFC 8291 (aes128gcm: ECDH, HKDF, AES-128-GCM) and VAPID authentication follows RFC 8292 (ES256 JWT), implemented on Web Crypto only so it fits the Workers CPU budget. An automated round-trip test encrypts a payload and decrypts it through an independent code path, and verifies the VAPID JWT signature.

Delivery results are stored as batched counters on the campaign row — one database write per 40 deliveries instead of one row per delivery. Endpoints a push service reports as 404 or 410 Gone are deleted during the send that discovers them.

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)