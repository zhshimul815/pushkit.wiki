Adding PushKit to a Next.js site takes one script component and one static file.

## Add the SDK
Use `next/script` in your root layout:

```tsx
import Script from "next/script";

<Script src="https://YOUR-PUSHKIT-HOST/sdk.js" data-site-id="YOUR_SITE_ID" strategy="afterInteractive" />
```

Replace the host with your PushKit install URL and `YOUR_SITE_ID` with the site ID from your PushKit site settings.

## Serve the service worker
Download `sw.js` from PushKit and save it as `public/sw.js` in your Next.js project, so it is served from your site's root origin. Browsers require the push service worker to be same-origin with the page that subscribes.

## Optional: tag subscribers from your app
After a reader subscribes, you can attach tags from your own pages and target campaigns by them:

```html
<script>
  window.PushKit && window.PushKit.tag("plan", "reader");
</script>
```

## Check it worked
Visit the site, accept the opt-in, then send a test campaign from the PushKit composer. The campaign history shows Sent, Clicks, and CTR, with clicks reported by the service worker itself.

Project overview and showcase: https://meetblogging.tech/open-source/pushkit/