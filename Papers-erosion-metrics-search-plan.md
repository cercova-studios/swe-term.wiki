# Paper search plan: erosion metrics for an archgraph–CPG convergence

Status: draft

## Decision to inform

Should swe-term converge the archgraph-mcp prototype onto the Fleet CPG engine,
so that architecture-erosion metrics run on CPG facts instead of archgraph's own
tree-sitter extractor?

The smallest decision: whether the erosion signals with published evidence need
the graph facts that the CPG engine provides (definitions and resolved calls), or
only per-function measurements that any AST pass can supply.

## Local anchor

- **Unresolved question.** archgraph-mcp is a local Rust prototype of about
  10,200 lines, outside this repository. It reports structural and verbosity
  signals and an aggregate `slop_penalty`, and describes itself as
  "SlopCodeBench-aligned". The proposal was to absorb it by having its analysis
  consume CPG facts.
- **Relevant evidence.**
  - An adversarial code review of the convergence claim, 2026-11-28. It found
    that only archgraph's three graph kernels (topology, centrality and
    community, about 580 lines) are independent of its extractor.
  - The plan on [Fleet CPG engine implementation (#41)](https://github.com/cercova-studios/swe-term/issues/41).
  - `engine/cpg-schema/src/lib.rs`. The CPG schema holds only `Def` and `Call` facts.
- **Architecture seams.**
  - `ARCHITECTURE.md` §9, analyzer and enrichment adapters (Target).
  - §12 item 6, the Fleet CPG engine (proposed, not accepted).
  - §10 invariant 11: incomplete graph absence is `unknown`.
  - §10 invariant 12: unknowns stay explicit.
- **Implemented versus target.**
  - Implemented: the CPG engine lowers TypeScript only. It emits `Def` and
    `Call` facts with file-scoped caller identity (schema v2).
  - Target: no analyzer adapter consumes the engine yet.
  - swe-term's own drift sensor (`cmd/drift`) is Go-only.
- **Constraints.**
  - A local single binary, with heavy engines run as out-of-process sidecars.
  - No new language lowering without a reason.
  - Metrics that feed agent decisions must not present heuristic absence as fact.

## Mechanism inventory

| Mechanism family | Synonyms and failure terms | Why it could affect the local failure |
|---|---|---|
| Iterative code-quality degradation | slop, erosion, verbosity, long-horizon, checkpoints, compounding | Defines which erosion signals are measured and validated in agent trajectories |
| Architecture-level smells | god class, unstable dependency, scattered functionality, cyclic dependency | Could justify graph-level metrics that need CPG facts |
| Architecture erosion measurement | erosion symptoms, coupling metrics, reflexion model | Could supply validated graph metrics independent of agent benchmarks |
| Control- and data-flow slop detection | dead branches, single-use wrappers, redundant null checks, code property graph | The strongest argument for a CPG, if the evidence exists |

## Query log

| Date | Query | Source or endpoint | Result count | Fallback or error | Notes |
|---|---|---|---:|---|---|
| 2026-11-28 | `SlopCodeBench` | HF Papers search API | 1 | — | 2603.24755 |
| 2026-11-28 | `architecture erosion metrics` | HF Papers search API | 6 | — | 2605.02741 relevant; 2501.11543 adjacent; others off-domain (buildings) |
| 2026-11-28 | `architectural erosion symptoms` | HF Papers search API | 3 | — | All off-domain (civil engineering, imagery) |
| 2026-11-28 | `iterative coding benchmark code quality degradation` | HF Papers search API | 6 | — | 2603.24755 again; others single-shot quality benchmarks |
| 2026-11-28 | `code erosion agent checkpoints` | HF Papers search API | 6 | — | 2603.24755 again; agent-trace papers not screened |
| 2026-11-28 | `2103.11392` | HF Papers paper API | 0 | Not on HF; used arXiv export API | Practitioner-perception study, see Exclusions |
| 2026-11-28 | `2603.24755v2` | arXiv HTML | 1 | HF Markdown served v1; used arXiv HTML for v2 | Current version, dated 2026-05-07 |

A user-supplied Perplexity thread suggested the starting vocabulary: layered
fitness functions, emergent contracts frozen at checkpoint 1, and Joern for
control and data flow. The thread is a query source only. Several of its
citations point at the wrong documents, so none of its claims are used as
evidence.

## Candidate ledger

| Paper | Mechanism | Local fit | Evidence | Evaluator | Reproduction | Operational fit | Independent support | Screen decision |
|---|---|---|---|---|---|---|---|---|
| [2603.24755](https://huggingface.co/papers/2603.24755) SlopCodeBench | Per-function erosion and verbosity tracked across checkpoints | high | medium | high | medium | high | medium | deep-read |
| [2605.02741](https://huggingface.co/papers/2605.02741) AI-Generated Smells | Architecture-level smells vs. code volume | medium | low | medium | unknown | unknown | medium | deep-read |
| [2501.11543](https://huggingface.co/papers/2501.11543) Quantitative framework for ML architectural patterns | Pattern evaluation for ML systems | low | unknown | unknown | unknown | unknown | unknown | reject (title screen: ML-system patterns, not code erosion) |
| [2604.11641](https://huggingface.co/papers/2604.11641) CodeTracer | Traceable agent states | low | unknown | unknown | unknown | unknown | unknown | watch (not screened beyond title) |
| [2607.09510](https://huggingface.co/papers/2607.09510) Failure as a Process | CLI agent trajectory failure anatomy | low | unknown | unknown | unknown | unknown | unknown | watch (not screened beyond title) |

Deep-read notes:

- [Papers-erosion-metrics-Note-2603-24755](Papers-erosion-metrics-Note-2603-24755)
- [Papers-erosion-metrics-Note-2605-02741](Papers-erosion-metrics-Note-2605-02741)

## Exclusions

- **arXiv 2103.11392** ("Understanding Architecture Erosion: The Practitioners'
  Perceptive", 2021). The Perplexity thread cited it for Import Linter contracts
  and for erosion metrics. It is an exploratory practitioner study: forum
  discussions, a survey of 10 people and 4 interviews. It defines no metric.
  Rejected as evidence for any metric claim.
- **Joern-based slop detection.** The thread maps dead branches, null-check
  redundancy and wrappers onto Joern's control- and data-flow graphs, and labels
  that mapping as its own untested inference. No paper found tests it. The swe-term
  CPG engine also has no control-flow or data-dependence facts, so the mechanism
  would not transfer even if it were validated.
- **Erosion-metrics mapping studies.** The thread asserts that a systematic
  mapping study found no significant link between erosion and the "architectural
  complexity" and "architectural technical debt" metric classes. Its citation
  points at the wrong document. The study was not located in this pass.
- **Bound.** Hugging Face Papers and arXiv only. No blogs, leaderboards or
  repository documentation as evidence, per the discovery contract.

## Search stop conditions

- [x] Each mechanism family has a screened candidate or documented no-result.
  Control- and data-flow slop detection is a documented no-result.
- [x] The leading mechanism has an evaluation challenge or independent comparison.
  SlopCodeBench's own sensitivity analysis (Appendix B.3) and 2605.02741's
  volume result both challenge structural metrics against size.
- [ ] New queries mostly produce duplicates or vocabulary-adjacent results.
  Partly. The erosion-metrics literature in software-engineering venues was not
  searched beyond Hugging Face.
- [x] At least one bounded experiment could now change the stated decision.
  See the synthesis reopen condition.

## Open uncertainties

- Whether graph-level metrics (cycles, instability, coupling) predict any
  maintenance outcome once code size is controlled. Unknown, not false.
- The mapping-study claim about which metric classes relate to erosion.
  Unverified.
- Whether SlopCodeBench's "predictive correlation" is Pearson or rank-based, and
  its confidence intervals. Not checked in this pass.
- Independence: both deep-read papers study Python. Neither covers Go or
  TypeScript, the languages swe-term's own code and its CPG engine target.
