# Event Webhooks

Set an events URL per site and PushKit will POST signed JSON events to it. You can point it at Zapier, Make, or your own backend.

## Events

- `subscriber.created`
- `campaign.clicked`
- `campaign.sent`

Each event is signed with HMAC-SHA256, sent in the `X-PushKit-Signature` header.

## Verify before you trust an event

Before acting on an event, verify the `X-PushKit-Signature` header against the request body using your signing secret. Only trust and process the event if the signature matches; reject requests whose signature does not verify.

## Not the publish webhook

Event webhooks are outbound notifications from PushKit to your URL. They are separate from the inbound publish webhook, `POST /api/webhooks/publish/:siteId`, which triggers an auto-push on new posts.

Learn more on the meetBlogging showcase page: https://meetblogging.tech/open-source/pushkit/
