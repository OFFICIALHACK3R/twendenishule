# twendenishule — Production Launch Guide

Everything in this folder is wired to run on **Vercel** with **Supabase PostgreSQL**, **AzamPay** (M-Pesa, HaloPesa, Mixx by Yas), and optional **Africa's Talking SMS** + **Resend Email** alerts.

## Step 1: Create Your Database (5 min)
1. Sign up free at https://supabase.com and create a project named `twendenishule`.
2. Go to **SQL Editor** → paste the contents of `supabase/schema.sql` → click **Run**.
3. Go to **Project Settings → API** and copy:
   - `Project URL` → `SUPABASE_URL`
   - `service_role` secret key → `SUPABASE_SERVICE_ROLE_KEY`

## Step 2: Deploy to Vercel (3 min)
1. Push this entire folder to a GitHub repo named `twendenishule`.
2. Open https://vercel.com/new and import the repository.
3. Under **Environment Variables**, add:
   - `SUPABASE_URL`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `DEMO_MODE=true` (keep `true` for initial testing before adding live AzamPay keys)
4. Click **Deploy**. Your site and all `/api/*` endpoints are now live with real cross-device database sync!

## Step 3: Turn On Real M-Pesa, HaloPesa & Mixx by Yas Payments
1. Create a merchant account at https://azampay.co.tz (or request sandbox credentials first).
2. Add these Vercel Environment Variables:
   - `DEMO_MODE=false`
   - `AZAMPAY_ENV=production` (or `sandbox` while testing)
   - `AZAMPAY_APP_NAME`
   - `AZAMPAY_CLIENT_ID`
   - `AZAMPAY_CLIENT_SECRET`
3. Set your AzamPay **Webhook / Callback URL** to:
   `https://YOUR-DOMAIN.vercel.app/api/webhook/azampay`
4. Redeploy on Vercel.

## Step 4: Turn On Real SMS & Email Alerts (Optional)
- **SMS to Secretary & Academic Teacher:** add `AFRICASTALKING_USERNAME` and `AFRICASTALKING_API_KEY`.
- **Email alerts:** add `RESEND_API_KEY` and `EMAIL_FROM`.

## Default Staff PIN
The built-in demo schools use Staff PIN `1234` for quick testing on the Dashboard and Scanner tabs. Replace this with server-verified per-school auth before onboarding public schools.
