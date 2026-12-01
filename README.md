# Seasonal demand in lost-sales inventory: heuristics, exact DP and deep RL

Code for **Topic 8** of the seminar *Advanced Analytics in Operations Management (Dynamic Decision Models)*, TUM School of Management, winter semester 2026/27.
Group: Sakhobiddin Abdukhakimov, Ekaterina Babina, Turan Yusif. Supervisor: Dr. Melis Boran.

**Anchor paper:** Gijsbrechts, J., Boute, R. N., Van Mieghem, J. A., & Zhang, D. J. (2022). Can deep reinforcement learning improve inventory management? Performance on lost sales, dual-sourcing, and multi-echelon problems. *Manufacturing & Service Operations Management*, 24(3), 1349–1368.

## Research question

To what extent can deep reinforcement learning exploit observable changes in demand, relative to season-dependent inventory heuristics and optimal dynamic programming benchmarks?

## What is in this repository

| Part | What it does | Status |
|---|---|---|
| A. Replication | Solves the paper's lost-sales model exactly (relative value iteration) and evaluates base-stock, capped base-stock and the 1- and 2-period myopic policies. All 24 optimality gaps match the paper's Figure 2 within 0.1 percentage points. | done |
| B. Seasonal extension | Adds the season phase to the state (4 high + 4 low periods, Poisson demand), solves the new MDP exactly and calibrates season-dependent heuristics in 12 settings. | done |
| C. Simulation | Runs policies on common random demand paths; simulated costs match the exact values within 0.3 %. | done |
| D. RL environment | Gymnasium-style environment (reset/step) for the same model. | done |
| E. PPO and A2C | Training with Stable-Baselines3, scored exactly against the optimum. | next |

## The model in one paragraph

Each period the planner sees the season phase, the stock on hand and every order still in transit, and orders 0 to 20 units that arrive after a lead time of *l* periods. Demand is Poisson with the mean of the current phase (for example 7 in the high and 3 in the low season, average 5 as in the paper). Unmet demand is lost (penalty *p* = 4 or 9 per unit), leftover stock costs *h* = 1 per unit. We minimise the long-run average cost per period. With a single phase the model is exactly the paper's.

## Quick start

```bash
git clone https://github.com/beshbarmoq/topic8-seasonal-drl-inventory.git
cd topic8-seasonal-drl-inventory
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install numpy matplotlib jupyter
jupyter notebook notebooks/topic8_inventory_models.ipynb   # then "Run All", about 12 minutes
```

For a quick check (a few seconds):

```python
import sys; sys.path.insert(0, "src")
from seasonal_inventory import Season
print(Season([5], p=4, l=2).average_cost())   # 4.3953, the paper's optimum for p = 4, l = 2
```

## Repository structure

```
notebooks/topic8_inventory_models.ipynb   main notebook (parts A-D, with outputs)
src/seasonal_inventory.py                 the same code as an importable module
results/                                  result tables printed by the notebook
figures/                                  figures used in the presentation
requirements.txt
```

## Key results so far

Season 7/3, *p* = 4, *l* = 3, gap to the exact optimum:

| Policy | Gap |
|---|---|
| Paper's base-stock (one level, assumes stationary demand) | 85.8 % |
| Naive seasonal base-stock (level from the current phase) | 167.4 % |
| Lead-time-aware seasonal base-stock | 7.6 % |
| Lead-time-aware, capped | 5.5 % |
| Seasonal myopic 2-period (needs the full demand model) | 1.0 % |

Planning for the demand until the order arrives cuts the cost per period from 8.43 to 4.88. Full tables for all 12 settings are in `results/`.

## Use of AI tools

We used AI assistants (as allowed in the seminar) to help write and check code and to structure our material. Every result was checked against the paper and by the sanity checks in the notebook. The conversation logs are listed in the appendix of our seminar paper.

## License

MIT, see `LICENSE`.
