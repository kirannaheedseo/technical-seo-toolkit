# Core Web Vitals: Performance Investigation

| Metric | Good target | What to investigate |
|---|---:|---|
| LCP | ≤ 2.5 s | Server latency, hero resource discovery, rendering |
| INP | ≤ 200 ms | Event handlers, main-thread work, third-party scripts |
| CLS | ≤ 0.1 | Unexpected shifts, late inserts and unsized media |

Targets refer to the 75th percentile of field measurements, evaluated separately by device type. Lighthouse lab results are diagnostic, not a replacement for real-user data. INP requires actual interactions; Total Blocking Time is not the same metric.

## Workflow
- Select representative templates: home, service, article, category and lead form.
- Record URL, device, date, tool, test conditions and whether field data is URL-level, origin-level or unavailable.
- Use PageSpeed Insights and Chrome Performance to locate bottlenecks. Repeat comparable lab runs; report the median and variation.
- LCP: identify element; examine response time, resource load delay and render delay. Do not lazy-load the actual LCP image; prioritise only when measurement supports it.
- INP: reproduce slow interactions; examine long tasks, scripting and rendering. Break up work and remove redundant listeners or scripts where appropriate.
- CLS: reserve dimensions for images/embeds; avoid pushing visible content with banners; review font loading and dynamic elements.
- Test changes in staging, preserve analytics and forms, deploy and monitor field data over time.

## Recording template
| URL/template | Device | Metric | Baseline | After | Data source/window | Change | Verified |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## Example (illustrative, not client results)
A service page has a late-loading hero image: inspect the request waterfall first, confirm it is the LCP element, then test appropriate image sizing and discovery. Compare before/after under the same conditions; verify the visual layout and form.

References: [Web Vitals](https://web.dev/articles/vitals), [PageSpeed Insights](https://pagespeed.web.dev/).
