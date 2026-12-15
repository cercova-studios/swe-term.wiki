# Test the decision to follow a call

December 14, 2026 · [Search record](Papers-query-aware-search-plan) · [RANGER transfer](Papers-query-aware-Note-2509-25257) · [Static expansion](Papers-dependency-expansion-synthesis)

[Experiment 105](https://github.com/cercova-studios/swe-term/issues/105) improved complete evidence from 14 to 19 of 40, but local coverage fell from 13 to 11 of 20. The four losses followed a parser, two default-option lookups and a date conversion. This failed the local guard. Keep local expansion as the comparator and reserve those cases for development.

**Disposition** · Query-conditioned one-hop expansion is an experiment-candidate. Hold the preview, eligible edge, scope and token budget fixed. Compare against both local and unconditional expansion on fresh answer sites. Assess whether the decision preserves each baseline's unique successes. Treat the lexical rule as a local hypothesis. No backend change, tool retirement or production default follows.

## Registration 1 result · December 14, 2026

[Experiment 106](https://github.com/cercova-studios/swe-term/issues/106) met the [preregistered](https://github.com/cercova-studios/swe-term/issues/106/artifacts/1) numerical criteria for considering a larger trial. Keep local expansion as the default pending human review.

| Strategy | Complete evidence | Go | TypeScript | Mean tokens | Follow-up p95 |
|---|---:|---:|---:|---:|---:|
| Local | 19/40 | 9/20 | 10/20 | 1841.0 | 4.694 ms |
| Always follow the first eligible call | 21/40 | 7/20 | 14/20 | 1937.9 | 5.434 ms |
| Query-aware | 23/40 | 9/20 | 14/20 | 1875.8 | 5.426 ms |

The query-aware rule retained every success from either baseline. The four gains over local came from named TypeScript targets. Following isDraft exposed the draft check, revokeScope showed cleanup, shallowCopy supplied the array copy and isDraftable showed both marker checks. All seven keyword-only hops tied local. The two gains over unconditional expansion came from staying in Go caller code. Following equalASCIIFold from a preceding function hid the protocol decision. Following isData hid writer cleanup.

All three strategies missed 17 questions. Choosing between these two destinations alone cannot recover them. Study initial ranking and call selection separately.

Each question counted once. Thirty additional rounds measured follow-up selection and rendering only. The paired sign tests gave p = 0.125 against local and p = 0.500 against unconditional expansion. The author knew the rule and each language had one repository. This offline pilot measures evidence visibility. It leaves agent accuracy and live search latency open.

## December 15 follow-up

[Independent comparison](Search-107-routing) found identical evidence outcomes for both rules. The initial ranker produced 29 empty primary previews. The [17 earlier misses](Search-106-misses) also show cases where the caller was visible and the first eligible edge was unhelpful. Separate initial retrieval from call selection. Keep observed questions for development.
