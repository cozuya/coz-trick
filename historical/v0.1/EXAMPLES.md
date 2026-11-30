# Historical example and cautions

## A057923: a successful pipeline before the rescue extension

Repository: https://github.com/cozuya/oeis-a057923

Problem source: https://oeis.org/A057923

The target was the two-step monotonicity conjecture a(n+2) > a(n) for the sequence starting 0, 2, with each next term chosen as the least nonnegative integer making the adjacent bitwise OR increase. The conjecture was attributed in the source to Robert Israel, August 13, 2017; the sequence's older creation date is not the conjecture date.

The resulting argument uses minimality to show adjacent terms are bit-disjoint, so their bitwise OR equals their sum. The defining strict inequality then gives two-step monotonicity. The repository contains the proof, Lean formalization, verification material, and provenance.

This was an AI-assisted result directed by Coz. The recorded prompt included an optional lead involving Neder/jOEIS, so it should not be represented as a fully hint-free discovery. The repo's provenance is the source of record for what was supplied and done.

This example predates the one-rescue-round extension documented here. It is not evidence that the rescue extension has been tested successfully. A formal proof also does not settle worldwide historical priority; “no prior resolution located” remains the appropriate scoped search claim when that is all the evidence supports.

## A373183: why stale status labels matter

A related target-selection exercise encountered an existing proof of the relevant recurrence conjecture in the trureturing project:

- https://github.com/the-omega-institute/trureturing/pull/5944
- https://github.com/the-omega-institute/trureturing/blob/c4ad17618205e87115e5fe3b7a13203fbab6fcb8/D5/S1/Digit/DyadicRowPolynomialRecurrence.lean

The lesson is methodological: an entry that still presents a question as conjectural is not sufficient evidence that it remains unresolved. Exact-statement prior-art checking belongs in target selection and in any later novelty claim. A successful independent solution of an already resolved problem should be recorded as such, rather than discarded or counted as a first resolution.

These examples are context, not a benchmark dataset or a measured success rate.
