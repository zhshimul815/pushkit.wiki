# Subscriber Management

PushKit is a self-hosted web push platform you run on your own Cloudflare account. The project home and live overview are at [meetblogging.tech/open-source/pushkit](https://meetblogging.tech/open-source/pushkit/). This page explains how subscribers are collected, identified, segmented, and cleaned up.

## How a subscriber is created

A visitor becomes a subscriber after granting notification permission on a site where you installed the PushKit embed. Each website you add in the dashboard gets its own site key and VAPID key pair, and the embed script is loaded with that key:

```html
<script src="https://your-pushkit.workers.dev/sdk/pushkit.js" data-site-key="pk_..." async></script>
```

The SDK registers the service worker, asks for permission (immediately, after a delay, on scroll, or on exit intent, depending on the site's prompt settings), and stores the resulting push subscription in your D1 database. No third-party push vendor sits between you and the browser vendor's push service.

## What is stored per subscriber

For each subscription PushKit records the browser endpoint and keys needed to deliver a notification, plus metadata used for targeting and housekeeping:

- **Site** — which of your websites the subscription belongs to. Subscribers are always scoped to a site, so one PushKit install can serve several sites without mixing audiences.
- **External user ID** — an optional identifier you set from your own app (see below), so you can target a known logged-in user instead of an anonymous browser.
- **Tags** — labels you attach to subscribers for segmentation.
- **Device and browser information** — used for device targeting and for the audience breakdowns on the dashboard.
- **Status** — active subscriptions versus ones that have expired or been removed.

## Identifying logged-in users

If your site has accounts, call `identify` after login so notifications can be addressed to a person rather than a single browser:

```html
<script>
  PushKit.identify('user_123');
</script>
```

You can then send to that user through the API with the `external_user_ids` field instead of broadcasting to the whole site. See [[API Reference]] for the full request format.

## Tagging and segmentation

Tags let you split one site's audience into groups — for example by plan, interest, or signup cohort. Set them from the page:

```html
<script>
  PushKit.setTags(['premium', 'newsletter']);
</script>
```

When composing a campaign you can target by tag, by device type, or by specific external user IDs. See [[Campaigns]] for how targeting combines with scheduling and A/B testing.

## Prompt behaviour affects list quality

The site settings control when the permission prompt appears (immediate, delayed, on scroll, or on exit intent) and whether a soft prompt (a bell or custom prompt) is shown before the browser's native prompt. A soft prompt usually produces fewer but more intentional subscribers, because only visitors who opt in twice ever see the browser dialog. Prompt text, delay, and position are configured per site; see [[Website Integration]] and [[Configuration]].

## Unsubscribes and dead endpoints

Subscribers can opt out at any time through the browser's own notification settings, and push endpoints also expire on their own when a browser profile is cleared or a device is retired. PushKit handles this automatically:

1. When a push service reports that an endpoint is gone (HTTP 404 or 410), the subscription is marked expired and removed from future sends.
2. Delivery results feed the per-campaign counts, so a shrinking active list shows up in your stats rather than silently inflating them.
3. Because cleanup happens during sending, you do not need a separate list-hygiene job.

## Importing an existing audience

If you are moving from another provider, subscribers can be imported from a OneSignal export CSV in the dashboard. Note that browser push subscriptions are tied to the VAPID keys they were created with, so imported subscribers only remain reachable when the keys match — see [[Migrating from OneSignal]] for the details and the re-subscribe strategy most sites use.

## Related pages

- [[Website Integration]] — installing the embed and prompt options
- [[Campaigns]] — targeting, scheduling, and A/B tests
- [[API Reference]] — sending to tags and external user IDs programmatically
- [[Free-Tier Limits]] — how subscriber counts interact with Cloudflare's free tier
