# Session Revocation

PushKit authentication is passwordless: a 6-digit one-time code (10-minute expiry, max 5 attempts) or a magic link, delivered by email through Resend.

## How sessions are stored

- Sessions use a random **256-bit token** in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie.
- Expiration is **30-day sliding** — active use keeps the session alive.
- Codes, tokens, and session IDs are stored in the database as **SHA-256 hashes**. Raw values never touch the database, so a database leak does not hand out live sessions.

## Revoking a session

Sessions are **revocable per session in Settings**. Revoking one signs that browser out without affecting other signed-in devices. Managing sessions is an owner-only capability; staff cannot manage team, sessions, or the Resend key.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/pushkit/
- See also the wiki pages on Passwordless Auth, Staff Invites, and Security.