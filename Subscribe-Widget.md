# Subscribe Widget

The SDK places a floating bell button on your site (bottom-left or bottom-right, per site — or hidden entirely if you prefer the timed card only). The opt-in card opens on click, or automatically after a delay, scroll depth, or number of page views you set — once per reader, and never again after they close it.

Clicking the card's button shows the browser's native permission prompt. PushKit draws no fake permission UI; only the card texts (title, body, Allow / Not now labels) are editable, per site.

## Languages
The SDK ships built-in widget texts in Bangla, Hindi, Spanish, and Portuguese and picks by the visitor's browser language. Per-language overrides are editable as JSON in the site settings.

## A/B testing
Enable the 50/50 split and set a Variant B title/body. New subscribers are attributed to a variant, and the overview shows opt-ins per variant.

## Welcome notification
An optional title, body, and URL sent once to every brand-new subscriber, the moment they subscribe.

## Reader topics
Define topics per site (for example Match reports, Transfer news). Readers pick theirs in the widget after subscribing and can change them from the bell anytime. Sending to a topic uses the composer's tag filter.

## Opt-in funnel
The Overview shows widget cards shown, subscribed, and dismissed for the last 30 days, with the opt-in rate — stored as batched daily counters, with no per-event rows.

Full project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)