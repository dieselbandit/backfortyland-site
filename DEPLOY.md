# Deploying backfortyland.com

The site is 5 static files — no build step, any static host works. The domain is
already at Namecheap (currently pointed at their parking lander) and email MX is
on privateemail.com — **do not touch the MX records; only change A/CNAME.**

## Option A — GitHub Pages (free, recommended)
1. Push this folder to a GitHub repo (Claude can do this on request — repo must be
   public for free Pages).
2. Repo → Settings → Pages → Deploy from branch → `main`, root. Set custom domain
   `www.backfortyland.com` and check "Enforce HTTPS" once the cert issues.
3. Namecheap → Domain List → backfortyland.com → Advanced DNS. **Delete the
   parking A/URL records only** (leave MX + TXT alone). Add:
   - CNAME | `www` | `<your-github-username>.github.io.`
   - A | `@` | 185.199.108.153 · 185.199.109.153 · 185.199.110.153 · 185.199.111.153 (four A records)
4. Wait for DNS (minutes to a few hours). https://backfortyland.com serves the site.

## Option B — Namecheap hosting (if a hosting plan exists on the account)
cPanel → File Manager → `public_html` → upload the 5 files. Done. (No hosting plan?
Option A is free — don't buy one for a static site.)

## After it's live — two checks
1. **FormSubmit activation:** submit the contact form once yourself. FormSubmit
   emails matt@backfortyland.com a one-time activation link — click it or the form
   stays dead. (Same drill as the Cox Earthworks form.)
2. Send a test text to (984) 229-8528 from the tel: link on your phone.

## Files
index.html · how-it-works.html · contact.html · styles.css · favicon.svg
(fonts load from Google Fonts; everything else is self-contained)

## Content notes
- Reply-time promise on every page: **one business day** — the intake setup has to honor it.
- The contact form asks for the letter reference number → feeds `_RESPONSE_LOG.csv` directly.
- No testimonials by design (none exist yet — "save for later"). Slot them in on the
  home page after the first closed deals produce real ones.
- When the first parcel is owned and listed: add a "Land for sale" page + nav link
  (that's the dispo-channel upgrade, deliberately not built yet).
