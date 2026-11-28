# Paper note: LongHorizon-Harness

Archived from [`dev` at `fb57d48`](https://github.com/cercova-studios/swe-term/blob/fb57d489425e3680b27cda5b2c8521ff11d3cb57/docs/research/papers/model-dependent-harness/notes/2608.01964.md) under [#35](https://github.com/cercova-studios/swe-term/issues/35).

Final disposition: experiment-candidate

The abstract reframes long-horizon execution as task-state management: explicit
state is maintained outside context and updated only with independently verified
environmental facts. Its Manage-Execute-Audit loop is a confound for the local
question because it changes both state and agent topology.

Transfer: compare a transcript summary with a compact, read-only typed snapshot
on the same repository tasks after a forced context reset and a controlled
environmental change. Exclude the manager/executor/auditor split and do not use
the paper's aggregate benchmark numbers as a local target.

Sources: <https://huggingface.co/papers/2608.01964>,
<https://arxiv.org/abs/2608.01964>.

source-insights entry: `545d445aa688b3c865aa605d` (general findings and cited evidence).
