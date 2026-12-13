# DBCooker demonstration · reference-only

[December 13, 2026 synthesis](Papers-dependency-expansion-synthesis) · [Paper §§3–4](https://arxiv.org/pdf/2612.13739v1#page=2) · Source-insights entry `383292bf576956ad2791890d`

The comparison uses one model on 25 SQLite synthesis tasks. It changes planning, context, tools and repair together. Figure 3 measures compilation and expected tests. It cannot identify an effect of expansion alone.

For swe-term, separate a declaration, its implementation and its registration. A small counterexample is an implementation that compiles but lacks registration. Check that integration independently before accepting a semantic result. Keep SQL conventions outside core.

Local fit, falsifiability and evidence legibility pass. Mechanism isolation fails for the full workflow. Defer copying the planner or retrieving prior attempts until each has its own control.
