# Google Search Console & Indexing Setup Guide

This guide explains how to verify, submit, and monitor **`https://purvakshibachauhan.vercel.app/`** in **Google Search Console (GSC)** using the files included in this package.

## Search Console Files Included

- `sitemap.xml` — XML sitemap declaring `https://purvakshibachauhan.vercel.app/` as the canonical URL with `lastmod` (`2026-12-30`), `hreflang` alternates (`en-IN`, `en`, `x-default`), and image sitemap entries (`purvakshiba_portfolio_photo.jpg` and `pc-logo.png`).
- `robots.txt` — Crawl directive allowing all search engine bots (`User-agent: *`, `Allow: /`) and pointing directly to `https://purvakshibachauhan.vercel.app/sitemap.xml`.
- `googleWUXRuS5uq6DwnoJDIqaPsJux5PKAqveXtswj1ug5WHY.html` — Google Search Console **HTML file** ownership verification file matching verification code `WUXRuS5uq6DwnoJDIqaPsJux5PKAqveXtswj1ug5WHY`.
- `site.webmanifest` — Web app manifest linked in `index.html` (`<link rel="manifest" href="site.webmanifest">`) with icon sizes (`16x16`, `32x32`, `180x180`, `192x192`) and light porcelain theme colors (`#fcf9f6` / `#5d2036`).
- `index.html` — Already contains `<meta name="google-site-verification" content="WUXRuS5uq6DwnoJDIqaPsJux5PKAqveXtswj1ug5WHY" />`, `<link rel="canonical" href="https://purvakshibachauhan.vercel.app/">`, `hreflang` tags, Open Graph & Twitter Card tags, and Schema.org JSON-LD (`WebSite`, `Person`, `ProfilePage`).

## Step-by-Step Setup in Google Search Console

1. **Deploy all files to the site root:**
   Upload `index.html`, `sitemap.xml`, `robots.txt`, `googleWUXRuS5uq6DwnoJDIqaPsJux5PKAqveXtswj1ug5WHY.html`, `site.webmanifest`, `pc-logo.png`, `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `favicon-192x192.png`, `apple-touch-icon.png`, and `purvakshiba_portfolio_photo.jpg` to the root of `https://purvakshibachauhan.vercel.app/`.
2. **Confirm live accessibility before verifying:**
   Check that these URLs return HTTP `200` on the live domain:
   - `https://purvakshibachauhan.vercel.app/googleWUXRuS5uq6DwnoJDIqaPsJux5PKAqveXtswj1ug5WHY.html`
   - `https://purvakshibachauhan.vercel.app/robots.txt`
   - `https://purvakshibachauhan.vercel.app/sitemap.xml`
   - `https://purvakshibachauhan.vercel.app/site.webmanifest`
3. **Add & verify the property in Google Search Console:**
   - Open Google Search Console (`https://search.google.com/search-console`) and add **URL prefix** property `https://purvakshibachauhan.vercel.app/` (or a **Domain** property for `purvakshibachauhan.vercel.app` / `vercel.app` depending on account access).
   - Verify via **HTML file** (`googleWUXRuS5uq6DwnoJDIqaPsJux5PKAqveXtswj1ug5WHY.html`) or **HTML tag** (already present in `<head>` of `index.html`). Keep `googleWUXRuS5uq6DwnoJDIqaPsJux5PKAqveXtswj1ug5WHY.html` and the `<meta name="google-site-verification">` tag in place so verification stays active.
4. **Submit `sitemap.xml`:**
   - In Google Search Console, go to **Indexing -> Sitemaps**.
   - Enter `sitemap.xml` and click **Submit**.
5. **Request indexing of the homepage:**
   - Paste `https://purvakshibachauhan.vercel.app/` into the top **URL Inspection** bar and click **Request Indexing** after deploying changes.

## Notes on Hash Routes & Rich Results

- Because secondary navigation sections (`#about`, `#projects`, `#skills`, `#contact`) are client-side hash views inside `index.html`, search engines consolidate ranking signals onto the canonical URL `https://purvakshibachauhan.vercel.app/`. Keeping `https://purvakshibachauhan.vercel.app/` as the primary `<loc>` in `sitemap.xml` aligns cleanly with `<link rel="canonical" href="https://purvakshibachauhan.vercel.app/">`.
- Update `<lastmod>` in `sitemap.xml` whenever you publish major content updates to `index.html`.
