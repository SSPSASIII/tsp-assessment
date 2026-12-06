# TSP Assessment: AI for Search and Optimisation (UFCEL1-15-M)

Solving a 50-city Travelling Salesman Problem with simulated annealing (SA)
and a genetic algorithm (GA), then comparing them.

## Files
- `tsp_stage1_sa.ipynb`: notebook with both algorithms, tuning, the 30-run
  comparison, statistical test and scalability tests
- `cities 2.csv`: coordinates of the 50 cities (X, Y)
- `best_route_sa.csv`, `best_route_ga.csv`: best route found by each algorithm
- `results_50_cities.csv`: final length of each of the 30 runs
- `scalability.csv`: results for 10, 20, 30, 40 and 50 cities
- `*.png`: figures used in the report

## How to run
1. Open `tsp_stage1_sa.ipynb` in Google Colab.
2. Upload `cities 2.csv` using the Files panel.
3. Click Runtime, then Run all (about 20 to 30 minutes).

Requires Python 3, NumPy, pandas, Matplotlib and SciPy. All are installed
in Colab.

## Method
- Route = permutation of the cities 0 to 49; fitness = total closed-tour
  Euclidean distance.
- SA: 2-opt move, start temperature 10, cooling 0.9999, 20,000 steps.
- GA: tournament selection (size 3), order crossover, 2-opt mutation (0.3),
  elitism, population 50, 400 generations.
- 30 runs per algorithm, seeds 0 to 29. Tuning used seeds 100 to 109.

## Results (50 cities, 30 runs)
| | Best | Mean | Std dev | Time (s) |
|---|---|---|---|---|
| SA | 561.13 | 582.39 | 10.70 | 1.24 |
| GA | 579.18 | 624.94 | 19.56 | 2.44 |

Mann-Whitney U test: p of about 1e-9, so SA was significantly better at this
budget (about 20,000 route evaluations).

## Use of AI
An AI assistant (Claude) helped with explanations, code and debugging, and
grammar checking. See the report for details.
