# Push Service Breakdown

The PushKit Overview breaks subscribers down by **push service**, derived from each subscription's endpoint host:

- **Chrome / FCM** — Google's Firebase Cloud Messaging endpoints
- **Apple** — Safari / Apple push endpoints
- **Windows** — Windows Notification Service endpoints
- **Firefox** — Mozilla push endpoints

## Why it matters

- It shows which browser ecosystems your audience actually uses, next to the Top Countries, Devices, Browsers, and OS breakdowns.
- Delivery problems are often service-specific. If one service's endpoints start returning errors, the breakdown tells you how much of your audience is affected.
- Campaign statistics show a delivery breakdown (delivered vs endpoint-gone 404/410 vs other errors), so you can compare services after a send.

Endpoints a push service reports as 404 / 410 Gone are deleted automatically during the send that discovers them, so the breakdown reflects live subscribers.

## Related

- Project overview: https://meetblogging.tech/open-source/pushkit/
- See also the Delivery Analytics and Subscriber Cleanup wiki pages.