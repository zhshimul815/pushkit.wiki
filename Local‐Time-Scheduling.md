# Local-Time Scheduling

A campaign can be scheduled for a wall-clock time in each subscriber's own timezone — for example 9:00 AM local time for everyone, wherever they are.

## How timezone is captured

At subscribe time the SDK captures the reader's IANA timezone and UTC offset and stores them with the subscription. No location permission is involved; the timezone comes from the browser.

## How sending works

When a local-time campaign becomes due, the cron fans the parent campaign out into one child campaign per timezone. Each child is sent when the scheduled wall-clock time arrives in that timezone. Local-time parent campaigns are handled by their own cron pass, separate from ordinary scheduled campaigns.

## Good uses

- Morning digests that should land at the same local hour for all readers
- Event reminders tied to the reader's day, not the sender's
- Avoiding night-time notifications across a global audience

Subscribers without a captured timezone fall back to the campaign's normal schedule handling.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/pushkit/
- See also Campaign Delivery Options and Audience Targeting.