# Technical SEO Audit Checklist

**Maintainer:** Kiran Naheed Akhtar  
**Version:** 1.0  
**Purpose:** A structured technical SEO audit framework for identifying, prioritising and resolving website optimisation issues.

---

## 1. Initial Website Assessment

- [ ] Confirm website domain and preferred URL format.
- [ ] Identify CMS, hosting and website technology.
- [ ] Define primary business objectives.
- [ ] Identify priority landing pages and conversion pages.
- [ ] Confirm Google Search Console access.
- [ ] Confirm Google Analytics 4 access.
- [ ] Record baseline organic traffic and search visibility.

## 2. Crawlability

- [ ] Verify robots.txt accessibility.
- [ ] Review robots.txt directives for unintended restrictions.
- [ ] Confirm important resources are accessible to search crawlers.
- [ ] Identify broken internal links.
- [ ] Identify redirect chains and loops.
- [ ] Identify unnecessary crawlable URL parameters.
- [ ] Review orphan pages using multiple discovery sources.
- [ ] Review Google Search Console Crawl Stats.
- [ ] Investigate recurring server response errors.

## 3. Indexation

- [ ] Review the Page Indexing report in Google Search Console.
- [ ] Inspect representative priority URLs.
- [ ] Identify unintended noindex directives.
- [ ] Investigate crawled but currently not indexed pages.
- [ ] Investigate discovered but currently not indexed pages.
- [ ] Review duplicate URL exclusion reasons.
- [ ] Verify important pages return HTTP 200 responses.
- [ ] Confirm indexing directives align with business requirements.
- [ ] Compare declared and Google-selected canonical URLs.

## 4. XML Sitemaps

- [ ] Confirm sitemap availability and valid XML formatting.
- [ ] Check sitemap submission in Search Console.
- [ ] Include preferred, indexable canonical URLs.
- [ ] Exclude redirected and broken URLs.
- [ ] Exclude intentionally non-indexable URLs.
- [ ] Check sitemap accuracy after website changes.
- [ ] Verify lastmod values reflect meaningful content updates.

## 5. Canonicalisation

- [ ] Review canonical tag implementation.
- [ ] Check canonicals across duplicate URL variations.
- [ ] Confirm canonical targets are accessible and suitable.
- [ ] Identify conflicting canonical and indexing signals.
- [ ] Check HTTP and HTTPS URL variations.
- [ ] Review www and non-www consistency.
- [ ] Review trailing slash and parameter variations.

## 6. Redirects and HTTP Status Codes

- [ ] Review permanent redirects for permanently moved content.
- [ ] Review temporary redirects for temporary changes.
- [ ] Identify and resolve redirect loops.
- [ ] Reduce unnecessary redirect chains.
- [ ] Review internal links pointing to redirected URLs.
- [ ] Investigate unexpected 404 and 410 responses.
- [ ] Investigate soft 404 reports.
- [ ] Investigate recurring 5xx server errors.

## 7. Core Web Vitals

### Recommended Good Thresholds

| Metric | Threshold |
| :--- | :--- |
| Largest Contentful Paint (LCP) | 2.5 seconds or less |
| Interaction to Next Paint (INP) | 200 milliseconds or less |
| Cumulative Layout Shift (CLS) | 0.1 or less |

Assess these metrics at the 75th percentile of real-user page loads, where sufficient field data is available.

- [ ] Review mobile and desktop field performance separately.
- [ ] Identify the LCP element.
- [ ] Investigate slow server responses.
- [ ] Review render-blocking resources.
- [ ] Identify long JavaScript tasks.
- [ ] Review excessive third-party scripts.
- [ ] Check image dimensions and layout stability.
- [ ] Verify loading behaviour of above-the-fold images.
- [ ] Review caching and asset compression.
- [ ] Validate improvements using comparable test conditions.

## 8. Mobile SEO

- [ ] Test representative pages on mobile devices.
- [ ] Verify responsive layouts.
- [ ] Check mobile navigation and important internal links.
- [ ] Verify primary content is accessible on mobile.
- [ ] Compare mobile and desktop metadata where applicable.
- [ ] Review intrusive overlays and interstitials.
- [ ] Check horizontal scrolling and layout overflow.

## 9. Site Architecture

- [ ] Review logical content hierarchy.
- [ ] Ensure important pages are internally linked.
- [ ] Identify unnecessarily complex URL structures.
- [ ] Review breadcrumb navigation where appropriate.
- [ ] Assess crawl depth in relation to page importance.
- [ ] Review pagination and faceted navigation where applicable.
- [ ] Verify navigation remains accessible to crawlers.

## 10. On-Page Technical Elements

- [ ] Review missing and duplicate title elements.
- [ ] Review missing and duplicate meta descriptions.
- [ ] Check heading hierarchy and descriptive headings.
- [ ] Verify meaningful alternative text for informative images.
- [ ] Review HTML metadata validity.
- [ ] Confirm primary content is available after rendering.
- [ ] Review hreflang implementation for multilingual sites.

## 11. Structured Data

- [ ] Identify relevant schema types.
- [ ] Ensure structured data reflects visible page content.
- [ ] Validate markup using Schema Markup Validator.
- [ ] Test supported rich result types using Google Rich Results Test.
- [ ] Resolve critical validation errors.
- [ ] Review conflicting or duplicate entity information.
- [ ] Confirm business information is accurate.
- [ ] Avoid misleading or fabricated structured data.

## 12. Security and Website Accessibility

- [ ] Verify HTTPS and certificate validity.
- [ ] Check mixed-content warnings.
- [ ] Review HTTP-to-HTTPS redirects.
- [ ] Check Search Console security issues.
- [ ] Review manual action notifications.
- [ ] Check important pages for accessibility barriers.
- [ ] Confirm confidential environments require authentication.

## 13. JavaScript SEO

- [ ] Compare initial HTML with rendered content.
- [ ] Verify JavaScript-generated internal links are crawlable.
- [ ] Confirm critical content is available after rendering.
- [ ] Review rendering errors in browser developer tools.
- [ ] Identify resources blocked from search crawlers.
- [ ] Test representative URLs using Search Console URL Inspection.

---

## Issue Documentation Template

| Field | Details |
| :--- | :--- |
| Issue ID | |
| Audit date | |
| Affected URL or template | |
| Issue description | |
| Evidence | |
| Affected URL count | |
| Severity | |
| Expected business impact | |
| Recommended fix | |
| Responsible person | |
| Implementation status | |
| Validation result | |

## Severity Framework

| Priority | Assessment |
| :--- | :--- |
| Critical | Important pages cannot be accessed or indexed |
| High | Broad or significant technical issues affecting priority pages |
| Medium | Technical improvements requiring planned implementation |
| Low | Minor maintenance and optimisation opportunities |

Prioritise according to affected page importance, issue scale, implementation risk and available evidence.

---

## Post-Implementation Validation

- [ ] Re-crawl affected URLs.
- [ ] Verify updated HTTP responses.
- [ ] Check indexing directives and canonicals.
- [ ] Confirm redirects reach their intended destinations.
- [ ] Revalidate structured data where applicable.
- [ ] Repeat performance measurements.
- [ ] Confirm conversion functionality remains operational.
- [ ] Record implementation dates.
- [ ] Monitor Search Console and analytics trends.
- [ ] Document unresolved issues and next steps.

---

## Important Considerations

- A sitemap does not guarantee indexing.
- Robots.txt controls crawling and is not a reliable method of preventing indexing.
- A noindex directive must be accessible to the crawler to be processed.
- Valid structured data does not guarantee rich results.
- Technical SEO improvements do not guarantee rankings or traffic growth.
- Recommendations should be supported by website-specific evidence.

## Official References

- [Google Search Technical Requirements](https://developers.google.com/search/docs/essentials/technical)
- [Google Crawling and Indexing](https://developers.google.com/search/docs/crawling-indexing)
- [Google Search Console](https://search.google.com/search-console/)
- [Core Web Vitals](https://web.dev/articles/vitals)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [Schema Markup Validator](https://validator.schema.org/)
- [Google Rich Results Test](https://search.google.com/test/rich-results)

---

## Maintainer

**Kiran Naheed Akhtar**

Technical SEO | AI Search & Digital Visibility | Marketing Automation

[LinkedIn](https://www.linkedin.com/in/kirannaheedseo) |
[Substack](https://kirannaheedakhtar.substack.com/) |
[Book a Consultation](https://calendly.com/kirannaheedakhtar)
