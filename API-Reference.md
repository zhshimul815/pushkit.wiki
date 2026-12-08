# API Reference

Full reference — every endpoint, auth model, request/response shapes, rate limits, and the webhook signature scheme — is in docs/API.md in the repository (https://github.com/zhshimul815/pushkit/blob/main/docs/API.md). This page summarises the endpoints.

## Public endpoints (used by sdk.js / sw.js)

| Endpoint | Auth | Purpose |
|---|---|---|
| GET /api/public/config?siteId= | Public | VAPID public key + opt-in prompt config |
| POST /api/public/subscribe | Origin must match site domain | Store subscription (siteId, subscription endpoint + keys, pageUrl, language, tags) |
| POST /api/public/tag | Origin must match site domain | window.PushKit.tag() updates (siteId, endpoint, tags) |
| POST /api/public/click | Public | Click telemetry (campaignId, subscriberId) from sw.js |
| POST /api/public/visit | Origin must match site domain | Daily visit ping (siteId, endpoint) from sdk.js (win-back + list cleaning) |
| GET /sw.js?siteId= | Public | Downloadable service worker for the site |

## Publish webhook

POST /api/webhooks/publish/:siteId — Authorization: Bearer <webhook secret> or X-PushKit-Signature: sha256=<HMAC-SHA256(secret, raw body)>. Ghost post.published payloads are detected automatically (post.current.title / excerpt / url / feature_image). Response: 201 { "ok": true, "campaignId": "...", "targets": 1234 }.

Generic JSON body example:

```bash
curl -X POST https://push.example.com/api/webhooks/publish/SITE_ID \
  -H "Authorization: Bearer <webhook secret>" \
  -H "Content-Type: application/json" \
  -d '{ "title": "New post", "body": "Summary", "url": "https://example.com/post", "image": "https://example.com/hero.jpg" }'
```

## Admin API (session cookie; role-checked)

Sites, campaigns (including fetch-metadata), subscribers (including ?export=csv, POST /api/subscribers/import, DELETE /api/subscribers/:id), templates, team, uploads to R2 (POST /api/upload, images ≤ 2 MB), media proxy (GET /api/media/...), settings (POST /api/settings/purge, GET /api/settings/export, GET|POST|DELETE /api/settings/email, POST /api/settings/email/test).

## Outbound event webhooks

Set an events URL per site and PushKit POSTs signed JSON events (subscriber.created, campaign.clicked, campaign.sent) — HMAC-SHA256 in the X-PushKit-Signature header — for Zapier, Make, or your own backend.

## Tagging from your pages

Tags come from your site, not a third-party tracker:

```html
<script>
  window.PushKit && window.PushKit.tag("plan", "reader");
</script>
```

## Delivery model

Campaign audiences are chunked into **40 subscriber IDs per Queue message**. The consumer encrypts per subscriber (ECDH → HKDF → AES-128-GCM, RFC 8291), signs a VAPID JWT (ES256, RFC 8292), and POSTs to the push service. Delivery results are stored as batched counters on the campaign row — one D1 write per 40 deliveries. Endpoints a push service reports as 404/410 Gone are deleted at send time; campaign status moves queued → sending → sent from the batched counters.

Project page: https://meetblogging.tech/open-source/pushkit/