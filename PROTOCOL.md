# Applying Coz's Trick

The methodology is a pattern for identifying and accomplishing worthwhile work. This document describes a practical implementation without requiring a particular agent architecture, model vendor, research budget, or number of attempts.

## 1. Specify the search space

Set constraints appropriate to the goal:

- A domain or an open-ended search space.
- What would constitute a worthwhile accomplishment.
- Models, tools, available evidence, and computational budget.
- Exclusions and any requirements for verification or publication.

The constraints should not unnecessarily predetermine the specific opportunity. The search may span existing targets, improvements, and newly formulated contributions.

## 2. Discover and select

Ask a research-capable AI to find or formulate candidate accomplishments that fit the constraints. The AI should investigate the relevant state of existing work, estimate tractability, and select a promising candidate.

A usable discovery output contains:

- An exact statement of what is to be accomplished.
- Why it would matter and what already exists.
- A reason the available AI capabilities might be a good fit.
- The proposed evaluation criterion and expected resources.
- A complete task suitable for an appropriate worker.
- Relevant sources and unresolved questions about the baseline or prior work.

The [opportunity-discovery prompt](prompts/01-discover.md) and [domain-specific prompts](prompts/README.md) are starting points.

It is acceptable for the scout to report that no sufficiently promising candidate was identified. That is preferable to manufacturing an opportunity.

## 3. Attempt the selected work

The worker receives the precise task and any context allowed by the chosen experimental design.

A fresh invocation with a self-contained seed is useful when testing how much the solver can accomplish independently. A context-rich attempt is useful when the objective is to achieve the result as efficiently as possible. The [worker seed](prompts/02-attempt.md) supports either variant.

An implementation may use one response, a bounded agentic run, multiple workers, or a more elaborate research harness. Set an appropriate stop rule and retain the result, including unsuccessful attempts.

A claimed accomplishment should include the artifact needed to evaluate it: a proof, a construction, code, a dataset, an experiment, or other concrete evidence.

## 4. Verify the accomplishment

Evaluate the actual output independently of the scout's confidence and the worker's claims.

- Mathematical proofs: check the exact statement and argument; formally verify when feasible.
- Computational records: check the witness against the original constraints and compare it with the correct record.
- Algorithmic improvements: test correctness, equivalent semantics, resource usage, and a reproducible baseline.
- New findings: assess the evidence and whether it supports the stated conclusion.

The [verification prompt](prompts/03-verify.md) helps plan and conduct an appropriate evaluation. A verifier's favorable response is not a substitute for running a formal checker or reproducible experiment where one is available.

Correctness, exact-statement fidelity, and novelty are distinct. A proof of a known theorem can be correct without representing a new discovery; a faster algorithm can be valid without beating the relevant existing baseline.

## 5. Record and decide what to do next

The [attempt record](templates/attempt-record.md) captures the selection process, execution, evidence, and outcome.

Record whether the result is complete, partial, unresolved, disproved, or affected by an execution failure. Record verification and prior-art status separately. Retain the resources consumed, not just the outcome.

Depending on the objective, stop, allocate another bounded attempt, investigate a specific missing ingredient, publish the verified result, or select another opportunity. The decision should follow the available evidence and budget rather than require completion of a fixed target at all costs.

## Implementation patterns

### Minimal manual experiment

1. Ask an AI to discover and select an opportunity.
2. Give the resulting task to an AI capable of attempting it.
3. Verify and record the result.

This requires no dedicated application.

### Catalog-based implementation

Use AI-guided discovery to populate and maintain a catalog. Then select an entry and attempt it under a defined solving and verification process. Discovery and execution can be separated in time, and the catalog can be shared across attempts.

ColdHarvest applies this pattern to unsolved problems in its initial release. This is one application rather than the definition of Coz's Trick.

### The original bounded rescue experiment

The October 2026 v0.1 protocol used a research-capable scout, a fresh worker, and at most one targeted helper round after an unsuccessful first attempt. Its exact instructions, prompts, and stop rule remain in [historical/v0.1/](historical/v0.1/README.md).

A rescue round remains a legitimate implementation choice, but it is not essential to the general methodology.

## Scope and boundaries

Coz's Trick does not require that a human delegate all research judgment. Human-defined constraints, evaluation, and editorial approval are compatible with the method.

Research access, independent critics, formal verification, and automation can improve an implementation. None alone defines the technique. The distinctive step is capability-guided discovery and selection of the work itself.
