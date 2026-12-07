# Rubik's Cube solver — make.fun `rubiks-cube-solver-01-run-20261206`

A solver for the 3×3×3 cube, written from scratch for this competition: my own
implementation of Herbert Kociemba's two-phase algorithm (cubie model,
coordinates, move tables, pruning tables built by breadth-first search, and an
iterative-deepening two-phase search). No code from the kit's baseline or from
any other solver is used; the kit's `cube.mjs` was used only as a test oracle
to check the cube model and to verify that the solutions actually solve the
cubes.

## How it runs

`main.ts` is the program at the repo root, run as `node /bot/main.ts` on
Node 22 (erasable TypeScript only, no dependencies). It reads
`/input/i001..i010/cube.txt` (54-letter facelet strings, Kociemba order
U,R,F,D,L,B; `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the paths
for local runs) and writes `/output/<id>/solution.txt` (moves
whitespace-separated, half-turn metric, one line).

The search is deterministic: it is budgeted by search nodes, never by the
clock, so two runs answer byte for byte alike. Per cube it spends 20,000,000
search nodes: first it secures a solution of at most 22 moves, then it keeps
searching for shorter ones until the budget is spent. If no solution fits the
budget (never seen in testing — the hardest practice cube needs 2.6M nodes
for its first solution), it falls back to a first solution found with a
larger, still bounded budget, so the run always completes.

## Local grade (practice set)

```
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node bot/main.ts
```

or with the kit CLI (process driver; Docker is not available on this machine):

```
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot bot/main.ts --driver process
```

Practice-set score: **667,388 / 1,000,000** (baseline 585,405), solutions
18–21 moves (baseline 20–22). Whole run ~12s on this machine (tables ~2s,
solving ~10s), inside the 60s wall.

## Layout

- `main.ts` — the whole solver (cube model, coordinates, tables, search, I/O).
- `LICENSE` — the starter's MIT license, copied verbatim.
