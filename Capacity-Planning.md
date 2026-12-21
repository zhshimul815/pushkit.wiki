# Capacity Planning

PushKit runs on the Cloudflare Free Tier. These planning numbers come from Cloudflare's published free limits and PushKit's batching design (40 subscribers per queue message, batched counters instead of per-delivery rows):

- Pushes per day: about 130,000 (10,000 Queue operations/day, roughly 3 operations per delivered message of 40 subscribers)
- Pushes per month: about 4,000,000
- Subscribers stored: 1,000,000+ (500 MB D1 database, under 500 bytes per subscriber row)
- Sites: unlimited — sites are D1 rows, each with its own VAPID key pair
- Images: unlimited via public URLs or auto-fetched Open Graph images, at zero cost
- Login email: 100/day on the Resend free plan — only codes, magic links, and invites use email
- Monthly cost: $0

Exceeding a daily limit pauses that resource until the daily reset; no data is lost. Paid Cloudflare plans raise every limit without code changes.

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)