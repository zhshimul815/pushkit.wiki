# VAPID Keys

PushKit uses VAPID (Voluntary Application Server Identification for Web Push) to authenticate your server to browser push services. Every site in PushKit gets its own VAPID key pair, so each site's subscribers are independent.

## One key pair per site

- When you create a site in PushKit, a fresh VAPID key pair is generated for that site automatically.
- The **public key** is served to browsers through the public config endpoint:

```
GET /api/public/config?siteId={id}
```

- The SDK on your site fetches this public key and uses it when subscribing a visitor. Check that this endpoint returns the site's VAPID public key if subscriptions are not working.
- The **private key** stays on the server and is used to sign push requests. Never share it or commit it to a repository.

## Rotating keys

- The site owner can rotate a site's VAPID key pair.
- Rotating a key invalidates subscriptions created under the old key: subscribers must re-subscribe with the new key before they can receive pushes again.
- Rotate only when you need to — for example, if a private key may have been exposed — and expect a period in which returning visitors re-subscribe.

## Why subscriptions are bound to a key

A push subscription is cryptographically bound to the VAPID key it was created with. That is a property of the Web Push standard, not a PushKit limitation:

- No tool can import an audience from another service and keep sending to it under PushKit's key. Imported subscribers from OneSignal, PushEngage, or another provider cannot become Active in PushKit on their own.
- Imported subscribers only convert when those visitors return to your site and the PushKit SDK re-subscribes them under the new VAPID key.

## Migrating from another provider

1. Import your old subscriber list (CSV) into PushKit.
2. Set the **"Migrating from"** field on the site so PushKit knows where the audience came from.
3. Install the PushKit SDK on your site. When returning visitors load a page, the SDK silently re-subscribes them under PushKit's VAPID key.
4. Over time, the imported audience converts to Active subscribers as visitors return. Visitors who never return cannot be re-subscribed.

## Standards

- **VAPID authentication:** RFC 8292 — an ES256 JWT, signed with the VAPID private key, sent with each push request.
- **Payload encryption:** RFC 8291 — `aes128gcm` content encoding, so notification payloads are encrypted end-to-end between PushKit and the browser.

## Configuration

Set the VAPID subject in `wrangler.toml` under `[vars]`:

```toml
VAPID_SUBJECT = "mailto:you@example.com"
```

Use a real contact address you control, for example `mailto:you@example.com`. Push services use this subject to contact the application server operator if there is a problem.

## See also

- [Configuration](Configuration) — VAPID keys, email (Resend), and site settings
- [Sending your first push](Sending-your-first-push) — add a site, install the snippet, send a campaign
- [FAQ](FAQ) — cost, migration, limits, and common questions

---

Project page: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)
