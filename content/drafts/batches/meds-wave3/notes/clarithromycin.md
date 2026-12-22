# clarithromycin: notes
Known issue (taste credited to NHS patient pages): CONFIRMED as doubtful.
- Search of https://www.nhs.uk/medicines/clarithromycin/side-effects-of-clarithromycin/ returned: nausea, stomach cramps, diarrhoea, bloating, indigestion, headaches, trouble sleeping. Summary: "Taste changes aren't mentioned on that page". (Search summary, not a direct page fetch, which is blocked.)
- Existing `sideEffects.source` on the page is "NHS: Clarithromycin" while `common` includes "A changed sense of taste".
- Support for taste: https://www.medicines.org.uk/emc/product/7072/smpc ("most frequent and common adverse reactions ... abdominal pain, diarrhoea, nausea, vomiting and altered taste").
- content/drug-classes.json#macrolides classEffects says "Taste disturbance (clarithromycin)"; its references are NHS/BNF/NICE, not the SmPC.
- Suggested (maintainer): add the SmPC to the references of the macrolides class page. The article here credits taste to the UK product information, and the patch adds that reference to the medicine page. The sideEffects field was not patched (NHS page does not contradict it, only omits it).
- The article says the retrieved NHS patient pages did not mention taste (2 sentences: section 2 and FAQ 1). The second pass may prefer to cut these.
Not covered: H. pylori use (in the page's usedFor) was not retrieved, so the article omits it. content/blog/clarithromycin-and-other-medicines.json has sources for it.
