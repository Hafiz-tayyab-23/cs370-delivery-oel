# CS-370 OEL: autonomous delivery agent

Hafiz Muhammad Tayyab Zia (501652) | Mursaleen Ahmad (534907) | Eesha Siddiqui (501426)

**Scope:** OEL Parts A, B and C, visualization and a six-page IEEE-style report.
The semester project is not started. Deadline: December 20, 2026, 11:59 PM PKT.
The third twist requirement is waived per the group's instructor.

From this directory, in PowerShell:

```powershell
python -m pip install -r requirements.txt
python run_all.py
```

Tests only: `python run_all.py --tests-only`.
Routine `run_all.py` runs all regressions and Part A, 24 seeded smaller scenarios,
all six algorithms, heuristic comparisons/ablation, route replay, eight figures,
the PDF and Word reports and artifact validation. It reuses the preserved assigned Part B
measurements, recording their checksum. Expect roughly one minute on this machine.

Full experiments: `python run_all.py --full-experiments` reruns assigned Part B
10/30/60-second experiments and uses 2-second limits for smaller scenarios. This
can take many minutes. The full mode is implemented; the prior verified assigned
runs and routine study were used for the delivered report.

Render existing results: `python run_all.py --render-only` (tests still run).
Small-case limit override: `python run_all.py --scenario-seconds 1`.
Standalone Part B: `python run_part_b.py` also regenerates [its report](docs/part_b.md).
Benchmark settings: `python run_all.py --number 1000 --repeats 7`.
The default output directory is `outputs/`; change it with `--output-dir PATH`.
NumPy handles grids; SciPy supplies statistical quantiles, Matplotlib figures,
ReportLab PDF layout, python-docx Word export and pypdf PDF validation. Core search algorithms use no
library solvers. Tests use standard-library `unittest`. Optional pypdfium2 was
used for visual PDF inspection; it is not required for reproduction.

Open the [six-page report](outputs/report/oel_report.pdf), its
[editable Word document](outputs/report/oel_report.docx),
[editable Markdown](outputs/report/oel_report.md),
[scenario results and confidence intervals](outputs/part_c_summary.md), or
[Part C methodology](docs/part_c.md). All standalone figures have PNG and PDF
versions in `outputs/figures/`.

## Files and responsibilities

Identification for this table: Hafiz Muhammad Tayyab Zia (501652) | Mursaleen Ahmad (534907) | Eesha Siddiqui (501426)

| Path | Purpose |
|---|---|
| Original PDFs, `oel_instance.py`, `grid_230e1f32.npy` | Preserved instructor inputs; never overwritten by the runner |
| `config/instance_230e1f32.json` | Generated metadata, verified against the generator |
| `config/original_files.json` | Original input checksums |
| `delivery/identity.py` | Shared full-member stamp via instructor helper |
| `delivery/grid.py` | Loader, validation, NumPy and loop cost maps, adjacent travel cost |
| `delivery/model.py` | Immutable state, assumed toll and rival rules, actual transitions |
| `delivery/planning.py` | Compatible `plan(start, goals)` / `cost(a, b)` interface, default A* |
| `delivery/benchmark.py` | Repeated exact-equality checked benchmark |
| `delivery/search.py` | Six from-scratch algorithms, limits and planner adapter |
| `delivery/kernel.py` | Snapshot transition kernel, tested against original model |
| `delivery/heuristics.py` | Exact relaxed-tour subset recurrence and baselines |
| `delivery/verification.py` | Independent reference replay, transition checks and oracle |
| `delivery/part_b_report.py` | Reproducible Part B Markdown report |
| `delivery/scenarios.py` | Fixed CMS-derived seeds and structured smaller scenarios |
| `delivery/aggregation.py` | Student-t 95% CIs, censoring counts, successful/all-attempt summaries |
| `delivery/study.py` | 240 measured core/baseline/ablation runs and tables |
| `delivery/figures.py`, `delivery/oel_report.py` | Eight stamped figures and six-page report |
| `delivery/workflow.py` | Orchestration and artifact validation |
| `export_word.py` | Editable Word export with native tables and clickable references |
| `tests/test_foundation.py` | Grid, transitions, constraints, theft and interface tests |
| `tests/test_search.py` | Optimality, heuristics, failures, replay and search integration tests |
| `tests/test_part_c.py` | Seeds, aggregation, CIs, all figure/PDF validation and CLI tests |
| `run_all.py` | One-command OEL reproduction, tests, full and render modes |
| `run_part_b.py` | Profile, verify and reproduce bounded Part B experiments |
| `docs/part_a.md` | PEAS, classification, agent analysis, assumptions and Part B checklist |
| `outputs/tests.txt` | Stamped executed test log |
| `outputs/part_a_results.json` | Stamped benchmark samples, environment, rules and smoke check |
| `outputs/part_b_results.json` | Complete capped search results, separate timing, replay and oracle evidence |
| `outputs/part_b_baseline_2s.json` | Preserved original 2-second results |
| `outputs/scenario_manifest.json` | All 24 seeds and exact scenario parameters |
| `outputs/part_c_results.json`, `outputs/scenario_results.csv` | Raw measurements and summaries |
| `outputs/validation.json` | Coverage, checksum, figure stamps, PDF page count and layout bounds |

## Model assumptions

Gate locations, fees, budget and rival policy are group assumptions, not generator
outputs. Defaults: tolls at `(0,0)`, `(0,1)`, `(0,3)`, fee 2 on every entry,
budget 12, rival starts `(22,18)`. The one-step greedy blocker moves after the vehicle,
blocks its current cell and steals a carried parcel when adjacent. Depot visits
restore stolen parcels; delivered parcels stay safe. See [the full model](docs/part_a.md)
for turn order, deterministic ties, PEAS and limitations.

`PlanningService` defaults to custom-heuristic A*, with explicit `SearchIncomplete`
exceptions for limits or infeasibility. `cost` is the cost of one adjacent terrain step;
sum the costs along a planned route for inter-stop travel. Custom A* produces a
replay-verified optimal route of cost 260, compared with Greedy's cost 320. See
[Part B results](docs/part_b.md) for complete tables and explicit resource limits.
The project's slip setting and depth are retained as metadata and are not executed.
The externally supplied replacement generator now supports `--project`. It was
accepted by the user; both checksum versions are retained. No project mode is run.

For live viva changes, use the independent launcher below. It does not edit the
original JSON or generator and does not use cached assigned routes. The official
report/reproduction workflow remains a snapshot of the assigned instance.

Small scenarios use seeds 1537985–1538008, 0.3-second wall limits, 16 MiB traced
memory, and depth 24. They are group-defined structured 3x3/4x4 scenarios, not
additional instructor-generated cities. CI tables identify successful counts;
timeouts are never imputed as zero cost. See the report for selection bias,
infeasibility, depth-cutoff and instrumentation limitations.

## Two-minute live viva demonstration

From the VS Code PowerShell terminal in this repository:

```powershell
python viva_demo.py --grass 5
```

Explain the change from grass cost 4 to 5. The launcher freezes the original
tolls/rival rules, applies only the override, runs fresh custom A* with a 30-second
wall limit and 64 MiB traced memory cap, then replays all five deliveries. Expect
cost **279**. The console prints original/modified values, status, expansions,
runtime, cost, moves and the unique output folder. Open `route.png` in that folder
to show the updated route and the correctly labeled `Grass (5)` legend. The stamp
is embedded in both PNG and PDF. `result.json` records parameters, metrics and replay.

Other independently verified examples (stop indices are **zero-based**):

```powershell
python viva_demo.py --stop-index 0 --stop-row 5 --stop-col 10
python viva_demo.py --toll-budget 10
python viva_demo.py --rival-row 21 --rival-col 18
```

Expected costs: **259**, **260**, **260**, respectively. Use one override example
at a time for the two-minute presentation; the first command normally takes only
a few seconds on this machine. All arguments can also be combined, but combined
cases have no pre-established cost or feasibility guarantee.

All outputs are under `outputs/viva_demo/run_*/`; no official results or reports
are overwritten. Each invocation gets a new folder. Incomplete searches save
their actual status with null cost and no route figure (exit 1). Invalid parameters
produce a clear error without searching (exit 2). Success exits 0. Supply all three
stop arguments together, and both rival coordinates together. Other changes may
be infeasible or exceed the search budget; no successful result is invented.
