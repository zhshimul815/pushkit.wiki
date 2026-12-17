# Opt-in Funnel Analytics

PushKit measures how the subscribe widget performs, so you can tune the prompt instead of guessing.

## What is counted

The SDK reports two widget events to a public endpoint: card **shown** and card **dismissed**. Subscriptions are counted when a reader completes the browser permission prompt and the subscription is stored.

The dashboard Overview shows a 30-day funnel card:

- **Shown** — readers who saw the subscribe card
- **Subscribed** — readers who subscribed
- **Dismissed** — readers who closed the card
- **Opt-in rate** — subscribed divided by shown

## How counting works

Counters are batched daily — there are no per-event rows in the database, which keeps the install inside Cloudflare free-tier limits. The opt-in rate only counts days with recorded card shows, so subscriber history from before this feature existed cannot inflate the rate.

## Using the funnel

- A high shown count with a low opt-in rate usually means the card text or timing is wrong, not that readers dislike the site.
- Try changing one thing at a time: card title, trigger (delay, scroll depth, or page views), or bell position.
- Closing the card stops all future automatic openings for that reader; the floating bell stays available.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/pushkit/
- See also the Subscribe Widget and Delivery Analytics wiki pages.