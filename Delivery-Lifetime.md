# Delivery Lifetime

Delivery lifetime (TTL) controls how long a push service keeps trying to deliver a notification while a subscriber is offline.

## Setting it

- TTL is set per campaign in the composer.
- The range is 1 hour to 4 weeks.
- If the subscriber's device comes back online inside that window, the notification is delivered; after it expires, the push service drops it.

## Choosing a value

- Breaking news: a short TTL (a few hours) so stale alerts never arrive late.
- Evergreen posts: a longer TTL is safe, because the content is still useful days later.

## Keep on screen

Desktop notifications can also be set to stay visible until clicked or dismissed (the `requireInteraction` behaviour). Use it sparingly — it is the most interruptive option PushKit offers.

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)