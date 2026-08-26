# Pitch site

Dark ink / paper / stamp look. Overview is `index.html`. Feature depth is `features.html` — short, not a spec.

- Live demo: [flowershop-demo.vercel.app](https://flowershop-demo.vercel.app)
- Case study: Papers & Petals — ₱626,265 gross in July 2026 (565 orders, 3 branches). Mentioned with their permission.
- Demo ₱ figures are sample data
- Customer storefront is pitched as an optional add-on, not the default
- **Fill `config.js` (Messenger / WhatsApp / email) before you send this to anyone**

## Run locally

```bash
npx --yes serve .
```

## Reachability

Set at least one in `config.js`:

- `messengerUrl` — e.g. `https://m.me/your.username`
- `whatsappUrl` — e.g. `https://wa.me/639171234567`
- `email`

If those stay empty, **Message on Messenger** copies a starter text.

## Deploy

Connect this repo to Vercel. Root `.`, no build command.

## Google Search Console

The site now ships `robots.txt`, `sitemap.xml`, canonical URLs, Open Graph tags, and schema for Google.

1. Open [Google Search Console](https://search.google.com/search-console) and add a **URL prefix** property: `https://www.rancepascua.com`
2. Verify ownership. Easiest: **HTML tag**. Copy the `content` value Google gives you, then add this inside both `<head>` blocks (`index.html` and `features.html`):

```html
<meta name="google-site-verification" content="PASTE_CODE_HERE" />
```

Or use **HTML file** upload: drop the `google*.html` file Google gives you in this repo root and deploy.

3. After the site is live, go to **Sitemaps** and submit:

```
https://www.rancepascua.com/sitemap.xml
```

4. Use **URL Inspection** on `https://www.rancepascua.com/` and `https://www.rancepascua.com/features`, then request indexing.

Google can take a few days to show queries. Search Console reports who found you. It does not rank you by itself. The titles, location copy, and sitemap are what crawlers actually read.

