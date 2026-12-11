# Delivery Analytics

PushKit records what happens to every notification it sends, so you can see whether a campaign actually reached people instead of guessing. The project home is [meetblogging.tech/open-source/pushkit](https://meetblogging.tech/open-source/pushkit/). This page explains the numbers on the dashboard and how delivery is counted.

## What is tracked

For each campaign and each API send, PushKit stores per-notification delivery records in your D1 database and aggregates them into:

- **Sent** — notifications handed to the browser vendors' push services.
- **Delivered / failed** — outcomes reported back by the push service for each endpoint.
- **Clicks** — subscribers who tapped the notification and landed on its URL.
- **Click-through rate** — clicks divided by sends, shown per campaign.
- **Subscriber growth** — new and expired subscriptions over time, per site.
- **Device and browser breakdown** — the composition of your audience, useful when a notification renders differently on mobile and desktop.

## How a send flows through the system

Understanding the pipeline explains why counts settle over a few minutes rather than instantly:

1. A campaign (manual, scheduled, A/B test, or an [[Auto-Push]] RSS item) or an API call creates a send.
2. Recipients are resolved from the site's subscribers, filtered by any tag, device, or external-user targeting. See [[Subscriber Management]].
3. Deliveries are fanned out through Cloudflare Queues in batches, so a large audience does not block on a single Worker invocation. Sends are also capped by the free-tier-aware batching described in [[Free-Tier Limits]].
4. Each delivery is encrypted and signed with the site's VAPID keys and posted to the subscriber's push endpoint (for example FCM for Chrome, Mozilla's push service for Firefox, or Apple's for Safari).
5. The push service response is recorded: success counts as delivered, a 404/410 marks the subscription expired and removes it from future sends, and other errors count as failures.
6. When a subscriber clicks, the service worker reports the click back to PushKit before opening the target URL, which increments the campaign's click count.

## Reading campaign results

- **High sent, low delivered** usually means a stale audience: many endpoints have expired since they subscribed. PushKit prunes those automatically, so the next send to the same segment should deliver at a higher rate.
- **Delivered but low CTR** points at the message itself — title, body, image, or timing. Use A/B testing in [[Campaigns]] to compare variants on the same audience instead of changing everything at once.
- **Growth flattening** after a prompt change suggests the new prompt timing or soft-prompt copy is converting fewer visitors; compare subscriber growth before and after the change.

## A/B test results

When a campaign runs as an A/B test, each variant gets its own sent/delivered/click counts, so the winner is decided on measured CTR rather than opinion. Keep the audience split even and let the test run long enough to collect a meaningful number of clicks before picking a winner for the remainder.

## API sends are tracked too

Notifications sent through `POST /api/v1/notifications` appear in the same stats as dashboard campaigns, so transactional sends (order updates, alerts to a specific `external_user_id`) are visible alongside broadcasts. See [[API Reference]] for the request format.

## Data ownership

All delivery records live in your own Cloudflare D1 database. There is no third-party analytics vendor, and no subscriber or click data leaves your account except the encrypted payloads sent to the browser push services themselves. See [[Security]] for how payloads and keys are protected.

## Related pages

- [[Campaigns]] — scheduling, targeting, and A/B tests
- [[Subscriber Management]] — how the audience is built and pruned
- [[Troubleshooting]] — what to check when delivery looks wrong
