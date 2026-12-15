# Business Boosters Academy — website + backend

Built 15 Dec 2026 after Shekinah approved the card designs ("both are perfect")
and authorised building everything: backend, frontend, admin.

## Architecture
- **Frontend:** `index.html` (v11, standalone single file, embedded media).
  White Coterie-style site; hero video; morning motivation flyer; monthly
  program; Business Boosters House (₦10,000/year, ₦6,000/6 months); reviews;
  private `#members-ask` anonymous box and `#drop-review` review link (neither
  is on the public page). Uses the backend when reachable, graceful local
  demo fallback offline.
- **Backend:** Cloudflare Worker `bba-api` + D1 database `bba-db`
  (`backend/worker.js`, `backend/schema.sql`, `backend/wrangler.toml`).
  - Live API: https://bba-api.sabibyshekinahavagah.workers.dev
    (`/api/health`, `/api/public`, `/api/register`, `/api/members`,
    `/api/anon`, `/api/reviews`, `/api/auth/login`, `/api/admin/*`,
    `/api/paystack/verify`)
  - Data: registrations/payment status, House members (birthday + photo),
    anonymous questions/rants, reviews (pending until admin approves),
    settings (program title/price/dates/focus, WhatsApp links, House prices,
    Paystack **public** key, morning motivation text). All admins see the
    same synced data.

## Cards (each its own approved design — never one template)
1. Morning motivation flyer — BUSINESS BOOSTERS / HOUSE bold centre, JOIN US
   + businessboostersacademy.vercel.app, small low write-up, faces clear.
2. Birthday — cream, confetti, balloons, gold arch photo (approved).
3. House membership — white, vendor picture big/main in arch, "I am not
   doing business alone.", name · business, "I am now a member of Business
   Boosters Academy", Join us + link (approved).
4. Monthly program — white professional typography, logo top, "I am part of
   the BBA [program]", big circle picture with yellow rim, yellow chip
   "I'm not doing business alone", details grid WHAT I DO / LOCATION /
   PHONE / FACEBOOK (approved).
Flow: pay → form (House: birthday + picture; monthly: business name, what
they do, phone, location, Facebook name, picture — no birthday) → card
download → WhatsApp group (each program its own group; House its own).

## Admin
- Sign in on the site via **Admin** with username + password (real backend
  logins; temporary passwords must be changed at first sign-in).
- 2 main admins: full control (program/prices/links, registrations,
  payments settings, admin accounts). Sub-admins: anonymous box, birthday
  cards, morning card, reviews. Main admins can add accounts in
  Admin → Payments → Admin accounts.
- Initial temporary credentials were handed to Shekinah privately — they are
  **not** stored in this repo.

## Payments (Paystack)
BBA has its **own separate Paystack account**
(thebusinessboostersacademy@gmail.com) — her Elroi dashboard (v2) has no
Add a Business option (confirmed by her screenshot + Paystack's own AI,
15 Dec 2026). BBA is registered separately from Elroi but has no corporate
bank account yet, so: **Starter Business** for now, payouts to Shekinah's
personal account (her choice), upgrade to Registered when a corporate
account opens.
When ready: paste BBA's **public** key in Admin → Payments (real Paystack
popup then activates automatically) and add the secret key as a Cloudflare
Worker secret named `PAYSTACK_SECRET_KEY` (never in code, chat, or repo).
Hardening prepared 15 Dec 2026 (local, awaiting her go to deploy):
server derives plan price from settings (browser amount ignored),
registrations start "Pending payment", verify checks success + NGN +
exact amount + customer email + reference not reused, and the WhatsApp
invite only appears after verification succeeds. Checkout box no longer
says DEMO MODE when a live key is set.

## Pending steps (need Shekinah)
1. **Paystack:** finish BBA's separate Starter signup, paste public key in
   Admin, add secret as Cloudflare Worker secret, approve deploying the
   payment-hardening patch, then test one real payment end to end.
2. **WhatsApp links:** admins paste House + February program group links
   in Admin when groups open (new group per program).
3. **Domain:** buy later; update flyer/card link line when it changes.
   Live now: https://businessboostersacademy.vercel.app
4. **Phone check:** card downloads, join flow and admin sign-in on her phone.
