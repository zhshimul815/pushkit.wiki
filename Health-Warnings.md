## Overview

Health warnings help you spot when a site's push notifications are not getting engagement. The overview and every site card show the 30-day click-through rate (CTR), so performance is visible at a glance.

## Low-CTR warning

When the CTR falls below 1% at volume, a warning explains the risk and the fix. This gives you a clear signal to act before low engagement becomes a bigger problem.

## Per-subscriber engagement

Per-subscriber engagement data is tracked for each subscriber, including:

- Received count
- Click count
- Last clicked

These figures are stored with batched writes, never as per-delivery rows.

## Pacing caps

Per-subscriber pacing caps default to a maximum of 3 per day, plus a minimum gap between sends. The caps are enforced inside the audience query.

## Learn more

See the PushKit showcase page: https://meetblogging.tech/open-source/pushkit/
