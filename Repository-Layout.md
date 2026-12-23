# Repository Layout

Where things live in the PushKit codebase:

| Path | Contents |
|---|---|
| `src/app/` | Landing, `/deploy` guide, login, dashboard pages, API route handlers |
| `src/app/api/public/` | `config`, `subscribe`, `click`, `tag` — public SDK endpoints |
| `src/app/api/settings/email/` | Resend key status / save / remove / test (owner only) |
| `src/app/api/webhooks/publish/[siteId]/` | Publish webhook |
| `src/lib/push/webpush.ts` | VAPID + `aes128gcm` engine (Web Crypto only) |
| `src/lib/push/fanout.ts` | Queue fan-out (40/message) + batch delivery |
| `src/lib/push/service-worker.ts` | Generated `sw.js` source |
| `src/lib/store.ts` | Data layer: D1 implementation + in-memory demo store for local dev |
| `src/lib/auth.ts` | OTP / magic link / invite flow, D1 sessions, RBAC |
| `src/lib/email-config.ts` | Resend key resolution: Settings (encrypted) → environment secret |
| `src/lib/cron.ts` | Scheduled campaigns, RSS polling, purge |
| `cloudflare-worker.ts` | Worker entry: `fetch` (Next.js) + `queue` + `scheduled` |
| `migrations/` | D1 schema (`0001_initial.sql`, `0002_settings.sql`) |
| `public/sdk.js` | Minified SDK (11.2 KB). Readable source: `sdk/sdk.js` |
| `wrangler.toml` | D1, R2, Queue (producer + consumer), Cron, vars |
| `tests/webpush.roundtrip.ts` | Independent decrypt + JWT verify test |

Project overview: [PushKit on meetBlogging](https://meetblogging.tech/open-source/pushkit/)