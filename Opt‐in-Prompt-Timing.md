# Opt-in Prompt Timing

Each site in a PushKit install has its own opt-in prompt: title, text, and Allow / Not now labels. The owner also controls **when** the prompt card appears.

## Timing options

- **Delay:** show the card after a set number of seconds on the page.
- **Scroll depth:** show the card after the reader scrolls a set percentage of the page.
- **Page views:** show the card after the reader has viewed a set number of pages (see the Page View Trigger page).
- **Bell only:** hide the automatic card and let readers open it from the floating bell widget.

The card opens once per reader and never again after they close it. Clicking its button shows the browser's native permission prompt — PushKit draws no fake permission UI, and only the card texts are editable.

## Choosing a setting

A short delay suits loyal audiences; scroll depth or page views suit readers who need to see value first. The Overview opt-in funnel (cards shown → subscribed → dismissed, last 30 days) shows which setting is working.

## Related

- Project overview: https://meetblogging.tech/open-source/pushkit/
- See also the Subscribe Widget and Opt-in Funnel Analytics wiki pages.