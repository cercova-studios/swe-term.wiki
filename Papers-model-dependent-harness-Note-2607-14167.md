# Paper note: Structured Feedback Improves Repair in an LLM Agent Loop

Archived from [`dev` at `fb57d48`](https://github.com/cercova-studios/swe-term/blob/fb57d489425e3680b27cda5b2c8521ff11d3cb57/docs/research/papers/model-dependent-harness/notes/2607.14167.md) under [#35](https://github.com/cercova-studios/swe-term/issues/35).

Final disposition: experiment-candidate

The paper's abstract compares raw diagnostics against feedback identifying a
failure location, observed value, and admissible alternatives in 50 paired
TextWorld games. It reports that complete feedback improves terminal success,
while location plus observed value alone stays near raw diagnostics; prose and
keyed JSON perform similarly. The local hypothesis is therefore interface
information design, not JSON syntax.

Transfer: use the same repair fixtures, tool powers, call cap, and information
budget in both variants. Exclude additional semantic hints that cannot be
recovered from raw output. The paper's models, games, and headline scores do not
transfer automatically.

Sources: <https://huggingface.co/papers/2607.14167>,
<https://arxiv.org/abs/2607.14167>.

source-insights entry: `5b020288d6e0d825e949744d` (general findings and cited evidence).
