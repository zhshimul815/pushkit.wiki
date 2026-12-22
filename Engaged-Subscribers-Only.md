# Engaged Subscribers Only

The campaign composer has an audience option that targets only engaged subscribers: people who clicked a notification in the last 90 days, or who subscribed in the last 30 days.

Sending to this narrower audience raises the click-through rate of a campaign and lowers the risk of Chrome revoking notification permission, which it can do automatically for high-volume sites with low interaction since October 2025.

Engagement is measured from per-subscriber delivery and click counts (received count, click count, last clicked), tracked with batched writes rather than one row per delivery, so the data costs almost nothing on the Cloudflare Free Tier.

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)