# Service Worker Setup

PushKit needs one file on your own domain: `sw.js`, downloaded from the site card in Dashboard → Sites. Service workers must be same-origin with the site they serve, so this file is the only part hosted outside your PushKit install.

## Steps
1. Add the site in Dashboard → Sites → Add Site with its domain (for example `blog.example.com`).
2. Download `sw.js` from the site card and place it at the root of your domain, so it loads at `https://blog.example.com/sw.js`.
3. Add the SDK snippet before `</body>`: `<script src="https://push.example.com/sdk.js" data-site-id="YOUR_SITE_ID" async></script>` (use your own PushKit URL and site ID).
4. If the worker cannot live at the root, set a custom path with `data-sw-path="/push/sw.js"` on the snippet.

## How it works
The SDK registers `/sw.js` on your site origin and calls `PushManager.subscribe()` with the site's VAPID public key. The worker shows the notification on the `push` event and reports clicks back to PushKit on `notificationclick`, which is how campaign CTR is measured.

## Platform notes
WordPress: the PushKit plugin serves the worker at `/pushkit-sw.js`. Next.js: serve the file as `public/sw.js`. Hosted platforms that do not let you serve a same-origin worker limit subscriptions by platform rules, not by PushKit.

Project overview: https://meetblogging.tech/open-source/pushkit/