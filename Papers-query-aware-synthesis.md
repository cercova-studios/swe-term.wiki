# Test the decision to follow a call

December 14, 2026 · [Search record](Papers-query-aware-search-plan) · [RANGER transfer](Papers-query-aware-Note-2509-25257) · [Static expansion](Papers-dependency-expansion-synthesis)

[Experiment 105](https://github.com/cercova-studios/swe-term/issues/105) improved complete evidence from 14 to 19 of 40, but local coverage fell from 13 to 11 of 20. The four losses followed a parser, two default-option lookups and a date conversion. This failed the local guard. Keep local expansion as the comparator and reserve those cases for development.

**Disposition** · Query-conditioned one-hop expansion is an experiment-candidate. Hold the preview, eligible edge, scope and token budget fixed. Compare against both local and unconditional expansion on fresh answer sites. Assess whether the decision preserves each baseline's unique successes. Treat the lexical rule as a local hypothesis. No backend change, tool retirement or production default follows.
