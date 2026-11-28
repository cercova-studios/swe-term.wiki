# Paper note: Benchmarking the Benchmarks

Archived from [`dev` at `fb57d48`](https://github.com/cercova-studios/swe-term/blob/fb57d489425e3680b27cda5b2c8521ff11d3cb57/docs/research/papers/model-dependent-harness/notes/2607.02577.md) under [#35](https://github.com/cercova-studios/swe-term/issues/35).

Final disposition: experiment-candidate

The paper audits tool-calling evaluation and reports disagreements between
benchmark evaluators and expert review, plus material variance in repeated LLM
judging. Its key transfer is an evaluator audit: task outcome, tool correctness,
side effects, evidence validity, and process quality must remain distinct.

Transfer: label the same swe-term trajectories with deterministic checks, two
human passes, and repeated model-judge calls. Report disagreement per dimension,
not a collapsed average. The paper's benchmark-specific corrected components are
not imported.

Sources: <https://huggingface.co/papers/2607.02577>,
<https://arxiv.org/abs/2607.02577>.

source-insights entry: `bc40775fc19adc6fa74b9aed` (general findings and cited evidence).
