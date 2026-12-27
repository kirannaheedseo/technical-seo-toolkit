# Crawlability and Indexation: Diagnostic Guide

Use alongside the existing [audit checklist](technical-seo-audit-checklist.md).

## Establish the intended index
Export the canonical service, category and article URLs from the CMS. Classify each as intended for search, intentionally excluded or retired. Compare against sitemap, crawler and Search Console data; each source has different coverage.

## Diagnostic sequence
1. Inspect representative URLs in Search Console; distinguish Google's stored evidence from the live test.
2. Request the URL and record HTTP status, final URL, robots headers, HTML canonical and meta robots.
3. Check robots.txt access for the specific path, rendering and required assets.
4. Compare rendered main content, links and canonical with initial HTML.
5. Confirm discovery through meaningful internal links and the sitemap. Compare declared and Google-selected canonical.
6. Verify changes after deployment; request indexing for a small set of important changed URLs if appropriate. Monitor rather than repeatedly requesting indexing.

| Observation | Investigation | Validation |
|---|---|---|
| Blocked by robots.txt | Intentional rule? Does it affect a service directory? | Retest access |
| Excluded by noindex | Check meta tag and X-Robots-Tag; confirm business intent | Verify live directive |
| Discovered, not indexed | Check discovery, server capacity and URL proliferation | Check crawl evidence over time |
| Crawled, not indexed | Evaluate content relevance, duplication and rendering; do not assume one cause | Inspect representative pages after changes |
| Duplicate, different canonical | Compare actual content, links, redirects and sitemap signals | Monitor selected canonical |
| Soft 404 | Check whether content is effectively missing despite a success status | Return honest status or restore useful content |

## Illustrative terminal checks
```sh
curl -sS -D - -o /dev/null https://example.com/services/
curl -sS -L -D - -o /dev/null --max-redirs 10 https://example.com/services/
curl -sS https://example.com/robots.txt
```
These inspect public endpoints only; they do not simulate Google's full rendering or prove index inclusion. Use a permitted site, limit request volumes.

References: [Technical requirements](https://developers.google.com/search/docs/essentials/technical), [URL Inspection](https://support.google.com/webmasters/answer/12482179), [Page indexing report](https://support.google.com/webmasters/answer/7440203).
