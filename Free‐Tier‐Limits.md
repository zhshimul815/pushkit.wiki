# Free-Tier Limits

PushKit runs entirely in your own Cloudflare account. Total running cost on the Cloudflare Free Tier: **$0/month**. These numbers come from Cloudflare's published free limits and PushKit's batching design (40 subscribers per queue message, batched counters instead of per-delivery rows).

| Capacity | Free tier |
|---|---|
| Pushes per day | ≈130,000 (10,000 Queue operations/day, ~3 ops per delivered message of 40 subscribers) |
| Pushes per month | ≈4,000,000 |
| Subscribers stored | 1,000,000+ (500 MB D1 database, <500 bytes per subscriber row) |
| Sites | Unlimited (sites are D1 rows with their own VAPID key pair) |
| Images | Unlimited via public URLs or auto-fetched OpenGraph (zero cost) |
| Login email | 100/day on Resend free plan — only codes, magic links, and invites use email |
| Monthly cost | $0 |

## Why the batching matters

Delivery results are stored as **batched counters on the campaign row** — one D1 write per 40 deliveries instead of one row per delivery. That is what keeps a 130,000-push day inside the free 100,000-rows-written/day D1 budget. If you changed the batching or run far above the documented capacity, writes can be throttled.

## Other limits to know

- **Queue fan-out:** campaign audiences are chunked into 40 subscriber IDs per Queue message, one message per consumer invocation — under the free tier's 50-subrequest-per-invocation limit, with headroom for the D1 read and counter write each message needs.
- **Login email:** the Resend free tier allows 100 emails/day (3,000/month). Only login codes, magic links, and staff invites use email, so this is rarely the binding constraint.
- **Subscribers not seen in 180 days** are purged by the daily cron, and endpoints a push service reports as **404 / 410 Gone** are deleted during the send that discovers them — the subscriber table stays clean automatically.
- **Cron:** scheduled campaigns and RSS polling run every 5 minutes; the purge runs daily at 03:00 UTC.

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)
