# Sending your first push

## 1. Add your site

Dashboard → Sites → Add Site, and enter the site's domain (for example blog.example.com). PushKit generates the site's VAPID key pair and a Site ID.

## 2. Install the service worker

Download sw.js from the site card and place it at the root of your domain: https://blog.example.com/sw.js. Service workers must be same-origin with the site — this file is the only thing hosted outside PushKit. (A custom path is supported with data-sw-path="/push/sw.js".)

## 3. Add the snippet

Add this before </body> on every page:

```html
<script src="https://push.example.com/sdk.js" data-site-id="YOUR_SITE_ID" async></script>
```

Replace push.example.com with your install's URL and YOUR_SITE_ID with the Site ID from the dashboard.

- **WordPress:** use the PushKit Web Push plugin in wordpress/pushkit-web-push/ — enter your PushKit URL, Site ID, and webhook secret under Settings → PushKit. It injects the snippet, serves the service worker at /pushkit-sw.js, and can auto-push every new post.
- **Ghost:** paste the snippet in Settings → Code injection → Site Footer, and upload sw.js to your server root — or use the publish webhook instead (see [[API Reference]]).
- **Next.js:** use next/script with strategy="afterInteractive" and serve the downloaded file as public/sw.js.
- **Substack / hosted platforms:** platforms that allow custom JavaScript accept the snippet, but sw.js must be served from the same origin, which hosted platforms may not allow.

## 4. Compose and send

Open the campaign composer:

1. Paste a URL and **Fetch URL Metadata** fills the title, description, and image from the page's Open Graph tags. Edit the title and message body, set the destination URL, and the **UTM builder** appends source, medium, and campaign parameters automatically.
2. Add up to **two action buttons** (for example Read and Later), each with its own URL.
3. Check the **live preview** — it renders the notification in Android Chrome, Windows Desktop, and macOS styles as you type.
4. Pick the audience: all subscribers, or filter by country, device, browser, or custom tag. The target count is calculated before the campaign is queued.
5. **Send Now** (queued and fanned out immediately), **Schedule** for a date and time, or **Save as Template**.

## 5. Check delivery

The overview dashboard shows Total Subscribers, New Today, Notifications Sent, and Average CTR. Every campaign in the history table shows Status, Sent, Clicks, and CTR %. Click a campaign title for its statistics page: target audience, delivered, clicks, CTR, a delivery breakdown (delivered vs endpoint-gone 404/410 vs other errors), and clicks by day.

## Going further

- **Auto-push:** give a site its feed URL and enable Auto-Push New Posts — the cron poller checks every 5 minutes and sends exactly one campaign per new post. Or use the publish webhook for instant pushes on publish.
- **Engagement protection:** the composer offers an engaged subscribers only audience (clicked in the last 90 days or subscribed in the last 30) — use it for high-volume sends.
- **Personalisation:** {{tag:plan}}, {{country}}, {{browser}}, {{os}}, {{device}}, {{language}}, and {{timezone}} in title, message, or link are replaced per subscriber at send time.

Project page: https://meetblogging.tech/open-source/pushkit/