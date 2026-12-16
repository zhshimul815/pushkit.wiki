# Substack and Hosted Platforms

PushKit integration is one script snippet plus `sw.js` served from the site's own origin. The service worker must be same-origin, so both parts matter.

## The hosted-platform limit

Platforms that allow custom JavaScript accept the snippet, but `sw.js` must be served from the same origin. Hosted platforms like Substack may not allow that. On those platforms, subscriptions are limited by the platform, not by PushKit.

## Platforms with documented routes

- **WordPress** — see the WordPress Plugin page in this wiki.
- **Ghost** — see the Ghost Integration page in this wiki: code injection plus `sw.js` at the server root.
- **Next.js** — see the Next.js Integration page in this wiki: `public/sw.js`.

If your platform lets you add custom JavaScript and serve `sw.js` from your own origin, the standard snippet route applies.

Learn more on the meetBlogging showcase page: https://meetblogging.tech/open-source/pushkit/
