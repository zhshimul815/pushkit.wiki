# FAQ

## How much does PushKit cost to run?

$0/month on the Cloudflare Free Tier. PushKit runs entirely in your own Cloudflare account (Workers, D1, R2, Queues) plus Resend's free plan for login emails. There are no paid tiers and no feature gates — everything in the install is included.

## What are the free-tier limits?

About 130,000 pushes per day and 1,000,000+ stored subscribers inside Cloudflare's free limits (10,000 Queue operations/day, ~3 ops per delivered message of 40 subscribers; 500 MB D1 database, under 500 bytes per subscriber row). Exceeding a daily limit pauses that resource until the daily reset; no data is lost. Paid Cloudflare plans raise every limit without code changes.

## Can I migrate my audience from OneSignal or PushEngage?

Partly. Subscriptions are cryptographically bound to the VAPID key they were created with, so no tool can file-import an audience and keep sending to it. PushKit does the honest version: import the old export CSV (Subscribers → Import) to store the audience as records, set Migrating from in the site settings, and the SDK **silently re-subscribes returning visitors** under your keys — permission is already granted, so there is no prompt. The subscribers table shows each record flip from Awaiting re-subscribe to Active as your audience converts.

## Will Chrome revoke my subscribers' notification permission?

Since October 2025, Chrome can automatically revoke notification permission for high-volume sites whose subscribers rarely interact. PushKit is built to keep you on the right side of that rule: an engaged subscribers only composer audience (clicked in the last 90 days or subscribed in the last 30), per-subscriber pacing caps (default max 3 per day, with a minimum gap), and health warnings when 30-day CTR drops below 1% at volume.

## How many sites can one install serve?

Unlimited. Each site has its own VAPID key pair, opt-in prompt, subscriber list, feed, and webhook secret. One install serves your own sites only — there is no public sign-up.

## How do subscribers stay clean?

Any endpoint a push service reports as 404 / 410 Gone is deleted during the send that discovers it, and subscribers not seen in 180 days are purged by the daily cron. Endpoint values are masked in list APIs — full endpoints never render in the UI.

## Which browsers are supported?

Web Push works in Chrome, Firefox, Safari, Edge, and other browsers that implement the Push API. PushKit records each subscriber's push service (Chrome/FCM, Apple, Windows, Firefox) from the endpoint host.

## Is PushKit really open source?

Yes — MIT licensed. The repository is https://github.com/zhshimul815/pushkit and the project page is https://meetblogging.tech/open-source/pushkit/.

## Where do I report a problem?

Open an issue on the repository: https://github.com/zhshimul815/pushkit/issues. See also [[Installation]] and [[API Reference]].