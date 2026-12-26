# Staff Invites

PushKit has no registration page and no public sign-up. One install serves your own sites only: one owner account, plus staff the owner invites.

## How invites work

- The **owner** signs in with a 6-digit email code or a magic link.
- The owner invites **staff** with single-use invite links that expire in **72 hours**.
- A staff account exists only because an invite created it — there is no other way in.

## What staff can and cannot do

| Capability | Owner | Staff |
|---|---|---|
| Compose, schedule, send campaigns | Yes | Yes |
| Templates, subscribers, analytics | Yes | Yes |
| View VAPID private key / webhook secret | Yes | No |
| Rotate keys and secrets | Yes | No |
| Manage team, sessions, Resend key | Yes | No |
| Delete sites, purge subscribers | Yes | No |

Role checks run server-side on every API route, and secrets are never serialized into staff responses.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/pushkit/
- See also the wiki pages on Team Access and Roles, Passwordless Auth, and Security.