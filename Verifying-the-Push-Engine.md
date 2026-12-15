PushKit implements the Web Push standards itself rather than depending on a hosted push service, so the repository ships a self-test for the two cryptographic pieces that must be exactly right.

## Run the test
```bash
npm run test:webpush
```

Expected output:
```
✓ RFC 8291 aes128gcm encrypt → decrypt round trip
✓ RFC 8292 VAPID ES256 JWT sign → verify
```

## What each check proves
- RFC 8291 (aes128gcm): a payload encrypted for a subscriber's keys decrypts back to the original — this is the message encryption browsers expect before they will display a notification.
- RFC 8292 (VAPID): the ES256 JWT PushKit signs with a site's VAPID private key verifies against the public key — this is how push services (Chrome/FCM, Apple, Windows, Firefox) know the sender is authorised for that subscription.

Run it after cloning, and again after any change that touches delivery, keys, or encryption. If either check fails, do not deploy — real subscribers would silently stop receiving pushes.

Project overview and showcase: https://meetblogging.tech/open-source/pushkit/