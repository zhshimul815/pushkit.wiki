# Publish Webhook

Every PushKit site gets a publish webhook for sending a push when new content goes live, without opening the dashboard:

`POST /api/webhooks/publish/:siteId`

Authentication: the site's `whsec_...` secret as a Bearer token, or an HMAC-SHA256 signature in the `X-PushKit-Signature` header (`sha256=<HMAC(secret, raw body)>`). Comparisons are timing-safe.

It accepts a Ghost `post.published` payload natively (title, excerpt, url, and feature_image are detected automatically), or a generic JSON body:

```bash
curl -X POST https://push.example.com/api/webhooks/publish/SITE_ID \
  -H "Authorization: Bearer whsec_..." \
  -H "Content-Type: application/json" \
  -d '{ "title": "New post", "body": "Summary", "url": "https://example.com/post", "image": "https://example.com/hero.jpg" }'
```

Response: `201 { "ok": true, "campaignId": "...", "targets": 1234 }`

This is the inbound publish webhook. For outbound events PushKit sends to your own backend (`subscriber.created`, `campaign.clicked`, `campaign.sent`), see the Event Webhooks page.

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)