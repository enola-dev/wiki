---
type: Protocol
tags:
  - seo
  - indexing
  - bing
---

# IndexNow

[IndexNow](https://www.indexnow.org/) is an open protocol (documented at [bing.com/indexnow](https://www.bing.com/indexnow)) that lets websites notify participating search engines immediately whenever URLs are added, updated, or deleted, rather than waiting for periodic crawler discovery.

## Participating Search Engines

- Microsoft Bing (which also feeds ChatGPT Search)
- Yandex
- Naver
- Seznam.cz
- Yep

Submitting to `https://api.indexnow.org/indexnow` shares the ping across all participating engines automatically. (Google does not currently participate in IndexNow; see [Google Search Console and Analytics](google.md) for Google Search Console indexing.)

## Setup

1. **Generate a key**: Create an 8–128 character hexadecimal (or `[a-zA-Z0-9-]`) key, e.g. via `openssl rand -hex 16`.
2. **Host the key file**: Serve `<key>.txt` at the site root (`https://example.com/<key>.txt`) with `Content-Type: text/plain` and body containing only `<key>`.
   - Note: This key file is separate from `BingSiteAuth.xml`, which is used only for one-time ownership verification in [Bing Webmaster Tools](bing.md).
3. **Submit URLs**: After deploying changes, send a `POST` request to `https://api.indexnow.org/indexnow`:

```json
{
  "host": "example.com",
  "key": "<your-key>",
  "keyLocation": "https://example.com/<your-key>.txt",
  "urlList": [
    "https://example.com/",
    "https://example.com/pricing/"
  ]
}
```

Up to 10,000 URLs can be sent in a single `POST` request; an HTTP `200` or `202` response confirms receipt.
