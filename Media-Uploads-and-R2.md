# Media Uploads and R2

Campaign icons and hero images in PushKit can come from three places:

1. **Public URLs** pasted directly into the composer.
2. **Open Graph metadata** auto-fetched from the campaign URL (Fetch URL Metadata fills title, description, and image).
3. **Uploads** to your own Cloudflare R2 bucket.

## Upload limits

- Images up to **2 MB** per upload (`POST /api/upload`).
- Uploaded media is served through the media proxy (`GET /api/media/...`).
- The R2 bucket (`pushkit-media`) is created during deployment; on the Cloudflare free tier R2 includes 10 GB of storage.

## Cost note

Public URLs and Open Graph images cost nothing and use no storage. R2 is only needed if you want to host campaign images yourself. Exceeding a free-tier daily limit pauses that resource until the daily reset; no data is lost.

## Related

- Project overview: https://meetblogging.tech/open-source/pushkit/
- See also the Notification Images and Icons and Free-Tier Limits wiki pages.