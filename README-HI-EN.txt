# Crown Real Estate website + admin backend

## Files
- `index.html`: public landing page and private buyer/seller enquiry form.
- `properties.html`: approved properties only; seller contact information is never queried or rendered.
- `admin.html`: admin login by Supabase email one-time link; private lead inbox and property approval.
- `assets/crown-logo.png`: supplied Crown logo.
- `supabase/schema.sql`: database tables and Row Level Security policies.
- `supabase/functions/submit-lead`: validated public enquiry intake.
- `supabase/functions/weekly-report`: complete-history + last-seven-days report email.

## Supabase setup
1. Open the existing Supabase project and run `supabase/schema.sql` in SQL Editor.
2. Keep the existing `crown_register_visitor` RPC and its underlying visitor-count table unchanged. `index.html` calls the original RPC with `p_visitor_id`; this project SQL intentionally does not replace it.
3. The admin page reads the private `leads` table directly; its SELECT grant is restricted by the admin-only RLS policy in the SQL file.\n4. In Authentication → URL Configuration, add your GitHub Pages website URL to Site URL / Redirect URLs, e.g. `https://crownrealinestate-netizen.github.io/crown-real-estate/**`.
4. Confirm `crownreal.in.estate@gmail.com` is the verified admin account. The admin page only permits that email. Enable email OTP/magic-link sign-in.
5. Deploy functions from this folder using Supabase CLI:
   `supabase functions deploy submit-lead`
   `supabase functions deploy weekly-report`
6. Set function secrets (never put these in HTML):
   `supabase secrets set SUPABASE_SERVICE_ROLE_KEY=YOUR_SERVICE_ROLE_KEY REPORT_CRON_SECRET=MAKE_A_LONG_RANDOM_SECRET RESEND_API_KEY=YOUR_RESEND_KEY REPORT_FROM="Crown Real Estate <verified-sender@your-domain>"`
   `SUPABASE_URL` is supplied automatically by Supabase in deployed Edge Functions.
7. Configure Resend with a verified sender domain. The report sends to `crownreal.in.estate@gmail.com`.

## Weekly Sunday 8:00 AM India report
Supabase SQL Editor: enable `pg_cron`, `pg_net`, and Vault (Dashboard → Integrations / Extensions, depending on project UI). Store the function URL and secret in Vault, then schedule:
```sql
select vault.create_secret('https://YOUR_PROJECT_REF.supabase.co/functions/v1/weekly-report','crown_weekly_report_url');
select vault.create_secret('MAKE_A_LONG_RANDOM_SECRET','crown_weekly_report_secret');

select cron.schedule(
 'crown-weekly-admin-report',
 '30 2 * * 0',
 $$
 select net.http_post(
   url := (select decrypted_secret from vault.decrypted_secrets where name='crown_weekly_report_url'),
   headers := jsonb_build_object(
     'Content-Type','application/json',
     'Authorization','Bearer '||(select decrypted_secret from vault.decrypted_secrets where name='crown_weekly_report_secret')
   ),
   body := '{}'::jsonb
 );
 $$
);
```
`02:30 UTC` is `08:00 Asia/Kolkata` (Sunday). Replace `YOUR_PROJECT_REF` and use exactly the same random secret configured as `REPORT_CRON_SECRET`. Run the two `vault.create_secret` statements only once; if secrets already exist, update them through Vault UI.

## Deploy to GitHub Pages
Upload/commit the root `index.html`, `properties.html`, `admin.html`, `assets/`, and `supabase/` folder to the repository's `main` branch. Keep the existing Google verification file at repository root. GitHub Pages serves `admin.html` at `/admin.html`.

## Security notes
- The publishable key in public HTML is designed to be public; never put the Supabase `service_role` key, Resend key, or report cron secret in HTML or GitHub.
- Lead insertion is only performed by the Edge Function with service role. Anonymous users cannot select leads.
- Admin RLS is based on the authenticated JWT email being exactly `crownreal.in.estate@gmail.com`.
- Public property view includes only approved property fields and does not expose owner/seller name, phone, or email.
- This version uses Supabase email one-time-link sign-in. It does **not** implement a custom WebAuthn/passkey flow.
- The weekly email requires Resend and the cron setup above. It is not active until configured and deployed.
- The public enquiry form has basic field validation. For production-grade abuse protection, add Cloudflare Turnstile and server-side rate limiting before advertising the form widely.
- Test with a dummy buyer and seller submission, verify both appear in admin, verify pending property is not public, then approve and verify it appears in `properties.html`.

## Important
This is a complete deployable baseline, not a claim that the backend is already deployed. GitHub repository write access was unavailable in this session, so the files are packaged for upload; no live repository changes were made.
