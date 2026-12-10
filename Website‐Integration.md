# Website Integration

Integration per site is one script tag plus one file (`sw.js`). Add the site first in Dashboard → Sites → Add Site (domain, e.g. `blog.example.com`).

## Any HTML site

1. Download `sw.js` from the site card and place it at the root of your domain: `https://blog.example.com/sw.js`. Service workers must be same-origin with the site — this file is the only thing hosted outside PushKit.
2. Add the snippet before `</body>`:

```html
<script src="https://push.example.com/sdk.js" data-site-id="YOUR_SITE_ID" async></script>
```

Optional: custom service worker path — `data-sw-path="/push/sw.js"`.

## WordPress

Use the **PushKit Web Push plugin** in `wordpress/pushkit-web-push/` in the repository: enter your PushKit URL, Site ID, and webhook secret under *Settings → PushKit*. The plugin injects the snippet, serves the service worker at `/pushkit-sw.js`, and can auto-push every new post through the publish webhook. Manual alternative: add the snippet with a header/footer plugin, upload `sw.js` to the WordPress root, and use RSS Auto-Push with your feed URL (`https://example.com/feed`).

## Ghost

Settings → Code injection → Site Footer: paste the snippet. Upload `sw.js` to your server root — or skip RSS and use the webhook: Settings → Integrations → Add custom integration → Webhooks → `post.published` → target `https://push.example.com/api/webhooks/publish/YOUR_SITE_ID`, header `Authorization: Bearer whsec_...`.

## Substack / hosted platforms

Platforms that allow custom JavaScript accept the snippet, but `sw.js` must be served from the same origin, which hosted platforms may not allow — on those, subscriptions are limited by the platform, not by PushKit.

## Next.js

```jsx
import Script from "next/script";

<Script src="https://push.example.com/sdk.js" data-site-id="YOUR_SITE_ID" strategy="afterInteractive" />
```

Serve the downloaded file as `public/sw.js`.

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)
