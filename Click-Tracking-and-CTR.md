# Click Tracking and CTR

PushKit measures clicks from the notification itself, not from landing-page visits. When a subscriber clicks a notification, the service worker handles the `notificationclick` event and sends `POST /api/public/click` with `keepalive`, so the click is recorded even as the destination page opens.

What you see in the dashboard:

- The overview shows Total Subscribers, New Today, Notifications Sent, and Average CTR, plus a subscriber growth and clicks chart switchable between 7 / 30 / 90 days.
- Every campaign in the history table shows Status, Sent, Clicks, and CTR %.
- A campaign's statistics page shows target audience, delivered, clicks, CTR, a delivery breakdown (delivered vs endpoint-gone 404/410 vs other errors), clicks by day, and the exact notification and audience used.
- The overview also breaks subscribers down by push service (Chrome/FCM, Apple, Windows, Firefox) from their endpoint hosts, and by top countries, devices, browsers, and OS.

Delivery results are stored as batched counters on the campaign row — one D1 write per 40 deliveries instead of one row per delivery. That is what keeps a 130,000-push day inside the free 100,000 rows-written/day budget.

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)