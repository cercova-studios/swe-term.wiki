# Paper note: AgentSpec

Archived from [`dev` at `fb57d48`](https://github.com/cercova-studios/swe-term/blob/fb57d489425e3680b27cda5b2c8521ff11d3cb57/docs/research/papers/temporal-journal-monitor/notes/2503.18666.md) under [#35](https://github.com/cercova-studios/swe-term/issues/35).

Final disposition: reference-only

## Identity and source

- arXiv ID and version: `2503.18666`; version not independently confirmed.
- Hugging Face page: <https://huggingface.co/papers/2503.18666>
- Original paper: <https://arxiv.org/abs/2503.18666>
- Publication status and date checked: arXiv preprint, checked 2026-08-31.
- Source path used: Hugging Face paper page.
- source-insights entry: `359dea8f79f4b5a4405bc0c9` (claim, mechanism, evidence, and evaluator audit live there)

## swe-term transfer

The paper validates the idea of runtime enforcement as a seam. A configurable
DSL and LLM-generated rules would add a second, unverified policy surface, so
they are specifically outside this experiment.

## Disposition

- [x] reference-only

It is useful contrast for explaining why the first implementation is closed and
table-driven rather than a general specification language.
