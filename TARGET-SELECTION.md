# Target selection: “Find a problem you think you can solve”

The distinctive emphasis of **Coz's trick** is asking a research-capable AI to choose an unresolved problem that it judges tractable for a serious, bounded AI attempt. The question is not merely “what is open?” or “solve this famous problem.” It combines finding a target with judging its fit to the worker's capabilities.

Research, proof attempts, independent checking, formalization, and recording results all have established precedents. This document explains the selection step's role in this workflow; it does not claim that nobody has used such selection before.

## What “thinks it can solve” means here

Treat it as a fallible forecast, not privileged access to a model's competence. A useful explanation describes observable evidence: the sources checked, the statement's structure, relevant methods, rejected candidates, and the reasons for proposing a bounded attempt. It is not a transcript of hidden reasoning or a reliable account of the model's internal mechanism.

The scout is looking for a conjunction:

- **A real unresolved target:** an exact statement grounded in a source, with current checks for an existing resolution
- **Model–method fit:** recognizable mathematical structure that gives available techniques a plausible foothold
- **A feasible attempt:** a clear proof or refutation objective that can be tackled under the chosen tools and budget

Those signals are useful without already having a solution. Requiring the scout to solve everything first would collapse selection into the worker's job.

## Practical screening signals

Simple representations can matter more than an impressive title. A problem involving a few variables, explicit recurrences, absolute values, finite combinatorial objects, or exact polynomial identities may expose manageable case splits, invariants, certificates, or counterexamples. A known theorem for a restricted family can suggest a meaningful gap worth attempting.

These are preferences, not mandatory filters. A short statement can conceal enormous difficulty; a complex-looking problem can admit a decisive reduction. “Easy in Lean” is a separate consideration from “likely to resolve informally.” The scout should follow promising evidence rather than mechanically reject every target outside elementary mathematics.

Historical cleanup is equally important. Search the exact statement and variants, inspect later literature and relevant proof repositories, and distinguish a still-visible conjecture label from evidence of present open status. State the limits of that search. “No prior resolution located” is a defensible report; “nobody has proved this” requires more evidence.

## Worked selection example: taxicab Erdős–Mordell

Petrović, Malešević, and Banjac's paper appeared as a [2019 preprint](https://arxiv.org/abs/1901.08758) and a [2020 journal article](https://files.ele-math.com/articles/jmi-14-84.pdf). The journal's Theorem 2 covers a restricted positioned family; Conjecture 1 on page 1318 asks for the coefficient 3/2 for arbitrary triangles. The paper explicitly excludes general rotations from its proved treatment. That restriction matters because taxicab distance is not rotation-invariant.

The observed search also considered sequence problems. A342827 was rejected after finding a [resolution of the relevant Joshi–Rust formulas](https://vibemathed.com/problem/thue-morse-all-three-joshi-rust-first-occurrence-formulas); A389536 likewise had a stale open-status lead with a resolution in trureturing. A prime-density candidate, A210527, was considered, but the taxicab problem offered a more concrete fit for this attempt.

The attraction was fixed two-dimensional geometry with three vertices and explicit absolute-value, maximum, and rational expressions. Those features made finite cases, geometric reduction, or an exact counterexample plausible routes. They did not guarantee that any route would work. The existing restricted theorem provided additional structure without resolving the unrestricted target.

The seed made the task self-contained: exact distances, the determinant/max formula for distance to a side's supporting line, and a barycentric definition of a strictly interior point. It warned against arbitrary rotation and requested a proof or refutation. No candidate proof or speculative method hints were supplied. In particular, the scout had **not derived the worker's coordinate-median reduction before selecting the problem**.

Targeted web and proof-repository checks located no prior resolution of the exact target. That was bounded negative evidence, not verified worldwide novelty.

## What the outcome does and does not establish

As of this note, Coz reported receiving an informal proof in about eight minutes; Lean verification was pending. That is a promising outcome of selection, not yet a certified new discovery.

Success would show that this selected problem was within reach under the recorded conditions. It would not establish how many people had tried, why it remained listed as open, or that most open problems are similarly tractable.

Keep the denominator: record candidates screened, stale targets rejected, attempts made, failures, rescues, verification outcomes, prompts, and supplied hints. This is how an appealing selection intuition can become measurable evidence. The [existing bounded protocol](PROTOCOL.md), including its one-rescue stop rule, remains unchanged.
