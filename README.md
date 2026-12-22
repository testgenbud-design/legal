# MyTST Legal Website

Standalone, zero-dependency static legal website for **MyTST (My Test / Teacher Support Tool)** containing:

- `/` — Legal documentation homepage (`index.html`)
- `/privacy-policy` — Privacy Policy (`privacy-policy/index.html`)
- `/terms` — Terms of Service (`terms/index.html`)
- `/404.html` — Custom 404 page

This repository is completely independent of the main MyTST application website (`mytst.cloud`). It uses pure semantic HTML5, a single CSS stylesheet (`assets/styles.css`), an SVG favicon (`favicon.svg`), and zero JavaScript, tracking scripts, analytics cookies, or third-party font/CDN requests.

---

## Local Preview

Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 4173 --bind 0.0.0.0
```

Then visit:

- `http://localhost:4173/`
- `http://localhost:4173/privacy-policy` (or `/privacy-policy/`)
- `http://localhost:4173/terms` (or `/terms/`)

---

## Vercel Deployment (Independent Project: `mytst-legal`)

`vercel.json` is preconfigured with `cleanUrls: true`, `trailingSlash: false`, security headers (including a strict Content-Security-Policy with `script-src 'none'`), and cache headers for `/assets/*`.

1. Ensure the source code from this branch is available on the branch Vercel will deploy from (merge to `main` if deploying production from `main`).
2. Sign in to [Vercel](https://vercel.com) and click **Add New… → Project**.
3. Import the GitHub repository **`testgenbud-design/legal`**.
4. Configure the project:
   - **Project Name:** `mytst-legal` (subject to availability on Vercel)
   - **Framework Preset:** `Other` (static HTML — no build step required)
   - **Build Command:** *(leave empty)*
   - **Output Directory:** *(leave empty / `.`)*
   - **Install Command:** *(leave empty)*
5. Click **Deploy**.

Preferred production URLs after deployment:

- Application home page: `https://mytst-legal.vercel.app`
- Privacy Policy: `https://mytst-legal.vercel.app/privacy-policy`
- Terms of Service: `https://mytst-legal.vercel.app/terms`

> **Note:** If Vercel assigns a different project URL or if you attach a custom subdomain such as `legal.mytst.cloud`, update the `<link rel="canonical">`, `og:url` meta tags, `robots.txt`, and `sitemap.xml` to match the final live origin.

---

## Placeholders to Complete Before Public Launch

No legal entity details, addresses, phone numbers, emails, certifications, prices, retention counts, or court cities have been invented. Search the repository for `[` (or `.placeholder`) and replace every highlighted bracketed item with verified information:

- `[LEGAL ENTITY NAME]` — Registered company, LLP, partnership, or sole proprietorship name
- `[CIN / LLPIN / REGISTRATION NUMBER, if applicable]`
- `[REGISTERED / MAILING ADDRESS, INDIA]`
- `[EFFECTIVE DATE]`
- `[PRIVACY CONTACT EMAIL]`
- `[LEGAL / SUPPORT EMAIL]`
- `[GRIEVANCE OFFICER NAME & DESIGNATION]` and `[GRIEVANCE OFFICER EMAIL]`
- `[CONTACT PHONE NUMBER]` *(optional)*
- `[CONFIRM FINAL GOOGLE OAUTH SCOPES BEFORE VERIFICATION]`
- `[CONFIRM WHETHER COPIES ARE STORED ON MYTST SERVERS]`
- `[DRIVE DATA RETENTION PERIOD]` and `[SHEETS DATA RETENTION PERIOD]`
- `[CONFIRM IF DOCS / FORMS SCOPES ARE REQUESTED]`
- `[CONFIRM GMAIL IS NOT USED]`
- `[LIST OF ACTIVE THIRD-PARTY AI PROVIDERS & REGIONS — to be completed before launch]`
- `[CONFIRM API DATA-TRAINING OPT-OUT & ZERO-RETENTION TERMS]`
- `[VPS / CLOUD HOSTING PROVIDER & DATA RESIDENCY REGION]`
- `[DATABASE / FILE STORAGE PROVIDER & LOCATION — to be confirmed before launch]`
- `[LOG & EXECUTION RETENTION PERIOD — e.g., X days]`
- `[BACKUP RETENTION SCHEDULE — to be confirmed]`
- `[DELETION RESPONSE TIMELINE]` and `[RESPONSE TIMELINE — subject to applicable law]`
- `[SUBSCRIPTION PLANS, FEES & BILLING CYCLE — to be confirmed before launch]`
- `[PAYMENT PROVIDER, if applicable]`
- `[GST / TAX REGISTRATION DETAILS, if applicable]`
- `[CANCELLATION NOTICE PERIOD & REFUND POLICY — to be confirmed before launch]`
- `[AGGREGATE LIABILITY CAP — e.g., fees paid in the preceding X months, or fixed cap to be confirmed by legal counsel]`
- `[CITY / STATE, INDIA — to be confirmed]`

Have the finalised Privacy Policy and Terms of Service reviewed by qualified legal counsel in India prior to commercial launch.

---

## Google OAuth Branding & Domain Verification Note

Google's OAuth Brand Verification requires that **all top private domains** used in your OAuth consent screen URLs (home page, privacy policy, terms of service, redirect URIs, and JavaScript origins) be verified in **Google Search Console**.

- `mytst.cloud` must be verified in Google Search Console using a Google Account that is an Owner or Editor on your Google Cloud project.
- `vercel.app` is a shared public-suffix hosting domain that you do **not** own — do **not** assume `vercel.app` satisfies Google's authorized-domain verification.
- Hosting these legal pages on `https://mytst-legal.vercel.app` works for staging, previews, and independent hosting, **but** for production Google OAuth brand verification Google expects the app homepage and privacy policy to live on a verified domain you own (for example, attaching a custom subdomain such as **`legal.mytst.cloud`** to the `mytst-legal` Vercel project via a DNS `CNAME` record once `mytst.cloud` is verified in Google Search Console).
