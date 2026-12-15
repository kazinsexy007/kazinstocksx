# KaziNStocksx — full-stack starter

This is a **development starter**, not a deployed production marketplace. It includes:
- Modern responsive marketplace homepage
- Starter routes for search, sign-up, login, contributor studio and admin console
- Supabase SQL schema for profiles, photos, orders and payout requests
- 80/20 commission calculation helper
- `.env.example` and setup notes

## 1. Run locally
1. Install Node.js 20+.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Create a Supabase project and fill in the public URL and anon key.
5. In Supabase SQL Editor, run `supabase/schema.sql`.
6. Run `npm run dev` and open `http://localhost:3000`.

## 2. What is not live yet
The forms and dashboard routes are starter UI. Authentication, actual uploads, paid downloads, payment checkout/webhooks, admin authorization, contributor balance ledger, payout execution, email, and deployment are not connected. No real payment is collected and no real money is transferred.

## 3. Payments
The product requirements are:
- Bangladesh methods: bKash, Nagad, Rocket
- Cards: Visa and Mastercard
- Contributor payout options: bKash, Nagad, Rocket, bank transfer
- Creator share: 80%; platform share: 20%

Payment provider selection and API integration must be completed after merchant onboarding. A locally supported payment aggregator may offer several methods through one checkout, subject to its current contract and enabled channels. Never store raw card data. Verify payment status only from signed server-to-server webhooks. Do not trust browser redirects as proof of payment.

## 4. Production work still required
- Secure Supabase Auth, role management and strict RLS review
- Private original-image storage, thumbnail generation and signed download URLs
- Copyright / model / property release workflow and moderation tools
- Server-side checkout session creation and webhook signature validation
- Immutable transaction ledger; refunds and chargebacks
- Payout reconciliation and admin approval
- Rate limiting, audit logs, backups, monitoring, privacy policy, terms and licensing terms
- Domain, hosting, HTTPS and production environment secrets

## 5. Safety and ownership
Only upload or sell images you own or have documented rights to license. For a real business and payment-provider contracts, use an appropriately authorized adult/business representative where required by local law and provider rules. Never share API secrets in chat or commit them to source control.
