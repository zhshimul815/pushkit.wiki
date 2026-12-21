# Cron Jobs and Purges

PushKit uses two Cloudflare Cron Triggers, declared in `wrangler.toml` and handled in `src/lib/cron.ts`:

## Every 5 minutes (`*/5`)

- Sends due scheduled campaigns, including the per-timezone child campaigns created by local-time scheduling.
- Polls RSS / Atom feeds for sites with Auto-Push enabled. Feeds are fetched with conditional GET (ETag / Last-Modified), so an unchanged feed costs a 304. The newest item's GUID is compared with the site's stored `last_pushed_guid`, and exactly one campaign is sent per new post. The first poll only records the cursor — your backlog is never blasted to subscribers.

## Daily at 03:00 UTC

- Purges subscribers not seen in 180 days. The SDK pings a visit once a day per browser, which is the signal this cleanup (and win-back audiences) relies on.

Separately, endpoints a push service reports as 404 / 410 Gone are deleted during the send that discovers them — that cleanup does not wait for cron.

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)