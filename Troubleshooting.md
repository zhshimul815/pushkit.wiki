# Troubleshooting

Common PushKit problems and how to fix them.

## First login code never arrives

The first login code is emailed via Resend, so email must work before the first deploy:

- Set the `RESEND_API_KEY` secret **before** the first deploy:

```bash
npx wrangler secret put RESEND_API_KEY
npx wrangler secret put SESSION_SECRET
```

- Verify the domain used in `EMAIL_FROM` in Resend. If the domain is not verified, Resend will not send the login code.
- Check the spam folder of the owner email address (`OWNER_EMAIL`).
- Confirm `EMAIL_FROM` and `OWNER_EMAIL` in `wrangler.toml` are correct, then redeploy.

## Fewer deliveries than the target count

This is usually expected, not a failure:

- Endpoints that return **404 or 410** are deleted at send time. Browsers return these codes when a subscription has expired or been removed, and PushKit cleans them up automatically — this is the self-cleaning behavior.
- A campaign's status moves **queued → sending → sent** as batched counters update. While a campaign is still sending, the delivered count is partial.
- Wait for the campaign to reach **sent**, then compare the delivered count with the target count. The difference is normally expired or removed subscriptions.

## Imported OneSignal / PushEngage subscribers never become Active

Subscriptions are cryptographically bound to the VAPID key they were created with, so an imported audience cannot be sent to under PushKit's key:

- Importing a CSV only creates records; it does not transfer the ability to push to those browsers.
- Imported subscribers convert only when those visitors return to your site and the PushKit SDK re-subscribes them under your site's VAPID key.
- Make sure the SDK is installed on your site and the **"Migrating from"** field is set on the site, then give returning visitors time to come back. Visitors who never return cannot be re-subscribed.

## The SDK will not subscribe

- Check that the public config endpoint serves the site's VAPID public key:

```
GET /api/public/config?siteId={id}
```

- Replace `{id}` with your site's ID. If the endpoint does not return a VAPID public key, the SDK cannot subscribe anyone.
- If you rotated the site's VAPID key, existing subscriptions created under the old key are no longer valid. Visitors must re-subscribe under the new key.
- Confirm the SDK snippet is installed on the site with the correct site ID, and that the browser has granted notification permission.

## Still stuck?

- Check the [Deployment](Deployment) page to confirm the resources and secrets were set up in the right order.
- Check the [VAPID-Keys](VAPID-Keys) page for how keys, rotation, and migration work.
- File an issue on the [PushKit repository](https://github.com/zhshimul815/pushkit/issues) with the steps to reproduce the problem. Never include secrets, API keys, or private VAPID keys in an issue.

---

Project page: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)
