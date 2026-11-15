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

## Google Analytics 4 (GA4)

GA4 measures on-site sessions, engagement, and conversions.

- **Consent Mode v2 (`gcs`)**: When `analytics_storage` is `'denied'`, pings carry `gcs=G100` (cookieless modeling pings that may not populate standard Realtime/User reports on low-traffic sites). Granting first-party `analytics_storage: 'granted'` (with `ad_storage`, `ad_user_data`, and `ad_personalization` `'denied'`) sends `gcs=G101`.
- **Product Linking**: Link GSC (`sc-domain:example.com`) inside **GA4 Admin -> Product Links -> Search Console Links** to combine search queries and landing-page impressions with on-site engagement in GA4.
