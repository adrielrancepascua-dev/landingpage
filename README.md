# rancepascua.com

Personal resume site for Rance Adriel M. Pascua: nursing student at Universidad de Dagupan and software developer.

One page, `index.html`. Styles in `styles.css`. The **Save as PDF** button opens the browser's print dialog, and the print styles turn the page into a clean A4 resume.

## Edit the content

Everything is plain HTML in `index.html`, grouped by section: Profile, Experience, Projects, Education, Skills. The numbers strip near the top is the `.stats` block.

## Run locally

```bash
npx --yes serve .
```

## Deploy

Connect this repo to Vercel. Root `.`, no build command. `/about` and `/features` from the old pitch site redirect to `/`.

## Google Search Console

`robots.txt`, `sitemap.xml`, the canonical URL, Open Graph tags, and Person schema are in place. The verification file `google6fd398105c6d0bf5.html` stays in the root. After deploying, resubmit `https://www.rancepascua.com/sitemap.xml`.
