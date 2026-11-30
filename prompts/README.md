# Prompt templates

These are starting points, not mandatory wording. Adapt them to the domain, available tools, and the objective of the experiment.

| Prompt | Purpose |
| --- | --- |
| [01-discover.md](01-discover.md) | Discover or formulate worthwhile opportunities and select a promising one |
| [02-attempt.md](02-attempt.md) | Attempt a precisely defined accomplishment |
| [03-verify.md](03-verify.md) | Evaluate correctness, value, and the relevant prior-work baseline |
| [domains/open-problems.md](domains/open-problems.md) | Discovery focused on unresolved questions |
| [domains/improvements.md](domains/improvements.md) | Discovery focused on records, algorithms, or other existing results |
| [domains/generalizations.md](domains/generalizations.md) | Discovery focused on new statements or relationships |

The domain-specific prompts can replace or supplement the discovery prompt. Bracketed placeholders should be filled in or removed before use.

A worker can receive the discovery output directly or a distilled task seed, depending on whether useful context is desired. Independent checking and any formal or computational verification follow the attempt.

Use the [attempt record](../templates/attempt-record.md) to preserve inputs, outputs, resources, and outcomes. The original five-prompt, one-rescue workflow remains available in [historical/v0.1/prompts/](../historical/v0.1/prompts/01-scout.md).
