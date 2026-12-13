# Audience Targeting

A campaign can go to **all subscribers** of a site, or to a filtered audience.

## Filters

- **Country** — recorded from the Cloudflare edge at subscribe time
- **Device** — mobile / desktop
- **Browser** — Chrome, Firefox, Safari, Edge, and others
- **Custom Tag** — key + value pairs set from your own pages

Tags come from your site, not a third-party tracker:

```html
<script>
  window.PushKit && window.PushKit.tag("plan", "reader");
</script>
```

The target count is calculated before the campaign is queued, and the campaign row records it next to the delivered count, so you can see exactly who a send was aimed at.

## Related

- Building the notification itself: [[Campaign Composer]]
- PushKit overview and showcase: https://meetblogging.tech/open-source/pushkit/