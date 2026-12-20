# Scheduled Campaigns

A campaign does not have to go out the moment you write it. In the composer you have three choices: **Send Now** (queued and fanned out immediately), **Schedule** for a date and time, or **Save as Template** for reuse.

## How scheduling runs
Scheduled campaigns are picked up by PushKit's cron trigger, which runs every 5 minutes. The same cron polls RSS feeds for Auto-Push, so no extra infrastructure is needed — the schedule lives in your own Cloudflare account.

## Local-time scheduling
If your readers are spread across timezones, use local-time scheduling instead of a single send moment: schedule once and every subscriber receives the notification at that time in their own timezone. The SDK records each subscriber's timezone at subscribe time, and a parent campaign fans out to one child campaign per timezone via cron.

## Delivery lifetime
Each campaign also has a delivery lifetime (TTL) from 1 hour to 4 weeks — how long the push service keeps retrying while a subscriber is offline. Pair a short TTL with time-sensitive posts so stale notifications do not arrive days late. Desktop notifications can also be set to stay on screen until clicked or dismissed.

## Pacing still applies
Scheduling does not bypass engagement protection: per-subscriber daily caps (default 3) and the minimum gap between sends are enforced inside the audience query for every send.

Project overview: https://meetblogging.tech/open-source/pushkit/