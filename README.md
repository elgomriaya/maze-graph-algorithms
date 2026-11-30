# Maze Game — Algorithmic Complexity & Graph Theory

Implementation and complexity analysis of classic graph algorithms applied to grid mazes and directed acyclic graphs (DAGs), developed for the *Algorithmic Complexity and Graph Theory* module (Master IASD).

## Contents
- **Grid-to-Graph Modeling:** Converts 2D grids (`#` walls, free cells) into adjacency dictionaries in $O(R \cdot C)$ time and $O(n + m)$ space.
- **Shortest Path (BFS):** Finds unweighted shortest paths and handles unreachable targets or multi-source starts.
- **Exploration (DFS):** Iterative and recursive depth-first traversal, including recursion-depth caveats on long corridors and detour examples.
- **Connected Components, Cycles & Perfect Mazes:** Finds isolated zones, detects cycles in undirected graphs, and checks whether a maze is a tree ($m = n - 1$).
- **Topological Sort & Sessions (Kahn's Algorithm):** Computes valid level unlock orders and parallel wave schedules in $O(n + m)$ time.

## Report
See `report_AYA_ELGOMRI.pdf` for the full lab report, complexity proofs, and theoretical comparisons.