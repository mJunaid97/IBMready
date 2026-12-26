# Changelog

## v1.14.1 — 2026-12-26

Amounts that v1.14.0 missed.

- Interaction notes on the amlodipine, atorvastatin, rosuvastatin and paracetamol pages keep their warnings but no longer give numbers.
- Half-life rows no longer give dosing intervals.

## v1.14.0 — 2026-12-26

No amounts on medicine pages.

- Strengths and dose intervals removed from 38 medicine pages. Form fields keep the form names only.
- Paracetamol: the daily maximum and overdose figures are gone; the page says never to take more than the pack or prescriber says, and keeps the emergency advice.
- Aspirin: in a suspected heart attack, call 999, then chew it unless allergic or told not to.
- Methotrexate's once-a-week warning, lab cut-offs and monitoring intervals are unchanged.

## v1.13.1 — 2026-12-24

Safety corrections.

- Apixaban and warfarin pages, and the two guides that mention it: a blow to the head now means A&E or 999 (Cambridge University Hospitals leaflets). The NHS medicine pages give NHS 111, so clinical review is still wanted.
- Chlorphenamine: cautions now include recent MAOI use, epilepsy and the other conditions the NHS lists.
- Cetirizine: removed "once a day", which the NHS does not say for children aged 6 to 11.

## v1.13.0 — 2026-12-24

16 more medicines and 18 deeper pages: 138 medicines in all.

- New: colchicine, febuxostat, tranexamic acid, mefenamic acid, adrenaline, prochlorperazine, betahistine, ispaghula husk, clotrimazole, terbinafine, mebendazole, permethrin, levonorgestrel, hydroxocobalamin, solifenacin, chloramphenicol.
- Articles added or extended on 18 pages; every medicine except the two scan agents now has one.
- Zopiclone: serious side effects now include breathing difficulty, hallucinations and suicidal thoughts, with their routes.
- Two-pass checked against search summaries. Source-verified, not clinically reviewed.

## v1.12.0 — 2026-12-22

24 more medicines: 122 in all.

- Blood pressure and heart: indapamide, bendroflumethiazide, doxazosin, atenolol, isosorbide mononitrate.
- Infection and steroids: phenoxymethylpenicillin, cefalexin, ciprofloxacin, hydrocortisone.
- Diabetes, thyroid, lungs: sitagliptin, linagliptin, carbimazole, tiotropium.
- Supplements and contraception: ferrous fumarate, folic acid, colecalciferol, desogestrel.
- Bladder, eye, gut, sleep, pain and sickness: oxybutynin, mirabegron, latanoprost, hyoscine butylbromide, melatonin, nefopam, cyclizine.
- Every page went through the two-pass source check against search summaries. Source-verified, not clinically reviewed.
- For review: where NHS pages disagree on 999 or 111, or on pregnancy and breastfeeding, the pages give the more urgent route or state both.

## v1.11.0 — 2026-12-22

More medicines and more depth.

- 11 new medicine pages (rivaroxaban, edoxaban, dabigatran, candesartan, escitalopram, paroxetine, trazodone, famotidine, senna, macrogol, mebeverine), with four new drug classes: 98 medicines in all.
- In-depth articles added to 12 medicine pages that had none (alendronate, allopurinol, azithromycin, beclometasone, clarithromycin, clopidogrel, furosemide, glyceryl trinitrate, inhaled corticosteroids, insulin, metoprolol, rosuvastatin).
- 13 new medicine guides, including prednisolone, omeprazole, beta blockers, clopidogrel, GTN spray, furosemide, insulin, alendronic acid, allopurinol, clarithromycin, HRT, the flu vaccine and testosterone.
- Every new page and article went through the two-pass source check. It is source-verified, not clinically reviewed.
- About 200 reference links that had moved now point at their final addresses; two dead ones are gone.
- For review: the apixaban and warfarin pages give NHS 111 for a head injury, while the new anticoagulant pages give A&E or 999 (NHS trust guidance). Attribution rests on search summaries, not full page text.

## v1.10.5 — 2026-11-05

Found by checking v1.10.4 against the deployed pages, page by page.

- Seven test pages (blood glucose, urine protein, hormone tests, pregnancy test, Holter monitor, pulse oximetry, spirometry) use the older page layout, which had no place for guideline thresholds. v1.10.4 wrote their
  sourced threshold records and cleared the review queue, but a reader saw none of them. The layout now has a *Guideline thresholds* section with each threshold, its country and its source, and urine protein shows
  its three ACR bands. The other five of the twelve (kidney function tests, CRP, ECG, echocardiogram, ESR) and the earlier tests already showed theirs.
- Smoke test: the spirometry, urine protein and blood glucose pages must show their thresholds table, and urine protein its bands.
- Evidence trail: the news-mhra batch report keeps the follow-up session's addendum (two dropped briefs, aficamten and Inqlexzo, still awaiting a date check).

## v1.10.4 — 2026-11-03

Every actionable item left in the review queues is cleared, the shoulder joint is written, and the visuals that were not built before are in.

- Shoulder Anatomy: the shoulder-girdle page covers the shoulder (glenohumeral) joint, the rotator cuff, the deltoid and the upper humerus as well as the clavicle and scapula (10 sections, about 1,800 words;
  "shoulder anatomy" is searched about 39,000 times a month and the old page answered only "shoulder bones"). Written from retrieved NHS, StatPearls and OpenStax text, checked in three passes (the third
  corrected four sentences, three of them urgent-care wording that named no route); the 3D page now highlights the humeri and the four rotator cuff muscles on each side.
- Test cut-offs: the twelve test pages that quoted numbers without a sourced record now carry 47 sourced threshold records between them (UK guidance first, each with its country and source). Figures no
  retrieved page gave were put into words: the 5.6 mmol/L impaired-fasting-glucose bound was the American value (WHO gives 6.1, NICE 5.5) and the page now says so; "double every two days", "20-25 IU/L", the 5-20 mg/L
  "mildly raised" CRP band and the ESR "over 100" are gone as numbers. The COPD condition page says "post-bronchodilator" like the spirometry page.
- UK availability notes for ten medicines (naproxen, esomeprazole, fexofenadine, sumatriptan, loperamide, lactulose, sildenafil, tadalafil, aciclovir, fluconazole): each record says what is sold without a prescription
  and what is not. MHRA moved Nexium Control tablets to general sale in 2015, so esomeprazole gains an over-the-counter record.
- Review queues: possible_active_ingredient_error, class_mapping_conflict, test_reference_range_risk, regulatory_status_conflict and sparse_public_page are empty (the combined pill is marked a combination product; amoxicillin's class text names
  the penicillins). What remains needs a clinician (688 pages not yet clinically reviewed, the quarantined amlodipine record, the CPR and choking re-check) or is a backlog (catalogued test concepts without a page).
- Ten thin drug-class pages deepened (triptans, 5-HT3 antagonists, dopamine-antagonist antiemetics, antimotility agents, osmotic laxatives, benzodiazepines, Z-drugs, nitroimidazoles, alpha blockers, 5-alpha reductase inhibitors):
  summary, mechanism, class effects and cautions written from retrieved NHS, MedlinePlus, StatPearls and NICE text and checked in two passes (33 sentences reworded to what the sources say); four to twelve references each;
  the protected safety fields (interactions, warnings, duplication rule) are unchanged.
- First aid: the CPR and choking notices say what the 2025 Resuscitation Council UK edition changes (call 999 for any unresponsive person without first confirming abnormal breathing; updated choking advice). The sequences are untouched.
- Anatomy snippets: 21 organ pages whose first sentence was too long for the answer-first rule (knee, foot, skull and pelvis among them) have a hand-written search description (`metaDescription`, checked by the compiler), and so
  does Shoulder.
- Visuals: **threshold bands** (the sourced thresholds of NT-proBNP, HbA1c, eGFR, CRP and urine ACR as one strip in order of value, above the table that holds their sources); **step flow** (the numbered steps of procedures
  and first aid are joined by a line); **"Use this 3D preview on your site"** on every modelled organ page (HTML with a link back and the CC BY 4.0 credit the 3D data requires, with a copy button). Tables of four or more
  columns keep their words whole and scroll inside their wrapper on a phone instead of being cut into letters.
- Smoke test: threshold bands on the NT-proBNP page, the preview box on the heart page.

## v1.10.3 — 2026-11-03

SEO and speed: a page-by-page audit of the production build (836 pages, Lighthouse on seven templates, structured data, sitemaps, headers, internal links, Ahrefs)
and what it found. The audit and its numbers are in `docs/seo/audit-2026-11-03.md`.

- Head tags on every page: `<html lang="en-GB">` (it was `en`) and `inLanguage` `en-GB`, `og:locale` `en_GB`, robots `index,follow,max-snippet:-1,max-image-preview:large,max-video-preview:-1`
  (large previews allowed: the 3D preview image is the reason to click), and the RSS feed announced on every page of a production build, not only the blog. The 3D explorer has the
  same rules and a `WebApplication` node.
- `blog/post.html`, the query-URL template of the blog, was shipped as a page with no canonical, no h1 and no content; the other templates were removed at build time and
  this one was missing from the list. It is removed and the smoke test fails if any template page is served.
- Speed: the 3D preview image, the largest thing above the fold on every article page, loads eagerly at high priority instead of lazily; the home hero is WebP, 80 KB instead of 176 KB, with the
  JPEG as fallback. A font preload was tried and left out: it made no difference with a compressing server and delayed the largest contentful paint by up to 1.4 s on a throttled phone without one.
- Internal links: every blog post ends with *More guides and news* (the next and previous post on the same subject, then the posts that share the most linked pages), so no post is linked
  from the hub alone (50 news briefs had two links in; the smoke test now requires three); the home page links the twelve conditions and twelve medicines in the hubs' "Start here" lists,
  which were re-chosen from UK search volume (Ahrefs) weighted by how realistic a first-page result is for a new site (lupus, sinusitis, fibroids, slipped disc, hernia, thrush, IBS and peptic
  ulcer rather than only the heavy head terms).
- Titles written for what people type: hubs read *Health Conditions A–Z: Symptoms & Treatment*, *Medicines A–Z: Uses, Side Effects & Interactions* and so on instead of "[Name]: A–Z Guide";
  the medicine title ends *Uses, Side Effects & How It Works* (the title builder drops trailing words first, and "[drug] side effects" is searched about a hundred times as often as
  "[drug] mechanism of action"); Lupus, ACL injury and Diverticulitis lead with the phrase searched, the old names stay as aliases. The medicines hub description no longer ends "doses.".
- The anatomy articles that went live in v1.10.1 are titled the same way: *Foot Skeleton Anatomy* is *Foot Anatomy* (searched 50,000 times a month; "foot bones" 40,000 is the first topic),
  *Gallbladder & Bile Ducts Anatomy* (the title builder cut it to "…Anatomy: Gallbladder") is *Gallbladder Anatomy*, *Ligaments of the Uterus & Ovary Anatomy* (cut to "…Anatomy: Broad") is
  *Uterine Ligaments Anatomy*, *Ureters Anatomy* is *Ureter Anatomy* like the other paired organs, and the prostate and pituitary titles lead with zones and hormones instead of "Position" and "Lobes".
  The shoulder-girdle article does not cover the shoulder joint or rotator cuff, so it keeps its honest title; the shoulder joint is the largest anatomy search still unanswered (`docs/seo/keyword-research.md`).
- A structured-data headline is at most 110 characters (one WHO brief had 111; the compiler now rejects a longer one).
- Server rules: a `.git` directory in the web root (the pull script creates one) is never served; Markdown and JSON files carry `X-Robots-Tag: noindex`; `.webp` has its media type and cache lifetime.
- Smoke test: `lang="en-GB"`, large-preview robots value, `og:locale`, feed link and headline length on every sitemap URL; every blog post linked from three pages;
  no template page served.

## v1.10.2 — 2026-11-03

- Hubs: a prerendered section hub now fetches its filter data as soon as the browser is idle, so the first keystroke or
  facet change filters immediately instead of waiting for the type, atlas and vocabulary files to download
- QA: the smoke test waits for a hub or search filter to react rather than pausing a fixed 400 ms, and a sitemap URL
  that does not answer within 45 s is retried once and recorded as a failure instead of ending the run (both found by
  the live check of v1.10.1, which failed on timing, not on content)

## v1.10.1 — 2026-11-03

Second pass on the 146 pages deepened in October (CLINICAL.md 5.5), and the last eleven anatomy articles.

- Verification: every sentence added to the 28 conditions, 16 tests, 7 imaging studies, 6 biomarkers, 13 procedures, 16
  medicines, 16 drug classes, 4 first-aid topics, 30 physiology pages and 10 anatomy articles was re-checked against a
  retrieved page from its cited publisher. 107 edits: 78 pages accepted as written, 68 with removals or rewordings, none
  rejected. Removed or corrected, among others: a lamotrigine skin-reaction risk list that had been pasted into the
  xanthine-oxidase inhibitors page; an andexanet alfa statement wider than NICE TA697; a GTN spray instruction that
  conflicted with the NHS page; an allopurinol taper and a titration frequency that no source gave; a warfarin missed-dose
  instruction; sertraline onset claims that contradicted the page's own figures; CT and PET dose comparisons, timing and
  prevalence figures and superlatives not in any source; cerebellar, laryngeal, oesophageal, bronchial and lingual
  anatomy statements corrected against the cited StatPearls chapters; "nausea" dropped from the adult stroke signs
- Anatomy: full articles for the gallbladder, spleen, ureters, prostate, penis, uterine ligaments, pituitary, thymus,
  rib cage, shoulder girdle and foot (five to six sections, key facts, atlas structures and sources each). Every one of
  the 48 organ pages is now an indexable article
- Review status is unchanged (source-verified: facts checked against the cited sources, not clinically reviewed)

## v1.10.0 — 2026-11-03

Health blog and news (221 posts), 64 new condition pages for the most-searched diseases, 46 new medicines, 28 new drug classes, and in-depth articles on 52 existing pages. Every claim was checked in two passes against its sources; nothing is clinically reviewed.

<!-- blog-and-batches -->
- Blog and health news: a new `blog` content type (one file per post under `content/blog/`, kind `guide` or `news`). The hub `/blog/`
  groups posts by month and filters by kind and topic; a post page has key points, a dated byline, its sources (a news brief always
  lists the announcement it summarises first, in a source box) and the condition, medicine and test pages it concerns, which in turn
  list it under "Guides and news". `Article` / `NewsArticle` schema, an RSS feed (`/feed.xml`, written by the packager for production
  builds), the `learning` sitemap, navigation, footer and a "Latest" block on the home page. The compiler derives and validates each
  post's search snippet (70 to 160 characters). The smoke test checks the blog pages, the feed and every feed link against the sitemap;
  the reference checker also reads the posts. 146 guides and 75 news briefs are published (MHRA 23, World Health Organization 19, US Food and Drug Administration 15, NICE 8, GOV.UK (Department of Health and Social Care) 2, NHS England 2, US National Institutes of Health 2, UK Health Security Agency 2, US Centers for Disease Control and Prevention 1, Department of Health and Social Care 1); US agency briefs say they are US decisions.
- Optional `article` block on any page (sections, questions and answers, key facts), rendered under the structured fields; every
  detail page gains "Connected pages in detail": one line per linked test, medicine, condition or symptom, taken from that page's own lead
  (derived text only, from `clinical.json` blurbs).
- Content wave from author sessions, each with its own search budget, under the two-pass evidence protocol (`docs/authoring/`,
  CLINICAL.md 5.6): 64 new conditions (114 in all; the new ones carry 800 to 1,200 words of article on top of the structured fields), 46 new medicines (87 in all) with
  28 new drug classes mapped into the therapeutic-area taxonomy, 32 existing conditions and 20 existing medicines deepened with an in-depth article. The second pass classified 19,255 first-pass sentences in 37 batches and removed 6,097
  (31 per cent) as unsupported, wrong or unsafe before merging. Everything is `source-verified`; nothing is clinically reviewed. Ledgers and reports are in `content/drafts/batches/`;
  `docs/verification/README.md` lists what a clinician should confirm first.
- Tools: `tools/verification/check_batch.py` (validate a batch against the real compiler in a scratch copy), `merge_batches.py` (fetch, validate and merge the batches
  that sessions push; waits for a final report), `lint_new_content.py` (doses, instructions, absolute claims, US spellings, urgency without a route),
  `post_merge_fixups.py` (reference redirects, prose and links the maintainer repairs after a merge), `map_taxonomy.py` (point taxonomy classes at drug-class pages).
  The medication taxonomy builder crashed on a drug class outside the taxonomy; fixed. Interaction records that named a now-existing medicine as a plain substance
  point at its page (simvastatin, methotrexate) or are split into a pair record and a group record (ondansetron, spironolactone).
- References: the Reference links check ran twice on the content wave (7 dead and 165 redirecting URLs, then 12 dead and 143 redirecting among the newer posts).
  Redirecting URLs now point at their final address (NHS medicine and condition sub-pages are merged into one page; Arthritis UK, Eczema UK, Miscarriage UK and Liver UK
  have rebranded; PubMed Central moved host; NICE renamed chapters), and references that became duplicates are merged into one entry whose "section" lists the original
  sub-pages. Dead URLs are repointed where the publisher's new address is known (hydroxychloroquine at Arthritis UK, the Liver UK blood tests page, the FDA loperamide
  notice, NHS pre-eclampsia, a NICE leaflet chapter to its guideline) and otherwise no longer cited: hospital leaflets that moved, a Food Standards Agency study and label
  page, a Right Decisions PDF, a South West London tirzepatide sheet, an NHS 111 Wales page, and a WHO commentary and a Met Office pollen page whose replacements, found by
  search, were dead as well. The sentences that named a dropped source are removed (hay fever season dates, the antibiotic-course nuance, a tirzepatide dehydration warning, an
  NHS 111 Wales contact warning). All of it is recorded in `tools/verification/post_merge_fixups.py`, which can be re-run safely.
- Conditions hub: the filter chips and the category tag on every card had 30 of 114 conditions (ADHD, depression, acne, eczema, flu and more) under one
  catch-all, "Blood, infection & other". Three groups are added (Mental health & neurodevelopment 8, Skin, allergy & eyes 7, Infections 10) and the catch-all
  is now "Blood, immune system & other" (5). A condition's `category` is the only thing that changes; URLs do not.
- Body figure ("where in the body"): every organ page shows a schematic front view of the body with the organ drawn at its
  real position and shape, beside the 3D preview, with a one-line description and X-ray, exploded and cross-section
  shortcuts into the explorer; system pages draw every organ of the system as a link; condition, test, procedure and
  symptom pages show the organs they concern. The shapes come from the 3D models themselves
  (`tools/build-silhouettes.mjs` decodes the compressed GLB files, projects every piece onto the front plane and keeps
  its outline; `tools/build-content.py` merges them into `data/content/locator.json`, 11 KB), so figure and model cannot
  disagree. The body is a neutral pictogram; paired organs get a shape per side; organs under 7 cm get a ring marker
- Anatomy: seven organ articles pass the second, adversarial source check and are merged (skull, hand, adrenal glands,
  small intestine, bony pelvis, bladder and urethra, testicle); 62 of 351 sentences were unsupported or wrong and were cut
  or reworded to what the sources say. Their audit trail is in `docs/verification/anatomy/`. Seven more organ pages become
  indexable; the small-intestine card no longer states a length the cited sources disagree on
- Editorial QA: sixteen reviewers without web access read every symptom, first-aid, condition, test, medicine, procedure,
  biomarker, physiology and anatomy page and the drug-class, interaction and comparison records. 126 of the 305 findings were
  fixed, including every high and all but one medium (`docs/verification/editorial-qa/`): every symptom red-flag list now ends with the emergency route (999, NHS 111,
  GP the same day), first-aid pages for burns, seizures, heart attack and poisoning name who to call, the US 10-year
  tetanus rule becomes UK wording, instructions to stop or start a medicine became descriptions, overstatements
  (cirrhosis, CT screening, a normal echo, amoxicillin, cetirizine, SSRIs in overdose) were softened and a number of
  anatomical, physiological and pharmacological errors corrected
- SEO: organ titles read "[Organ] Anatomy: 3D Model, [parts] | Anatomy Nexus" where the 3D model holds the organ;
  descriptions are the article's own opening sentence plus "Explore it in 3D"; `og:image:alt` and `primaryImageOfPage`
  describe the 3D preview; the home and systems hub titles lead with what people search for. The meta-description builder
  split sentences at decimal points ("about 1.5 kg" started descriptions with "5 kg of …"); fixed and asserted. The
  keyword research behind the choices is in `docs/seo/keyword-research.md`
- QA: smoke test asserts the body figure and image schema on every organ page, 999 on every symptom red-flag list and
  that no description starts mid-sentence; link targets are read with `getAttribute` so SVG links are checked too
- Filters: every section hub (conditions, symptoms, physiology, tests, biomarkers, imaging, procedures, medications,
  drug classes, drug targets, first aid, health) gains a body-system facet derived from each page's anatomy, a live
  result count announced to assistive technology, a clear-filters control, pressed-state category chips and an empty
  state with a way out; tests add a kind and a detail facet, medications a detail facet, imaging modality and radiation
  dose, symptoms body region, first aid urgency, drug targets target kind. The filter state lives in the URL
  (`?cat=&q=&system=&specimens=…`), so a filtered view can be bookmarked, shared and restored, and the A–Z bar now
  really hides while a filter is active (a global `[hidden]` rule that no display rule can override)
- Search: the search page filters by type and by body system (the index now carries each page's systems), shows a
  result count and keeps type and system in the URL alongside the query
- Anatomy and medical terms: the anatomy hub gets a name filter, body-system chips and a "full articles" view that hide
  cards and sections in place; the terminology dictionary gets a live count, a clear control and URL state
- QA: five new smoke checks cover the hub filter state, the clear control, deep links, the search filters and the
  anatomy hub filter (79 checks)
- Reference links: the weekly link check failed on five dead addresses (the Thames Valley Cancer Alliance oesophageal
  cancer page, two FDA drug safety communications, NHS biopsy and NHS breast lumps) and listed 90 redirects. All are
  fixed: the NHS medicine sub-pages that now redirect to one page are merged into a single reference, renamed pages
  (PCOS is now PMOS on nhs.uk, gender dysphoria and incongruence) carry their new titles, the two FDA communications
  are replaced by the FDA prescribing information that carries the same warnings, the dead Oxford leaflet is removed,
  the NHS pulse page, which now redirects to the atrial fibrillation page, is replaced by the British Heart Foundation
  page, the PCOS page answers to PMOS and polyendocrine metabolic ovarian syndrome, and two mislabelled citations are
  corrected (a "Pulse oximetry" reference that pointed at the generic NHS blood-tests page is removed; the lungs article's
  "Lungs and airways" reference is titled for the COPD page it points to); the first check run on this branch also
  found three prednisolone pages that NHS has since merged and a renamed FDA mammography FAQ, now updated
- Vulva page (issue #10): the surrounding-structures view no longer highlights the male reference body's hip bones or
  switches on its skin; it frames the vagina, schematic urethra, pudendal veins, anal sphincter and levator ani with the
  female layer on, and the page now says that the atlas's base body is an adult male body
- Review queues: the FDG ingredient variant and the paracetamol and insulin class text no longer raise data-conflict
  entries (an ingredient variant may match a synonym of the name; the class text names the linked class)
- SEO: titles are capped at 65 characters (a long descriptor is shortened, not dropped outright), short meta
  descriptions are completed, the hub pages with cards gain a hidden section heading so the outline no longer jumps from
  h1 to h3, the 3D explorer has a main landmark, and the Drug Interaction Checker keeps its prerendered markup (faster
  largest paint) and gives the selected-medicines group an ARIA role
- QA: the smoke test's sitemap crawl also asserts, for every indexable page, a title of 15 to 65 characters, a meta
  description of 70 to 160, exactly one h1 and no `..` address in the breadcrumb structured data
- CI: actions/checkout 5, setup-python 7, setup-node 5 and upload-artifact 7 (Node 24 runtimes; GitHub warned that the
  Node 20 actions are being forced to Node 24), Playwright 1.64.1
- Content depth: first-pass drafts of anatomy articles for ten of the eighteen organs that still have none (skull, small
  intestine, bladder and urethra, ureters, testes, bony pelvis, hand, adrenals, pituitary, thymus), each with a sentence
  ledger, are parked in `content/drafts/anatomy/` (not compiled, packaged or served) until the second, adversarial source
  check has been run; `content/drafts/thresholds/` holds the work plan for the twelve tests whose numeric cut-offs still
  have no sourced threshold record. Both were cut short by the web-search limit of 200 calls per turn

## v1.9.0 — 2026-10-07

Fixes from the independent site audit (clinical content integrity, the interaction checker, mobile layout, editorial
accountability, privacy, SEO, navigation and 3D fallbacks). Details in `docs/audit-fixes/implementation-report.md`.

- Clinical: the CPR and choking pages state the Resuscitation Council UK edition their steps follow (2021), carry an
  interim notice pointing at the current official guidance and are marked pending re-check and clinical approval; their
  derived quiz and viva items are withheld. Amlodipine's condition-level coronary artery disease contraindication is
  quarantined with a proposed, approval-pending correction, and the build rejects any active contraindication keyed to
  a licensed indication. Two references labelled NHS now name St John Ambulance; editions and access-date semantics
  are shown on every Sources list
- Names: a new `searchTerms` field keeps related terms (angina, cardiac arrest, cerebrum, end-stage liver disease,
  beta blocker, DOAC) findable without presenting them as synonyms; "Also known as" and JSON-LD alternate names carry
  exact synonyms only; full blood count also answers to complete blood count
- Medications: routes and dosage forms render from the vocabularies (no more "Oral (Oral (tablets…))"), the regimen
  line is labelled a reference summary, and the dosing note no longer contradicts it
- Checker: a dataset miss reads "No matching record in this dataset. This does not establish that the combination is
  safe"; pairs involving a medicine without a page are listed as outside the dataset's coverage; processing errors and
  data failures are reported as such; coverage and review status sit beside the result; twelve regression tests
- Layout: medication and test pages no longer overflow on phones (shrinkable grid tracks, wrapping identifiers); the
  compact header starts at 1080 px; urgent-care blocks sit above the 3D preview on symptom, condition and first-aid
  pages; the smoke test checks twelve templates at eight widths
- Editorial: the "About this page" block separates editorial status (source checked · pending clinical review), clinical
  review (shown only from a recorded reviewer and date) and the sources-checked date; derived-content fingerprints
- Privacy: a privacy page describing the verified analytics behaviour; the tag receives origin + path only for the
  page address and referrer, re-applied after history changes, with Google signals off; the contact page is a
  ContactPage, warns that issues are public and names the private route
- SEO and navigation: meta descriptions are complete statements (346 truncated descriptions fixed); the homepage links
  its examples and offers three start paths; search shows a loading state and labels anatomy articles, body systems,
  atlas layers and 3D structures; the mobile menu closes on Escape and returns focus; related topics show twelve links
  per group with a disclosure for the rest
- Explorer: plain-language failure states with retry and a route to the anatomy text for missing WebGL, lost graphics
  contexts and failed downloads; a failed model download no longer reports "Atlas ready"

## v1.8.1 — 2026-09-18

Fixes from an independent QA pass over v1.8.0. The male BodyParts3D systems are still untouched.

- Geometry: 18 of the female meshes shipped wound inside-out (the vagina, cervix, body of the uterus and nipples
  rendered as hollow shells). The builder now unifies winding across each connected component, orients each
  component by a ray-cast facing test (what the renderer sees, valid for open shells and surface patches where
  the signed volume is not), gives open sheets a reversed copy of their faces so they read from both sides, and
  fails the build if a piece stays inconsistently wound. Verified with a renderer-accurate culling check against
  the male systems as control
- Geometry: sheets and open shells (boundary edges, or an inner wall the view rays reach) are flagged two-sided
  and get the reversed copy of their faces from build-atlas after simplification, so the lite tier's 0.6 mm error
  budget no longer pushes the copy through the original (the nipples and areolar tubercles rendered moth-eaten on
  phones); mirror partners share the decision, so the right fimbriae, right areola, tube isthmuses, vagina and
  vesico-uterine pouch no longer disappear from the views their partners survive. See-through pixels on every
  female piece are now below 2% in both tiers (the male systems' 0% is the reference)
- Geometry: the neovaginal canal's apex stops below the point where the reference rectum sweeps forward and the
  canal thins towards it (overlap with the undissected rectum down from 556 to 112 mm³, with the bladder from
  2,632 to 752 mm³); the labia are drawn as far medially as their width allows between thighs that touch in the
  standing reference body, and the layer's summary says what still overlaps
- Geometry: the schematic tube frames are now carried along the path (parallel transport), removing the folded
  cross-sections in the labia and neourethra; the neourethra's route is re-drawn with evenly spaced control points
  (the path spline overshot at its hairpin, so the tube crossed itself at the base of the shaft) and now ends at the
  glans tip; every schematic solid is checked for self-intersecting triangles (none); the right breast is
  pre-simplified to the density of the left
- Female layer: the HRA female bladder (with trigone and neck) and a schematic female urethra join the layer, and
  while it is shown the viewer hides the male reproductive organs, bladder and urethra it stands in for, so the
  cervix no longer sits inside the male bladder (`hides`, a list of structure names on the system, replaces the
  system-level `conflicts`)
- Gender-affirming surgery is now two layers, *Vaginoplasty* and *Phalloplasty*, each self-consistent: the
  vaginoplasty layer keeps the prostate, seminal vesicles and bladder and hides the penis, testes, ducts and male
  urethra; the phalloplasty layer hides all the male reproductive organs and the urethra. The neovaginal canal is
  drawn collapsed as a slit in front of the rectum, about 8 cm deep because the reference pelvis has no dissected
  space, and the copy says so
- Content: the breast article no longer teaches the lactiferous sinus as a reservoir with 15 to 20 openings; one
  neovaginal depth (about 10 to 13 cm) everywhere; the vaginoplasty page no longer says metoidioplasty is drawn;
  the female bladder, trigone, bladder neck and urethra share the bladder organ's clinical topics (`also` on an
  organ); colposuspension and mid-urethral tapes told apart; the ureter runs beneath the broad ligament rather
  than inside it; one bladder capacity and one urethral length
- Content: the vulva moves to the female system and no longer names the whole-body skin among its surroundings;
  female-only clinical pages leave the male reproductive system; corrections to the tube parts (fimbriae fringe
  the infundibulum), the uterine isthmus, the classical caesarean site, the lactiferous sinuses and duct
  openings, the neovaginal depth and lubrication statements; the Visible Human Female's age and the fit scale are
  stated where organ sizes are quoted
- Explorer: selecting a structure a visible layer masks (the prostate while the female body is shown, from search,
  the organs list, a related-structures chip or a deep link) switches that layer off and says so, instead of
  leaving an empty view with an x-ray toast; switching a layer on drops masked pieces from the selection; rows
  of the systems list say how many of their pieces a layer is hiding; the tab title counts pieces, as the page
  does; the vulva page frames the female urethra rather than the male one the female layer hides
- Previews: the renderer checks that the presented frame drew triangles and presents again if it did not, so a
  loaded machine cannot leave a blank system image
- Explorer: study deep links start once their system has loaded (they only ever worked for the skeleton); the
  study scope, *Show all* and the share URL respect the hidden layers; the vulva is searchable and opens its page;
  the Help dialog's Data paragraph credits every source
- Docs and counts: the home page's systems card counts from the site data instead of saying sixteen; its callout names
  both surgical layers and its topic count is current; the tools hub and roadmap carry the compiled counts; the systems
  hub's description lists the teeth; the attribution carries the HRA citation the source notice asks for, describes the
  re-winding and two-sided copies made to the HRA meshes, and reads in the plural for the two schematic layers
- Attribution and docs: HRA wording follows the source files; counts and the README data table updated; the
  explorer, about page and system pages name every source
- Counts: 2,299 pieces, 1,736 structures, 19 systems; HD 3.75 M triangles (14.6 MB), lite 1.31 M (6.1 MB)

## v1.8.0 — 2026-09-17

The female body and the anatomy of gender-affirming surgery in 3D. The male BodyParts3D atlas is untouched;
two layers are appended after it and are hidden by default.

- Female reproductive layer (`reproductive-female`, 49 pieces): uterus (body, fundus, isthmus, cervix, internal
  and external os), vagina, uterine tubes (isthmus, ampulla, infundibulum, fimbriae), ovaries, the broad, round,
  cardinal, uterosacral, suspensory and ovarian ligaments, mesosalpinx, mesovarium and vesico-uterine pouch,
  and both breasts (body, lobes of the mammary gland, lactiferous ducts and sinuses, suspensory ligaments,
  areola, areolar tubercles, nipple). Meshes from the NIH Human Reference Atlas united female model v1.5
  (Visible Human Female, CC BY 4.0), fitted into the reference pelvis on the pubic symphysis, sacral
  promontory and hip bones and onto the reference chest wall; attribution in `data/ATTRIBUTION.md`, the
  footer and the about page
- Gender-affirming surgery layer (`gender-affirming`, 12 pieces, schematic): neovaginal canal, neoclitoris,
  labia majora and minora; neophallus shaft and glans, neourethra, neoscrotum, testicular implants. Drawn
  procedurally to typical dimensions, labelled as schematic on every structure card
- New tool `tools/build-female-atlas.mjs` and mapping `tools/manifest/female-source.json`: decodes the
  source, fits, orients, simplifies and packs the layers with the male settings and merges them into
  `atlas.json` (`base` keeps the male counts so a rebuild replaces the layers); `build-atlas.mjs` honours a
  `winding: keep` flag for open patches
- Explorer: the two layers load after the male systems and start hidden; switching a layer on hides the male
  reproductive organs (reversible from the list); a *Female body* preset shows the whole body with the female
  organs; the systems list notes which layers are hidden by default and which are schematic; concept groups
  can come from UBERON, the HRA or this project as well as the FMA
- Content: uterus, ovaries and tubes, vagina, breasts, neovagina and neophallus are now modelled organs (their
  pages open the model instead of the surrounding structures); new organ group *Ligaments of the uterus and
  ovary*; new *Female reproductive* and *Gender-affirming surgery* system pages; 38 structure descriptions;
  the vulva stays a written page and now names the vagina among its surrounding structures
- Counts: 2,295 pieces, 1,732 structures, 18 systems

## v1.7.0 — 2026-09-17

Women's and trans anatomy: the reproductive layer is no longer male-only. Built on v1.6.0 (the SEO
foundation), which is merged in with everything it contains. The 3D atlas is still one adult
male body (BodyParts3D), so the compiler now accepts organs without atlas geometry when they carry a full
article and name the modelled structures around them; their pages show that surrounding anatomy in 3D.

- Anatomy: eight new organ pages with full articles. Women's: uterus and cervix, ovaries and fallopian tubes,
  vagina, vulva and clitoris, breasts, pelvic floor (modelled: levator ani, coccygeus, anal sphincter).
  Gender-affirming surgery: neovagina (vaginoplasty) and neophallus (phalloplasty, metoidioplasty). The
  reproductive system overview covers female, male and gender-affirming anatomy; shared structure notes
  (urethra, prostate, pubic hair) are written for every body
- Physiology: menstrual cycle, pregnancy and birth, menopause, sex hormones and puberty, gender-affirming
  hormone therapy
- Conditions (new "Reproductive & sexual health" category): endometriosis, polycystic ovary syndrome,
  fibroids, breast cancer, cervical cancer, ovarian cancer, ectopic pregnancy, pelvic organ prolapse,
  urinary incontinence, gender dysphoria (gender incongruence)
- Symptoms (new "Pelvis & genitals" region): pelvic pain, heavy periods, breast lump, unusual vaginal
  bleeding
- Tests, biomarkers, targets: cervical screening; oestradiol, testosterone and hCG; oestrogen and androgen
  receptors
- Procedures: hysterectomy, caesarean section, vaginoplasty, phalloplasty and metoidioplasty, chest
  masculinisation (top surgery)
- Medications and classes: estradiol (oestrogens), testosterone (androgens)
- Health: transgender and non-binary health (screening and care by the anatomy a person has), women's
  health through the life course
- Medical terms: neo-, hyster-/metr-, oophor-/salping-, mast-/mamm-, colp-/vagin-, orchi-, gonad
- Existing pages cross-linked: mammography, ultrasound, pregnancy and hormone tests, urinary tract infection,
  osteoporosis, hormone physiology, abdominal and back pain, haemoglobin, catheterisation, lifestyle topics
- Compiler: `match`-less organs with `nearby` structures (validated, at most 12), a rule that such organs need
  an article, new condition category and symptom region, reference hosts for WPATH, the Endocrine Society,
  UCSF, RCOG, NCI and women's-health charities
- Site: anatomy pages, hubs, system pages, the explorer navigator and search, term links, embedded views and
  preview rendering handle organs without geometry (the surrounding structures are shown instead of a
  missing model); the home page no longer describes the site as built on a male body alone

## v1.6.0 — 2026-09-14

SEO foundation: the sitemap architecture, crawl policy and regression tests of the SEO Foundation
specification, with no change to the approved visual design.

- Sitemaps: `sitemap.xml` is now an index of exactly five child sitemaps — core (12 URLs), anatomy (31),
  clinical (245), medications (92) and learning (2), 382 canonical indexable URLs in total — replacing the
  per-section files. The tools hub, the Drug Interaction Checker and the methodology page sit in core as
  high-value tools and editorial pages; the test-category hub and its indexable categories go to clinical and
  the medication class hub to medications; `/medical-terms/` and `/study/` move to learning, and the
  `/anatomy/`, `/systems/` and `/organs/` hubs to anatomy
- Sitemap entries carry only `<loc>` and a meaningful `<lastmod>`: `<changefreq>` and `<priority>` are no
  longer emitted, because search engines do not use them
- One function, `sitemap_eligible()`, now decides sitemap membership, so indexability is read in a single
  place; it rejects noindex pages, aliases, redirects and parameterised state. The per-entity `seo.index`
  flag fails closed: a record without one is no longer indexed by default
- A build without `--site-url`/`--pretty` writes no sitemap at all rather than one full of relative or
  `?id=` URLs, and a www or non-HTTPS `--site-url` is rejected outright
- robots.txt allows everything except `/api/` and names the sitemap absolutely. The `/search/` and `?embed=`
  blocks are gone: a page blocked in robots.txt can never be read for its `noindex`, so suppression belongs
  in the page. `/search/` and `/roadmap/` keep their server-rendered `noindex,follow` and stay out of every
  sitemap
- The embedded explorer view is served `X-Robots-Tag: noindex, follow` from `.htaccess` and `vercel.json`;
  it previously relied on a script a crawler never runs
- The 3D explorer landing page gains the `<h1>` it was missing and an `og:url`
- QA: the smoke suite asserts the five child sitemaps by name, that no sitemap emits `<priority>` or
  `<changefreq>`, that every sitemap URL is absolute HTTPS non-www with no query string, is not `noindex`
  and canonicalises to itself, and that no indexable page is orphaned (all 382 URLs are linked from another
  page). robots.txt is checked for 200 text/plain, an absolute sitemap line, no blanket disallow and nothing
  needed for rendering or the public tools blocked. The live check no longer requests a child sitemap that
  cannot exist and now fails, rather than only printing, when the sitemap index or robots.txt is wrong

## v1.5.0 — 2026-09-12

Comprehensive tests and medications: the Tests and Medications sections become a terminology-driven, extensible
clinical knowledge graph (Comprehensive Clinical Tests & Medications Master Specification; see CLINICAL.md §8).
Built on top of v1.4.0 (the brand release) and v1.3.0 (the Drug Interaction Checker): everything in both
releases below is included, and the new pages carry the Anatomy Nexus identity.

- Master test taxonomy: 36 public categories in four groups over a catalogue of 837 test concepts with abbreviations
  and synonyms (§4–§40); a category hub at /tests/categories/ and one page per category listing the tests with a page
  and the catalogued concepts still to be written (indexable only with two or more pages, so the catalogue never
  produces thin pages)
- Master medication taxonomy: 31 therapeutic areas → 536 pharmacologic class concepts mapped to WHO ATC codes and to the
  drug-class pages, browsable at /medications/classes/; the 14 ATC first-level groups (§42–§74)
- Controlled vocabularies enforced at build time: test kinds, specimens, methods, imaging modalities, 28 routes, 47 dosage
  forms, 10 jurisdiction-aware regulatory statuses, product types (biologic, vaccine, contrast agent, radiopharmaceutical,
  gene and cell therapy…), vaccine platforms, advanced-therapy kinds (§3, §75–§77)
- Canonical terminology identifiers on entities: LOINC on tests and biomarkers, RxNorm RxCUI, ATC and FDA Established
  Pharmacologic Class on medicines and classes, shown as asserted until a licensed release verifies them; MedicalCode
  entries in the MedicalTest and Drug schema (§2)
- Drug-name rules: an alias may never be another ingredient, a class, a class member or a product; brands map to one
  ingredient; combination products list every ingredient; 60 confusing "also known as" entries removed from existing
  pages (nifedipine is not a synonym of amlodipine) (§79, §95)
- Every test now declares its kind, categories, specimen(s) and method(s); panels link their component tests; genetic
  tests state their scope; tests that are abbreviations carry a canonical name; each page lists the medicines whose
  sourced monitoring plans name it and the catalogued concepts it covers
- Every medicine now declares its product type, therapeutic area, vocabulary routes and dosage forms, ingredient
  variants, availability by country with a source per row, and terminology codes; same-class medicines are shown apart
  from related medicines; umbrella entities list their members
- Knowledge graph: 2,336 typed edges with the specification's relationship names (TEST_MEASURES … MEDICATION_EXCRETED_BY),
  clinical edges emitted only from sourced records (§80–§81)
- Editorial review queues computed by the build (§94): needs_source, needs_medical_review, potential_duplicate,
  possible_synonym_error, possible_brand_mapping_error, class_mapping_conflict, test_reference_range_risk,
  regulatory_status_conflict, deprecated_terminology, sparse_public_page, coverage_gap…; provenance and freshness
  metadata on every entity (§91)
- Terminology ingestion pipelines (tools/terminology/): LOINC and RxNorm releases → canonical candidates (variants
  collapsed, deprecated records flagged, specimens/methods/categories/dose forms/routes/ATC/EPC mapped), matched to the
  catalogue and pages, review queues, and verification of every asserted code; unit tests on synthetic fixtures run in
  CI; licensing and cadence documented (§84–§85, §102)
- New content (Phase 2–3 seed): prothrombin time and INR, iron studies, vitamin B12 and folate, vitamin D, hepatitis B
  tests, HIV test, blood pressure measurement (with NICE thresholds), DXA scan; clopidogrel, bisoprolol, citalopram,
  clarithromycin, tramadol, oxycodone, chlorphenamine, inhaled beclometasone; the influenza vaccine, iodinated
  contrast agents and FDG-18 as first entities of the vaccine, contrast-agent and radiopharmaceutical product types,
  with their classes; biomarkers INR, vitamin B12, folate, 25-hydroxyvitamin D; interaction records that named
  clopidogrel and clarithromycin now link their pages
- Hubs: tests filter by category, specimen and method; medications by therapeutic area, route, dosage form and
  product type (§96); search resolves canonical names, abbreviations, ingredient variants, brands and every catalogued
  synonym (§83); the Drug Interaction Checker preloads ?drug=<ingredient> from every medication page, and the
  recommended address /medications/classes/<class>/ redirects to the class page in one hop (§97, §100)
- Compiler: quality gates require a test's purpose, measures, interpretation and limitations and a medicine's product
  type, brands, class, uses, mechanism, side effects, warnings, interactions, monitoring and regulatory status before
  indexing (§89–§90); the electrolytes panel lost its prose reference ranges (§41)

## v1.4.0 — 2026-09-12

Brand release: the Anatomy Nexus identity from the logo package (`brand/`) is applied across the whole
product, from the home page to the deepest anatomy, test, medication and condition pages and the 3D
explorer, on top of the v1.3.0 Drug Interaction Checker.

- Design tokens: `site/site.css` and `explorer/styles.css` open with the brand palette (Deep Navy
  `#0B2D45`, Soft Teal `#4E9CAB`, Cool Gray `#A7B3BD`, Light `#F7F9FB`) and derive every surface, border,
  text, link, button and status tint from it for the light theme, the dark toggle and the system
  preference; spacing, radius, shadow, type, control and container tokens follow; components never name
  a raw colour, and amber and red are reserved for warnings and serious safety information
- Logo: the primary horizontal lock-up in the header, footer and explorer top bar, the reversed white
  version on dark surfaces, the AN monogram on narrow screens, all served as SVG from `site/logo/`
- Favicon and app icons from the kit (`favicon.ico`, a dark-scheme-aware `favicon.svg`, Apple touch icon,
  192 and 512 px app icons), manifest colours and a navy theme colour on every page
- Typography: Inter, self-hosted (variable weight with the optical-size axis), a scale from display to
  clinical label, body copy at 16px
- Header with the logo, the primary sections, a "More" menu grouped into anatomy, clinical, medicines
  and learning, the search box with type-tinted results and a full-height drawer on phones; footer with
  the logo, content columns, policies, copyright and version
- One inline SVG icon set replaces every emoji on the home page, hubs, chips, comparisons, the clinical
  tools hub and the checker
- Home page: positioning line, universal search, primary and secondary calls to action, the explorer
  itself as the product preview
- Components: navy primary buttons, chips, badges, cards, five callout styles (information, clinical
  note, important, warning, urgent), tables, forms, references with external-link marks, the editorial
  block, the mechanism pathway with teal connectors, branded empty and loading states, the 404 page
- Drug Interaction Checker, clinical tools hub and methodology page restyled on the same tokens; the
  checker's usage note is an important notice and an unmatched entry a warning, red stays for
  contraindicated or major results
- 3D explorer: the same tokens, the logo in the top bar and loading card, a teal selection highlight,
  the hint moved above the toolbar, the piece count no longer runs under the search box
- Images: every 3D preview re-rendered on the brand backdrop with a brand plate (reversed logo and view
  name), a new hero and a new social cover (`tools/render-previews.mjs --extras`)
- Packaging and QA: the kit folder stays out of the deployed package, woff2 and ico media types and
  caching, the smoke test checks the logo, favicon set and absence of emoji icons on every page

## v1.3.0 — 2026-09-12

Drug Interaction Checker: the medication interaction checker becomes the flagship clinical tool of
the platform, at `/tools/drug-interaction-checker/` (the old `/interactions/` URL redirects, query
string included), with a clinical tools hub at `/tools/` and a methodology page at
`/editorial/drug-interaction-methodology/`.

- A pure engine (`site/interaction-engine.js`, unit-tested in Node by the QA workflow) implements
  the checker's API contract: every unique pair of entries is checked across every pair of their
  active ingredients, records written for a drug class apply only to its members as the source
  states, duplicate ingredients and therapeutic duplication are reported separately, pairs with no
  record are listed with the cautious wording, and every result keeps its sources, the document
  that supports its state and its review status
- The six source states are mapped onto the specification's display tiers (contraindicated or
  avoid, major, moderate, minor, not graded) without inference; nothing is labelled minor, and a
  documented-but-ungraded interaction is shown as not graded
- Named substances: a record whose other party has no page names its agents (`bAgents`), and class
  members without a page become selectable too, so "amlodipine + simvastatin", "losartan + naproxen"
  or "azithromycin + clarithromycin" resolve to their records; brand names, salt forms and true
  synonyms resolve to the medicine while a grouped page's other members no longer do
- Every record carries validated knowledge-graph links (classes, shared organs, the anatomy and
  physiology of its mechanism, the test or biomarker page of each monitoring item), shown on the
  checker and on the medication and class pages
- The page: an accessible combobox with spelling tolerance and live announcements, removable chips,
  a summary panel (medicines checked, pairs reviewed, results by tier), severity-first sections with
  pair cards, the stronger notice for contraindicated or major results, related topics, the
  provenance block, references and the medical information notice; indexable with a fixed canonical
  and `WebApplication` schema, shareable `?drugs=` state, `?drug=` from every medication page's new
  *Check interactions* section
- Privacy: analytics receive counts and tiers only, and every page URL is now reported to analytics
  without its query string
- Packaging: the two web pages under `tools/` are served, `/tools/` is no longer disallowed in
  `robots.txt`, `/interactions/` is a one-hop 301, the dev server emulates it, the smoke test covers
  the checker end to end

## v1.2.0 — 2026-09-12

Clinical content layer: the tests, medications and interactions of the Clinical Content Depth
specification become structured, source-backed, region-aware entities (see CLINICAL.md).

- Two new sections: biomarkers (30 pages: what each analyte is, units, why higher or lower,
  factors, the tests that measure it) and drug targets (22 pages: receptors, enzymes, channels,
  transporters and pathways, with the medicines and classes that act on them)
- Tests: 16 pages at full depth in the specification's question order, with a quick summary,
  specimen, components linked to biomarkers, a reference-range policy, guideline thresholds with
  jurisdiction and source, factors that affect the result and what the test cannot tell; troponin,
  BNP, CRP, ESR, TSH, ferritin and creatinine/eGFR get canonical pages (301s from the old panel
  ids and aliases)
- Medications: 12 pages at full depth (amlodipine, losartan, lisinopril, metformin, atorvastatin,
  rosuvastatin, aspirin, ibuprofen, paracetamol, omeprazole, amoxicillin, azithromycin) with
  brands and prescription status by region, uses by licence status and country, plain and
  technical mechanism, a linked pathway, targets, sourced side effects, serious safety information,
  typed warnings, contraindications, interactions, monitoring, special populations, condition
  cautions, effects on tests and pharmacokinetics; every structured fact carries a source marker
  with its country; the macrolides class and 14 brand or combination products are added
- Drug classes: targets, class warnings, class interactions and therapeutic-duplication rules
- Interactions: 69 sourced records (drug–drug, drug–class, therapeutic duplication) with mechanism,
  effect, official wording, management, monitoring, evidence and a severity state assigned only
  where the cited wording supports it; shown on every medication and class page and in the new
  interaction checker at /interactions/ (noindex), which resolves brands, products and classes to
  ingredients, checks every pair, flags duplication and never says "safe"
- Comparisons at /compare/: CRP vs ESR, creatinine vs eGFR, ECG vs echocardiogram, CT vs MRI,
  TSH vs free T4, HbA1c vs blood glucose, atorvastatin vs rosuvastatin
- Every page shows its review status honestly and a universal "at a glance" sidebar; Drug schema
  carries active ingredient, class, mechanism, routes, prescription status, contraindications,
  interacting drugs and food, alcohol, pregnancy and breastfeeding warnings
- Compiler: jurisdiction-aware references, vocabularies, sources required on every clinical fact,
  completeness rules for full-depth pages, review-status indexability, products and the checker
  index; packaging, prerendering, sitemaps, redirects and the smoke test cover the new sections

## v1.1.2 — 2026-09-12

Search Console verification meta tag and Google Analytics 4

- Search Console verification token and Google Analytics 4 measurement id for anatomynexus.com
- Google Analytics 4 behind a config value; clean URLs require prerendering
- Live check: every curl has a connect and total timeout so a stalled request cannot hang the job

## v1.1.1 — 2026-09-12

Cache-safe deploys. The first v1.1.0 deploy served pages of the new release with the previous
release's cached scripts (no fingerprinted file names, one-day cache lifetime), which broke the page
scripts until the cache expired.

- Every internal module import, script tag, stylesheet link and data fetch in the package carries
  `?v=<version>`, so cached modules of one release are never used by another
- Deploy guide: purge the hosting cache once after each release

## v1.1.0 — 2026-09-12

Search architecture release: the site becomes Anatomy Nexus, every page is prerendered static HTML
with complete metadata and structured data, and the URL, sitemap, redirect and credibility rules of
the SEO architecture specification are implemented (see SEO.md).

- Brand: Anatomy Nexus everywhere (pages, explorer, manifest, social cards); home page rewritten
  ("Explore the Human Body. Understand Medicine.") with hub links and featured entities
- URLs: clean trailing-slash URLs for every entity (`/conditions/gout/`), canonical anatomy pages at
  `/anatomy/<organ>/` with `/organs/` as a browse hub, `/medical-terms/`, `/drug-classes/`; ids
  renamed to canonical slugs (complete-blood-count, x-ray, ct-scan, pet-scan); 205 URL aliases
  (synonyms, abbreviations, brand names, old ids) as one-hop 301 redirects; query URLs,
  `index.html`, missing trailing slashes and retired paths redirect; unknown slugs are real 404s
- Prerendering: `tools/prerender.mjs` writes every page as static HTML; scripts hydrate only
- Metadata: title pattern, unique descriptions, canonical, robots, Open Graph and Twitter tags on
  every page; JSON-LD graph (Organization, WebSite + SearchAction, BreadcrumbList, MedicalWebPage
  with citations, MedicalCondition, Drug + DrugClass, MedicalTest, ImagingTest, MedicalProcedure,
  AnatomicalStructure, AnatomicalSystem, MedicalSignOrSymptom, HowTo, DefinedTermSet, ItemList)
- Content: 12 full anatomy articles (heart, brain, lungs, liver, kidneys, stomach, pancreas, aorta,
  coronary arteries, knee joint, spine, large intestine); 23 drug-class pages; losartan; summaries
  for every imaging modality and medicine; references for every physiology and symptom page
  (298 references, each with publisher, evidence tier and date checked); "start here" priority
  pages per hub; content dates
- Credibility: About, editorial policy, medical review policy, references policy, corrections
  policy, disclaimer and contact pages; an "About this page" block with author, review status,
  last-updated date and source count on every entity page; structured sources with tiers
- Hubs: intro, start-here pages, category filters, A–Z groups, body-system links, other sections;
  breadcrumb lists with schema on every page; related topics from the knowledge graph
- Performance: click-to-load 3D model with a static preview image on article pages (the model no
  longer loads with the page); previews rendered from the atlas (also used as social images)
- Build and QA: sitemap index with one file per section and meaningful lastmod; robots rules;
  generated `.htaccess` URL rules; `tools/qa/serve.py` emulates them; the smoke test checks
  metadata, schema, breadcrumbs, sources, redirects, sitemaps, prerendered HTML and hydration;
  a weekly reference-link check; the Release, Deploy and Pages workflows build the prerendered
  package; indexability quality gate in the compiler

## v1.0.0 — 2026-09-12

First production release, live at https://anatomynexus.com.

- 3D anatomy explorer: 2,234 selectable pieces (1,671 named structures) in 16 systems from
  BodyParts3D 4.0, streamed as meshopt-compressed glTF; search, organs, regions, isolate, x-ray,
  three-plane slicing, exploded and inventory views, labels, deep links, embeds
- Body system and organ pages with live 3D and related clinical topics
- Physiology (30), symptoms (18), conditions (40), medical tests (26), imaging (7),
  procedures (14), medications (24), first aid (16), health (7); 149-term medical dictionary
- Knowledge graph with 3,247 validated typed links and computed reverse links; universal search
- Study tools: identify and locate structures in 3D, flashcards, quiz banks, viva questions
- Accessibility and phone layout pass; strict Content-Security-Policy with no inline scripts
- Production packaging (clean URLs, sitemap, headers, 404), CI smoke tests, Hostinger deployment
