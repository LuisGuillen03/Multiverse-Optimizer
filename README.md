# Multi-Verse Optimizer (C++)

C++ implementation of the **Multi-Verse Optimizer (MVO)**, a population-based metaheuristic inspired by white holes, black holes and wormholes (Mirjalili, Mirjalili & Hatamlou, 2016).

## How it works (as implemented)

- Each candidate solution is a **universe**; its fitness is its **inflation rate**.
- **WEP** (wormhole existence probability) grows from `0.2` to `1` over the iterations, and **TDR** (travelling distance rate) shrinks over time, following Eqs. 3.3 and 3.4 of the original paper (referenced in `MVO.cpp`).
- **White holes** are chosen with roulette-wheel selection over the normalized inflation rates (`RouletteWheelSelection`).
- The run stores a **convergence curve** and prints the best universe found, dimension by dimension.

## Files

| File | What it is |
|---|---|
| `main.cpp` | Entry point: number of universes, benchmark function and maximum iterations |
| `MVO.cpp`, `MVO.h` | Optimizer loop (WEP, TDR, white/black holes and wormholes) |
| `RouletteWheelSelection.cpp`, `.h` | Roulette-wheel selection |
| `initialization.cpp`, `.h` | Random initialization within the search bounds |
| `Get_Functions_details.cpp`, `.h` | 12 benchmark functions with their bounds and dimensions |

## Configuration

Set in `main.cpp`: `Universes_No` (default `6`), `Function_Number` (which benchmark to run) and `Max_iteration` (default `50000`).
