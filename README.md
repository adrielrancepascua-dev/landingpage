# rancepascua.com

Two pages:

- `index.html` (`/`): pitch for flower shops that need an order, stock, and branch system. Built around the live Papers & Petals setup. Styles in `styles.css`.
- `resume.html` (`/resume`): Rance's resume. Styles in `resume.css`. **Save as PDF** prints a two-page A4 resume.

Papers & Petals numbers and screenshots in `proof/` are shared with their permission. Pricing lives in the `#pricing` section of `index.html`.

## Run locally

```bash
npx --yes serve .
```

## Deploy

Connect this repo to Vercel. Root `.`, no build command. Old `/about` links go to `/resume`, and `/features` goes to `/#features`.

## Google Search Console

The verification file `google6fd398105c6d0bf5.html` stays in the root. After deploying, resubmit `https://www.rancepascua.com/sitemap.xml`.
