# Capability-guided opportunity discovery

The distinctive feature of Coz's Trick is not autonomous task execution. It is the use of AI to identify worthwhile work based on an assessment of AI's ability to perform that work.

The scope is broader than searching for known open problems. An opportunity may be a previously unasked question, an improvement to an existing artifact, a new application of an established technique, or a capability that has not yet been demonstrated.

## What makes an opportunity promising?

An opportunity has several relevant dimensions:

- **Value:** what would be gained if the attempt succeeded?
- **Tractability:** how plausible is success with the available models, tools, and information?
- **Cost:** what resources are needed to attempt and evaluate it?
- **Verifiability:** what evidence would distinguish a real accomplishment from a plausible-looking answer?
- **Prior work:** what already exists, and what incremental contribution would the proposed result make?

These are selection criteria, not a mandatory numerical score. Their importance depends on the objective. A proof of a modest conjecture can be valuable because it is inexpensive to attempt and rigorously checkable; a more ambitious discovery may justify a larger investment.

The AI's judgment is a forecast rather than privileged access to its own capabilities. The relevant evidence includes recognizable structure, applicable methods, available tools, existing partial results, and the cost of testing an idea. The outcome of the attempt is the eventual test of that forecast.

## Search the space of accomplishments, not just tasks

When selecting work, it is useful to distinguish three cases:

| Opportunity | Example | What would count as success? |
| --- | --- | --- |
| Existing target | A published open conjecture | A valid proof or refutation of the exact statement |
| Improvement target | A known construction or algorithm | A strictly better result on an equivalent specification |
| Newly formulated target | A possible generalization of a known theorem | A precisely stated, worthwhile new result supported by a valid argument |

These categories overlap. None exhausts the space of potential accomplishments.

A discovery step should be permitted to formulate its own candidates rather than merely rank a fixed list, unless the experiment intentionally constrains the search. Selection from a catalog is also useful: the catalog may itself be the output of earlier AI-guided discovery.

## Why capability-guided selection matters

Human expertise remains valuable, especially in identifying meaningful contributions and evaluating evidence. The hypothesis is not that AI forecasts difficulty perfectly or that human judgment is obsolete.

The relevant difference is that human and AI capabilities are not identical. A problem that is tedious or unintuitive for a person may fit a model's learned mathematical patterns, search tools, or ability to generate and test code. Conversely, an apparently simple question may defeat a strong model.

A fixed set of human-selected problems can therefore underrepresent what a model can accomplish. Searching for good matches between available capabilities and worthwhile work can yield results without changing the solver.

This is a distinct research lever from training a stronger model, increasing inference compute, or adding further rounds of critique to an existing attempt.

## Practical discovery patterns

**Live discovery.** A research-capable AI searches primary sources, software, datasets, and related work. It proposes opportunities, investigates their status, and selects promising candidates.

**Catalog discovery.** AI can discover and screen opportunities ahead of time, producing a reusable catalog. An attempt can subsequently select from that catalog without repeating the original discovery research. The status and exact statement of catalog entries may need updating.

**Opportunity formulation.** Rather than retrieving an already stated task, AI may inspect existing results for a missing generalization, neglected relationship, or improvement. The discovery stage must formulate the contribution precisely enough for a worker and verifier to evaluate it.

**Adaptive discovery.** Recorded attempts can inform later selection. A pattern of successes, failures, or expensive verification can suggest new candidate families or changes to screening criteria. This need not require a continuously running agent.

## Establish the baseline

The meaning of "new" depends on the work. For known problems, search for an existing resolution of the exact statement rather than relying on an old open-status label. For improvements, identify a comparable baseline and match its assumptions, resources, and acceptance criteria. For newly formulated results, check related literature and determine whether a known theorem already implies the result.

The absence of a located precedent is bounded evidence, not proof of historical priority. A rediscovery can still demonstrate capability, but should not be counted as a first resolution or a new record.

## Selection and execution are separate questions

A scout may select a target without knowing its solution. It can also find a target whose tractability depends on an obvious method or relevant existing result.

The worker may be the same model, a fresh invocation, or another model. An experimental design can withhold speculative solution ideas to study unassisted performance, or retain useful leads to maximize accomplishments. Record the choice.

The best selection method depends on the objective. An experiment measuring capability might control the worker's context; an implementation maximizing useful results might deliberately provide additional context, tools, and verification.

## Measuring the effect

A collection of wins is evidence that certain accomplishments are within reach, not a measure of how frequently capability-guided selection works.

To test selection as a strategy, retain the candidates considered, the selected targets, the reasons for selecting them, the resources spent, and the outcomes. Compare against a suitable baseline at a comparable total budget, including the cost of discovery and verification.

The appropriate comparison may be a random or human-curated selection from the same pool, a fixed benchmark, or another selection procedure. Avoid interpreting differences in target value or evaluation difficulty as differences in solver capability.

The original worked selection example, including the taxicab Erdős–Mordell conjecture, is preserved in the [v0.1 target-selection document](historical/v0.1/TARGET-SELECTION.md).
