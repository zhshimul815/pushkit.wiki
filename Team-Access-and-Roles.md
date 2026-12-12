# Team Access and Roles

PushKit has no public registration page and no public sign-up. One install serves your own sites only: one owner account, plus staff the owner invites.

## Signing in
The owner signs in with a 6-digit email code or a magic link, delivered by Resend. Staff are invited with single-use links that expire in 72 hours.

## Roles

| Capability | Owner | Staff |
|---|---|---|
| Compose, schedule, send campaigns | Yes | Yes |
| Templates, subscribers, analytics | Yes | Yes |
| View VAPID private key / webhook secret | Yes | No |
| Rotate keys and secrets | Yes | No |
| Manage team, sessions, Resend key | Yes | No |
| Delete sites, purge subscribers | Yes | No |

Role checks run server-side on every API route, and secrets are never included in staff responses. Sessions can be revoked per session in Settings.

## Email configuration
Login codes, magic links, and staff invites are delivered by Resend. After first login, the Resend API key can be managed in Dashboard, Settings, Email (Resend): it is stored AES-GCM encrypted in your D1 database, is never displayed back (only its last 4 characters), and a Send Test Email button verifies delivery. A key saved in Settings takes priority over the RESEND_API_KEY environment secret; removing it falls back to the secret.

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)