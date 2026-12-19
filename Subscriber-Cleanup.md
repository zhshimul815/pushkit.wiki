## Overview

PushKit keeps subscriber lists tidy automatically, so dead or stale subscriptions do not linger. Cleanup happens in two ways: immediately when a push service reports an endpoint as gone, and on a schedule for subscribers who have not been seen for a long time.

## Dead endpoints

Endpoints reported as 404 or 410 Gone by the push service are deleted during the send that discovers it. There is no separate waiting period - the subscription is removed as soon as the failure is confirmed.

## Inactive subscribers

Subscribers not seen in 180 days are purged by a daily cron job. This keeps lists focused on people who are still reachable.

## Privacy and manual controls

- Endpoint values are masked in list APIs, and full endpoints never render in the UI.
- Individual subscribers can be deleted from the table.

## Exporting your data

The owner can export everything - sites, subscribers with keys, campaigns, and templates - as one JSON backup from Settings.

## Learn more

See the PushKit showcase page: https://meetblogging.tech/open-source/pushkit/
