# Canonicalisation and Redirect Audit

## Decision table
| Situation | Candidate approach |
|---|---|
| Equivalent accessible URL variants | Consolidate signals around preferred canonical |
| Content moved permanently | Relevant 301/308 redirect |
| Temporary destination change | Appropriate temporary redirect, e.g. 302/307 |
| Permanently removed with no equivalent | Appropriate 404/410 rather than irrelevant redirect |
| Distinct pages with distinct search intent | Preserve independent indexable URLs where justified |

Canonical tags are signals, not commands. Align internal links, sitemap entries and redirects with the preferred URL; avoid contradictory directives.

## Audit procedure
1. Export URLs, status, redirect destinations, declared canonicals and internal links.
2. Group duplicate variants and review intended content at the final URL.
3. Identify loops, chains, unrelated destinations, errors or contradictory canonicals.
4. Design a source-to-target mapping; preserve meaningful query parameters when applicable.
5. Back up configurations and test staging before deployment.
6. Re-crawl every changed source and destination, validate key forms and monitor Google's selected canonical.

Illustrative HTML:
```html
<link rel="canonical" href="https://example.com/services/">
```
Use only on the intended duplicate/canonical set; never blanket-copy to unrelated pages.

| Source URL | Current status | Current destination | Proposed status | Proposed destination | Approved | Verified |
|---|---|---|---|---|---|---|
| | | | | | | |

Reference: [Redirects](https://developers.google.com/search/docs/crawling-indexing/301-redirects), [Canonicalisation](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls).
