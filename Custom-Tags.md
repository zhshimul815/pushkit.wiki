# Custom Tags

Custom tags let your own pages label subscribers, so campaigns can target a slice of the audience instead of everyone. Tags are key + value pairs set from your site — no third-party tracker is involved.

## Setting a tag
```html
<script>
  window.PushKit && window.PushKit.tag("plan", "reader");
</script>
```
The SDK sends the update to `POST /api/public/tag`. The request `Origin` must match the site's registered domain, so other sites cannot write tags to your audience.

## Using tags
- In the campaign composer, choose the Custom Tag audience filter and enter the key and value (for example `plan` = `reader`).
- The target count is calculated before the campaign is queued, so you see the audience size first.
- Tags also feed personalisation tokens: `{{tag:plan}}` in a title, message, or link is replaced per subscriber at send time.
- Reader topics use the same mechanism: sending to a topic is the tag filter `topic:<name>` = `1`.

## Seeing tags
The subscribers table shows each endpoint's tags alongside site, country, browser, OS, device, subscribed page URL, and language. Endpoint values themselves are masked in list APIs and never render in full in the UI.

Project overview: https://meetblogging.tech/open-source/pushkit/