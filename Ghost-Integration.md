PushKit works with a Ghost site in two parts: the subscribe snippet on the site, and an optional webhook so new posts push automatically.

## Add the subscribe snippet
In Ghost Admin go to Settings → Code injection → Site Footer and paste the snippet from your PushKit site settings. Then upload `sw.js` (downloaded from PushKit) to your server root, so it is served from the same origin as your Ghost site. The service worker must be same-origin — that is a browser rule, not a PushKit choice.

## Push new posts automatically
Two options:
- RSS: give PushKit your Ghost feed URL and enable Auto-Push New Posts. The poller checks every 5 minutes and sends exactly one campaign per new post; your backlog is never blasted.
- Webhook: in Ghost go to Settings → Integrations → Add custom integration → Webhooks, choose the `post.published` event, and set the target to `https://YOUR-PUSHKIT-HOST/api/webhooks/publish/YOUR_SITE_ID` with header `Authorization: Bearer <redacted>`. PushKit accepts the Ghost payload natively.

## Notes
- Each site in PushKit has its own VAPID key pair, opt-in prompt, subscriber list, feed, and webhook secret, so one install can serve your Ghost site alongside other sites you own.
- Test with a draft post first and check Delivery Analytics before announcing.

Project overview and showcase: https://meetblogging.tech/open-source/pushkit/