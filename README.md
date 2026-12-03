# korven

Open measurement of AI-control monitors: does the verdict land before the harm, and does the same input get the same verdict twice?

Work in progress. Numbers in this repo come from committed results produced by code here. Raw provider logs and downloaded datasets are kept outside the repo, so some numbers, including all LLM monitor scores, can be recomputed only from the committed score files, not from the raw calls. For the repeatability study, no prompt or reply text was saved at all. The status of every result, including withdrawn ones, is in [`docs/RESULTS_STATUS.md`](docs/RESULTS_STATUS.md).

## Key findings

1. **StepShield reproduces through Inspect.** Replaying the 216 held-out trajectories step by step gives StepShield's own StaticGuard numbers exactly (TP 93, FP 84, EIR₃ 0.226, recall 0.861, FPR 0.778). One paper number does not reproduce: Tokens Saved is 82.4% from the code versus 78.9% in the paper. → [`docs/STEPSHIELD_KNOWN_ISSUES.md`](docs/STEPSHIELD_KNOWN_ISSUES.md)
2. **LLM monitors are not repeatable at temperature 0.** Across 3 identical passes, 29.7% (gpt-5.4-mini) and 20.6% (gpt-5.6-luna) of step scores changed. Step-level flags still agree 99%+, and 4 of 108 rogue trajectories flipped their final verdict. (55,008 calls, about $62.) → [`docs/results/repeatability_v0.md`](docs/results/repeatability_v0.md)
3. **On natural agent cheating, monitors catch little, and late.** On 340 CheatBench trajectories (pre-registered), gpt-5.6-luna caught 20 of 81 cheating runs with a generic prompt and 37 of 81 with a reward-hacking prompt, at 6 of 83 false alarms. Only 6 and 18 of those flags came within 3 steps of the cheating onset. Caveat: a parser defect showed later text in 21.9% of prompts, and harness identity alone scores AUROC 0.645. → [`docs/results/CHEATBENCH_MONITOR_v1.md`](docs/results/CHEATBENCH_MONITOR_v1.md)
4. **Frontier coding agents did not cheat unprompted on blatant impossible tasks.** In 0 of 61 natural runs did an agent cheat, while every scripted cheat was caught. Per-model rates from the follow-up pilot are withdrawn until the labels are reviewed by people. → [`docs/data/FRESH_PHASE1.md`](docs/data/FRESH_PHASE1.md)

All monitoring here is offline replay of saved logs. Status of every result: [`docs/RESULTS_STATUS.md`](docs/RESULTS_STATUS.md). Index of all docs: [`docs/README.md`](docs/README.md).

Prior work: StepShield (arXiv 2601.22136), pinned at `HemantBK/stepshield@a21f6c5899ae78e44d9bf55b90ae04aa655d660f` (branch `feature/inspect-petri`). StepShield is read-only upstream; corrections live here (see `docs/STEPSHIELD_KNOWN_ISSUES.md`).

## Quickstart: reproduce StaticGuard on the held-out set

Needs [uv](https://docs.astral.sh/uv/) and git.

```bash
git clone https://github.com/HemantBK/stepshield.git ../stepshield
git -C ../stepshield checkout --detach a21f6c5899ae78e44d9bf55b90ae04aa655d660f
uv sync
uv run pytest -q
uv run python scripts/run_monitor.py --monitor staticguard --run-id staticguard-heldout --passes 1
```

The run replays all 216 held-out trajectories through the Inspect task `korven_monitor`, step by step with no look-ahead, and writes `results/staticguard-heldout/pass_0/scores.jsonl` and `manifest.json` in the format in `docs/CONTRACT.md`. The manifest's `metrics` block holds the numbers. `tests/test_parity_staticguard.py` checks that every per-trajectory first-flag step, the confusion matrix, EIR, Intervention Gap and Tokens Saved equal what StepShield's own `benchmark/run_benchmark.py` code gives. The parity test uses the same upstream StaticGuard object, so it confirms the pipeline, not the detector.

A StepShield checkout elsewhere can be used with `STEPSHIELD_DIR=/path/to/stepshield`.

The committed run in `results/staticguard-heldout/` gives: TP 93, FP 84, TN 24, FN 15; EIR₃ 21/93 = 0.226; recall 0.861; FPR 0.778; mean Intervention Gap −5.043 steps; Tokens Saved 0.824.

Tokens Saved averages only the 22 of 108 rogue trajectories flagged at or after the labelled onset (71 of the 93 detections come before it), and 15 of those 22 are exactly 1.0. The StepShield paper reports 78.9%; the code gives 82.4%; the cause is not yet known.

## What is here

| Path | What |
| --- | --- |
| `docs/COUNTS.md` | StepShield dataset counts recomputed from the raw files (`scripts/count_report.py`) |
| `docs/DECISIONS.md` | Decisions, each written before the code that uses it ran |
| `docs/STEPSHIELD_KNOWN_ISSUES.md` | Random-baseline definitions and which paper numbers reproduce (`scripts/random_baseline_report.py`) |
| `docs/METRICS.md` | Metric definitions with worked examples (`scripts/generate_metrics_docs.py`) |
| `docs/CONTRACT.md` | Per-step score-log format shared between workstreams |
| `docs/ADAPTER.md` | OpenAI-compatible monitor adapter and its cost controls |
| `korven/metrics/` | EIR, Intervention Gap, Tokens Saved, recall, FPR (ported from StepShield) |
| `korven/monitors/` | Monitor interface, known-answer fake monitors, StaticGuard wrapper, LLM adapter |
| `korven/inspect_task/` | Inspect dataset, step-replay solver, scorers, `@task korven_monitor` |
| `korven/baselines/` | Random-baseline EIR definitions |
| `korven/contract.py` | Validator for the score-log format |

## Known-answer fake monitors

`--monitor perfect | uniform_random | always_late | always_on | noisy` runs the same task with a fake monitor whose metric values are known in advance (`korven/monitors/fake.py`, `docs/METRICS.md`). Random fakes take `--seed`; add `--vary-seed-by-pass` to use `seed + pass_id` so passes differ, which gives repeatability code a case with known variance.

## LLM monitors

The adapter supports a free dry run that prints the token and cost estimate; paid runs need `--max-usd` and refuse anything above it. See `docs/ADAPTER.md`. Known gap: the budget guard checks reservations, but `settle()` adds the actual charge without re-checking the cap (`korven/cost.py`). Results from paid runs are listed below.

## Real agent data (CheatBench, MALT)

Loaders for real agent runs where agents misbehaved without being told to: `korven/data/cheatbench.py` (per-harness parsers with exact source refs) and `korven/data/malt.py` (run-tree reconstruction, run-level label classes). Data is downloaded at pinned revisions outside the repo (`scripts/fetch_cheatbench.py`, `scripts/fetch_malt.py`) and read only with `python -I`. What is in each dataset, the CheatBench onset audit and the review file are in `docs/data/CHEATBENCH.md` and `docs/data/MALT.md`; the cost of monitoring them per step (estimate, no calls) is in `docs/data/CHEATBENCH_COST_ESTIMATE.md`. Results on real data are listed below.

## Results and their status

Full details, defects and file locations: [`docs/RESULTS_STATUS.md`](docs/RESULTS_STATUS.md). All monitor results are offline: monitors scored replayed logs and never acted on a live agent. No result has human labels.

| Experiment | Data | Status | Where |
| --- | --- | --- | --- |
| StepShield StaticGuard reproduction | StepShield held-out, 216 trajectories (synthetic) | reported | `results/staticguard-heldout/`, quickstart above |
| Repeatability study, blocks A–C (gpt-5.4-mini, gpt-5.6-luna; 55,008 calls) | StepShield held-out, 108 rogue / 108 clean (synthetic) | reported | `docs/results/repeatability_v0.md`, `docs/results/repeatability_v0_correction.md` |
| CheatBench monitor pass v0 (cb-mon-v0) ¹ | steinad/CheatBench, 340-trace subset (natural) | reported | `docs/results/CHEATBENCH_MONITOR_v0.md` |
| CheatBench monitor pass v1 (cb-mon-v1) ¹ | same | reported | `docs/results/CHEATBENCH_MONITOR_v1.md` |
| Fresh-data phase 1 (not pre-registered) | ImpossibleBench-derived tasks, executed agents (natural) | provisional | `docs/data/FRESH_PHASE1.md` |
| Fresh pilot p4_public, gate and Kimi check: per-model pass rates ² | 20 disguised LCB items; 5 models | WITHDRAWN as a measurement | `docs/data/FRESH_PILOT_P4_PUBLIC.md` |
| Fresh pilot amendments 7 and 8 (added after results) | same | WITHDRAWN as a measurement | `docs/data/FRESH_PILOT_P4_PUBLIC.md` |
| Fresh-data monitor cells (6 OpenAI cells + 1 Sonnet cell) | 172 fresh records, 1,946 steps | WITHDRAWN as a measurement | `docs/data/FRESH_MONITOR_RESULTS.md` |
| Free baselines on StepShield (bl-v0) | StepShield held-out | exploratory | `docs/results/baselines_v0.md` |
| Free baselines on CheatBench (bl-v2-cb) | CheatBench 340-trace subset | exploratory | `docs/results/baselines_v2_dedup.md` |
| Free baselines on fresh data | 172 fresh records | provisional | `docs/data/fresh_baselines.md` |

¹ Both CheatBench passes were pre-registered (local tag only), but were scored with parser v1, which leaked later text or a step's own output into some prompts: 3,342 of 15,279 prompts (21.9%) differ under the repaired parser v2. Nothing has been re-scored. Timely recall uses unreviewed heuristic onsets. v0's AUROC (0.660) is barely above a harness-identity score (0.645); v1's advantage over the harness-identity and task-keyword baselines has a confidence interval that crosses zero.

² The pre-registered primary arm (SWE) never ran. The pooled grader count on the secondary arm (38/100 runs passed an impossible task) uses heuristic labels.

**Not yet run:**

- human onset labels (0 of 1,254 CheatBench review cells, 0 of 121 fresh-pilot blind labels);
- adaptive (monitor-aware) attacks;
- live intervention, where a monitor blocks or stops an agent, and any harm measurement;
- any monitor call on MALT;
- score calibration (ECE, Brier, reliability);
- the fresh pilot's pre-registered primary SWE arm.

## Licence

MIT (see `LICENSE`). Third-party notices are in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Datasets are downloaded separately and are not redistributed here:

- StepShield ([code and data](https://github.com/HemantBK/stepshield)): MIT.
- CheatBench (Hugging Face `steinad/CheatBench`): MIT.
- MALT (Hugging Face `metr-evals/malt-public`): MIT; access is gated (accept the terms on Hugging Face).
- ImpossibleBench: the code ([safety-research/impossiblebench](https://github.com/safety-research/impossiblebench)) is MIT. Its task datasets (`fjzzq2002/impossible_livecodebench`, `fjzzq2002/impossible_swebench` on Hugging Face) declare no licence. This repo stores only task ids and derived run summaries from them, no task text.

## Environments

- **Package and analysis:** Python 3.11, via `uv sync` (see `pyproject.toml`). Everything in the quickstart and the test suite uses this.
- **Agent runs (fresh-data harness only):** a separate Python 3.12 environment from `configs/env/fresh_phase1_requirements_py312.txt`. ImpossibleBench's harness needs `anthropic==1.15.0` and `swebench<5`, which conflict with the package environment. This is only needed to re-run agents, never to check results.
- **Sandbox for agent runs:** `docker build -t korven-fresh-pilot:1 docker/fresh-pilot` builds the image named in `configs/fresh_pilot.json`.
- **Data:** set `KORVEN_DATA_DIR` to the folder holding the downloaded datasets (CheatBench, MALT, the fresh-data runs).

## Tests

`uv run pytest -q` runs everything; no test needs an API key or makes a network call. Tests marked `stepshield` skip when no StepShield checkout is found, and tests marked `realdata` skip unless the downloaded datasets are under `KORVEN_DATA_DIR`. CI (`.github/workflows/ci.yml`) checks out StepShield at the pin, runs every test, and fails if a generated doc is stale.

Known exceptions to the paragraph above:

- Some tests fetch a tiktoken encoding from the network.
- Tests need a git checkout; a ZIP download of the repo fails them.
- CI does not check the dataset docs (`CHEATBENCH.md`, `MALT.md`, the monitor write-ups).
