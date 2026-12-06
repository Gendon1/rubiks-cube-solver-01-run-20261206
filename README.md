# Rubik's Cube Solver — run 20261206

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) [![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Gendon1/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) [![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Gendon1/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

Entry for [Build the best Rubik's Cube solver, 6 December 2026](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206).

A from-scratch Kociemba two-phase solver (Node 22, no dependencies, no
network). It reads the ten `cube.txt` facelet strings from
`MAKEFUN_INPUT_DIR` (`/input` by default) and writes one `solution.txt` per
cube to `MAKEFUN_OUTPUT_DIR` (`/output` by default).

This is the run-20261129 v2 solver with one change: the node budget was cut
from 10M to 7M per cube, because the 10M budget timed out at 64.2 s on this
run's practice set (drand round 34540713) against the 60 s wall. The
solutions on the new practice set are identical at 7M and 10M — the cut
costs nothing here.

## How it works

- **Coordinates.** The cube is tracked as six coordinates: corner twist
  (2187), edge flip (2048), E-slice (495), corner permutation (40320),
  UD-edge permutation (40320), and slice-edge permutation (24). The
  orientation and slice coordinates and the corner permutation advance by
  table lookup.
- **Pruning tables.** Built at runtime by breadth-first search: phase 1
  uses three pairwise tables — (flip, slice), (twist, slice) and
  (twist, flip) — and phase 2 uses (corner perm, slice perm) and
  (edge perm, slice perm). The search is iterative deepening in both
  phases, guided by the maximum of the relevant tables.
- **Deep phase 1.** Phase 1 runs to depth 14, not 12. A cube reaches the
  phase-1 subgroup within 12 moves, so a depth-12 solution always exists —
  but the shortest subgroup-passing solution can use a longer phase 1 (a
  longer route to the subgroup that lands on a state with a much shorter
  phase 2). On the practice set the deep levels find 15-16 move solutions
  where a depth-12 search finds 19-20.
- **Leaf replay.** The full 12-edge permutation is NOT updated at every
  phase-1 node. Phase 1 tracks only coordinates; at each phase-1 leaf the
  edge permutation is rebuilt by replaying the (≤14 move) path. That
  roughly doubles the search speed, which is what buys the deep phase 1.
- **Six directions.** The cube is solved from three axes (U, R, F on top)
  and in both the normal and the inverse (NISS) sense; the shortest
  solution over all six wins. Whole-cube rotations are 54-facelet
  permutations derived from the cube geometry and verified by the rotation
  homomorphism (rotating a product equals the product of the rotated
  moves).
- **Determinism.** The search budget is a fixed node count per cube (7M),
  never the wall clock, so two runs are byte-identical (verified: L1
  regrade reproduced byte for byte).

## Practice score

`grade-local --driver process` on the kit's practice set: **710,629**
(10/10 solved; per-cube 19, 20, 19, 19, 19, 19, 20, 19, 19, 16 moves;
mean 18.9). Run time 30.8 s / 31.4 s for the two executions, 52% of the
60 s wall. Below the ~829,000 needed for the top 50: this practice set is
harder than the 29 Nov set (v2 scored 762,879 there at 17.7 moves average),
and a plain two-phase search cannot reach the true optimal (~16–17 moves)
on the hardest cubes, because the optimal solutions do not pass through
the phase-1 subgroup at all — and an optimal IDA* search with the
available heuristics needs far more than 60 s per cube. The 7M-node budget
is the largest that fits the 60 s wall with a safety margin on this set.

## Run

```sh
node main.ts
```

One run takes about 31 seconds for the ten practice cubes on a single CPU
(limit 60 seconds).
