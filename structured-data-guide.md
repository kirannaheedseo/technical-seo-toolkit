# Structured Data Validation Guide

## Choose markup intentionally
- Organisation: consistent identity, verified contact and official links.
- LocalBusiness: an appropriate subtype for applicable businesses; use accurate business/location information.
- BreadcrumbList: reflect meaningful page hierarchy.
- Article: only for suitable articles, with accurate visible authorship and dates.

Schema.org vocabulary and Google's supported rich-result features are not identical. Valid syntax does not guarantee a rich result.

## Illustrative organisation JSON-LD (fictional placeholder)
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://example.com/#organization",
  "name": "Example Company",
  "url": "https://example.com/"
}
</script>
```
Replace with verified information; do not publish a fabricated organisation or rating.

## Audit workflow
1. Inventory existing markup across page templates and SEO plugins.
2. Check entity IDs and conflicting duplicate information.
3. Confirm claims match visible content; omit unsupported ratings, reviews and credentials.
4. Test syntax in Schema Markup Validator and eligible Google features in Rich Results Test.
5. Fix relevant errors; evaluate warnings against real requirements.
6. After deployment, test rendered pages and review Search Console enhancement reports where applicable.

References: [Schema.org](https://schema.org/), [Google structured data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data), [Rich Results Test](https://search.google.com/test/rich-results).
