# Batch meds-e: report

Version 2, 25 December 2026. It replaces the version of 3 November 2026 (commit `347a5db`). Every figure was recomputed from the ledgers and reports, and every statement about the live pages was checked against v1.13.1.

## Status

All seven medicines and their seven drug classes are finished; none was skipped. The batch was merged in `2587965` and released in v1.10.0 on 3 November 2026. No content is left to merge, but the live pages need a follow-up fix: my second pass cut some correct safety information (rows 1 to 5 below).

The pages are source-verified, not clinically reviewed. All source text was read through search summaries, never as full pages.

## To fix on the live pages

New wording still has to go through the two-pass check.

### Safety information that is missing

| # | Page and field | What the live page says | What the source says |
| --- | --- | --- | --- |
| 1 | sumatriptan `cautions[0]` | Only "heart problems, including a previous heart attack". Angina and coronary heart disease are not named anywhere on the page. | NHS who-can page: coronary heart disease, chest pain (angina), heart rhythm problems (arrhythmia) or a previous heart attack. |
| 2 | sumatriptan `sideEffects.serious[1]` | Call 999 for a suspected heart attack, with no description of what one feels like. | NHS main page: severe pain or tightness in the chest. NHS side-effects page: for continued or increasing tightness or tingling in the face, arms, legs or chest, take no more and tell a doctor urgently or call 111. |
| 3 | sumatriptan `cautions[3]` and `article.faqs[2]` | NHS pages differ on children. It leaves out that sumatriptan is not officially approved for them, which the triptans class page on this site does say. | NHS who-can page: not officially approved for children; a specialist may sometimes prescribe it. Batch classes-a verified this too. |
| 4 | ondansetron `sideEffects.serious[0]` | No mention of an irregular heartbeat or fainting. They appear only in the last article section, from MedlinePlus (US). | UK leaflets: irregular heartbeat (uncommon) and a heart rhythm disturbance that can cause sudden loss of consciousness (rare). |
| 5 | lactulose `cautions[1]` | No mention of lactose intolerance, or of allergy to galactose or fructose. | The NHS lists them as reasons not to take it. The summary was less clear on this one, so confirm it on the full page. |

### Wording and labels

* **Notes about my research are visible to readers.** Sumatriptan `monitoring`, metoclopramide `howItWorks` and diazepam `howItWorks` say that the sources "do not describe" something. The class pages now have sourced mechanisms that could replace the last two.
* **Second person or direct instructions**, which the writing rules exclude: sumatriptan `sideEffects.serious[1]`, `cautions[11]`, `monitoring`, `article.sections[2]` and `article.sections[3]`; loperamide `summary` and `article.faqs[1]`.
* **Three source labels name the wrong publisher.** The `regulatory` records for ondansetron (prescription), diazepam (controlled) and zopiclone (controlled) are titled "NHS: ..." but link to medicines.org.uk or legislation.gov.uk. Readers see "UK" as the link text and the wrong title as its tooltip. Each page's own references already name the right publisher.
* **Lactulose `brands`** holds "Lactulose oral solution", which is a description. No UK brand was retrieved.
* **Lactulose `article.faqs[2]`** puts leaflet wording ("a liver disease that causes confusion") in a sentence about the NHS, which says "a condition caused by severe liver disease".
* **Diazepam `article.faqs[2]`** asks "Can diazepam be drunk with alcohol?", which needs rewording.

## How the second pass cut correct warnings

The checkers marked a sentence "unsupported" (in one case "wrong") when their own searches did not return it, and I applied every verdict without going back to the first-pass excerpt. Search summaries differ from run to run, so a line missing from one summary says little about the page itself.

Six correct statements were lost this way. The most serious was on zopiclone. The first pass had difficulty breathing, hallucinations and low mood as serious side effects, the checker did not see them, and v1.10.0 to v1.12.0 were released without them. v1.13.0 restored them, with suicidal thoughts and the routes to care. The other five are rows 1 to 5 above.

Version 1 said that more searches "would not have added much detail". That was wrong. 83 searches were unspent, four re-check searches on 25 December found the text for rows 1, 2, 4 and 5, and v1.13.0 extended the articles, delivered at 319 to 428 words each, to between 555 and 694 words with the same kind of source.

For later batches: when the first pass holds a direct excerpt and the second pass does not find it, search again before cutting. Never cut a safety warning only because one search did not return it.

## What was delivered

Paired figures are medicine + class page.

| Medicine | Class page | Article words, delivered | Article words, v1.13.1 | Sentences checked | Failed the check | Changed or cut |
| --- | --- | --- | --- | --- | --- | --- |
| sumatriptan | triptans | 428 | 694 | 56 + 5 | 19 + 1 | 23 + 2 |
| ondansetron | 5-ht3-receptor-antagonists | 349 | 591 | 41 + 7 | 10 + 1 | 16 + 2 |
| metoclopramide | dopamine-antagonist-antiemetics | 347 | 555 | 39 + 7 | 4 + 0 | 6 + 0 |
| loperamide | antimotility-agents | 343 | 671 | 45 + 7 | 13 + 2 | 13 + 2 |
| lactulose | osmotic-laxatives | 319 | 670 | 42 + 7 | 14 + 3 | 14 + 4 |
| diazepam | benzodiazepines | 361 | 685 | 44 + 8 | 4 + 1 | 4 + 1 |
| zopiclone | z-drugs | 353 | 663 | 42 + 8 | 8 + 1 | 8 + 1 |

* **Second pass:** 358 sentences, of which 263 supported, 14 textbook, 60 unsupported, 12 wrong, 9 unsafe and 0 unchecked.
* **Changes:** 96 sentences (27%) were changed or cut: the 81 that failed, and 15 that passed but were reworded, re-sourced or dropped as duplicates. Replacement sentences were not checked a third time.
* **My own tidy-ups:** four of the 96. Sumatriptan c01 and c34 and ondansetron c06 were removed as duplicates, and metoclopramide c18 was reworded.
* **Textbook sentences:** the ledgers mark 19 (5.3%), just over the 1-in-20 limit. Ten of them are route-to-care lines. After the second pass the figure was 14 (3.9%).
* **Searches:** 121 of 200. The first pass used 31, the seven second-pass checkers 86, and this version 4.

## Closed since version 1

| Item | Closed by |
| --- | --- |
| `tools/taxonomy.py` crashed on a class page that the taxonomy did not link | `2587965`, v1.10.0 |
| The seven class pages had no `page` link in `content/medication-taxonomy.json` | `2587965`, v1.10.0 |
| `content/interactions.json` named ondansetron as a plain substance | `2587965`, v1.10.0, which gave it its own `azithromycin-ondansetron` record |
| Class pages were thin | batches classes-a and classes-b, v1.10.4 |
| Availability notes for sumatriptan, loperamide and lactulose | v1.10.4 |
| Macrogol was not covered | its own page, v1.11.0; the osmotic laxatives class now lists it |
| Articles were short | v1.13.0 |
| Zopiclone serious side effects were incomplete | v1.13.0 |

## Do not apply scratch-fixes.patch

The file is on `claude/laughing-johnson-ox2ycb` only (commit `bf8d0c0`). It lets `check_batch.py` pass on the batch's old base, but it removes ondansetron from the azithromycin record without adding the pair record, so the interaction checker loses azithromycin with ondansetron. `check_batch.py` does not catch this. The fix in `2587965` keeps the pair. The patch is superseded and can be deleted.

## Source conflicts for a clinical reviewer

* **Sumatriptan and breastfeeding:** one NHS page says to wait at least 12 hours after a dose, another says breastfeeding is fine if the baby is healthy. The page says only that NHS pages differ.
* **Ondansetron and breastfeeding:** the NHS Specialist Pharmacy Service says it can be used with caution; UK manufacturers' leaflets advise against it. The page gives both.
* **Loperamide and breastfeeding:** the page gives only the NHS pregnancy page's view (acceptable). The NHS who-can page lists breastfeeding as something to check first, and some manufacturers advise against it.
* **Metoclopramide and breastfeeding:** NHS pages differ. The article has given both views since v1.13.0, but `cautions` says nothing.
* **Lactulose timing:** NHS pages say "at least 2 days" and "2 to 3 days" to work. For when to see a doctor, the first pass saw 4 or 5 days, and the article now says 3 days.
* **Length of treatment:** the zopiclone page gives the NHS figure (2 to 4 weeks). The diazepam page says only "short term" (NHS: up to 4 weeks), and the metoclopramide page gives no figure (MHRA: up to 5 days). All three should follow the same rule.
* **Zopiclone and driving:** the 12-hour advice is on the NHS main and how-to-take pages, not on its common-questions page.
* **Ondansetron `usedFor[0]`** says the age limits differ between uses. The leaflets are not consistent about children, so check it.

## Sourcing notes

* **Controlled status:** Schedule 4 Part 1 comes from legislation.gov.uk for diazepam and zopiclone. Class C comes from the ACMD report (diazepam) and Home Office Circular 008/2014 (zopiclone). For zopiclone the second pass used 2014 sources only.
* **Ondansetron is prescription-only:** seen on the emc entries for the 4 mg orodispersible tablets (first pass, the link used) and the oral solution (second pass).
* **Diazepam:** withdrawal symptoms in a newborn are from the manufacturer's leaflet. The route-to-care line in the dependence section follows the site's signposting rule and is not NHS wording.
* **Brands:** Imigran, Maxolon, Imodium and Zimovane are from emc, Valium from NHS inform, and Zofran from hospital guides. No US brands were added.
* **Class members:** zolpidem rests on an NHS page title and NICE TA77, and lorazepam and clonazepam on the ACMD report.

## Corrections to version 1

* The sumatriptan article was 428 words, not 438.
* The four tidy-ups are not marked as mine in the JSON reports, although version 1 and the reports' own notes say they are.
* The taxonomy did not already list all seven classes. It had no `z-drugs` entry, and antimotility agents were listed as `antidiarrhoeals`.
* The statement about unspent searches was wrong, as explained above.

## Files

* **On `content/meds-e`:** this report, `fragment.json`, and a ledger and a report for each of the 14 entities.
* **On `claude/laughing-johnson-ox2ycb`:** the same ledgers and reports, `scratch-fixes.patch`, and version 1 of this report until this one is merged.
* `fragment.json` is the text as delivered on 3 November. The live pages have changed since, and `check_batch.py` now rejects it because every entity already exists.
