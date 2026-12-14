How PushKit actually delivers a push, on Web Crypto only.

## Standards-based encryption and auth
Payload encryption per subscriber follows RFC 8291 (`aes128gcm`: ECDH, then HKDF, then AES-128-GCM). VAPID authentication follows RFC 8292 (ES256 JWT). Both are implemented on Web Crypto only — no Node-only libraries in the send path — so delivery fits the Workers 10 ms CPU budget.

## Verification
An automated round-trip test (`npm run test:webpush`) encrypts a payload and decrypts it through an independent code path, and verifies the VAPID JWT signature.

## Queue fan-out
Campaign audiences are chunked into 40 subscriber IDs per Queue message, one message per consumer invocation. That stays under the free tier's 50-subrequest-per-invocation limit, with headroom for the D1 read and counter write each message needs.

## Self-cleaning
Endpoints a push service reports as 404/410 Gone are deleted at send time. Campaign status moves `queued` to `sending` to `sent` from the batched counters, instead of one database row per delivery.

Project overview: https://meetblogging.tech/open-source/pushkit/