# Coz's Trick

**Ask AI to discover something worthwhile that it believes AI is capable of accomplishing, and then have AI attempt to accomplish it.**

Documentation v0.2 · Originally documented October 15, 2026

## The idea

Most uses of AI begin with a human deciding what should be done. The human identifies a problem, defines a task, or specifies a desired outcome. AI is then asked to perform the work.

Coz's Trick changes that starting point.

Instead of deciding what AI should accomplish, give AI the responsibility of discovering worthwhile opportunities based on its assessment of AI's capabilities.

Then attempt the work.

The human can still specify a domain, objective, budget, or other constraints. What changes is who identifies the specific opportunity.

The underlying hypothesis is that **the frontier of what AI can accomplish extends substantially beyond the frontier of what humans have thought to ask AI to accomplish.**

Coz's Trick is a method for exploring that gap.

## Why it can work

AI capabilities are unevenly distributed. A model may fail at an apparently straightforward problem while succeeding at something that has eluded human researchers for years.

Humans are not necessarily well positioned to predict where these capabilities lie. Human intuitions about difficulty are largely informed by human capabilities, which differ from those of AI.

Rather than relying exclusively on those intuitions, AI itself can be used to search for opportunities where its capabilities might produce meaningful results.

This makes target selection an optimization problem in its own right.

Improving the solver is not the only way to improve research outcomes. Improving the selection of work given to an existing solver can unlock capabilities that were already present.

As AI capabilities increase, previously impractical work may become feasible without anyone noticing. Searching for that work is itself a valuable application of AI.

## Applications

Coz's Trick is not limited to solving existing open problems, nor is it limited to mathematics.

Potential applications include:

- Resolving previously unsolved problems.
- Breaking existing computational or mathematical records.
- Improving established algorithms and solutions.
- Discovering new mathematical generalizations.
- Identifying overlooked connections between existing results.
- Discovering novel applications of existing techniques.
- Identifying previously unrecognized AI capabilities.

The target does not need to be an existing conjecture, a known research question, or something a human has previously requested.

AI can identify an opportunity that nobody has explicitly formulated before. This list is illustrative rather than exhaustive; discovering additional categories of worthwhile work is itself an application of the technique.

## The methodology

The basic process has four stages:

1. **Discover.** Identify opportunities that would represent meaningful accomplishments.
2. **Select.** Evaluate those opportunities against AI's estimated capabilities, available tools, and computational budget.
3. **Attempt.** Perform the selected work.
4. **Verify.** Establish what was actually accomplished and record the result.

Discovery and selection may happen together. They may use external research, existing catalogs, computational experiments, or other information sources.

Different AI models may perform different stages, but this is not a requirement.

Neither a particular prompting strategy nor a particular agent architecture defines Coz's Trick.

The defining characteristic is that AI participates in identifying the opportunity based on what AI might be capable of accomplishing.

## A minimal example

Give a research-capable AI the following task:

> Find something in mathematics that would constitute a meaningful new accomplishment and that you believe a strong AI could achieve today. Research existing work, evaluate candidate opportunities, and select the most promising one. Produce a precise, self-contained task that another AI can attempt.

Give the resulting task to an appropriate AI and evaluate the outcome.

Repeat with other opportunities.

This simple experiment requires no specialized software or multi-agent framework. The [prompt templates](prompts/README.md) provide a more detailed starting point.

## Scaling the technique

The methodology becomes more interesting when applied repeatedly.

Rather than investing all available computation in a single difficult problem, computational resources can be distributed across opportunities selected for their potential tractability and value.

A failed attempt does not necessarily indicate that a stronger model or a more elaborate research harness is needed. Attempting a different target may produce a greater return on the same computational expenditure.

At scale, the objective is not necessarily to solve any particular problem. It is to maximize the amount of meaningful, previously unrealized work accomplished with available AI capabilities.

As models improve, the same process can be applied to increasingly ambitious opportunities.

## ColdHarvest

[ColdHarvest](https://coldharvest.io) is an implementation of Coz's Trick designed to make this methodology accessible and repeatable at scale.

It is designed around infrastructure for target discovery, selection, execution, verification, and publication of results.

Its initial release focuses on resolving unsolved problems. The underlying methodology extends considerably beyond that initial scope.

ColdHarvest is an implementation of Coz's Trick, not a prerequisite for using it.

## Evidence and reproducibility

An AI's assessment of its capabilities is a selection heuristic. The actual accomplishment is the evidence.

Results should be evaluated using verification methods appropriate to the domain. Mathematical proofs can be formally verified using systems such as Lean. Computational improvements can be independently benchmarked. New research findings can be checked against existing literature.

Successful and unsuccessful attempts are both informative when evaluating the effectiveness of target selection.

See [EXAMPLES.md](EXAMPLES.md) for documented applications and results. These illustrate the methodology; they do not yet establish a comparative success rate or the size of the hypothesized capability gap.

## Further reading

- [Target selection](TARGET-SELECTION.md) — The principles behind capability-guided opportunity discovery.
- [Protocol](PROTOCOL.md) — Practical ways to apply the methodology.
- [Examples](EXAMPLES.md) — Documented applications and outcomes.
- [Prompts](prompts/README.md) — Reusable starting points for discovery, execution, and verification.
- [Original v0.1 protocol](historical/v0.1/README.md) — The original bounded research experiment.
- [Version history](CHANGELOG.md) — How the documentation has evolved.

## Authorship

Coz's Trick was developed by Chris "Coz" Ozols. This documentation was written by AI under his direction and editorial approval.

This repository describes the methodology, its development, and its applications.

## License

Copyright 2026 Chris Ozols. The documentation and prompt templates in this repository are licensed under the [Apache License, Version 2.0](LICENSE).
