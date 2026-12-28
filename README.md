# Vidflow Landing Page

Static marketing site for [vidflow.io](https://vidflow.io). Hosted on
Cloudflare Pages (free tier). Signup and sign in live in the app
(`app.vidflow.io/signup` and `/login`). The contact form posts to a Google Apps
Script web app.

## Stack

- `index.html`, `pricing.html`, `map.html`, `approvals.html` and `help/`: no framework, no build step
- `apps-script.gs`: Google Apps Script web app behind the contact form
- Prices and plan limits on `index.html`, `pricing.html` and `llms.txt` are typed by hand from
  `shared/plans.ts` in the app repo. Change them there first.

## Deploy steps

### 1. Push to GitHub (already done)

Repo: `cosmicarcmedia/vidflow-landing`. Push to `main` to auto-redeploy.

### 2. Connect Cloudflare Pages

1. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** tab → **Connect to Git**
   (Make sure you pick **Pages**, not Workers. A Worker will just serve "hello world".)
2. Pick the `vidflow-landing` repo
3. Build settings:
   - **Framework preset:** None
   - **Build command:** _(leave blank, no build step)_
   - **Build output directory:** `/`
4. **Save and Deploy** → you get a `*.pages.dev` preview URL

### 3. Custom domain

1. In the Pages project → **Custom domains → Set up a custom domain**
2. Add `vidflow.io`, then `www.vidflow.io` (Cloudflare auto-adds the DNS records)

### 4. Contact form (one-time)

Follow the setup steps at the top of [`apps-script.gs`](./apps-script.gs), deploy it
as a **Web app**, and put the `/exec` URL in `index.html` as `CONTACT_ENDPOINT`.

## Local preview

```bash
npx serve .
```
The contact form only submits once `CONTACT_ENDPOINT` points at a deployed
Apps Script URL. Cloudflare serves `/pricing` from `pricing.html`.

## Updating

Every push to `main` redeploys on Cloudflare Pages.
