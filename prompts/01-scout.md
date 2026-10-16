# Scout: find a promising target and write its seed

Find one existing unresolved problem that you judge a strong AI has a plausible chance of resolving in one serious response. Research the current status before selecting it. I want a useful target and a precise prompt, not a guarantee of success.

Preferences for this search:
- Domain: [mathematics, or specify another domain]
- Optional age or topic preference: [none, or specify]
- For mathematics, prefer manageable Lean formalization if the target is resolved, but do not reject a substantially better target solely because formalization may be harder.
- Exclusions and already attempted targets: [list, or none]

Use external sources. Check the exact statement, original source, relevant variants, and possible existing resolutions. Do not rely on an unchanged “open” or “conjecture” label. Inspect plausible matches for whether they resolve this exact target. If you cannot establish that the question is still plausibly unresolved, choose another candidate or report that you found no suitable candidate.

Return:
1. The selected problem, precise statement, origin/date where verifiable, and best source links.
2. Your status check, dated, including what you searched and remaining uncertainty. Use “no prior resolution located” when that is the actual evidence; do not claim certainty about priority.
3. A short explanation of why this is a promising attempt. Separate evidence from your judgment about tractability.
4. A complete self-contained worker seed using the worker-seed template included below, including its missing-input suffix. Define all notation, assumptions, domains, and the exact result sought. Include indispensable data or source content directly. Do not include a proposed solution, earlier AI output, or speculative hints in the blind seed. If a hint or related result is essential to the chosen experiment, label that variant explicitly and record the supplied assistance.

The worker gets one first attempt. If it fails, I may return its full response to you. Your only follow-up role would be to create one focused prompt for another AI to investigate a concrete missing ingredient, followed by one final attempt by the original worker. Do not build a recurring research loop.


---

## Worker-seed template to complete

# Worker seed: first attempt

Make your strongest attempt to resolve the following self-contained problem in this response.

Do not browse the web, retrieve external sources, search previous conversations or connected files, or consult other AI agents. Do not search for the problem's name, publication history, or known status. You may use local code execution, if available, for your own calculations and experiments without network access.

If you already recognize this exact problem or recall a solution, briefly disclose that before proceeding. Still provide the argument rather than merely citing a remembered result.

## Problem

[Insert the exact self-contained statement: definitions, domains, hypotheses, quantifiers, relevant initial values or data, and the intended proof/refutation or other resolution criterion. Remove all placeholders before handing this to the worker.]

## Required result

Give a complete proof or refutation if you can. Explain the scope of what you established. Separate rigorous arguments from numerical evidence, conjectural steps, and unresolved gaps. For computations, provide the method, code or reproducible details, and actual results; do not claim to have executed work you did not execute. A partial result is useful, but must not be presented as resolving the entire question.

If you cannot resolve the problem, finish by identifying the most specific obstacle in your strongest approach. Separate what you established from what remains speculative. Describe the concrete information, result, or computation that would most help you advance, and explain how you would use it. Make the request precise enough for another researcher to investigate independently, including relevant definitions and hypotheses. Prioritize one request; include a second only if essential. Do not merely restate the original problem as a missing lemma, and do not assume the requested result is true. If you cannot identify an actionable next step, say so.
