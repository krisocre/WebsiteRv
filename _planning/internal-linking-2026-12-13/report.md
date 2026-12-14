# ReviewsBoost internal linking audit and implementation

13 December 2026 · Local changes prepared for publication

The practical question for a business owner is often narrower than “how do I remove a review?” A manager may have two reviews stemming from one appointment, a review about the wrong location, or an invoice covering several reported posts. The revised articles link at that decision to the relevant evidence, tool, or paid service. The homepage already received a link from every other indexable page.

## Results

| Measure | Before | After |
| --- | ---: | ---: |
| Internal link occurrences across public HTML source pages | 2,094 | 2,250 |
| Cross-page links between the 52 indexable pages | 1,471 | 1,627 |
| Cross-page links in main content | 439 | 595 |
| Distinct pairs of linking and receiving pages | 757 | 881 |
| Pages linked by only one or two other indexable pages | 12 | 0 |
| Orphan indexable pages | 0 | 0 |
| Furthest indexable page from the homepage | 2 clicks | 2 clicks |
| Homepage incoming links, including section links | 302 | 320 |
| Homepage incoming links in main content | 52 | 70 |
| Pages linking to the homepage from main content | 33 | 36 |

**156 net new contextual links** were added. Comparing exact destinations, 157 occurrences were gained and one existing FAQ link was retargeted to a more precise section. Ten new links lead to the homepage assessment, seven introduce the homepage service, and one leads to homepage pricing.

The crawl covered 56 public HTML files and 13 section shortcuts that serve the homepage template, for 69 public routes. The 56 include 52 indexable pages, three legacy entry points and the custom 404 document. The inventory counts the shared homepage once. Same-page anchors, files and downloads count in the first row. Cross-page metrics count links between distinct indexable pages, group fragments under their page, and exclude links to downloads. Main content excludes navigation, forms, breadcrumbs, tables of contents and author boxes. Before counts use the actual working copy at the start of this request, including previously prepared edits.

## Commercial destinations

Counts come from all other indexable pages. A link from an article to a pricing or assessment section on the homepage counts towards the homepage.

| Destination | Incoming links before | Incoming links after | Distinct sources before | Distinct sources after | Main-content links after |
| --- | ---: | ---: | ---: | ---: | ---: |
| Canadian Google review removal homepage | 302 | 320 | 51 | 51 | 70 |
| Online reputation management | 151 | 151 | 49 | 49 | 21 |
| Canadian pricing guide and fee calculator | 66 | 69 | 34 | 34 | 48 |
| How paid review removal works | 23 | 25 | 20 | 22 | 25 |
| French Canadian removal service | 8 | 9 | 5 | 5 | 7 |

## Reader paths

| Owner’s question | Where the links now lead |
| --- | --- |
| Should I report this myself or hire help? | The Playbook and company page introduce the Canadian service. The paid-work guide connects the written quote to the fee calculator and the success-fee confirmation guide. |
| What if a competitor wrote the review or several reviews arrived together? | Incident guides connect to the evidence checklist, reporting and appeals, decision-by-review pricing, and the free assessment. The competitor guide gained links from nine additional pages. |
| What can staff say about a customer or patient? | Practice-specific articles connect to staff-name research, response examples, and guidance for handling sensitive or threatening reviews. |
| Could the review belong to another branch? | The Montréal service-area entry links to the French guide. Its related reading identifies English-language resources for receipt links, branch handoffs and location mismatches. |
| Is my rating calculator or review widget showing the full picture? | Research articles connect to the relevant rating calculator, widget limits and missing-review troubleshooting. Methods, citations and free research downloads are preserved. |

Existing related-reading sections were retained where useful. Articles that lacked one received a compact list using their existing typography. Relevant sector and service-area pages were used as they exist, including dental and veterinary clinics, mechanics, restaurants, trades, Québec and the existing Canadian service area. No new city or industry landing pages were required.

## Validation and remaining issues

- All 52 live sitemap destinations returned HTTP 200, were allowed in robots.txt, declared a matching canonical, and permitted indexing. The local and live sitemaps list the same addresses. Actual Google index coverage requires Search Console.
- All newly targeted URLs and fragments resolved locally and on production. The 71 distinct destinations span 41 existing pages and include 40 deep links. No links to retired pages, unnecessary redirects, noncanonical hosts, hidden targets or internal nofollow attributes were found in the indexable-page graph.
- The previous live crawl identified one Cloudflare-generated email-protection 404 in a sample on the QR-code guide. The live page still exposes the masked address. The correction was already present in the starting local copy. This pass found zero additional broken internal links. Historical retired URLs have no incoming links from the current site.
- The homepage file matched the baseline byte for byte. Every changed page retained its head, forms, scripts, external links and embedded frames. All additions use ordinary HTML anchors. The CSS, sitemap and URL structure were preserved.
- The SEO audit, isolated build, commercial SEO suite, homepage suite, Playbook navigation, guided checker, consent and conversion tests, synthetic enquiry flow and 65 unit tests passed. Desktop and mobile checks covered keyboard navigation and viewing related articles without JavaScript. The six research generators were checked in isolation and the downloadable code archive matches its source files. No live lead was submitted.
- Nothing was deployed. After publication and recrawling, compare Canadian Search Console traffic to the service and pricing pages, assessment starts from organic guide visits, and qualified organic leads that become paid orders. Use comparable queries, devices and positions over equal 28-day periods. Page and link counts alone do not establish an increase in sales.

## All files changed

46 HTML pages, six generator files and one downloadable research-code archive changed in this pass.

### HTML pages

- [about.html](../../about.html)
- [blog.html](../../blog.html)
- [confirm-google-review-removal-before-payment.html](../../confirm-google-review-removal-before-payment.html)
- [fake-google-reviews-restaurants.html](../../fake-google-reviews-restaurants.html)
- [fake-review-statistics.html](../../fake-review-statistics.html)
- [get-more-google-reviews.html](../../get-more-google-reviews.html)
- [google-fake-business-profile-statistics.html](../../google-fake-business-profile-statistics.html)
- [google-review-after-customer-refund.html](../../google-review-after-customer-refund.html)
- [google-review-appeal-builder.html](../../google-review-appeal-builder.html)
- [google-review-bombing-after-social-media-post.html](../../google-review-bombing-after-social-media-post.html)
- [google-review-calculator.html](../../google-review-calculator.html)
- [google-review-extortion-canada-data-study.html](../../google-review-extortion-canada-data-study.html)
- [google-review-from-a-competitor.html](../../google-review-from-a-competitor.html)
- [google-review-link-qr-code.html](../../google-review-link-qr-code.html)
- [google-review-policy-canada.html](../../google-review-policy-canada.html)
- [google-review-rating-resilience-study.html](../../google-review-rating-resilience-study.html)
- [google-review-removal-auto-repair-shops.html](../../google-review-removal-auto-repair-shops.html)
- [google-review-removal-checker.html](../../google-review-removal-checker.html)
- [google-review-removal-cost-canada.html](../../google-review-removal-cost-canada.html)
- [google-review-removal-dental-clinics.html](../../google-review-removal-dental-clinics.html)
- [google-review-removal-language-study.html](../../google-review-removal-language-study.html)
- [google-review-removal-optometry-clinics.html](../../google-review-removal-optometry-clinics.html)
- [google-review-removal-real-estate-agents.html](../../google-review-removal-real-estate-agents.html)
- [google-review-removal-renovation-contractors.html](../../google-review-removal-renovation-contractors.html)
- [google-review-removal-time-study.html](../../google-review-removal-time-study.html)
- [google-review-removal-veterinary-clinics.html](../../google-review-removal-veterinary-clinics.html)
- [google-review-removal-worth-it-hotels.html](../../google-review-removal-worth-it-hotels.html)
- [google-review-replies-removal-bias-study.html](../../google-review-replies-removal-bias-study.html)
- [google-review-sentiment-preprocessing-study.html](../../google-review-sentiment-preprocessing-study.html)
- [google-review-widget-coverage-study.html](../../google-review-widget-coverage-study.html)
- [google-review-wrong-business.html](../../google-review-wrong-business.html)
- [google-reviews-faq.html](../../google-reviews-faq.html)
- [google-reviews-not-showing.html](../../google-reviews-not-showing.html)
- [google-reviews-psychotherapy-clinics.html](../../google-reviews-psychotherapy-clinics.html)
- [google-reviews-staff-names-study.html](../../google-reviews-staff-names-study.html)
- [google-reviews-tree-service-crews.html](../../google-reviews-tree-service-crews.html)
- [one-star-google-review-no-text.html](../../one-star-google-review-no-text.html)
- [online-reputation-management.html](../../online-reputation-management.html)
- [paid-google-review-removal.html](../../paid-google-review-removal.html)
- [remove-fake-google-review.html](../../remove-fake-google-review.html)
- [report-false-google-reviews-moving-companies.html](../../report-false-google-reviews-moving-companies.html)
- [respond-to-google-reviews.html](../../respond-to-google-reviews.html)
- [signalement-avis-google-quebec.html](../../signalement-avis-google-quebec.html)
- [suppression-avis-google.html](../../suppression-avis-google.html)
- [threatening-google-review.html](../../threatening-google-review.html)
- [two-google-reviews-one-visit.html](../../two-google-reviews-one-visit.html)

### Generators and download

- [build-google-extortion-article.py](../../build-google-extortion-article.py)
- [build-google-maps-language-article.py](../../build-google-maps-language-article.py)
- [build-google-removal-time-article.py](../../build-google-removal-time-article.py)
- [build-google-reply-article.py](../../build-google-reply-article.py)
- [build-google-review-coverage-article.py](../../build-google-review-coverage-article.py)
- [build-google-staff-name-article.py](../../build-google-staff-name-article.py)
- [reviewsboost-research-code.zip](../../reviewsboost-research-code.zip)


### Audit files

- [Report](report.md)
- [All 52 indexable pages with incoming links and click depth, before and after](page-comparison.csv)
- [Full internal link inventory, grouped by page, href, anchor text and placement](link-inventory.csv)
- [Changed destinations, including anchor text and per-page occurrence changes](changed-destinations.csv)
