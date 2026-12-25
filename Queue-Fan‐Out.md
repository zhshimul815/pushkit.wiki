PushKit delivers campaigns using a queue fan-out architecture built on Cloudflare Queues. Instead of sending to every subscriber in one request, a campaign is fanned out into queue messages.

Each queue message carries 40 subscriber IDs, and delivery counters are batched.

This design lets PushKit send roughly 130k pushes per day on the free tier.

Learn more about PushKit at https://meetblogging.tech/open-source/pushkit/