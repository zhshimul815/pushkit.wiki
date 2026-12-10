# Security

## No public sign-up

One install serves your own sites only. The owner is bootstrapped from `OWNER_EMAIL`; staff exist only via owner invites. There is no registration page.

## Passwordless auth

The owner signs in with a 6-digit email code or a magic link. Codes, tokens, and session IDs are stored as **SHA-256 hashes** — raw values never touch the database. OTP: 10-minute expiry, max 5 attempts. Sessions: random 256-bit token in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie; 30-day sliding expiration; revocable per session in Settings.

Staff are invited with single-use links that expire in 72 hours. Role checks run server-side on every API route; secrets are never serialized into staff responses.

| Capability | Owner | Staff |
|---|---|---|
| Compose, schedule, send campaigns | ✓ | ✓ |
| Templates, subscribers, analytics | ✓ | ✓ |
| View VAPID private key / webhook secret | ✓ | — |
| Rotate keys and secrets | ✓ | — |
| Manage team, sessions, Resend key | ✓ | — |
| Delete sites, purge subscribers | ✓ | — |

## Public endpoint hardening

- `Origin` must match the site's registered domain on subscribe/tag.
- Push endpoints are validated against an allowlist (`fcm.googleapis.com`, `updates.push.services.mozilla.com`, `web.push.apple.com`, `*.notify.windows.com`) to block SSRF.
- Webhooks verify Bearer token or HMAC-SHA256 with timing-safe compare.
- Per-IP rate limits on auth and subscribe.
- CSP, `X-Frame-Options: DENY`, and `nosniff` headers on all responses.

## Secrets at rest

Login codes, magic links, and staff invites are delivered by **Resend**. The Resend key saved in Dashboard → Settings → Email (Resend) is stored **AES-GCM encrypted** in the D1 database (key derived from `SESSION_SECRET`), is never displayed back (only its last 4 characters), and a **Send Test Email** button verifies delivery. A key saved in Settings takes priority over the environment secret (`RESEND_API_KEY`); removing it falls back to the secret.

## Delivery engine

Payload encryption per subscriber follows **RFC 8291** (`aes128gcm`: ECDH → HKDF → AES-128-GCM) and VAPID authentication follows **RFC 8292** (ES256 JWT), implemented on **Web Crypto only** — no Node-only libraries in the send path, so it fits the Workers 10 ms CPU budget. An automated round-trip test (`npm run test:webpush`) encrypts a payload and decrypts it through an independent code path, and verifies the VAPID JWT signature. Campaign audiences are chunked into **40 subscriber IDs per Queue message**; 404/410 endpoints are deleted at send time.

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)
