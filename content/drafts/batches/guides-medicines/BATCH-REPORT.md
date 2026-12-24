# guides-medicines: batch report

Wave 1 (2026-11-03): 12 guides. Wave 2 (2026-12-11): 13 more guides, so that every medicine on the site is linked from at least one guide except the two diagnostic agents (fluorodeoxyglucose-f18, iodinated-contrast), left for the scans batch. 25 guides in fragment.json; check_batch.py ends "ok".

Twelve guides, all through the two-pass protocol (separate author and checker subagents). `check_batch.py` on `fragment.json` ends "ok".
Searches used: about 180 of 200 (authors about 87, checkers about 92; a few calls were refused by a usage limit and are included).
Topics from the seed list not written: steroid tablets (prednisolone), proton pump inhibitors (omeprazole), medicines and driving (budget).

Every guide is shorter than the author's first draft because the second pass removed unsupported sentences. Several bodies are below the 700-word
guideline (antidepressants 616, alcohol and antibiotics 575, antibiotics and viruses 593, statins 632); they were not padded.

## Guides (first-pass counts from the second-pass report)
- how-long-antidepressants-take-to-work (28 supported, 2 textbook, 14 unsupported, 1 wrong; body 616 words, below target; crisis route present; 7 searches)
- warfarin-apixaban-medicines-and-food (27 supported, 15 unsupported; body 797 words; review: missed-dose rules, vitamin K/DOAC statements and the paracetamol INR caveat rest on NHS inform, SPS and trust pages rather than nhs.uk; apixaban alcohol sources conflict and the text says so; 6 searches)
- ibuprofen-and-paracetamol-together (25 supported, 2 textbook, 22 unsupported; body 755 words; review: NHS adult ibuprofen page itself never read, NHS pages differ on ibuprofen overdose 111 vs 999 so it is left out; 7 searches)
- metformin-what-to-expect (26 supported, 1 textbook, 10 unsupported, 1 wrong; body 742 words; review: Diabetes UK and NHS pregnancy-page claims rest on search summaries; 7 searches)
- alcohol-and-antibiotics (29 supported, 2 textbook, 18 unsupported; body 575 words, below target; review: its report was classified partly by keyword rules so per-claim url/newSentence fields are incomplete; NHS 111 Wales page seen via summaries only; one reference is an ouh.nhs.uk leaflet; 8 searches)
- ace-inhibitors-arbs-and-amlodipine-compared (28 supported, 1 textbook, 22 unsupported; body 783 words; review: NICE NG136 points kept from nice.org.uk search results only; missed-dose advice verified for amlodipine only; no explicit pharmacist/GP route for non-urgent questions, only 999, NHS 111 and 'a doctor'; 8 searches)
- opioid-painkillers-explained (18 supported, 25 unsupported, 1 wrong; body 717 words; weak/strong section, FRANK number and fpm.ac.uk reference removed; tolerance attributed to the NHS tramadol page; 8 searches)
- reliever-and-preventer-inhalers (22 supported, 2 textbook, 22 unsupported, 1 wrong; body 692 words; 'never a reliever alone' reattributed to NHS inform; 8 searches)
- why-antibiotics-do-not-work-for-viruses (24 supported, 1 textbook, 22 unsupported; body 593 words, below target; review: nhs.uk Antibiotics/Antibiotic resistance pages never returned so NHS inform and NHS England carry those claims; 'finish the course' reported as attributed statements, not an instruction; UKHSA-type sentence sourced to the DHSC campaign page; 8 searches)
- statins-common-questions-answered (first-pass 45 sentences: 33 supported, 2 textbook, 10 unsupported; body 632 words, below the 700 target; searches: author 7, checker 9)
- sedating-and-non-sedating-antihistamines (33 supported, 1 textbook, 11 unsupported, 2 wrong; body 759 words; chlorphenamine driving line and 999 allergy list reworded to retrieved text; MedlinePlus (US) added as second publisher; 8 searches)
- levothyroxine-timing-and-other-medicines (30 supported, 10 unsupported, 1 unsafe (a 999 sentence, removed); body about 705 words; nhs.uk attributions rest on search summaries quoting the page; calcium/iron spacing labelled US and cites NHS trust leaflets; thyroid-crisis signs carry the NHS 111 route only; 7 searches)

## For a human reviewer
- Search summaries blended pages throughout; nhs.uk sub-pages often did not return as their own text. Several attributions rest on summaries that named the page.
- ace-inhibitors guide has no explicit pharmacist/GP route for non-urgent questions (only 999, NHS 111, "a doctor").
- alcohol-and-antibiotics report was classified partly by keyword rules, so per-claim url/newSentence fields are incomplete.
- Site contradiction: the site's salbutamol page calls it "safe" and gives a "more than twice a week" threshold; the inhalers guide does neither.
- fpm.ac.uk is absent from HOST_META in tools/build-content.py and OFFICIAL in tools/validate_article.py; the opioid guide no longer cites it.
- No medicine names in these guides were found to clash with content/interactions.json by the author sessions (not checked exhaustively).

## Wave 2 (2026-12-11): second batch of searches, about 187 of a new 200
Same two-pass protocol: one author subagent and one separate checker subagent per guide. The inhalers guide also now links `inhaled-corticosteroids` (link only, no new text).
First-pass counts from each second-pass report:
- beta-blockers-bisoprolol-and-metoprolol (24 supported, 2 textbook, 19 unsupported; body 698 words; 999 signs credited to the NHS bisoprolol page only; 'mainly slows the heart' rests on BHF; Kent community trust booklet cited; author 7 + checker 7 searches)
- omeprazole-and-proton-pump-inhibitors (22 supported, 1 textbook, 19 unsupported, 1 wrong (esomeprazole named as an NHS alternative); body 723 words; onset 2-3 days / up to 4 weeks kept, attributed to the NHS common questions page; sources disagree on the urgency level for black, sticky poo; author 7 + checker 7 searches)
- clopidogrel-and-antiplatelet-medicines (30 supported, 2 textbook, 23 unsupported; body 726 words; serious bleeding -> A&E and allergic reaction -> 999 as the NHS side-effects page says; atrial fibrillation use rests on one source; SITE CONTRADICTION: NHS common questions says clopidogrel starts working within an hour, the site's onset field says "over several days at the usual daily dose"; author 7 + checker 7 searches)
- steroid-tablets-prednisolone-explained (27 supported, 1 textbook, 21 unsupported; body 656 words, below target; hospital-leaflet claims removed; the NHS list of uses was not retrieved, so the asthma and COPD links were dropped; author 7 + checker 7 searches)
- gtn-spray-for-angina (23 supported, 2 textbook, 17 unsupported, 2 wrong; body 750 words; all dose counts, minute counts and the tablet-expiry figure removed; 999 chest-pain signs come from the NHS heart attack page; "less effective with frequent use" rests on a BHF booklet and sits awkwardly with the NHS common-questions page; author 7 + checker 7 searches)
- alendronic-acid-for-osteoporosis (23 supported, 1 textbook, 27 unsupported; body 655 words, below target; 'bones may get stronger in about 6 to 12 months' kept, attributed to the NHS from a summary whose top link was the common-questions page; SITE NUANCE: the NHS text says a doctor may suggest a dental check-up before starting, the site lists it as a requirement; author 6 + checker 7 searches)
- furosemide-water-tablets-explained (24 supported, 2 textbook, 24 unsupported; body 723 words; NHS 111 overdose line may sit on the how-and-when page rather than side effects; BHF potassium/sodium wording cited to a BHF leaflet; author 7 + checker 7 searches)
- allopurinol-for-gout (31 supported, 2 textbook, 15 unsupported; body 785 words; 'first eight weeks' figure removed; tests links dropped; SITE CONTRADICTION: NICE NG219 says offer allopurinol or febuxostat first-line (allopurinol first only with major cardiovascular disease), the site's xanthine-oxidase-inhibitors page calls allopurinol 'the first choice'; author 7 + checker 7 searches)
- insulin-types-and-hypos (first check: 22 supported, 3 textbook, 22 unsupported, 1 wrong, leaving 436 words; a separately checked extension added 12 supported sentences, 7 cut; final body 630 words; the nhs.uk hypo page gives glucagon-related 999 triggers, 'not responding normally / unconscious' is NHS 111 Wales wording, both cited; author 6+4, checkers 7+4 searches)
- clarithromycin-and-other-medicines (25 supported, 2 textbook, 16 unsupported, 3 wrong; body 694 words; NHS names only epilepsy medicines, warfarin/ticagrelor and statins, other interacting drugs credited to UK product information (emc SmPC); H. pylori section rests on one local NHS guideline (nottsapc.nhs.uk); SITE NOTE: taste disturbance is not on the NHS patient pages, only NHS England Pharmacy First documents; author 7 + checker 7 searches)
- flu-vaccine-who-and-why (29 supported, 3 textbook, 14 unsupported, 2 wrong (out-of-date egg-allergy advice, rewritten to current UKHSA/Green Book wording); body 711 words; no 999 route found in NHS text, so none is given (vaccinators treat reactions on the spot, NHS 111 and pharmacist/GP routes kept); eligible-condition list rests partly on a GOV.UK blog: check against the live nhs.uk list; author 7 + checker 7 searches)
- hrt-estradiol-what-to-know (33 supported, 2 textbook, 18 unsupported; body 764 words; NICE sentences and reference removed (not re-retrieved); 999 kept for clot/stroke signs per the NHS oestrogen side-effects page, a newer NHS page puts sudden chest pain under pharmacist/doctor but keeps 999 for suspected lung clot or stroke (conflict noted in report); 'small increase' wording from a search summary; author 6 + checker 7 searches)
- testosterone-treatment-explained (24 supported, 2 textbook, 23 unsupported, 1 wrong (gel sites); body 717 words; several monitoring/side-effect sentences rest on NHS trust leaflets (RUH Bath, North Cumbria); no NHS 999 wording was found, so clot-like warning symptoms are given from MedlinePlus (labelled US) as 'report to a doctor right away'; shared-care and waiting-time sentences removed (local documents only); author 7 + checker 7 searches)

### For a human reviewer (wave 2)
- Site contradictions to check: clopidogrel onset (NHS says within an hour; the site says over several days at the usual daily dose); xanthine-oxidase-inhibitors page calls allopurinol "the first choice" but NICE NG219 offers allopurinol or febuxostat first-line; the clarithromycin/macrolides pages attribute taste disturbance to NHS patient pages, which do not list it; the alendronate page lists a dental check before starting as a requirement, the NHS text says a doctor may suggest one.
- Bodies below 700 words after cuts (not padded): prednisolone 656, alendronic acid 655, insulin 630 (after a checked extension), beta blockers 698, clarithromycin 694.
- Several guides cite NHS trust or local NHS documents (testosterone, clarithromycin H. pylori section, beta blockers Kent booklet, HRT UCLH page); their hosts may give build notes.
- Some guides have more than 6 references (HRT 9, clarithromycin 9, testosterone 8): the checkers kept every URL that supports a published sentence.
- No 999 route could be sourced for the flu vaccine or testosterone guides; they give the routes the retrieved text supports.
