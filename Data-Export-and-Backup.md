# Data Export and Backup

PushKit is self-hosted, so your subscriber data lives in your own Cloudflare D1 database — and you can take it out again. There is no per-subscriber billing and no vendor holding the list.

## What you can export
- **Subscribers CSV:** from the subscribers table, export the full list for a site. Search and site filters help you check the list first; endpoint values are masked in list APIs, and full endpoints never render in the UI.
- **Full JSON backup:** from Settings, the owner can export everything — sites, subscribers with keys, campaigns, and templates — as one JSON backup file.

## Why the keys matter
Subscriptions are cryptographically bound to the VAPID key pair they were created with. Keeping the exported keys with your backup is what makes the data portable; without the matching keys, no tool can keep sending to an imported audience. That is also why migrating in from OneSignal or PushEngage works by silently re-subscribing returning visitors under your keys rather than by file import alone.

## Routine worth keeping
Export the JSON backup before rotating VAPID keys or webhook secrets, and after large audience changes. Only the owner can rotate keys, manage the team, delete sites, or purge subscribers — staff roles cannot reach those actions, and role checks run server-side on every API route.

Project overview: https://meetblogging.tech/open-source/pushkit/