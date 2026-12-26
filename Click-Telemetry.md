# Click Telemetry

PushKit measures clicks from the notification itself, not from landing-page visits.

## How a click is reported

When a subscriber clicks a notification, the service worker fires `notificationclick` and POSTs to `POST /api/public/click` with `keepalive`, sending the campaign ID and subscriber ID. Because the report comes from the service worker, the click-through rate reflects real notification clicks — a landing-page visit from some other route does not inflate it.

## Where the numbers appear

- The campaign history table shows **Status, Sent, Clicks, and CTR %** for every campaign.
- A campaign's statistics page shows target audience, delivered, clicks, CTR, a delivery breakdown (delivered vs endpoint-gone 404/410 vs other errors), and clicks by day.
- Per-subscriber engagement data (received count, click count, last clicked) is tracked with batched writes, never per-delivery rows.

Delivery results are stored as batched counters on the campaign row — one D1 write per 40 deliveries — which is what keeps a 130,000-push day inside the Cloudflare free tier's 100,000 rows-written/day budget.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/pushkit/
- See also the wiki pages on Delivery Analytics, Click Tracking and CTR, and Engagement Protection.