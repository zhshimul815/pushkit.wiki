# Keep on Screen

Desktop notifications normally disappear on their own after a short time. PushKit's **Keep on screen** campaign option changes that: the notification stays visible until the reader clicks it or dismisses it.

## How it works

The option sets the Web Notifications API `requireInteraction` flag on the notification the service worker shows. It is a per-campaign delivery option, chosen in the composer alongside settings such as delivery lifetime (TTL).

## When to use it

- Important announcements a reader should not miss if they step away from the desk.
- Time-sensitive posts where a missed notification means a missed visit.

Use it sparingly. A notification that refuses to go away is more intrusive than a normal one, and overuse can push readers to revoke notification permission entirely.

## Related

- Project overview: https://meetblogging.tech/open-source/pushkit/
- See also the Delivery Lifetime and Campaign Delivery Options wiki pages.