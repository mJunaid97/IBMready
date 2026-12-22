Open points for the second pass
- indapamide, bendroflumethiazide: searches did not return the NHS route (111/GP) for non-allergic serious side effects. Retrieve it and add it to sideEffects.serious.
- All four: brands is {} (no brand names were retrieved).
- Class lists: drug-classes beta-blockers.medications and alpha-blockers.medications do not include atenolol or doxazosin (not patched).
- doxazosin: two NHS wordings differ on a missed dose, so it is omitted.
- drug-classes thiazide-diuretics is new, in items/indapamide.json; bendroflumethiazide depends on it.
- Text comes from search summaries, not page text.
