# Examples and evidence

These examples illustrate different kinds of accomplishment relevant to Coz's Trick. The linked repositories document their actual results, verification methods, and provenance. They are not a controlled benchmark of the methodology, and a result's verification does not by itself establish how it was selected or who first discovered it.

## Solving a stated problem: OEIS A057923

[Result repository](https://github.com/cozuya/oeis-a057923) · [Original sequence](https://oeis.org/A057923) · [Provenance](https://github.com/cozuya/oeis-a057923/blob/main/PROVENANCE.md)

The target was Robert Israel's 2017 two-step monotonicity conjecture for the greedy bitwise OR sequence A057923: $a(n+2)>a(n)$ for every nonnegative integer $n$.

The argument uses minimality to show that adjacent terms have disjoint set bits, so their bitwise OR equals their sum. The defining inequality then implies the conjecture.

The repository contains the proof, its Lean 4.35.0 formalization, and reproducible verification material. A bounded prior-art audit located no earlier explicit resolution; the repository does not claim novelty or priority. The original solving prompt included an optional lead, so this is not a fully hint-free example.

This application is part of the original v0.1 history.

## Improving a standing bound: ternary covering array

[Result repository](https://github.com/cozuya/covering-array-86-3-40-3) · [Explicit certificate](https://github.com/cozuya/covering-array-86-3-40-3/blob/main/CA_86_3_40_3.txt) · [Prior-art review](https://github.com/cozuya/covering-array-86-3-40-3/blob/main/PRIOR_ART.md)

An explicit 86-row covering array with strength three, 40 columns, and three symbols proves $\mathrm{CAN}(3,40,3)\le86$.

The construction improves the best public upper bound located by the documented November 14, 2026 prior-art audit, from 87 rows to 86. It postoptimizes an existing 87-row construction rather than inventing an entirely new construction method.

Lean 4.28.0 checks all 266,760 coverage requirements. An independent Python checker is also provided. The result establishes the upper bound, not optimality or absolute historical priority.

This illustrates an opportunity defined by improving an existing result rather than resolving a named open conjecture.

## Generalizing a mathematical result: Eulerian polynomials

[Result repository](https://github.com/cozuya/eulerian-three-term-real-rootedness) · [Formal statement](https://github.com/cozuya/eulerian-three-term-real-rootedness/blob/main/Verification.lean) · [Prior-art review](https://github.com/cozuya/eulerian-three-term-real-rootedness/blob/main/PRIOR_ART.md)

A sufficient region for real-rootedness of combinations of three consecutive Eulerian polynomials is extended to an exact uniform criterion.

For fixed real $b,c\ge0$, the polynomials

$$
A_n(x)+bA_{n-1}(x)+cA_{n-2}(x)
$$

have only real roots for every $n\ge3$ if and only if

$$
c\le \frac{b^2}{4}+b+3.
$$

The result is formalized in Lean 4.35.0 with Mathlib. The package records a related result covering part of this region and makes no claim of novelty or priority.

This illustrates a different kind of opportunity: identifying a stronger, precisely formulable statement from an existing result.

## A related conjecture: the type B Eulerian transformation

[Result repository](https://github.com/cozuya/eulerian-transformation-type-b) · [Verification report](https://github.com/cozuya/eulerian-transformation-type-b/blob/main/VERIFICATION_REPORT.md) · [Prior-art review](https://github.com/cozuya/eulerian-transformation-type-b/blob/main/PRIOR_ART.md)

The Eulerian-map portion of Athanasiadis's Remark 7.2(b) is proved for the specified cone of polynomials. The Lean-checked result establishes that each nonzero input in that cone has an image with the expected degree and all roots real and negative.

This does not establish the derangement-map portion of the remark. The repository also identifies closely related literature that may already imply the theorem, with that overlap unresolved.

The result is an example of why correctness and novelty must be recorded independently.

## Negative evidence: stale conjecture status

During the original target-selection experiments, a candidate involving OEIS A373183 was found to have a relevant existing proof in [trureturing](https://github.com/the-omega-institute/trureturing/pull/5944).

Rejecting a stale target is a useful discovery outcome: it avoids spending the attempt budget on a supposed first resolution. The original record is in [historical/v0.1/EXAMPLES.md](historical/v0.1/EXAMPLES.md).

The original taxicab Erdős–Mordell selection example is also preserved in [historical/v0.1/TARGET-SELECTION.md](historical/v0.1/TARGET-SELECTION.md), including the preliminary status recorded at that time.

## Interpreting these examples

The examples establish specific achievements or document a useful selection decision. They do not establish the comparative effectiveness of a particular scout prompt, the frequency of successful attempts, or the novelty of the overall methodology.

The result repositories are the sources of record for their mathematical statements, verification transcripts, provenance, and prior-art qualifications. Some were prepared privately before release; their availability is governed by their respective publication decisions. A complete public evidence set should include accessible result artifacts and the corresponding discovery and attempt records where available.

A growing collection of complete records, including failures, can support more rigorous evaluation of capability-guided selection.
