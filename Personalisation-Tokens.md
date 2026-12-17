# Personalisation Tokens

Campaign title, body and link can contain tokens that are replaced per subscriber at send time.

## Available tokens

- `{{tag:key}}` — a tag value stored on the subscriber
- `{{country}}`
- `{{browser}}`
- `{{os}}`
- `{{device}}`
- `{{language}}`
- `{{timezone}}`

## Example

Title: `New post for {{country}} readers`
Body: `Reading on {{device}}? This one is short.`

Each subscriber receives their own rendered version; the campaign itself is stored once.

## Notes

- Tokens are replaced at send time, so tag changes after scheduling are reflected in what is sent.
- Keep a sensible reading when a value is missing — write copy that still makes sense without the token's value.
- Personalisation is not a substitute for targeting: use audience tags and reader topics to decide who receives a campaign, and tokens to make the message fit them.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/pushkit/
- See also Campaign Composer and Audience Targeting.