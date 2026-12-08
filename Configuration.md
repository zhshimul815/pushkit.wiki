# Configuration

## VAPID keys

Each site gets its **own VAPID key pair**, generated automatically when the site is created in the dashboard and rotatable by the owner. VAPID (RFC 8292) is how push services authenticate your server — the public key goes to subscribers' browsers, the private key never leaves your Cloudflare account.

- Rotate a site's keys from the site settings in the dashboard. Staff accounts cannot view the VAPID private key (owner only).
- Set VAPID_SUBJECT in wrangler.toml to a mailto: address identifying you — push services use it to contact the application server operator.

## Email (Resend)

Login codes, magic links, and staff invites are delivered by **Resend**. Configure it either way:

1. **Dashboard (recommended after first login):** Settings → **Email (Resend)** → paste the API key → Save. The key is stored **AES-GCM encrypted** in your D1 database (key derived from SESSION_SECRET), is never displayed back (only its last 4 characters), and a **Send Test Email** button verifies delivery. A From address can be set in the same form.
2. **Environment secret:** wrangler secret put RESEND_API_KEY — required before the *first* login, since the first login code is itself delivered by email.

A key saved in Settings takes priority over the environment secret. Removing it falls back to the secret. Resend's free plan covers 100 login emails per day — only codes, magic links, and invites use email.

## Session secret

SESSION_SECRET (set with wrangler secret put SESSION_SECRET) salts the SHA-256 hashes of login codes, tokens, and session IDs, and encrypts the Settings-stored Resend key. Set it before the first deploy.

## Per-site settings

Each site in the dashboard has its own:

- **Opt-in prompt** — title, text, Allow / Not now labels, shown after a delay in seconds or at a scroll percentage (or after N page views).
- **Widget languages** — built-in texts in Bangla, Hindi, Spanish, and Portuguese, picked by the visitor's browser language; per-language overrides are editable as JSON.
- **Pacing caps** — max notifications per subscriber per day (default 3) and a minimum gap between sends, enforced inside the audience query.
- **A/B testing** — 50/50 split on the opt-in card with a Variant B title/body; opt-ins are attributed per variant.
- **Welcome notification** — an optional title/body/URL sent once to every brand-new subscriber.
- **Reader topics** — topics readers pick in the widget (for example Match reports); sending to a topic is the composer's tag filter.
- **Feed URL + webhook secret** — for RSS auto-push and the publish webhook.

## Team access

There is no registration page. The **owner** signs in with a 6-digit email code or a magic link and invites **staff** with single-use links that expire in 72 hours. Staff can compose, schedule, and send campaigns and use templates, subscribers, and analytics; only the owner can view secrets, rotate keys, manage the team, or delete sites.

## Learn more

- Project page: https://meetblogging.tech/open-source/pushkit/
- Next: [[Sending your first push]]