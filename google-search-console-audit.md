# Google Search Console Audit

## Access and baseline
- Confirm property scope, permissions, export date and target markets. Prefer a verified domain property for full coverage if authorised.
- Export Performance data for comparable date ranges, same search type and filters. Record seasonality, campaigns and known releases.
- Separate brand/non-brand query analysis only with a documented matching rule. Do not treat averages as exact rank tracking.

## Review sequence
| Report | Check | Action |
|---|---|---|
| Performance | Clicks, impressions, CTR and average position by page/query/device/country | Identify affected segments; investigate rather than attributing automatically |
| Page indexing | Intentional and unexpected exclusions | Sample priority URLs and classify causes |
| URL inspection | Stored and live data, chosen canonical, accessibility | Separate current live behaviour from previously crawled state |
| Sitemaps | Submission and processing status | Check eligible preferred URLs at source |
| Crawl stats | Unusual response errors or crawl changes where available | Compare with hosting logs/releases |
| Core Web Vitals | Template groups and device issues | Find representative URLs and investigate field data |
| Security and manual actions | Reported issues | Escalate to authorised owner |
| Links | Sample links and top linked pages | Investigate discoverability; report limitations |

## Interpretation
CTR = clicks / impressions when impressions > 0. Changes in position may reflect query mix, device or geography. Compare equivalent periods; a drop after a change does not alone establish causation. Not every exclusion is an error.

## Monthly record
| Metric | Current range | Previous comparable range | Absolute change | Context |
|---|---|---|---|---|
| Clicks | | | | |
| Impressions | | | | |
| CTR | | | | |
| Average position | | | | |
| Priority pages indexed (sample) | | | | |

References: [URL Inspection](https://support.google.com/webmasters/answer/12482179), [Page indexing report](https://support.google.com/webmasters/answer/7440203), [Search Console](https://search.google.com/search-console/).
