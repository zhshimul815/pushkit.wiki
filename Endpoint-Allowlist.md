# Endpoint Allowlist

When a browser subscribes, PushKit stores the push endpoint URL the browser gives it. Because the server later POSTs encrypted payloads to that URL, an unvalidated endpoint would be a server-side request forgery (SSRF) hole. PushKit closes it with an allowlist.

## Allowed push service hosts

Push endpoints are validated against an allowlist of real push services:

- `fcm.googleapis.com` (Chrome / FCM)
- `updates.push.services.mozilla.com` (Firefox)
- `web.push.apple.com` (Apple / Safari)
- `*.notify.windows.com` (Windows)

An endpoint on any other host is rejected, so the send path can only ever talk to genuine push services.

## Other public-endpoint hardening

- `Origin` must match the site's registered domain on subscribe and tag requests.
- Webhooks verify a Bearer secret or HMAC-SHA256 signature with timing-safe comparison.
- Per-IP rate limits apply on auth and subscribe.
- All responses carry CSP, `X-Frame-Options: DENY`, and `nosniff` headers.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/pushkit/
- See also the wiki pages on Security, Service Worker Setup, and Push Service Breakdown.