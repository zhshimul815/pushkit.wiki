# UTM Builder

The PushKit campaign composer includes a UTM builder. It appends source, medium, and campaign parameters to the destination URL automatically.

## Why it matters

- Push clicks then show up in your analytics as their own channel, separate from search or social.
- You do not need to hand-write query strings for every campaign.
- Clicks are also reported by the service worker itself, so PushKit CTR reflects real notification clicks, not landing-page visits. UTM tags give you the matching view inside your site analytics.

## In practice

Set the destination URL in the composer, fill the UTM fields, and send. Personalisation tokens can also be used in title, message, or link and are replaced per subscriber at send time.

## Related

- Campaign Composer
- Delivery Analytics
- Personalisation Tokens

Project overview: https://meetblogging.tech/open-source/pushkit/