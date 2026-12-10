# Auto-Push — RSS & Webhooks

PushKit can send a notification automatically whenever you publish, so readers hear about a new post without anyone opening the composer.

## RSS / Atom

Give a site its feed URL and enable *Auto-Push New Posts*. The cron poller (every 5 minutes) fetches the feed with conditional GET (ETag / Last-Modified — unchanged feeds cost a 304), compares the newest item's GUID with the site's stored `last_pushed_guid`, and sends exactly one campaign per new post. The first poll only records the cursor — your backlog is never blasted to subscribers.

## Publish webhook

Every site gets `POST /api/webhooks/publish/:siteId`, authenticated with the site's `whsec_...` secret as a Bearer token or an HMAC-SHA256 signature. It accepts a Ghost `post.published` payload natively, or a generic JSON body:

```bash
curl -X POST https://push.example.com/api/webhooks/publish/SITE_ID \
  -H "Authorization: Bearer whsec_..." \
  -H "Content-Type: application/json" \
  -d '{ "title": "New post", "body": "Summary", "url": "https://example.com/post", "image": "https://example.com/hero.jpg" }'
# → 201 { "ok": true, "campaignId": "...", "targets": 1234 }
```

WordPress users: the PushKit plugin in `wordpress/pushkit-web-push/` can auto-push every new post through this webhook. Ghost users: Settings → Integrations → Add custom integration → Webhooks → `post.published` → the webhook URL above.

## Choosing between them

RSS polling needs no platform configuration — just a feed URL. The webhook is instant (no 5-minute poll delay) and carries the exact title, excerpt, URL, and feature image from the publish event. Either way, one publish produces exactly one campaign.

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)
