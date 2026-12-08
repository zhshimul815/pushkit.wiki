# Installation

Deploy PushKit on your own Cloudflare account. Prerequisites: Node.js 20+, a Cloudflare account (free), and a Resend account (free, for login emails).

The full guide — including the free-tier capacity math and a post-deploy checklist — is on the /deploy page of any running install, and in docs/LAUNCH.md in the repository.

## 1. Clone and install

```bash
git clone https://github.com/zhshimul815/pushkit.git
cd pushkit
npm install
npx wrangler login
```

## 2. Create Cloudflare resources

```bash
# D1: create, paste the returned database_id into wrangler.toml, migrate
npx wrangler d1 create pushkit-db
npm run db:migrate:remote

# R2 + Queues
npx wrangler r2 bucket create pushkit-media
npx wrangler queues create pushkit-send
npx wrangler queues create pushkit-dlq
```

## 3. Configure

Edit wrangler.toml → [vars], then set the Resend secret **before the first deploy** — the first login code is delivered by email, so verify the EMAIL_FROM domain in Resend first:

```toml
NEXT_PUBLIC_APP_URL = "https://push.example.com"
OWNER_EMAIL = "you@example.com"
EMAIL_FROM = "PushKit <auth@yourdomain.com>"
VAPID_SUBJECT = "mailto:you@example.com"
```

```bash
npx wrangler secret put RESEND_API_KEY
npx wrangler secret put SESSION_SECRET   # recommended: salts hashes, encrypts the Settings-stored Resend key
npm run deploy
```

## 4. First login

Open https://push.example.com/login, enter OWNER_EMAIL, and sign in with the emailed code. The first login creates the owner account. After that, the Resend key can be managed in Dashboard → Settings → Email (Resend).

## Local development

```bash
cp .env.example .env.local   # set OWNER_EMAIL; RESEND_API_KEY optional
npm run dev                   # http://localhost:3000
```

With no Resend key configured, login codes print to the server log and are returned in the API response (devCode, non-production only). Without Cloudflare bindings, the app uses an in-memory demo store — data resets on restart. For real local D1/R2/Queues: npm run db:migrate:local, then npm run preview:cf.

## Verify the push engine

```bash
npm run test:webpush
# ✓ RFC 8291 aes128gcm encrypt → decrypt round trip
# ✓ RFC 8292 VAPID ES256 JWT sign → verify
```

## Learn more

- Project page: https://meetblogging.tech/open-source/pushkit/
- Repository: https://github.com/zhshimul815/pushkit
- Next: [[Configuration]]