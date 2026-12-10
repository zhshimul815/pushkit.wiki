# Campaigns

## Composer

Build a notification the way you publish a post. Paste a URL and **Fetch URL Metadata** fills the title, description, and image from the page's Open Graph tags. Edit the title and message body, set the destination URL, and the **UTM builder** appends source, medium, and campaign parameters automatically. The icon and hero image can be pasted directly as public URLs or auto-filled from page Open Graph metadata. Add up to **two action buttons** (for example *Read* and *Later*), each with its own URL.

A **live preview** renders the notification in Android Chrome, Windows Desktop, and macOS styles as you type. When the campaign is ready: **Send Now** (queued and fanned out immediately), **Schedule** for a date and time, or **Save as Template**.

## Audience targeting

Send to **all subscribers** of a site, or filter by:

- **Country** — recorded from the Cloudflare edge (`request.cf.country`) at subscribe time
- **Device** — mobile / desktop
- **Browser** — Chrome, Firefox, Safari, Edge, …
- **Custom Tag** — key + value pairs set from your own pages (`window.PushKit.tag("plan", "reader")`)
- **Engaged subscribers only** — subscribers who clicked in the last 90 days (or subscribed in the last 30)
- **Win-back audiences** — subscribers not seen in 7 / 14 / 30+ days (the SDK pings a visit once a day per browser)

The target count is calculated before the campaign is queued, and the campaign row records it next to the delivered count.

## Delivery options

- **Delivery lifetime (TTL):** per campaign — 1 hour to 4 weeks — how long the push service retries while a subscriber is offline.
- **Keep on screen:** desktop notifications can stay until clicked or dismissed (`requireInteraction`).
- **Local-time scheduling:** schedule once and every subscriber gets it at that time *in their own timezone* (the SDK records each subscriber's timezone at subscribe; a parent campaign fans out to one child per timezone via cron).
- **Personalisation tokens:** `{{tag:plan}}`, `{{country}}`, `{{browser}}`, `{{os}}`, `{{device}}`, `{{language}}`, `{{timezone}}` in title, message or link are replaced per subscriber at send time.
- **Send to one subscriber:** the campaigns API accepts `audience: { "subscriberId": "…" }` for transactional sends (order updates, account alerts) — exact target, no pacing limits.
- **Outbound event webhooks:** set an events URL per site and PushKit POSTs signed JSON events (`subscriber.created`, `campaign.clicked`, `campaign.sent`) — HMAC-SHA256 in the `X-PushKit-Signature` header — for Zapier, Make, or your own backend.

## Analytics

The overview dashboard shows **Total Subscribers**, **New Today**, **Notifications Sent**, and **Average CTR**, plus subscriber growth and clicks charts switchable between **7 / 30 / 90 days**, and ranked breakdowns for **Top Countries, Devices, Browsers, and OS**.

Every campaign in the history table shows **Status, Sent, Clicks, and CTR %**. Clicks are reported by the service worker itself (`notificationclick` → `POST /api/public/click` with `keepalive`), so CTR reflects real notification clicks, not landing-page visits. Click a campaign title for its **statistics page**: target audience, delivered, clicks, CTR, a **delivery breakdown** (delivered vs endpoint-gone 404/410 vs other errors), **clicks by day**, and the exact notification and audience used.

## Templates

Recurring sends — *New post*, *Weekly roundup*, *Product update* — are saved as templates with title, body, URL, icon, hero image, and action buttons. One click in the composer loads a template, ready to edit and send.

## Engagement protection

Since October 2025, Chrome can **automatically revoke notification permission** for high-volume sites whose subscribers rarely interact. PushKit is built to keep you on the right side of that rule: engaged-subscribers-only targeting, per-subscriber pacing (per-site caps: max notifications per subscriber per day, default 3, and a minimum gap between sends, enforced inside the audience query), health warnings (the overview and every site card show 30-day CTR; below 1% at volume, a warning explains the risk and the fix), and per-subscriber engagement data (deliveries and clicks tracked per subscriber with batched writes, never per-delivery rows).

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)
