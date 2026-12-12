# Engagement Protection

Since October 2025, Chrome can automatically revoke notification permission for high-volume sites whose subscribers rarely interact. PushKit is built to keep you on the right side of that rule.

## Engaged subscribers only
A composer audience option that targets subscribers who clicked in the last 90 days, or subscribed in the last 30 days.

## Per-subscriber pacing
Per-site caps: a maximum number of notifications per subscriber per day (default 3) and a minimum gap between sends. The caps are enforced inside the audience query, so no send can exceed them.

## Health warnings
The overview and every site card show 30-day click-through rate. Below 1% at volume, a warning explains the permission-revocation risk and the fix.

## Per-subscriber engagement data
Deliveries and clicks are tracked per subscriber (received count, click count, last clicked) with batched writes — never one row per delivery — which is also what keeps a large send inside the Cloudflare free-tier database write budget.

## Win-back audiences
The SDK pings a visit once a day per browser, so the composer can target subscribers not seen in 7, 14, or 30+ days. The same signal powers the automatic cleanup of subscribers not seen in 180 days.

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)