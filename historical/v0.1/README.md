# Coz's trick

**A bounded way to find promising open problems, give an AI a serious first attempt, and optionally supply one missing ingredient before moving on.**

Documentation v0.1 · 2026-10-15 (UTC−05:00)

The central idea is simple: ask an AI with research access to find a genuinely unresolved problem that it thinks a strong AI has a plausible chance of resolving in one response. Have that scout turn the problem into a precise, self-contained prompt. Give the prompt to a fresh worker without the surrounding search history. Save what happens, including failures.

If the worker cannot finish, allow **one bounded rescue**: it identifies concrete missing information; the original scout turns that diagnosis into a research or computation prompt for another AI; that helper's complete response goes back to the original worker verbatim for one final attempt. Then stop and record the outcome.

This is a practical research experiment, not a promise of discovery. It is deliberately small enough to avoid turning into an open-ended multi-agent research campaign.

## The distinctive step: choosing the problem

Coz's emphasis is on asking the AI to **find an unresolved problem it judges it can plausibly solve**, rather than only asking it to solve a problem chosen for it. Retrieval, proof attempts, formal verification, and the optional rescue support that selection step; they are not claimed as new techniques here.

[TARGET-SELECTION.md](TARGET-SELECTION.md) explains the observable screening process, why the taxicab conjecture was selected, and what a successful attempt does and does not tell us about the model's judgment.

## Quick start

1. Give a research-capable AI the [scout prompt](prompts/01-scout.md). Ask for one selected target, sources, and a completed worker seed. Keep the scout's conversation available for a possible rescue.
2. Check the exact target and its reported open status. Prefer problems with a plausible short proof or counterexample and manageable formalization, when relevant.
3. Put only the completed [worker seed](prompts/02-worker-seed.md) into a fresh worker conversation. The default first attempt has no browsing or other-agent consultation; local calculations are allowed if available.
4. Save the seed and entire response. If there is a candidate resolution, assess it separately. A confident answer is not yet a verified discovery.
5. If unresolved, send the original scout the seed and full worker response with the [rescue-prompt creator instructions](prompts/03-create-rescue.md).
6. Give the resulting [helper prompt](prompts/04-helper.md) to another AI. Return its complete response, unedited, to the original worker using the [final continuation](prompts/05-final-attempt.md).
7. Stop after that final attempt. Fill out the [attempt record](templates/attempt-record.md), retain the actual files, and move to another target.

For precise scope and the stop rule, see [PROTOCOL.md](PROTOCOL.md).

## Why try it?

A model may be capable of resolving some neglected open problems without anyone having supplied the right problem and context. Finding a promising question can be a separate job from solving it. A failed first attempt may also reveal one specific knowledge or computational gap that a separate helper can fill.

These are hypotheses worth testing. This repository does not establish how often the method works, whether it outperforms another workflow, or that the workflow itself is new.

## What this repository contains

- [Problem selection: the central idea](TARGET-SELECTION.md)
- [Protocol and rationale](PROTOCOL.md)
- Five copyable [prompt templates](prompts/01-scout.md)
- [Attempt-record template](templates/attempt-record.md)
- [Historical example and cautions](EXAMPLES.md)

Replace bracketed placeholders before using a prompt. The templates are operational wording for this v0.1 protocol, not transcripts of earlier runs.

## Scope

The initial applications are mathematical problems. Lean-friendly targets are attractive because a proposed proof can later be checked formally. That preference does not restrict the idea to mathematics forever: a non-mathematical target needs an appropriately precise claim, accessible evidence, and a credible way to evaluate the result.

The bounded attempt ends when its result is recorded. Separate verification, formalization, literature checking, or publication may follow by choice; none is an automatic continuation or a new rescue loop.

## Authorship and sharing

This documents the idea and workflow developed by Chris “Coz” Ozols in conversation with AI assistants. Documentation was prepared with AI assistance. No claim of first invention of the workflow is made.

This repository is licensed under Apache 2.0; see the top-level [LICENSE](../../LICENSE). The original v0.1 text of this section, which predates that decision, is in commit [009fc86](https://github.com/cozuya/coz-trick/commit/009fc868073ab3ad3daab2f06e6f4f803035ef11).
