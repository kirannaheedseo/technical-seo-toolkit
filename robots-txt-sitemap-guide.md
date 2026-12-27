# Robots.txt and XML Sitemap Audit

## Robots.txt
Retrieve the file at the root of the relevant protocol/host. Inspect user-agent groups, allow/disallow patterns and sitemap declarations. Check production and staging separately.

Illustrative example only, not a configuration to deploy without review:
```text
User-agent: *
Disallow: /checkout/
Sitemap: https://example.com/sitemap.xml
```
A crawl restriction is not access control and does not reliably prevent indexing. For private content use authentication. A noindex directive must be visible to the crawler to be processed. Do not block required CSS/JS or revenue-critical URLs by accident.

## Sitemap
- Identify the CMS-generated or maintained sitemap and any index files.
- Compare listed URLs with intended indexable canonical pages.
- Check final status, canonical, robots directive, last modification accuracy and duplicates.
- Remove retired, redirected, non-indexable or inappropriate entries from the intended index sitemap.
- Submit the sitemap through Search Console and monitor processing. Submission is not an indexing guarantee.

Illustrative minimal XML:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://example.com/services/</loc></url>
</urlset>
```

## Validation and rollback
Back up existing settings, agree scope with owner, test representative URLs after changes, document previous and new directives and re-check Search Console. Do not remove staging authentication when publishing unrelated updates.

References: [Robots introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro), [Sitemaps overview](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview), [Noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing).
