## Overview

Transactional sends let you deliver a push notification to exactly one subscriber. Instead of choosing a broad audience, you target a single person, which makes this mode suitable for messages that belong to that subscriber alone.

## How it works

The campaigns API accepts an audience of `{"subscriberId":"..."}` to send to exactly one subscriber. Provide the ID of the intended recipient, and the notification is addressed only to that subscriber.

## Typical uses

- Order updates for a specific customer
- Account alerts for a specific user

## Pacing

Because the target is exact, no pacing limits apply to transactional sends. This differs from broadcast campaigns, which have per-subscriber daily caps.

## Learn more

See the PushKit showcase page: https://meetblogging.tech/open-source/pushkit/
