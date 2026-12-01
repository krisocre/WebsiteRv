# ReviewsBoost Canadian search work

## Search evidence

The latest available Search Console performance export was downloaded on 24 November 2026. Its daily rows cover 2 September through 22 November. Over that period the Canada country row had 52 clicks, 2,010 impressions, 2.59% CTR and an average position of 15.01. The unfiltered site totals were 71 clicks and 2,903 impressions.

| Unfiltered Search Console row | Clicks | Impressions | Average position |
| --- | ---: | ---: | ---: |
| Query: online reputation management toronto | 0 | 74 | 24.28 |
| Query: google review removal service | 0 | 28 | 16.75 |
| Query: reputation management for psychotherapy clinics | 0 | 8 | 16.88 |
| Query: tree service online reputation management service | 0 | 16 | 68.31 |
| Page: Canadian removal pricing | 4 | 242 | 25.62 |
| Page: online reputation management | 2 | 281 | 33.75 |
| Page: French service | 1 | 29 | 18.41 |
| Page: Google review policy | 4 | 347 | 9.20 |
| Page: Google review rating calculator | 1 | 314 | 9.03 |
| Page: fake-review statistics | 1 | 246 | 7.79 |

The export does not join country, query and landing page. Treat the industry queries as small content tests. Compare equivalent Canadian search windows and wait for a meaningful impression count before drawing conclusions about CTR. [Search Console performance guidance](https://support.google.com/webmasters/answer/17010961)

In the unfiltered device view, mobile accounted for 40 clicks on 1,091 impressions. Desktop accounted for 31 clicks on 1,792 impressions. Treat mobile access to the calculator result, checker recommendation and assessment form as part of the search landing-page check.

The 26 November coverage export lists 77 recent URLs under “Crawled – currently not indexed.” None match an entry in the production sitemap. Many are research downloads. The live checks found all 49 current sitemap URLs returning HTTP 200 with self-canonicals. The live `/index.html` and `/blog` aliases return 200 with canonicals to the root and `/blog.html`. Five retired pages for platforms other than Google return HTTP 404 and are absent from the sitemap. Edge redirects can consolidate the two aliases later if hosting access is available.

A cold-cache Chrome mobile sample checked the four live buying entry points at 390 × 844, with a 4× CPU slowdown, 150 ms network latency and approximately 1.6 Mbps download speed. Observed largest paints were 2.10 s on the homepage, 1.34 s on Canadian pricing, 1.36 s on Toronto reputation management and 1.76 s on the French service page. None had horizontal overflow or an observed layout shift during that sample. The PageSpeed Insights API returned a quota error. Treat these values as one local lab run. No real-user Core Web Vitals were verified. [PageSpeed Insights methodology](https://developers.google.com/speed/docs/insights/v5/about)

## Releases and outreach

- Field Notes published a review-evidence redaction checklist and a French QR-code handoff for business owners changing providers. The live pages, URLs, feed and sitemap were verified. [Field Notes](https://reviewsboost-field-notes.piledmotor16.chatgpt.site/)
- The main-site changes passed the isolated build, technical SEO audit and browser checks. Commits `13a663e` and `5a34025` add the psychotherapy and tree-service guides and strengthen the Toronto and French service pages. Commit `d92ba32` adds the review-reply moderation workflow. Commit `162a36a` prevents temporary image overflow on the payment verification guide. Commit `b52fd21` improves first steps for restaurants, auto repair shops and renovation contractors.
- The available GitHub account can read the production repository. Its push to production returned HTTP 403. The commits are available for repository-owner review in [pull request 1](https://github.com/krisocre/WebsiteRv/pull/1). The new guides remain pending publication on the main domain until that pull request is merged and production checks pass.
- Nine other referral pages checked pointed to working ReviewsBoost URLs. Montreal Times sends review-bombing readers to the rating-resilience study. Commit `51cc094` connects the study’s interpretation to the existing incident worksheet and leaves the dataset unchanged. DesignRush and Capterra show outdated offers. Both received correction requests through official channels. [DesignRush profile](https://www.designrush.com/agency/profile/reviewsboost) · [Capterra pricing](https://www.capterra.com/p/10183257/ReviewsBoost/pricing/)
- Commit `dbf8032` clarifies that the Google policy guide covers Maps and Search reviews and updates the staff invitation checklist. The statistics page now offers the reporting route near the opening figures. The dataset and figures remain intact.
- Commit `77c6f3a` adds a French guide for Québec managers handling a review about the wrong branch. The removal checker now sends genuine complaints to the reply workflow. Shared rating estimates open at the calculation result and its next step. Updated commercial resources and the new guides are wired into the relevant sections, sitemap and feed.
- Réseau accès PME confirmed a French training proposal is under review. It links to the Field Notes QR handoff guide and offers a reusable exercise for Québec business advisers. [Training program](https://eequebec.com/accespme/)
- The homepage HTML SHA-256 remained `E313BE1E590DD1D37F858E2A1D0A2ECA264C079BA0C44E0085E852B62A45A79A`.
- The [submission register](BLOG-AND-SUBMISSION-REGISTER.md#30-november-seo-sprint-outreach-and-publications) contains the editor, library and training outreach, the complimentary-placement follow-up and the DesignRush correction request.

## Measure qualified demand

1. After the main-site release, verify the new pages in the sitemap and inspect the three new guides, Toronto and French service pages, and pricing and refund pages in the verified Search Console property. The live pricing and terms already show CAD $45 and $95, although public search snapshots displayed obsolete rates. [ReviewsBoost Search Console](https://search.google.com/search-console?resource_id=sc-domain%3Areviewsboost.ca) · [URL Inspection guidance](https://support.google.com/webmasters/answer/9012289)
2. Compare 28-day Web search windows filtered to Canada. Record clicks and impressions for the exact landing pages. Check removal service and fees, Toronto reputation management, French removal queries and the two new industry guides separately.
3. Compare saved, qualified assessments and paid orders over the same periods. A qualified assessment identifies a Canadian business and a concrete review or reputation question. Keep paid ads and referral traffic separate. A saved enquiry can be counted without treating a click, consent-denied visit or unconfirmed submission as a customer.
4. Track publisher replies, editorial commitments, published resources and identifiable referral enquiries. Ask for the cost and audience of paid opportunities before assessing value. The observed counts should guide whether to expand each topic or placement.

Use the existing lead spreadsheet’s qualifying stages. For each reporting window record saved organic Google leads, how many reached Qualified and how many reached Paid. Keep the cohort of pre-release leads separate when they convert later. Report suppressed and ambiguous source visits as unknown. Avoid collecting individual search terms, review text or customer information in the search scorecard. Browser and submission fixtures passed without writing test leads to production.

## Follow-up once the new guides return HTTP 200

| Search intention | Page to track | First distribution opportunity |
| --- | --- | --- |
| Toronto owner comparing reputation and single-review services | `/online-reputation-management.html` | Share the new owner comparison only in responses to Canadian editorial and business training contacts already recorded. |
| Québec manager handling a review about another branch | `/signalement-avis-google-quebec.html` | Use the live guide as a second resource if Réseau accès PME accepts the workshop. |
| Clinic manager choosing whether to reply, flag or leave a review | `/google-reviews-psychotherapy-clinics.html` | Consider an educational resource submission to [OAMHP](https://oamhp.ca/membership-resources-new/) or the [Build Your Private Practice media team](https://www.buildyourprivatepractice.ca/media/). Confirm current submission criteria and avoid any suggestion of professional endorsement. |
| Owner pricing help for one or more eligible reviews | `/google-review-removal-cost-canada.html` | Verify the current CAD fees in search and in both directory correction threads. Compare the paid service page and price calculator by visits followed by qualified enquiries. |

Keep new English and French resources tied to a distinct task an owner can do. ReviewsBoost’s priority is the team workflow. Research-only topics that require deeper evidence belong with the separate research brand. Measure existing pages and update them before expanding to more sectors or creating local pages.

## Closing verification

On 1 December at 00:31 Toronto time, both Field Notes posts returned HTTP 200. The live ReviewsBoost sitemap still had 49 URLs. Pull request 1 was open and mergeable at `77c6f3a`, with 52 proposed sitemap URLs and 38 RSS entries. The three main-site guides still awaited publication. The homepage SHA-256 matched the start of the sprint.

All 12 outbound emails were verified in Gmail Sent. No delivery failures or new human replies were found in the sprint mailbox check. Réseau accès PME confirmed its workshop proposal was under review. The two Capterra messages received automated responses. Publisher acceptances and directory corrections remain pending. Spend was CA$0.
