---
type: Tool
tags:
  - seo
  - google
  - analytics
---

# Google Search Console and Analytics

Google provides two complementary free tools for organic search visibility and user-behavior measurement: **Google Search Console (GSC)** and **Google Analytics 4 (GA4)**. (For Microsoft Bing and ChatGPT Search, see [Bing Webmaster Tools](bing.md) and [IndexNow](indexnow.md).)

## Google Search Console (GSC)

GSC measures search impressions, clicks, average position, crawl diagnostics, and canonical selection.

- **Property Type**: Prefer a **Domain property** (`sc-domain:example.com`) verified via DNS TXT record so `http`/`https` and subdomains are consolidated.
- **Sitemaps**: Submit `https://example.com/sitemap.xml` containing only canonical, indexable URLs (excluding `noindex` or redirected pages).
- **URL Inspection**: Check whether Google respects your `<link rel="canonical">` and use **Request Indexing** in the web UI for priority pages (note: Google provides no public API for Request Indexing).
- **Cloudflare Pages Trailing-Slash & File Collisions**: Cloudflare Pages enforces HTTP `308` redirects based on file layout—flat `<slug>.html` files canonicalize to `/<slug>` (redirecting `/<slug>/` -> `/<slug>`), whereas directory `<slug>/index.html` files canonicalize to `/<slug>/` (redirecting `/<slug>` -> `/<slug>/`). Choose one convention consistently, never emit both `foo.html` and `foo/index.html`, and match `sitemap.xml`, `<link rel="canonical">`, `hreflang`, and internal links to that exact form.
- **SPA Fallback Canonical Conflicts (`noindex`)**: Never serve a root `index.html` carrying `<link rel="canonical" href="https://example.com/" />` and homepage `hreflang` tags as an HTTP `200` fallback on `noindex` app routes (which pair `X-Robots-Tag: noindex, nofollow` with a homepage canonical) or soft-404 URLs. Prerender minimal `noindex` shells without `<link rel="canonical">` or `hreflang` for known app routes, and strip `canonical`/`hreflang` dynamically on `noindex` and not-found SPA views.
- **Interpreting Page Indexing Buckets**: `Page with redirect` and `Excluded by ‘noindex’ tag` are informational exclusion buckets—legacy redirects and intentionally `noindex` utility/app routes belong there while dropping out of search. Audit internal navigation (avoid linking to redirect-parent URLs, fix relative `<Navigate>` targets inside nested routes, and add `rel="nofollow"` to internal links targeting `noindex` routes) rather than validating intentional exclusions.

## Google Analytics 4 (GA4)

GA4 measures on-site sessions, engagement, and conversions.

- **Consent Mode v2 (`gcs`)**: When `analytics_storage` is `'denied'`, pings carry `gcs=G100` (cookieless modeling pings that may not populate standard Realtime/User reports on low-traffic sites). Granting first-party `analytics_storage: 'granted'` (with `ad_storage`, `ad_user_data`, and `ad_personalization` `'denied'`) sends `gcs=G101`.
- **Product Linking**: Link GSC (`sc-domain:example.com`) inside **GA4 Admin -> Product Links -> Search Console Links** to combine search queries and landing-page impressions with on-site engagement in GA4.
