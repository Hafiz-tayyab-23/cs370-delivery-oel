
# Autonomous Delivery Agent

**Constraint-Aware Route Planning with Classical AI Search Algorithms**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
![Artificial Intelligence](https://img.shields.io/badge/AI-Search%20Algorithms-00897B)
![Status](https://img.shields.io/badge/Status-Completed-success)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An autonomous delivery planning system built in Python that navigates a weighted grid environment, completes multiple deliveries, manages limited resources, and responds to a moving rival.

The project implements **six classical artificial intelligence search algorithms from scratch**, including A*, Uniform-Cost Search, and Greedy Best-First Search. It includes experimental benchmarking, route verification, visualization, and automated testing.

---

## Overview

Traditional pathfinding focuses on finding a route between two points. Real-world autonomous delivery planning involves additional constraints:

- Different terrain types have different movement costs.
- Multiple destinations must be visited.
- Toll gates consume a limited budget.
- A moving rival can interfere with deliveries.
- Route decisions must account for changes in the environment.

This project models these challenges as a **state-space search problem**.

Instead of tracking only the agent's location, the planning system considers its position, delivery progress, available resources, and rival state.

The objective is to complete all deliveries while minimizing total travel cost and respecting the environment's constraints.

## Key Features

### Intelligent Route Planning

- Weighted-grid navigation with different terrain costs.
- Multi-destination delivery planning.
- Constraint-aware search using full environment states.
- Custom A* heuristics for efficient route exploration.
- Route reconstruction and independent verification.

### Dynamic Environment

- Limited toll budget.
- Deterministic rival movement.
- Parcel theft and recovery mechanics.
- Delivery completion tracking.
- Configurable environment parameters.

### Algorithm Benchmarking

- Six search algorithms implemented without external solver libraries.
- Runtime and memory measurements.
- State expansion and generation statistics.
- Heuristic comparisons and ablation experiments.
- Reproducible scenarios and confidence intervals.

### Visualization and Testing

- Grid and route visualizations.
- Experimental figures and summaries.
- Automated unit and integration tests.
- Independent route replay.
- Fresh-search demonstration with configurable parameters.

---

## Search Algorithms

The project implements six classical search algorithms.

| Algorithm | Approach | Characteristics |
|---|---|---|
| Breadth-First Search (BFS) | Uninformed | Explores states by depth |
| Uniform-Cost Search (UCS) | Uninformed | Prioritizes lowest accumulated cost |
| Depth-Limited Search (DLS) | Uninformed | Searches within a fixed depth limit |
| Iterative Deepening Search (IDS) | Uninformed | Repeatedly increases the depth limit |
| Greedy Best-First Search | Informed | Prioritizes estimated remaining cost |
| A* Search | Informed | Combines accumulated cost and heuristic estimates |

### A* Search

A* evaluates states using:

\[
f(n) = g(n) + h(n)
\]

Where:

- `g(n)` represents the accumulated path cost.
- `h(n)` estimates the remaining cost.
- `f(n)` determines search priority.

The project evaluates custom and baseline heuristics to investigate their effects on search performance.

**Note:** A* optimality depends on the heuristic's properties and the search implementation. The system also reports incomplete searches caused by resource limits.

Implementation: [`delivery/search.py`](delivery/search.py)

---

## Environment Model

The assigned environment is represented as a **23 × 23 weighted grid** containing five delivery destinations.

### Terrain Types

The environment includes:

- Road
- Grass
- Mud
- Ford
- Blocked cells

Traversable terrain types have different movement costs, making shortest-distance routes potentially different from lowest-cost routes.

### Additional Constraints

**Toll gates:** Entering designated cells consumes part of the available toll budget.

**Moving rival:** A deterministic rival moves during environment transitions and may interfere with carried parcels.

**Delivery progress:** The agent tracks completed deliveries and parcels that still need to be delivered.

**Recovery:** The environment supports recovering stolen parcels through depot visits.

These constraints are incorporated into the state-transition model rather than handled as independent post-processing steps.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application and search algorithms |
| NumPy | Grid representation and numerical operations |
| SciPy | Statistical analysis |
| Matplotlib | Route and experiment visualizations |
| ReportLab | PDF generation |
| python-docx | Word document generation |
| pypdf | PDF validation |
| unittest | Automated testing |

The search algorithms are implemented from scratch using Python data structures and standard-library utilities.

---

## Getting Started

### Prerequisites

- Python 3.10 or newer
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Hafiz-tayyab-23/cs370-delivery-oel.git
cd cs370-delivery-oel
```

### 2. Create a Virtual Environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the Project

```bash
python run_all.py
```

The default workflow executes the automated tests, validates the environment, performs benchmarking and scenario evaluation, and generates experimental artifacts.

Generated results are saved under the `outputs/` directory.

---

## Usage

### Run Automated Tests

```bash
python run_all.py --tests-only
```

Or run the test suite directly:

```bash
python -m unittest discover -s tests -v
```

### Run the Complete Workflow

```bash
python run_all.py
```

### Run Extended Experiments

```bash
python run_all.py --full-experiments
```

Extended experiments rerun longer bounded search evaluations and may require substantially more execution time.

### Configure Scenario Limits

```bash
python run_all.py --scenario-seconds 1
```

### View Available Options

```bash
python run_all.py --help
```

---

## Interactive Route Planning Demo

The project includes a standalone demonstration that allows environment parameters to be modified without changing the original instance files.

Unlike a static visualization, this demonstration performs a **fresh A* search** and independently verifies the resulting route.

### Change Terrain Cost

```bash
python viva_demo.py --grass 5
```

Changes the grass traversal cost to `5` and searches for a new route.

### Change a Delivery Destination

```bash
python viva_demo.py --stop-index 0 --stop-row 5 --stop-col 10
```

Moves delivery stop `0` to a different grid position.

### Change the Toll Budget

```bash
python viva_demo.py --toll-budget 10
```

### Change the Rival's Starting Position

```bash
python viva_demo.py --rival-row 21 --rival-col 18
```

Successful runs generate:

- Route visualization (`route.png`)
- Vector visualization (`route.pdf`)
- Structured search results (`result.json`)

Outputs are saved in separate directories under:

```text
outputs/viva_demo/
```

If a search reaches its time or memory limit, the program reports an incomplete result instead of presenting an unverified route.

---

## Project Structure

```text
cs370-delivery-oel/
│
├── config/
│   ├── instance_230e1f32.json
│   └── original_files.json
│
├── delivery/
│   ├── __init__.py
│   ├── aggregation.py
│   ├── benchmark.py
│   ├── figures.py
│   ├── grid.py
│   ├── heuristics.py
│   ├── identity.py
│   ├── kernel.py
│   ├── model.py
│   ├── oel_report.py
│   ├── part_b_report.py
│   ├── planning.py
│   ├── scenarios.py
│   ├── search.py
│   ├── study.py
│   ├── verification.py
│   └── workflow.py
│
├── tests/
│   ├── test_foundation.py
│   ├── test_part_c.py
│   ├── test_search.py
│   └── test_viva_demo.py
│
├── outputs/
│   ├── part_b_baseline_2s.json
│   └── part_b_results.json
│
├── export_word.py
├── grid_230e1f32.npy
├── oel_instance.py
├── run_all.py
├── run_part_b.py
├── viva_demo.py
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

### Core Modules

| Module | Responsibility |
|---|---|
| `grid.py` | Grid loading, terrain costs and validation |
| `model.py` | Environment state and transition rules |
| `kernel.py` | Search transition processing |
| `search.py` | Six search algorithm implementations |
| `heuristics.py` | Heuristic estimation |
| `planning.py` | Planning interface |
| `verification.py` | Independent route verification |
| `scenarios.py` | Reproducible experimental scenarios |
| `aggregation.py` | Statistical summaries and confidence intervals |
| `figures.py` | Visualizations |
| `workflow.py` | End-to-end orchestration |

---

## Experimental Evaluation

The project evaluates search algorithms using multiple performance metrics.

| Metric | Description |
|---|---|
| Solution status | Whether a valid route was found |
| Route cost | Total weighted traversal cost |
| Expanded states | Number of states expanded |
| Generated states | Number of successor states generated |
| Runtime | Search execution time |
| Peak traced memory | Maximum tracked Python allocation memory |
| Search depth | Depth reached during exploration |

### Recorded Results

For the assigned environment, the project's verified results include:

| Algorithm | Recorded Route Cost |
|---|---:|
| Custom A* | 260 |
| Greedy Best-First Search | 320 |

These are results for the specified instance and configuration, not general performance guarantees.

The project also evaluates 24 seeded smaller scenarios, heuristic alternatives, and search behavior under bounded computational resources.

### Reproducibility

The repository includes preserved JSON measurements required by the default workflow.

Other artifacts, including plots, summaries, and generated reports, are produced locally when the workflow runs.

Experimental results may vary depending on hardware, Python version, and resource limits.

A timeout or depth cutoff does not necessarily mean that no feasible route exists.

---

## Testing and Validation

The project includes automated tests covering:

- Grid and environment validation
- State transitions
- Terrain and toll constraints
- Rival interactions
- Search algorithm correctness
- Heuristic behavior
- Route reconstruction and replay
- Experimental aggregation
- Visualization and workflow functionality
- Parameter-change demonstrations

To execute the complete test suite:

```bash
python -m unittest discover -s tests -v
```

Independent route replay is used to validate reported solutions against the environment's transition rules.

---

## Design Considerations

Several design decisions support correctness and reproducibility.

**Full-state search:** Planning accounts for resources, deliveries, and rival behavior rather than using position-only pathfinding.

**Deterministic experiments:** Fixed scenarios and parameters make comparisons easier to reproduce.

**Explicit resource limits:** Search outcomes distinguish successful solutions from timeouts, memory limits, and depth cutoffs.

**Independent verification:** Reported routes are replayed to check consistency with the environment model.

**Modular architecture:** Environment logic, search algorithms, heuristics, evaluation, and visualization are implemented in separate modules.

---

## Limitations

The system is a research-oriented planning simulation rather than a production robotics platform.

Current limitations include:

- A deterministic rival rather than a learned or probabilistic opponent.
- Grid-based movement rather than real-world road-network routing.
- Resource-bounded search that may terminate without a solution.
- Computational cost that increases with the size and complexity of the state space.
- Evaluation based on simulated scenarios rather than physical delivery operations.

These limitations provide opportunities for future research and development.

---

## Future Improvements

Potential extensions include:

- Dynamic obstacles and changing terrain conditions.
- Real-time replanning.
- Multi-agent coordination.
- Additional informed search algorithms.
- Interactive route visualization through a graphical interface.
- Larger environments and more delivery destinations.
- Integration with real-world mapping data.

These are proposed enhancements, not features currently implemented.

---

## Contributors

Developed collaboratively by:

- **Hafiz Muhammad Tayyab Zia**
- **Mursaleen Ahmad**
- **Eesha Siddiqui**

Originally developed as part of the CS-370 Artificial Intelligence coursework at the National University of Sciences and Technology (NUST), Pakistan.

This public repository focuses on the software implementation, testing, and reproducible experimentation.

---

## License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for the full license text.

Copyright © 2026 Hafiz Muhammad Tayyab Zia, Mursaleen Ahmad, and Eesha Siddiqui.
