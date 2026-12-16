# Comparison

PushKit is a free, open-source, self-hosted web push tool that runs on the Cloudflare Free Tier. This page compares it with a few well-known alternatives so you can judge the trade-offs for your own sites.

| | PushKit | OneSignal | PushEngage | LaraPush |
| --- | --- | --- | --- | --- |
| Price | $0 | Free up to 10k subscribers, then per-subscriber | From $19/mo | $499 one-time |
| Subscribers / domains | Unlimited subscribers and domains | Per-subscriber pricing beyond the free tier | SaaS plan | Unlimited |
| Hosting | Self-hosted on Cloudflare Free Tier | SaaS | SaaS | PHP server |
| Source | Open source, MIT | Closed source | Closed source | Closed source |
| Data | In your own D1 database | On OneSignal servers | SaaS | On your server |

## An honest note

PushKit is one install for your own sites only. There is no public sign-up: you deploy your own instance and use it for the sites you run. That keeps your subscriber data in your own D1 database, but it also means you are the operator of your instance.

Learn more on the meetBlogging showcase page: https://meetblogging.tech/open-source/pushkit/
