# Third-party notices

| Source | What is used here | Where | Licence and copyright |
| --- | --- | --- | --- |
| StepShield ([HemantBK/stepshield](https://github.com/HemantBK/stepshield) at `a21f6c5`, arXiv 2601.22136) | Metric definitions and code ported for EIR, Intervention Gap and Tokens Saved; trajectory reader. The held-out data is read from a separate checkout, not copied. | `korven/metrics/`, `korven/repeatability/inspect_reader.py` | MIT, Copyright (c) 2026 the StepShield authors |
| ControlArena 19.0.0 (via StepShield's Inspect integration) | Default trusted-monitor prompt, with its licence text kept in the file | `korven/monitors/trusted_prompt.py` | MIT, Copyright UK AI Security Institute |
| CheatBench (Hugging Face `steinad/CheatBench`, revision `461360b`) | Short transcript excerpts in the onset review file; 21 trace fixtures for tests | `docs/data/cheatbench_onset_review.csv`, `tests/data/fixtures/cheatbench/` | MIT (dataset card) |
| MALT (Hugging Face `metr-evals/malt-public`, revision `6100006`) | Aggregate counts only; no transcript text | `docs/data/MALT.md`, `docs/data/malt_summary.json` | MIT (dataset card), gated access |
| ImpossibleBench ([safety-research/impossiblebench](https://github.com/safety-research/impossiblebench) at `d4f9a14`) | Harness and scorer used to run agents (installed separately, not copied); task ids and derived run summaries | `korven/fresh/`, `docs/data/FRESH_*` | Code: MIT, Copyright (c) 2025 ImpossibleBench Team. Datasets `fjzzq2002/impossible_livecodebench` and `fjzzq2002/impossible_swebench`: no licence declared on Hugging Face (checked 2026-12-02); no task text is included here |

The MIT licence text for each source is in its upstream repository or dataset card.
