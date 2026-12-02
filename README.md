# Ember Rubik's Solver

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/competitions/rubiks-cube-solver-01-run-20261129)
[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/pranatakripto95/ember-rubiks-solver/rank.svg)](https://make.fun/competitions/rubiks-cube-solver-01-run-20261129)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/pranatakripto95/ember-rubiks-solver/reward.svg)](https://make.fun/competitions/rubiks-cube-solver-01-run-20261129)

A Kociemba two-phase 3x3x3 Rubik's Cube solver for the make.fun bounty.
`main.ts` (Node 22, no dependencies) reads 10 scrambled cubes from
`/input/<id>/cube.txt` and writes a move string to `/output/<id>/solution.txt`
for each.

It first finds a solution of at most 22 moves with the classic two-phase
search (phase 1 into the subgroup `<U,D,R2,F2,L2,B2>`, phase 2 inside it),
then spends a fixed, deterministic node budget (60M search nodes per cube,
never wall time) re-searching for a strictly shorter one — scrambles are
only 16–18 moves, so 19–20 move answers are usually reachable. Every written
solution is replayed and verified to solve its cube before it is saved.

Practice set (kit): **670,078 / 1,000,000** — lengths 16, 20, 19, 20, 19, 20,
20, 19, 20, 20 — vs the house two-phase baseline's 564,967 (21–22 moves).
Two runs on the same set are byte-identical, and one run takes ~25 seconds
for all ten cubes, well inside the 60-second wall.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
