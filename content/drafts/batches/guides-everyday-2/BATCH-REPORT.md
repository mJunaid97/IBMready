# Batch report: guides-everyday-2 (prevention and self-care guides)

## Finished (10 guides, all through the independent second pass; `check_batch.py` ends with `ok`)

| Guide | Sentences | Supported | Textbook | Unsupported (edited or removed) | Wrong |
| --- | --- | --- | --- | --- | --- |
| lower-blood-pressure-with-lifestyle-changes | 30 | 22 | 1 | 7 | 0 |
| being-active-with-a-long-term-health-condition | 23 | 14 | 1 | 8 | 0 |
| eating-well-with-type-2-diabetes | 28 | 19 | 0 | 8 | 1 |
| diabetes-foot-care-daily-checks-and-annual-review | 28 | 15 | 0 | 13 | 0 |
| sun-safety-and-checking-your-skin | 29 | 22 | 0 | 7 | 0 |
| preventing-food-poisoning-at-home-the-four-cs | 25 | 14 | 0 | 11 | 0 |
| looking-after-your-teeth-and-gums | 27 | 20 | 0 | 7 | 0 |
| protecting-your-hearing-from-loud-noise | 28 | 20 | 0 | 8 | 0 |
| eye-tests-who-gets-a-free-nhs-sight-test | 27 | 20 | 0 | 7 | 0 |
| how-to-read-food-labels-traffic-lights-and-salt | 22 | 20 | 0 | 2 | 0 |

Across 267 first-pass sentences the second pass found 80 unsupported and 1 wrong (about 30%). Every one was edited to what the re-retrieved text supports or removed; the published text is the corrected text. Per-sentence classifications and replacements are in `reports/`; first-pass ledgers are in `ledgers/`.

## Dropped

* Healthy ageing (muscles and bones): already covered by the activity, falls and bone-health guides.
* Cutting down on alcohol: the alcohol-units guide already has a section on this.
* Heart-healthy eating: overlaps the cholesterol, Eatwell and new blood pressure guides.

## Things a reviewer should look at

* **Length.** The guides are 280 to 480 words of body text, below the 700 to 1,000 target in `guides.md` (the compiler accepts them). Searches return summaries, so each topic supported only 22 to 30 sentences. I preferred short and verified over padded.
* **Searches.** About 105 of 200 were used (36 first pass, about 68 second pass, counts self-reported by the checkers). The remaining budget was not spent, so fewer guides were produced than the 10 to 12 aimed for in a tight session; this was the main shortfall.
* **Evidence quality.** The search tool returns blended summaries, not page text. Several claims rest on NHS trust leaflets, which are named as such in the text. The checkers flagged: NHS glaucoma and diagnosis page claims (eye guide) confirmed through the diagnosis page and trust pages; salt label thresholds (labels guide) confirmed through the NHS food-labels page; the ABCDE checklist (sun guide) comes from Cancer Research UK and a hospital page, not nhs.uk; free-test eligibility details (eye guide) are softened to "the NHS page gives the details".
* **Textbook sentences.** Three, each signposting only (call 999 in an emergency).
* **England/Scotland.** NHS inform is Scottish; sentences drawing on it say so where it matters (eye tests, dental recall). Free sight test and dental eligibility are England only.
* **Existing site pages.** No contradictions found with existing pages. The blood pressure guide overlaps `high-blood-pressure-what-happens-next` by design (lifestyle only).
* No interactions-record or alias issues. No files outside this directory were changed.

---

# Round 2 (8 more guides, same batch id, written 2026-12-08)

The ten guides above were merged into `content/blog/`; this fragment holds eight new slugs only. Same protocol: first pass from retrieved text with ledgers, then independent second-pass subagents that re-retrieved and classified every sentence (`reports/`). `check_batch.py` ends with `ok`.

| Guide | Sentences | Supported | Textbook | Unsupported (edited or removed) | Wrong |
| --- | --- | --- | --- | --- | --- |
| nhs-health-check-who-is-invited-and-what-it-covers | 25 | 14 | 0 | 11 | 0 |
| preventing-type-2-diabetes-prediabetes-and-nhs-support | 23 | 11 | 0 | 11 | 1 |
| adult-vaccinations-on-the-nhs-who-is-offered-which | 22 | 15 | 1 | 6 | 0 |
| constipation-what-helps-and-when-to-see-a-gp | 22 | 13 | 1 | 8 | 0 |
| drinking-enough-hydration-and-dehydration | 24 | 17 | 0 | 7 | 0 |
| staying-warm-and-well-in-cold-weather | 21 | 12 | 0 | 9 | 0 |
| losing-weight-what-the-nhs-suggests | 19 | 11 | 0 | 8 | 0 |
| sugar-free-sugars-labels-and-tooth-decay | 21 | 17 | 0 | 4 | 0 |

Of 177 first-pass sentences, 64 were unsupported and 1 wrong (about 37%); all were edited to what the re-checked sources support, or removed.

## Reviewer notes

* **Length.** Bodies are about 250 to 380 words, short of the 700 to 1,000 target; unsupported detail was cut rather than padded. The compiler accepts them.
* **Self-referral claim corrected.** The first draft said people could self-refer to the NHS Diabetes Prevention Programme after a Diabetes UK risk assessment. The checker found NHS England allows self-referral only for people with a history of gestational diabetes; the text now says so. The programme length is stated as about nine months.
* **Vaccination eligibility changes.** Shingles and RSV rules changed in 2025 to 2026 and the national nhs.uk vaccine pages were seen only through search summaries; the guide points readers to the NHS pages for current eligibility. Worth a human re-check against nhs.uk before publishing.
* **Cold weather.** The 18°C advice is attributed to NHS Inform with "ideally"; NHS 111 Wales says healthy adults under 65 can keep homes cooler. Hypothermia is described by NHS Inform as a medical emergency; the guide gives NHS 111 for worry about hypothermia and 999 for life-threatening emergencies. I hand-edited the summary sentence to say "NHS Inform" and "ideally" to match the corrected key point (a manual change after the second pass, narrower than the checked claim).
* **Weight loss.** NICE tier and medicine statements rest on NICE quality standard and guideline summaries, not the full NG246 text; the checker cut local-ICB detail it could not retrieve.
* **Structure edit.** In the diabetes prevention guide the first two sections were merged because removals left the first too short.
* **Searches.** About 170 of 200 used in total across both rounds (round 2: 16 first pass, about 50 second pass; counts self-reported by the checkers).
* **Dropped topics.** Handwashing and a rewrite of healthy ageing were not attempted (the latter overlaps existing falls, bone-health and activity guides).

---

# Round 3 (2 more guides, written 2026-12-09)

Added to the same fragment (it now holds 10 new slugs: the 8 above plus these two). Same two-pass protocol; `check_batch.py` ends with `ok`.

| Guide | Sentences | Supported | Textbook | Unsupported (edited or removed) | Wrong |
| --- | --- | --- | --- | --- | --- |
| how-to-wash-your-hands-and-when-it-matters | 20 | 13 | 0 | 7 | 0 |
| reducing-the-risk-of-dementia-what-the-nhs-says | 20 | 17 | 0 | 3 | 0 |

* Hand washing: NHS wording on why washing removes germs was not visible in retrieved text, so it is stated as a general fact; the gel-does-not-work-on-norovirus point is confirmed by GOV.UK and the UKHSA blog.
* Dementia risk: the "4 in 10" figure is attributed to the NHS prevention page and flagged as an estimate; the checker removed a "see a GP" sentence for lack of an NHS source. I hand-softened two sentences by dropping "good evidence", which the checker could not find verbatim (a manual change after the second pass, narrower than the checked claim). Sensitive topic: wording is non-blaming and says nothing guarantees prevention.
* Searches: about 187 of 200 used in total (round 3: 4 first pass, 13 second pass). The rest is left unspent on purpose.

---

# Round 4 (1 more guide, written 2026-12-09)

* **5-a-day-what-counts-as-a-portion** (21 sentences: 18 supported, 3 unsupported, of which 2 edited and 1 removed; 0 wrong). Added to the same fragment (now 11 new slugs). The checker flagged that the British Heart Foundation link between the 400g target and lower disease risk rests on a search summary, not verbatim text.
* Searches: about 196 of 200 used in total. The budget is now spent; no further guides were started.

---

# Round 5 (1 more guide, written 2026-12-24)

* **carbon-monoxide-poisoning-signs-and-prevention** (19 sentences: 10 supported, 9 unsupported and edited, 0 wrong). Added to the same fragment (now 12 new slugs). Only 4 second-pass searches were available, so the checker worked from search summaries and cut or re-attributed anything it could not see: the NHS-attributed alarm and servicing advice now credits UKHSA and the HSE, and the "24 hours a day" claim for NHS 111 was dropped. After the checker's edits I removed one duplicate sentence (the NHS 111 route appeared twice). The 46 per cent alarm figure is confirmed as UKHSA's 2020 figure, but its source survey was not. Worth a human re-check against the live NHS carbon monoxide page, which was seen only via summary.
* Searches: the 200-search budget is now spent (about 200 by my count and the checkers' self-reports). No further guides were started.
