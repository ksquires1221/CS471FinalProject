# A* Aerial Refueling Route Optimization

This project demonstrates cost-aware route planning for an aircraft traveling from a base to a refueling tanker. It represents the environment as a 3D waypoint graph and compares A* with breadth-first search (BFS) and Dijkstra's algorithm across three constructed scenarios.

The scenarios include modeled terrain, restricted airspace, and high-wind zones. They are simplified demonstrations, not operational flight plans or real-world airspace data.

## Project Goals

- Build a waypoint graph that represents possible routes through a 3D environment.
- Remove connections that intersect restricted airspace or violate the terrain-clearance rule.
- Assign each legal connection a modeled cost based on distance, climb, and wind exposure.
- Use A* to find a minimum-cost route and compare it with BFS and Dijkstra's algorithm.
- Visualize each scenario, its hazards, and the selected route in 3D.

## Algorithms

- **A\*** prioritizes nodes using the cost accumulated so far plus a heuristic estimate of the remaining cost.
- **Dijkstra's algorithm** is implemented by running the same search with a zero heuristic. It provides a minimum-cost reference for each graph.
- **BFS** finds a route with the fewest legs, without minimizing the cost assigned to those legs.

A* and Dijkstra return the same modeled route cost in all three scenarios. A* expands fewer nodes than Dijkstra in Scenarios 1 and 2, and the same number in Scenario 3.

## Environment and Cost Model

Each waypoint has east, north, and altitude coordinates. Connections are directed, so a connection from waypoint A to B does not automatically create a connection from B to A.

The notebook samples each proposed connection at 2,000 points. It removes a connection if any sampled point enters a restricted-airspace box or falls below the modeled terrain plus the required clearance. For legal connections, the cost is:

```text
cost = distance / DIST_SCALE
     + climb / CLIMB_SCALE
     + WIND_PENALTY * wind_fraction * distance / DIST_SCALE
```

`wind_fraction` is the fraction of sampled points inside the high-wind zone. The heuristic estimates remaining cost using straight-line 3D distance to the tanker and the minimum climb needed to reach its altitude:

```text
heuristic = straight_line_distance / DIST_SCALE
          + max(0, tanker_altitude - current_altitude) / CLIMB_SCALE
```

The notebook checks that the heuristic does not overestimate the remaining cost in the tested scenarios. All route costs are **modeled cost units**, not measured fuel consumption.

## Scenarios and Results

The scenarios use different waypoint layouts and hazard configurations. Route costs, leg counts, and node expansions from the notebook are summarized below.

| Scenario | Algorithm | Modeled cost | Above optimum | Legs | Nodes expanded |
|---|---|---:|---:|---:|---:|
| 1 | BFS | 43.21 | 9.8% | 3 | 13 |
| 1 | Dijkstra | 39.34 | 0.0% | 5 | 13 |
| 1 | A* | 39.34 | 0.0% | 5 | 10 |
| 2 | BFS | 60.11 | 111.1% | 3 | 8 |
| 2 | Dijkstra | 28.47 | 0.0% | 4 | 7 |
| 2 | A* | 28.47 | 0.0% | 4 | 5 |
| 3 | BFS | 62.38 | 32.5% | 5 | 10 |
| 3 | Dijkstra | 47.09 | 0.0% | 6 | 10 |
| 3 | A* | 47.09 | 0.0% | 6 | 10 |

BFS produces a higher modeled cost in every scenario, even though it finds routes with fewer legs. A* matches Dijkstra's minimum cost and reduces node expansions in two of the three scenarios. The graphs are small, so these results do not establish performance on larger networks or measure execution time.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- pandas
- Plotly

Install the packages in a notebook cell or terminal if needed:

```bash
python -m pip install numpy pandas plotly jupyter
```

The notebook uses Python standard-library modules as well; these do not require separate installation.

## Run the Project

1. Open `projectMilestoneFinal 2.ipynb` in Jupyter Notebook or JupyterLab.
2. Install the dependencies listed above if they are not already available.
3. Run all cells from top to bottom. The waypoint and hazard data are defined in the notebook; no external dataset is required.
4. Review each scenario's A*, BFS, and Dijkstra results, correctness checks, and interactive Plotly visualizations.

The correctness checks compare A*'s cost with Dijkstra's and test the heuristic against the true remaining costs from each reachable waypoint in each scenario.

## Limitations and Future Work

The graphs are small and hand-built. Terrain, wind, and restricted airspace are simplified, and the cost function is not an aircraft fuel model. The model does not account for aircraft-specific performance, changing weather, wind direction, a moving tanker, or routes outside the predefined connections. Edge safety checks use finite sampling, so they approximate continuous paths.

Future work could use a larger route network, validated aircraft performance and fuel data, operational terrain and airspace data, current weather forecasts, and a moving tanker. Those additions would be needed to evaluate the approach against realistic operational baselines.

## Project Notebook

See `projectMilestoneFinal 2.ipynb` for the implementation, scenario definitions, results, visualizations, checks, and project contribution statement.
