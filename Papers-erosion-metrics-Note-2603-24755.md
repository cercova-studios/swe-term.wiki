# Paper note: SlopCodeBench — Benchmarking How Coding Agents Degrade Over Long-Horizon Iterative Tasks

Final disposition: reference-only

## Identity and source

- **arXiv ID and version:** 2603.24755v2. HTML dated 2026-05-07; v1 dated 2026-03-25.
- **Hugging Face page:** <https://huggingface.co/papers/2603.24755>. Its Markdown export serves **v1**.
- **Original paper:** <https://arxiv.org/abs/2603.24755v2>
- **Authors and affiliations relevant to independence:**
  - Orlanski, Roy, Yun, Shin, Gu, Ge, Adila, Sala and Albarghouthi.
  - Institutions: University of Wisconsin–Madison, Washington State University and MIT.
  - The authors also maintain the benchmark and its rules.
- **Publication status and date checked:** preprint, checked 2026-11-28.
- **Linked code, data, models or project page:**
  - <https://www.scbench.ai/>
  - The upstream repository is reported as SprocketLab/slop-code-bench. Not inspected.
- **Source and fallback path used:**
  - Hugging Face Markdown (v1) for the method sections.
  - arXiv HTML for v2: metric definitions, "Alternative Metrics", Appendix B.3.
  - The arXiv export API for version metadata.
- **source-insights entry ID:** pending. General findings not yet published.

**Version note.** v1 and v2 differ in scale. v1 had 20 problems, 93 checkpoints,
11 models and 48 human repositories. v2 has 36 problems, 196 checkpoints, 15
agents and 473 human repositories. The erosion and verbosity definitions are the
same in both. Blog posts and repository documentation describe earlier draft
metrics: Ruff lint rates and churn inside erosion, and a 45-criteria LLM rubric
inside verbosity. Neither paper version uses those.

## Claim, mechanism and evidence (v2)

- **Claim.** Coding agents that extend their own code across checkpoints produce
  code whose complexity concentrates and whose redundancy grows. Structural
  erosion rose in 77% of trajectories and verbosity in 75.5%. Prompts for quality
  lower the starting level by up to a third but do not change the per-checkpoint
  slope.
- **Erosion.** mass(f) = CC(f) × √SLOC(f). Erosion is the share of total mass
  held by callables with CC > 10, the cutoff Radon uses.
- **Verbosity.** |lines flagged by 137 AST-grep rules ∪ clone lines| / LOC,
  bounded to [0, 1].
- **No graph input.** Neither metric uses an import graph, a call graph,
  control flow or data flow.
- **Design choice.** "Alternative Metrics" explicitly rejects composite scores
  such as the Maintainability Index. Erosion and verbosity are kept separate
  because they measure independent failure modes.
- **Calibration.** Agent code was 2.3× more verbose and 2.0× more eroded than
  473 open-source Python repositories. The human repositories degraded less often
  and by smaller margins across their git histories.
- **Sensitivity (Appendix B.3, Table 6).** Predictive correlation with the next
  checkpoint's outcome:

  | Metric | Next pass rate | Next cost |
  |---|---|---|
  | Reported erosion | −0.018 | 0.167 |
  | Best erosion variant | −0.136 | 0.095 |
  | LOC | −0.212 | 0.502 |
  | Max CC | −0.117 | 0.356 |
  | Clone ratio | −0.042 | 0.114 |
  | AST-grep hits / LOC | −0.052 | 0.151 |

  Size-heavy baselines are stronger raw predictors. The erosion family is
  stable across thresholds and size terms, but it predicts little.

## Boundary conditions and limitations

- Python only. swe-term's own code is Go, and its CPG engine lowers TypeScript.
- Problems are small CLI and API programs. Full re-extraction per checkpoint is
  cheap at that scale. This is inference; the paper reports no extraction costs.
- The human-repository panel is a calibration reference, not a matched baseline.
  The repositories differ in task, age and process. The paper says so.
- The type of "predictive correlation" (Pearson or rank) and its uncertainty were
  not checked in this pass.
- The metrics are descriptive proxies. They locate where complexity collects.
  Appendix B.3 shows they barely predict next-checkpoint breakage.

## swe-term transfer

- **Local decision:** whether to converge archgraph-mcp onto the CPG engine
  (§9 analyzer adapters; §12 item 6).
- **Relevant seams:**
  - The `ContextPacket` and analyzer adapter contract.
  - Invariant 12: unknowns stay explicit.
  - `cmd/drift`, a ratchet sensor.
- **Smallest transplantable mechanism.**
  - Per-function erosion (CC × √SLOC over CC > 10) and verbosity, tracked as a
    slope across revisions.
  - Both need per-function AST measurements, not graph facts.
  - If swe-term ever wants them, the CPG lowering could emit a per-function
    metric fact during its single parse.
- **What not to copy.**
  - The benchmark harness, its Docker workspaces and its problem set.
  - Any composite "slop" score.
  - The 137 Python AST-grep rules. They are language-specific and not inspected.
- **New risk.** Treating erosion as a predictor of breakage. The paper's own
  data do not support that use.

## Cheapest falsification

The paper does not drive an experiment here. It sets the bar any future graph
metric must clear:

- **Hypothesis:** a CPG-derived graph metric (for example cycle participation
  or instability) adds predictive value for next-checkpoint cost beyond LOC on
  agent trajectories.
- **Null:** the metric's partial correlation with next-checkpoint cost,
  controlling for LOC, is indistinguishable from zero.
- **One independent variable:** inclusion of the graph metric in a model that
  already contains LOC.
- **Smallest fixture set:** published SlopCodeBench trajectories, if released.
  Not yet checked.
- **Primary component metric:** partial correlation or incremental R² for
  next-checkpoint cost.
- **Safety-critical counter:** none. This is a measurement question.
- **Required artifacts:** trajectory data and a lowering for the trajectories'
  language (Python; CPG has none yet).

## Admission gates

- [x] Local fit: it answers the convergence decision directly.
- [ ] Mechanism isolation: not applicable. This is a measurement paper, not a
  harness mechanism.
- [x] Falsifiability: the reopen test above is bounded.
- [x] Evidence legibility: the definitions, sensitivity table and limitations
  are explicit.

## Qualitative judgment

- Transfer relevance: high. It defines the metrics archgraph claims to align with.
- Evidence strength: medium. Large trajectory set; predictive correlations are weak and uncertainty is unreported.
- Evaluator validity: high. The metrics are deterministic and the tests black-box.
- Reproduction feasibility: medium. The code is public; the trajectory release was not checked.
- Operational fit: high. Per-function metrics are cheap.
- Independent support: medium. 2605.02741 independently finds size dominating structural smells.

## Disposition

- [ ] experiment-candidate
- [x] reference-only
- [ ] defer
- [ ] reject

**Reason.** It fixes the definitions archgraph should match. It shows the
validated erosion signals need no graph facts. And it supplies the LOC baseline
that any graph metric must beat before convergence is reconsidered.

## Taste update

- Check the paper version before comparing numbers. Hugging Face served v1, while
  secondary sources quoted v2 counts with draft-era metric definitions.
- The appendix sensitivity table was more decision-relevant than the headline.
  Look for metric-versus-LOC baselines in every metric paper.
- "SlopCodeBench-aligned" in a tool's README is a claim to verify against the
  formulas, not a citation.
