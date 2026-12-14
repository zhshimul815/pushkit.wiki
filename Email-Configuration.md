Login codes, magic links, and staff invites are delivered by Resend. PushKit itself sends no marketing email.

## Option 1: Dashboard (recommended after first login)
Settings, then Email (Resend): paste the API key and Save. The key is stored AES-GCM encrypted in your D1 database (key derived from `SESSION_SECRET`), is never displayed back — only its last 4 characters — and a Send Test Email button verifies delivery. A From address can be set in the same form.

## Option 2: Environment secret
`wrangler secret put RESEND_API_KEY` — required before the first login, since the first login code is itself delivered by email. Verify the `EMAIL_FROM` domain in Resend first.

## Which key wins
A key saved in Settings takes priority over the environment secret. Removing the Settings key falls back to the secret.

## Volume
On the Resend free plan, 100 emails/day covers login codes, magic links, and invites for a normal install — those are the only emails PushKit sends.

Project overview: https://meetblogging.tech/open-source/pushkit/