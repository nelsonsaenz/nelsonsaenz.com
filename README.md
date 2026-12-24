# nelsonsaenz.com

Personal website for **Nelson Saenz**. Plain HTML, CSS, and a tiny bit of JavaScript: no build step, no dependencies, no framework.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page content (hero, about, focus, speaking, connect) |
| `styles.css` | Styling, light/dark themes, responsive layout |
| `script.js` | Theme toggle (remembers your choice in the browser) |
| `favicon.svg` | Site icon |
| `vercel.json` | Clean URLs and security headers for Vercel |

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on Vercel (free Hobby plan)

1. Sign in at [vercel.com](https://vercel.com) with your GitHub account (Hobby is free and fine for a personal, non-commercial site).
2. Click **Add New… → Project**, then **Import** next to `nelsonsaenz/nelsonsaenz.com`. If you don't see it, click **Adjust GitHub App Permissions** and grant access to the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty (there is nothing to build).
4. Click **Deploy**. You'll get a `*.vercel.app` URL. Every push to `main` redeploys automatically.

## Connect nelsonsaenz.com (DNS stays at GoDaddy)

1. In Vercel, open the project → **Settings → Domains** → add `nelsonsaenz.com`, and also add `www.nelsonsaenz.com`. Choose which one redirects to the other.
2. Vercel shows the exact DNS records it wants for each domain. Use those values.
3. In GoDaddy: **My Products → Domains → nelsonsaenz.com → DNS**. Make sure the nameservers are GoDaddy's default ones.
   - For `nelsonsaenz.com`: edit (or add) the **A** record with **Name** `@` and **Value** = the IP Vercel shows (commonly `76.76.76.21`). Delete GoDaddy's default "Parked" A record for `@` if it conflicts.
   - For `www`: edit the **CNAME** record with **Name** `www` and **Value** = the target Vercel shows (commonly `cname.vercel-dns.com`).
   - Leave MX and other email records alone.
4. Back in Vercel, wait for both domains to show **Valid Configuration**. DNS changes usually take minutes but can take up to 48 hours. Vercel issues the HTTPS certificate automatically.

## Editing

Edit `index.html` for text and `styles.css` for look, commit, and push to `main`. Vercel redeploys on its own.
