PushKit campaigns have delivery controls beyond send-now/schedule.

## Delivery lifetime (TTL)
Per campaign, from 1 hour to 4 weeks: how long the push service retries while a subscriber is offline.

## Keep on screen
Desktop notifications can stay until clicked or dismissed (`requireInteraction`).

## Local-time scheduling
Schedule once and every subscriber gets it at that time in their own timezone. The SDK records each subscriber's timezone at subscribe time, and a parent campaign fans out to one child per timezone via cron.

## Personalisation tokens
Tokens such as `{{tag:plan}}`, `{{country}}`, `{{browser}}`, `{{os}}`, `{{device}}`, `{{language}}` and `{{timezone}}` in the title, message or link are replaced per subscriber at send time.

## Send to one subscriber
The campaigns API accepts `audience: { "subscriberId": "..." }` for transactional sends such as order updates or account alerts — exact target, no pacing limits.

## Outbound event webhooks
Set an events URL per site and PushKit POSTs signed JSON events (`subscriber.created`, `campaign.clicked`, `campaign.sent`) with HMAC-SHA256 in the `X-PushKit-Signature` header, for Zapier, Make, or your own backend.

Project overview: https://meetblogging.tech/open-source/pushkit/