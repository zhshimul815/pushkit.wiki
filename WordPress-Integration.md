Two ways to add PushKit to a WordPress site.

## PushKit Web Push plugin
Use the plugin in `wordpress/pushkit-web-push/` in the repository. Enter your PushKit URL, Site ID, and webhook secret under Settings, then PushKit, in WordPress admin. The plugin injects the SDK snippet, serves the service worker at `/pushkit-sw.js`, and can auto-push every new post through the publish webhook.

## Manual alternative
Add the SDK snippet with a header/footer plugin, upload `sw.js` to the WordPress root (service workers must be same-origin with the site), and use RSS Auto-Push with your feed URL, typically `https://example.com/feed`.

## Before you start
Add the site first in the PushKit dashboard (Sites, then Add Site, with your domain) so you have a Site ID and webhook secret to enter. Each site gets its own VAPID key pair, opt-in prompt, subscriber list, feed, and webhook secret.

Project overview: https://meetblogging.tech/open-source/pushkit/