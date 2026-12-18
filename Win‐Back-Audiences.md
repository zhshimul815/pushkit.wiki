# Win-Back Audiences

PushKit can target subscribers who have gone quiet, instead of sending every campaign to the whole list.

## How it works

- The SDK pings a visit once a day per browser.
- In the composer you can target subscribers not seen in 7, 14, or 30+ days.
- The same visit signal powers the 180-day cleanup: subscribers not seen in 180 days are purged by the daily cron.

## Why use it

A win-back send goes only to people who stopped visiting, so engaged readers are not spammed with "we miss you" messages. It also helps engagement protection: sending less to inactive subscribers keeps click rates healthier.

## Related

- Subscriber Management
- Engagement Protection
- Audience Targeting

Project overview: https://meetblogging.tech/open-source/pushkit/