# Learning agents vs. heuristics: gap to the exact optimum (%)

Gap = (average cost of the policy − optimal average cost) / optimal average cost. PPO and A2C: greedy policy read from the trained network and evaluated exactly; mean ± sd over seeds (min–max).

| Season | p | l | Optimum | Paper's base-stock | Best constant order | LT-aware | LT-aware capped | Myopic 2 | PPO | A2C | PPO without phase |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 7/3 | 4 | 2 | 4.335 | 64.5 | 48.0 (q = 4) | 5.3 | 3.8 | 0.4 | 3.9 ± 0.1  (3.8–4.0) | 15.6 ± 11.2  (8.6–28.6) | 46.9 ± 1.5  (45.2–48.0) |
| 7/3 | 4 | 3 | 4.538 | 85.8 | 41.4 (q = 4) | 7.6 | 5.5 | 1.0 | 3.6 ± 2.1  (1.5–5.7) | 17.3 ± 20.9  (4.0–41.4) | 41.4 ± 0.0  (41.4–41.4) |
| 7/3 | 9 | 2 | 6.027 | 65.4 | 89.4 (q = 4) | 3.5 | 2.6 | 0.3 | 5.7 ± 3.1  (3.6–9.2) | 14.7 ± 5.9  (9.7–21.2) | – |
| 7/3 | 9 | 3 | 6.460 | 77.4 | 76.7 (q = 4) | 5.1 | 4.0 | 0.8 | 3.6 ± 1.4  (2.8–5.3) | 14.4 ± 9.4  (4.7–23.5) | – |

## Stochastic policy (network samples its order), simulated over 50,000 periods

| Season | p | l | PPO | A2C | PPO without phase |
|---|---|---|---|---|---|
| 7/3 | 4 | 2 | 4.3 ± 0.2  (4.2–4.5) | 16.8 ± 11.1  (9.8–29.5) | 47.4 ± 1.8  (45.5–49.0) |
| 7/3 | 4 | 3 | 4.2 ± 2.2  (2.0–6.4) | 18.5 ± 20.6  (5.9–42.3) | 42.3 ± 0.0  (42.3–42.3) |
| 7/3 | 9 | 2 | 6.2 ± 3.4  (3.7–10.0) | 16.0 ± 5.6  (11.7–22.4) | – |
| 7/3 | 9 | 3 | 4.2 ± 1.4  (3.3–5.9) | 14.4 ± 7.5  (6.8–21.8) | – |

## Tuning runs (season 7/3, p = 4, l = 2, seed 0, 1M steps)

| Algorithm | Learning rate | Entropy coef. | Final gap | Best gap during training | Minutes |
|---|---|---|---|---|---|
| A2C | 0.0003 | 0 | 12.02% | 9.79% | 2.0 |
| A2C | 0.0007 | 0 | 22.03% | 8.08% | 1.9 |
| A2C | 0.0007 | 0.001 | 24.86% | 24.82% | 1.9 |
| A2C | 0.0003 | 0.001 | 28.94% | 28.94% | 2.0 |
| A2C | 0.0001 | 0.001 | 47.99% | 47.99% | 1.9 |
| A2C | 0.0001 | 0 | 47.99% | 47.99% | 1.9 |
| PPO | 0.0003 | 0 | 2.94% | 2.83% | 4.3 |
| PPO | 0.0003 | 0.001 | 3.10% | 3.10% | 4.3 |
| PPO | 0.0001 | 0.001 | 3.29% | 3.28% | 4.0 |
| PPO | 0.0001 | 0 | 4.24% | 4.04% | 4.0 |
| PPO | 0.001 | 0.001 | 5.27% | 5.23% | 4.3 |
| PPO | 0.001 | 0 | 7.95% | 4.95% | 4.3 |
