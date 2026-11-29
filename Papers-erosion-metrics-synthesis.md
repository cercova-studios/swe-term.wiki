# Paper synthesis: erosion metrics for an archgraph–CPG convergence

Status: draft

## Decision and local failure

**Decision.** Should swe-term absorb archgraph-mcp by running its architecture
and erosion metrics on Fleet CPG facts instead of archgraph's own tree-sitter
extractor?

**Recommendation: do not converge now.** Keep archgraph standalone and align its
metrics with the published definitions. Keep the CPG engine on the plan in
[#41](https://github.com/cercova-studios/swe-term/issues/41). Reopen under the
conditions in "Search closure".

The question touches these parts of `ARCHITECTURE.md`:

- §9: analyzer and enrichment adapters (Target).
- §12 item 6: the Fleet CPG engine (proposed, not accepted).
- §10 invariant 11: incomplete graph absence is `unknown`.
- §10 invariant 12: unknowns stay explicit.

archgraph-mcp is a local prototype outside this repository. Its README describes
its metrics as "SlopCodeBench-aligned".

## Evidence map

| Mechanism | Foundational anchor | Direct proposal | Evaluation challenge | Independent support | Remaining unknown |
|---|---|---|---|---|---|
| Per-function erosion and verbosity across checkpoints | Cyclomatic complexity (McCabe 1976), clone metrics | SlopCodeBench v2 (2603.24755) | SlopCodeBench Appendix B.3: LOC correlates more strongly than erosion with next-checkpoint pass rate and cost | 2605.02741: architecture smells correlate ρ = 0.94 with LOC | Whether any metric adds value *beyond* LOC. B.3 reports one metric at a time, so incremental value is unmeasured. |
| Graph-level architecture metrics (cycles, instability, coupling) | Architecture-erosion literature (not located in this pass) | None found | 2605.02741 size confound | None | Predictive value with size controlled |
| CPG control- and data-flow slop detection | Joern-style CPGs; dead-path detection over control flow (named by one reviewer, not deep-read here) | None found for agent "slop" | — | — | Whether it detects agent slop; the swe-term CPG has no control-flow or data-flow facts in any case |

## Convergence and disagreement

**Where the evidence converges.** Two independent lines indicate that size
dominates structural quality signals:

- SlopCodeBench Appendix B.3. Univariate correlations with the next checkpoint:
  LOC −0.212 (pass rate) and 0.502 (cost); erosion −0.018 and 0.167.
- 2605.02741. Spearman ρ = 0.94 between total LOC and raw architecture-smell
  counts.

They share no authors, use different detectors (Radon-style CC and AST-grep
versus PyExamine) and different agents. Both study Python only.

**What the evidence does not show.** Neither paper shows that structural metrics
add *no* value beyond size. B.3 compares metrics one at a time. Two reviewers
noted this independently, so the packet does not claim it.

**What the validated metrics need.** SlopCodeBench's erosion and verbosity use
no import graph, call graph, control flow or data flow. Erosion is per-callable.
Verbosity is a repository-wide line ratio built from AST-grep matches and clone
spans. Both need an AST pass, not graph facts.

**Where terminology misled.**

- The user-supplied Perplexity thread and secondary sources describe draft-era
  definitions: Ruff lint rates and churn in erosion, a 45-criteria LLM rubric in
  verbosity. Neither paper version uses them.
- The thread cites arXiv 2103.11392 for metric and Import Linter claims. That
  paper is a practitioner-perception study.
- The case for a "CPG" in slop detection rests on Joern's control and data flow,
  which swe-term's Def/Call CPG does not have.

## Local code findings that bear on the decision

**Reviews.** Three independent reviews read the code against seven numbered
claims:

- a fresh Claude agent;
- Codex (`codex exec`, read-only sandbox);
- Gemini, through the Antigravity CLI in plan mode. Antigravity built
  archgraph, so this reviewer is not independent of the author.

All three agreed on these findings:

| Finding | Evidence | Reviewers |
|---|---|---|
| archgraph's "SlopCodeBench-aligned" erosion uses CC ≥ 15 and a raw CC sum, not CC × √SLOC over CC > 10 | archgraph `src/graph/mod.rs:290-301` | all three |
| archgraph's verbosity and `slop_penalty` are weighted composites with uncalibrated constants. SlopCodeBench explicitly rejects composite scores ("Alternative Metrics"). | archgraph `src/erosion.rs:8-32` | all three |
| Only the three graph kernels (topology, centrality and community, 581 lines) take a bare graph. Snapshot assembly and the semantic layer need archgraph's extractor outputs. | archgraph `src/graph/{topology,centrality,community}.rs`, `src/graph/mod.rs:28-29` | all three; Codex adds that the diff, penalty and trajectory consumers could survive a producer change if their input semantics hold |
| CPG lowers TypeScript only. archgraph covers C, Rust, Go, Python and TypeScript. swe-term itself is Go. | `engine/cpg-lowering-typescript/src/lib.rs` | all three |
| A graph built from bare callee names merges common names into artificial hubs and loses receiver identity. Resolution must keep ambiguous calls `unknown` (invariant 11). | `engine/cpg-lowering-typescript/src/lib.rs:91-125` | all three |

Findings raised by a single reviewer and verified in source:

- **CPG store reopen-order bug (Codex), pre-existing and independent of archgraph.**
  `write_overlay` always records `layer: 1` (`engine/cpg-store/src/lib.rs:92`).
  `discover_manifests` sorts only by layer (`:145`), and `Engine::open` takes the
  last manifest as HEAD (`engine/cpg-engine/src/lib.rs:24`). After a restart with
  two or more overlays, the merge order and HEAD depend on directory iteration
  order. Overlays should be ordered by following `parent_revision`.
- **Metric continuity (Codex).** archgraph's clone ratio is computed from a
  truncated 200-pair list, and its trajectory rows carry no metric version.
  Correcting the formulas would create artificial steps in recorded trends
  unless rows are versioned. Not independently verified beyond Codex's
  citations: `src/extract/clones.rs:85`, `src/semantic/store.rs:89`.

**Steelman for convergence**, combined from the reviewers:

- One parse could serve both call facts and quality measurements.
- CPG's parent-checked overlays could make per-checkpoint trajectories cost the
  size of the diff instead of the repository.
- CPG's file-scoped symbol identity and resolution tiers are stricter than
  archgraph's identity scheme.
- One sidecar seam could replace a second daemon and MCP surface.

None of these outweighs the parity gaps today. Each becomes relevant under the
reopen conditions below.

## Mechanisms selected

| Mechanism | Paper note | Local seam | Why now | Cheapest falsification | Final disposition |
|---|---|---|---|---|---|
| Per-function erosion and verbosity, tracked as a slope with LOC beside them | [Note 2603.24755](Papers-erosion-metrics-Note-2603-24755) | archgraph metric definitions; possibly `cmd/drift` later | archgraph claims alignment it does not have | Not an experiment: a correctness fix to match published formulas | reference-only |
| Size normalization of structural and graph metrics | [Note 2605.02741](Papers-erosion-metrics-Note-2605-02741) | Any future graph metric in an analyzer adapter | Prevents a graph metric that only restates LOC | Partial correlation of the metric with the outcome, controlling for LOC | reference-only |

No paper became an `experiment-candidate`. The decision needs no preregistered
run: the evidence and the code review both point the same way.

## Rejected and deferred paths

| Candidate or mechanism | Disposition | Reason | Reopen condition |
|---|---|---|---|
| Full convergence (CPG facts replace archgraph's extractor) | reject (now) | CPG lacks imports, visibility and kind, per-function metrics, a file inventory with coverage, revision-addressable snapshots, and four of archgraph's five languages | See "Search closure" |
| Joern-style control- and data-flow slop detection | defer | No evidence for agent slop; swe-term's CPG has no control or data flow | A paper or local measurement shows it finds slop that AST rules miss |
| arXiv 2103.11392 as metric evidence | reject | Practitioner-perception study; defines no metric | — |
| Erosion-metrics mapping study (asserted by the Perplexity thread) | defer | Not located; the citation pointed at the wrong document | Locate and read before citing |

## Experiment handoff

None. No candidate passed all admission gates, and the decision does not depend
on a result-producing run.

## Research-taste update

- **Highest-signal query family:** the benchmark's own name. Appendix
  sensitivity tables beat abstracts.
- **Noise:** secondary summaries mixing paper versions with draft-era
  definitions, and a "CPG" argument that silently assumed Joern's control and
  data flow.
- **What changed the ranking:** SlopCodeBench B.3 and the ρ = 0.94 size result.
  Together they made "does a graph metric beat LOC?" the gating question.
- **Unknown, not false:** whether graph metrics add predictive value beyond
  size.
- **Heuristics to inherit:**
  - Check the arXiv version before comparing numbers.
  - Verify any "aligned with paper X" claim against the formulas.
  - Ask every structural metric for its result controlling for LOC.

## Search closure

The search stopped because every mechanism family has a screened candidate or a
documented no-result. The leading evidence carries its own evaluation challenge.
Three independent code reviews agree on the decision.

Reopen convergence when any of these occurs:

1. A graph metric derived from CPG facts shows predictive value beyond LOC on
   agent trajectories.
2. A shared projection measurably improves verified blast-radius or impact
   results, judged on labeled import-only cycles, ambiguous calls and isolated
   files. Codex suggested this condition.
3. A large-repository, many-checkpoint use case makes full re-extraction cost
   measurably matter.
4. The CPG engine gains multi-language lowering and a file inventory, and §12
   item 6 is accepted.
