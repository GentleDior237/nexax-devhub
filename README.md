# NEXA X DEVHUB - Phase 1 foundation

Node.js + Express + EJS + PostgreSQL. Built to deploy on Render.

## What is in this version (v0.2)
**Accounts and security**
- Owner account created once from environment variables, forced password change, then **forced two-factor login (TOTP + recovery codes)**
- Argon2id hashing, server-side sessions, CSRF protection, login rate limits, 5-failure lockout, audit log and security events
- Registration, email verification, forgot/reset password (hashed one-time 30-minute tokens, all sessions revoked on reset)
- Strict Content-Security-Policy and security headers

**Owner control center (`/owner-control`)**
- Site name, tagline, headline phrases, logo, footer, SEO text, maintenance mode, announcements
- Social links (add/edit/remove/reorder/visibility/placement), public profile (Saleem / MR DIOR CYBER), portfolio projects (verified-live check)
- **Files:** upload images, documents and product files (8 MB max, type checked by content, stored in the database)
- **Shop:** create free or paid products with a file attached, publish/unpublish
- **Payments:** Paystack checkout, signed-webhook + server-side verification (amount and currency checked), idempotent fulfilment,
  ledger, revenue, order search, refund tracking, webhook event log, Pro price and AI limits
- **Lab content:** add articles/resources to WebLab, BotLab, AppLab, CodeVault, API Hub and LearnHub
- **Modules:** switch each department on or off
- **Moderation:** community reports, job approvals
- Users: search, suspend/ban/restore (password re-confirmation), change membership

**Public site**
- Home with animated logo, typewriter and network background, portfolio at `/@saleem`, announcements, legal templates
- 10 browser-only DevTools, user dashboard with saved snippets
- Labs (6 departments), Shop with authenticated downloads, Pricing + Pro (one-time period purchase, not auto-renewing)
- AI assistant (8 modes) with daily quotas per membership, rate limiting, a global daily cap, and no stored conversations
- Community (questions, discussions, showcases, replies, reporting) and DevJobs (user submissions approved by you)

## Still NOT built (be aware)
- Open creator marketplace: other people selling products, creator dashboards, reviews, creator payouts and split payments
- Auto-renewing subscriptions, Flutterwave, team workspaces, GitHub integration
- Admin roles below Owner (Super Admin / Admin / Moderator) - only the Owner role works in the panel
- Malware scanning and EXIF stripping of uploads; for large files or many users move uploads to object storage (S3/R2)
- Advanced security dashboard / WAF automation (set up Cloudflare rules yourself)
- WebLab playground and BotLab generators (the labs are content libraries for now); API request tester
- Streaming AI answers
- **None of this code has been run by me.** Expect small bugs on first deploy; check Render logs.

## Deploy on Render
1. Create a GitHub repository and push this folder (do NOT commit `.env`).
2. In Render choose **New > Blueprint**, pick the repo. `render.yaml` creates the web service and a Postgres database.
3. When asked, fill in the environment variables:
   - `APP_URL`: your Render URL (for example `https://nexa-devhub.onrender.com`) or your custom domain
   - `OWNER_BOOTSTRAP_EMAIL`: `gentledior9@gmail.com`
   - `OWNER_BOOTSTRAP_PASSWORD`: your initial password (min 10 characters). Type it only in Render, never in the code or in chat.
   - `RESEND_API_KEY` and `EMAIL_FROM`: needed for password recovery and verification emails
   - Optional later: `PAYSTACK_SECRET_KEY` (payments), `AI_API_KEY` and `AI_MODEL` (AI assistant)
4. Deploy. On first start the owner account is created. Log in at `/login`, set a new password when prompted, then
   **delete `OWNER_BOOTSTRAP_PASSWORD` from the Render environment**.
5. You will be asked to set up two-factor login (authenticator app). Save the recovery codes somewhere safe.
6. Open `/owner-control` and fill in your profile, projects, social links and site name.

### Email (important)
Password recovery will not work until email is configured. Resend (HTTP API) is recommended because some hosts restrict
outgoing SMTP ports. You must verify a sending domain with the provider to email arbitrary addresses.
SMTP is supported through `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`.
Until email is configured, new registrations are auto-verified and the owner dashboard shows a warning.

### Cloudflare / custom domain
Add your domain in Render, then put Cloudflare in front for WAF and bot rules (blueprint section 12.5).

## Run locally
```
npm install
cp .env.example .env     # fill in values; needs a local PostgreSQL database
npm run dev
```

## Where to edit
- `views/` page templates (EJS), `public/css/style.css` design tokens at the top
- `src/routes/` server logic: `public.js`, `auth.js`, `owner.js`
- Homepage text, phrases, site name: Owner control > Site (no code needed)

## Turning on payments (Paystack)
1. Create a Paystack account and complete business verification. Check which currencies and payment methods your account supports.
2. Add `PAYSTACK_SECRET_KEY` in Render (use the **test** key first).
3. In the Paystack dashboard set the webhook URL to `https://YOUR-DOMAIN/webhooks/paystack`.
4. In Owner control > Payments set currency, Pro price, tick "Accept payments".
5. Make a test purchase, confirm access is granted, then switch to your live key.

## Turning on the AI assistant
Set `AI_API_KEY` (Anthropic key) and optionally `AI_MODEL`. Set daily limits in Owner control > Payments. Watch your provider bill; `AI_GLOBAL_DAILY` (default 300) caps total requests per day.
