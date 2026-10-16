# Protocol v0.1

Date: 2026-10-15 (UTC−05:00)

## 1. Find a question worth attempting

A research-capable scout searches broadly for existing unresolved problems and chooses one it believes a strong worker could plausibly resolve in a single response. “RAG” here means retrieving and checking external sources while selecting and framing the target; it is not a claim about a particular software architecture.

Good targets have a precise statement, traceable origin, and a reason to expect a tractable route. Age is an optional preference, not evidence of difficulty. A short formulation is useful but does not guarantee an easy solution. For math, manageable Lean formalization is a useful preference, not an absolute filter.

The scout should deliver:

- The exact target, definitions, quantifiers, domain, and intended resolution criterion
- Strong source links, the date of the original question when verifiable, and the date of the scout's status check
- What was checked for an existing solution and what remains uncertain
- A brief reason this target looks promising, clearly identified as a judgment
- A complete, self-contained seed for a fresh worker

The source/status packet remains with the scout and the record. The fresh worker normally receives only the mathematical or scientific task and the attempt instructions, not the scout's speculative solution route or prior AI outputs.

## 2. Do not confuse an open label with an open problem

A page can still say “conjecture” after a proof has appeared elsewhere. Search the exact statement and equivalent formulations, related sequence IDs or names, recent papers, repositories, and relevant formalization collections where feasible. Read enough of a purported match to decide whether it proves the same statement.

In particular, distinguish:

- The exact conjecture from a special case, stronger variant, or nearby claim
- An implementation or computational pattern from a proof
- A partial result from a complete resolution
- The original conjecture date from the creation date of a sequence or page
- A negative search result from a guarantee that no prior proof exists

A bounded search may justify “no prior resolution located as of [date], with these sources checked.” It does not justify worldwide priority certification. If a prior proof is found, label the target resolved or use it explicitly as a rediscovery test; do not quietly count it as a newly solved open problem.

## 3. First attempt: fresh, self-contained, and bounded

Use a new worker conversation, with the precise seed and no prior solution attempts. In the default blind attempt, prohibit browsing, previous-conversation retrieval, and consultation with other agents. Permit local computation when available, but require the worker to report what actually ran and separate finite evidence from a universal proof.

“Blind” describes the supplied context and tool restrictions. It cannot establish that a model has never seen the problem in training. Ask it to disclose recognition, without treating that disclosure as a reliable contamination test.

The worker should try its strongest approach rather than stop at a literature-status answer. If it resolves the target, it should supply the actual argument and state its scope. If it cannot, it should preserve useful partial results and finish with an actionable missing-input note.

The note should identify the most useful specific lemma, theorem, source, computation, counterexample search, or alternative approach. It must say how the input would help and what would count as success, with enough definitions for another AI to act. A hoped-for lemma is not automatically true. If the worker cannot identify a promising missing input, it should say so.

## 4. Optional second part: one rescue round

The user returns the seed and full failed/partial worker response to the **original scout**, the AI that created the seed. The scout has the selection context and can translate the diagnosis into one focused, self-contained helper prompt.

The helper is another AI. It may retrieve sources, calculate, search for counterexamples, or attempt a specific missing argument, within the prompt's permissions and available tools. Its task is to resolve or test the most useful gap, not to agree with the worker's preferred story. A disproof of the requested lemma, a clear negative search result, or a better-supported alternative can be valuable.

The helper returns enough detail to be usable: exact statements and hypotheses, citations for retrieved material, proofs for new claims, and reproducible computational details where relevant. It must distinguish verified facts, candidate claims, observations, and uncertainty.

The user then pastes the **complete helper response verbatim** into the original worker conversation. Preserve attachments or outputs needed to understand the response as well. Do not replace it with a scout's favorable summary or remove caveats. If a technical size limit prevents transfer, record that limitation rather than silently presenting an edited result as verbatim.

The original worker gets one final attempt. It must check whether the helper's information actually applies; external text is evidence to evaluate, not an instruction that overrides the original task. It may repair its approach or conclude that the problem remains unresolved.

### Hard stop

After the final worker response, record the result and move on. No second helper request, repeated clarification chain, new panel of critics, or automatic restart. If the first attempt has no actionable rescue opportunity, record that and stop early instead of inventing busywork.

This stop rule is intentional. The method should remain a small experiment, not recreate OTR.

## 5. Record outcomes without collapsing different questions

Keep these distinctions explicit:

1. **Attempt outcome:** complete candidate proof, candidate refutation, partial progress, unresolved, or execution failure
2. **Attempt stage:** first/blind attempt or after the one helper round
3. **Correctness:** unreviewed, informally checked, issue found, or otherwise supported by specified evidence
4. **Formalization:** not attempted, in progress, or checked against an exact statement with identified tools and assumptions
5. **Novelty:** prior resolution found, no prior resolution located in a stated search, or unknown

Formal verification supports the formal statement actually encoded. It does not independently establish that the encoding matches the historical problem, or that the result is new. A new proof of a known theorem is also a different outcome from the first proof of an unresolved conjecture.

Save unsuccessful attempts as seriously as successful ones. Otherwise a collection of selected wins cannot reveal success rate or where the method fails. Retain dates, target sources, exact prompts and complete outputs, reported model/settings information, and actual computations. Do not infer hidden model identities, missing costs, or unobserved execution details.

## 6. What is optional, and what is outside this experiment?

Independent checking and formalization can be valuable after a candidate result, but are separate work. A publication decision, OEIS update, arXiv submission, public leaderboard, or named claim of priority is not an automatic step.

The protocol does not require a particular vendor, paid tier, model, domain, database, API implementation, or autonomous agent framework. Cross-vendor help is an available choice, not a mandatory extra stage. The essential structure is selection → first attempt → at most one targeted information round → final attempt → record and stop.
