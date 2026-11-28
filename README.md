# Scientifics Lab (`scientificslab.com`)

Official website and technical materials catalog for **Scientifics Lab** — an advanced materials R&D laboratory and specialty chemical manufacturer in Peenya, Bengaluru, India.

## Structure

- `index.html` — Main landing page & interactive single-page application
- `products/` — Crawlable complete product catalog (`products/index.html`) and 11 dedicated product specification pages
- `services/`, `rnd/`, `applications/`, `quality/`, `about/`, `resources/`, `contact/`, `privacy/`, `terms/` — Crawlable static pages for every section
- `assets/styles.css` & `assets/images/` — Shared stylesheet and product imagery
- `logo.png` — Brand logo referenced by Open Graph, Twitter Card, Schema.org JSON-LD, and `site.webmanifest`
- `sitemap.xml` & `robots.txt` — Search engine sitemap (22 canonical URLs + image entries) and crawler directives
- `CNAME` & `.nojekyll` — GitHub Pages custom domain and static hosting configuration

## Search Console & Indexing Checklist

1. Enable **GitHub Pages** in repository **Settings → Pages** (Source: `main` branch, root `/`) and verify the custom domain `scientificslab.com` with HTTPS enforced.
2. Verify `https://scientificslab.com/` in **Google Search Console** and **Bing Webmaster Tools**.
3. Submit `https://scientificslab.com/sitemap.xml` in both consoles.
4. Request indexing for `/` and `/products/` after DNS propagation.
