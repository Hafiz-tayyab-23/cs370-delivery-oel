# Autonomous Delivery Agent

**Constraint-aware route planning and search algorithm evaluation in Python**

An autonomous delivery agent that plans routes across a weighted grid while handling multiple delivery destinations, toll constraints, and a moving rival. The project implements six classical AI search algorithms from scratch and provides tools to compare their behavior, validate routes, and reproduce experiments.

## Overview

Finding a route is straightforward when every step has the same cost and the world stays still. This project explores a harder planning problem: terrain has different travel costs, the vehicle must complete five deliveries, toll gates consume a limited budget, and a deterministic rival can interfere with carried parcels.

The agent searches over the **full environment state**, not just its current grid position. Its decisions account for delivery progress, remaining resources, and the rival's state.

### Features

- **Six search strategies:** Breadth-First Search (BFS), Uniform-Cost Search (UCS), Depth-Limited Search (DLS), Iterative Deepening Search (IDS), Greedy Best-First Search, and A*.
- **Weighted terrain:** route costs reflect road, grass, mud, and ford traversal rather than distance alone.
- **Stateful constraints:** delivery completion, toll budget, and rival movement affect valid plans.
- **Custom A* heuristics:** compare heuristic variants and study their effect on search performance.
- **Independent route verification:** replay candidate routes against the environment's transition rules.
- **Experimental evaluation:** measure search outcomes, explored states, runtime, and memory usage across reproducible scenarios.
- **Visualization:** generate route maps and experiment figures.
- **Automated tests:** validate model behavior, search correctness, and the experiment workflow.

## Search algorithms

| Algorithm | Search strategy | Role in this project |
| --- | --- | --- |
| BFS | Explores states by depth | Baseline for unweighted exploration |
| UCS | Expands lowest accumulated-cost states | Cost-optimal reference when a solution is found under the applicable assumptions |
| DLS | Depth-first exploration with a cutoff | Examines bounded-depth search behavior |
| IDS | Repeats depth-limited search with increasing limits | Compares iterative depth exploration |
| Greedy Best-First | Prioritizes estimated remaining cost | Fast heuristic-driven baseline without an optimality guarantee |
| A* | Prioritizes accumulated cost plus estimated remaining cost | Main constraint-aware planning approach |

Search implementations live in [`delivery/search.py`](delivery/search.py). They use Python's standard data structures, including `heapq` for priority queues, rather than external search solvers.

## Getting started

### Requirements

- Python with support for the project's type annotations (Python 3.10 or newer)
- `pip`

Clone the repository:

```bash
git clone https://github.com/Hafiz-tayyab-23/cs370-delivery-oel.git
cd cs370-delivery-oel
```

Create and activate a virtual environment (recommended):

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Run the project

```bash
python run_all.py
```

This runs the test suite and the default experimental workflow, using the preserved baseline data where appropriate. Generated figures, measurements, and reports are written under `outputs/`.

Other useful commands:

```bash
# Run only the automated tests
python run_all.py --tests-only

# Run the test suite directly
python -m unittest discover -s tests -v

# Re-run the longer bounded experiments (may take substantially longer)
python run_all.py --full-experiments

# See available workflow options
python run_all.py --help
```

## Interactive parameter-change demo

The standalone demonstration runs a **fresh A* search** with a changed environment parameter and verifies the resulting route; it does not simply display a stored solution.

```bash
python viva_demo.py --grass 5
```

Additional examples:

```bash
# Move delivery stop 0 to a new grid cell
python viva_demo.py --stop-index 0 --stop-row 5 --stop-col 10

# Change the initial toll budget
python viva_demo.py --toll-budget 10

# Change the rival's starting position
python viva_demo.py --rival-row 21 --rival-col 18
```

Each successful run writes a route visualization and structured results to a new folder under `outputs/viva_demo/`. Search limits or infeasible parameter combinations may prevent a route from being found; the program reports that outcome rather than inventing a solution.

## Project structure

```text
cs370-delivery-oel/
├── config/                 # Instance metadata and input checksums
├── delivery/
│   ├── grid.py             # Grid loading, terrain costs, validation
│   ├── model.py            # Environment state and transition rules
│   ├── kernel.py           # Search transition kernel
│   ├── search.py           # Six search algorithms
│   ├── heuristics.py       # Heuristic functions
│   ├── planning.py         # Planning interface
│   ├── verification.py     # Independent route replay and checks
│   ├── scenarios.py        # Reproducible evaluation scenarios
│   ├── aggregation.py      # Experimental summaries and intervals
│   ├── study.py            # Comparative experiments
│   ├── figures.py          # Visualizations
│   └── workflow.py         # End-to-end orchestration
├── tests/                  # Automated tests
├── outputs/                # Baseline inputs and generated results
├── grid_230e1f32.npy      # Grid instance data
├── oel_instance.py         # Instance generation/loader support
├── run_all.py              # Main workflow entry point
├── run_part_b.py           # Bounded search experiments
├── viva_demo.py            # Fresh parameter-change demonstration
└── requirements.txt
```

## Evaluation and reproducibility

The evaluation compares algorithms using **solution status, route cost, expanded/generated states, runtime, and traced memory**. It includes seeded smaller scenarios, heuristic comparisons, route replay, and summary statistics with confidence intervals.

The repository includes the preserved Part B JSON measurements needed by the default workflow. Most generated outputs are intentionally not version-controlled; run the project locally to regenerate them.

**Interpretation matters:** a search timeout, memory limit, or depth cutoff is not evidence that a problem is unsolvable. Similarly, performance measurements depend on hardware, Python version, and measurement settings. Greedy search and inadmissible heuristics should not be assumed to produce optimal routes.

## Technology

**Python · NumPy · SciPy · Matplotlib · ReportLab · python-docx · pypdf · unittest**

The search algorithms themselves are implemented without third-party solver libraries.

## Contributors

- Hafiz Muhammad Tayyab Zia
- Mursaleen Ahmad
- Eesha Siddiqui

## Project background

Developed as a CS-370 Artificial Intelligence open-ended lab project. This public repository focuses on the implementation, tests, and reproducible experiments; private academic instructions and submitted documents are intentionally excluded.

## License

No open-source license has been added yet. Until the contributors agree on a license, the code is publicly viewable but **not automatically licensed for reuse or redistribution**.
