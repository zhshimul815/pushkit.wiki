# Migrating from OneSignal

PushKit is a free, open-source, self-hosted alternative to OneSignal that runs on Cloudflare's free tier. The project home is [meetblogging.tech/open-source/pushkit](https://meetblogging.tech/open-source/pushkit/). This guide covers what carries over when you move, what does not, and the order to do things in.

## Why people migrate

Hosted push providers typically charge per subscriber, so costs grow with your audience even when you send rarely. PushKit runs in your own Cloudflare account (Workers, D1, Queues, and Cron Triggers), so there is no per-subscriber fee and your subscriber data stays in your own database. See [[Free-Tier Limits]] for what the free tier covers in practice.

## The one hard constraint: VAPID keys

A browser push subscription is created against a specific VAPID public key. If the new sender uses different keys, existing subscriptions cannot be delivered to — the browser vendor's push service rejects them. This is a property of the Web Push protocol, not of any particular provider, and it shapes the whole migration:

- If you can obtain the VAPID key pair your OneSignal app used, you can configure PushKit with the same keys and imported subscribers keep working.
- If you cannot, imported records are only useful as a reference list. Real reach is rebuilt by re-prompting visitors on your site with the PushKit embed, which creates fresh subscriptions against your new keys.

Plan for the second case unless you have confirmed you hold the original keys. See [[VAPID Keys]] for how PushKit generates and stores a key pair per site.

## Step 1: Deploy PushKit and add your site

1. Deploy PushKit to your Cloudflare account (see [[Installation]] and [[Deployment]]).
2. Sign in to the dashboard and add your website. PushKit generates a site key and VAPID pair for it.
3. Configure the prompt behaviour (timing, soft prompt, bell) to match or improve on your current setup; see [[Website Integration]].

## Step 2: Export and import subscribers

1. In OneSignal, export your web push subscribers to CSV.
2. In the PushKit dashboard, use the OneSignal import for the matching site and upload the CSV.
3. Check the imported count against the export. Imported subscribers whose endpoints were created under different VAPID keys will fail delivery and be cleaned up automatically as expired, as described in [[Subscriber Management]].

## Step 3: Swap the embed

Replace the OneSignal SDK snippet on your site with the PushKit embed:

```html
<script src="https://your-pushkit.workers.dev/sdk/pushkit.js" data-site-key="pk_..." async></script>
```

Remove the old provider's service worker file from your site root once the new embed is live, so browsers do not keep two push service workers registered. Returning visitors who previously subscribed will be re-prompted under the new keys; a soft prompt or bell widget makes this less intrusive than an immediate native prompt.

## Step 4: Rebuild segments and automations

Concepts map across as follows:

| OneSignal concept | PushKit equivalent |
| --- | --- |
| Segments | Tags, device targeting, and external user IDs |
| External user ID | `PushKit.identify('user_123')` |
| Tags | `PushKit.setTags([...])` |
| Campaigns / journeys | Campaigns with scheduling and A/B tests, plus [[Auto-Push]] RSS-to-push |
| REST API sends | `POST /api/v1/notifications` with a site API key |

Recreate your tag taxonomy in the embed code first, then rebuild any scheduled campaigns. See [[Campaigns]] and [[API Reference]].

## Step 5: Send a test and compare reach

Send a test notification to a small tag or to your own external user ID before the first full broadcast. Expect the reachable audience to start below your old list size and grow as visitors return and re-subscribe; that is normal for any provider change without the original VAPID keys. Track the recovery in the dashboard stats — see [[Delivery Analytics]].

## Checklist

- [ ] PushKit deployed and site added
- [ ] OneSignal CSV exported and imported
- [ ] Embed swapped and old service worker removed
- [ ] Tags and external user IDs wired up in site code
- [ ] Campaigns and auto-push feeds recreated
- [ ] Test send verified on desktop and mobile
