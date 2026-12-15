# Exact-name routing tied the full rule

December 15, 2026 · [Experiment 107](https://github.com/cercova-studios/swe-term/issues/107) · [Frozen protocol](https://github.com/cercova-studios/swe-term/issues/107/artifacts/1) · [Separate 106 miss review](Search-106-misses)

The exact-name rule failed its strict improvement criterion. Keep the local default. The pilot could rarely distinguish routing policies. The ranker discarded every word on 29 of 40 primary questions. Only eight of the remaining eleven offered an eligible call. Neither lexical policy took one.

| Evidence complete | Local | First eligible | Full | Exact | Either baseline succeeded |
|---|---:|---:|---:|---:|---:|
| Primary | 4/40 | 5/40 | 4/40 | 4/40 | 5/40 |
| Go | 4/20 | 5/20 | 4/20 | 4/20 | 5/20 |
| TypeScript | 0/20 | 0/20 | 0/20 | 0/20 | 0/20 |
| Cross-file | 0/20 | 1/20 | 0/20 | 0/20 | 1/20 |
| Local answers | 4/20 | 4/20 | 4/20 | 4/20 | 4/20 |
| Identifier-rich challenge | 16/40 | 17/40 | 17/40 | 17/40 | 19/40 |
| Go | 9/20 | 11/20 | 9/20 | 9/20 | 11/20 |
| TypeScript | 7/20 | 6/20 | 8/20 | 8/20 | 8/20 |
| Cross-file | 5/20 | 7/20 | 6/20 | 6/20 | 8/20 |
| Local answers | 11/20 | 10/20 | 11/20 | 11/20 | 11/20 |

Three independent AI authors worked from source and compiler links without seeing the policies or earlier results. These are constructed questions. Nineteen challenges reuse primary evidence lines. Compare policies within each set only. The difference between sets cannot quantify the effect of changing wording. One repository per language limits generalization.

## Every outcome change

Both lexical rules produced identical success flags on each question. Exact versus full had zero wins, zero losses and 40 ties in each set. Exact versus local had 0/0/40 primary and 1/0/39 challenge. Exact versus unconditional had 0/1/39 primary and 2/2/36 challenge. All two-sided paired sign p values were 1. These comparisons cannot establish equivalence.

| Case | Source inspection |
|---|---|
| g01 primary | Only unconditional followed NewRouter to NewMux. The fresh tree and pool allocations at mux.go line 53 were missing locally. |
| g21 challenge | The same unnamed constructor supplied the pool factory on lines 52–56. This overlaps g01. |
| g30 challenge | Only unconditional reached chain.go lines 43–46 for reverse middleware wrapping. The question named updateRouteHandler but omitted chain. |
| t24 challenge | Both rules matched makeMap. Following it exposed the null-prototype lookup at makeMap.ts lines 10–13. Local lacked the body. |
| t29 challenge | The earliest call led to endBatch. Staying local retained the second map lookup at dep.ts line 390. |
| t32 challenge | The first call led to makeMap. Staying local preserved the built-in symbol filtering at baseHandlers.ts lines 35–39. |

## Every change between lexical policies

Full followed eight calls in the challenge and exact followed four. Four keyword-only hops changed packets. None changed the score.

- g25 used “calls” and reached MethodNotAllowed. Both missed the context lookup.
- g32 used “inside” and reached chain. Both missed the Use guard.
- g37 used “inside” and reached RouteContext. Both missed dispatch path selection.
- g39 used “helper” and reached RouteContext despite “Skip”. The preview already covered the answer.

No observed routing difference isolates negation. Exact drops both keyword matching and the negation veto. The TypeScript compiler reported TS2322 in ref.ts at line 278. The diagnostic stays in the snapshot. Neither arm establishes complete graph coverage.

## Cost and checks

| Policy | Primary mean tokens | Challenge mean tokens | p50 ms | p95 ms | Peak worker MiB |
|---|---:|---:|---:|---:|---:|
| Local | 575.1 | 1969.4 | 0.467 | 6.033 | 109.88 |
| First eligible | 596.4 | 1868.4 | 0.464 | 9.608 | 109.47 |
| Full | 575.1 | 1936.8 | 0.526 | 6.853 | 109.72 |
| Exact | 575.1 | 1957.2 | 0.631 | 6.748 | 109.47 |

One scored round and 32 additional timing rounds balanced all four starting positions. Each latency distribution covers 2,560 selection and rendering observations, including empty results. Excludes index, retrieval and model costs. The token means include the empty previews.

Verified the terminal hashes, 132 ordered batches, 10,560 observations, identical preview bytes, first eligible targets, lexical decisions, source text, largest fitting windows, scores and budgets. The fixture kept the original ranking filter. Thirteen Go and sixteen TypeScript primary questions contained no term with an uppercase letter after the first character. Examples include single-word names such as Use and Handle. All 40 challenge previews were nonempty.

## Next decision

Test first-stage retrieval on new, independently authored questions before another routing comparison. Hold rendering and budgets fixed. Measure usable terms, empty previews, required caller or local lines, eligible calls and complete packets separately. Check common words, short identifiers and case collisions. Keep exact enumeration separate. Use the prior misses only for development.
