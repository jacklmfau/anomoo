# WSTicK (`anomoo.com`) — GitHub + Vercel + Cloudflare Migration

This folder contains the exact static copy of `anomoo.com` exported from Wix, configured for **Vercel** (`cleanUrls: true` + `/api/contact` Serverless Function via Resend) and **Cloudflare** (DNS + Email Routing).

## Files Included
- `index.html` — Home page
- `contact-us.html` — Contact page (wired to `POST /api/contact`)
- `privacy-policy.html` — Privacy Policy page
- `terms-conditions.html` — Terms & Conditions page
- `api/contact.js` — Vercel Serverless Function sending form submissions via Resend
- `vercel.json` — Enables `cleanUrls: true` (`/contact-us`, `/privacy-policy`, `/terms-conditions`)

## Vercel Environment Variables
Add these in **Vercel Project → Settings → Environment Variables**:
- `RESEND_API_KEY`: Your Resend API key (`re_...`)
- `TO_EMAIL`: Your private destination email (e.g. `contact@anomoo.com` or your Gmail; never exposed in HTML or GitHub)
- `FROM_EMAIL`: Sender address after verifying `anomoo.com` in Resend (e.g. `WSTicK Contact <noreply@anomoo.com>`)

## Deploy Steps
1. Push this folder to a GitHub repository.
2. Import the repository in **Vercel** (Framework Preset: **Other**), add the environment variables above, and deploy.
3. In **Cloudflare**, add `anomoo.com`, enable **Email Routing** (create `contact@anomoo.com` → forward to your Gmail), and add the DNS records provided by **Resend** (DKIM / SPF) and **Vercel** (`A` / `CNAME`).
