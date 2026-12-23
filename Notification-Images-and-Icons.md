# Notification Images and Icons

Every PushKit campaign can carry an icon and a hero image.

## Adding images

- Paste a public image URL directly into the campaign composer, or
- Paste the article URL and use Fetch URL Metadata — the icon and hero image are auto-filled from the page's Open Graph tags.

Images served from public URLs or Open Graph metadata cost nothing to store, so there is no image count limit. If you enable image uploads instead, they use Cloudflare R2 storage (10 GB on the free tier).

## Tips

- Use a square, recognisable icon — it is what readers see first in the notification tray.
- A wide hero image works best on Android Chrome and desktop; the composer's live preview shows Android, Windows and macOS styles before you send.

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)