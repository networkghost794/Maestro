# Maestro Chess Engine (`v58.0`)

**Maestro** is a UCI-compatible chess engine written in modern C++20, combining an AVX2-vectorized quantized NNUE evaluation network (`maestro_gen8_qat.nnue`) with multi-threaded Lazy SMP search, modern alpha-beta pruning, and 5-man Syzygy endgame tablebases.

---

## Architecture & Evaluation
- **Neural Network (NNUE):** Quantization-Aware Trained (QAT) deep NNUE (`maestro_gen8_qat.nnue`) with 16 king-bucketed perspectives (`1024 -> 16 -> 32 -> 1`).
- **SIMD Inference:** Hand-tuned AVX2 intrinsics (`_mm256_madd_epi16`, `_mm256_add_epi16`, `_mm256_sub_epi16`) with incremental accumulator updates across `makeMove` / `unmakeMove`.
- **Opening Book:** Built-in polyglot/opening line book probing (`probeMorphyBook`) for varied opening play in timed games.

---

## Search & Pruning Features
- **Core Framework:** Iterative Deepening with Principal Variation Search (PVS) and dynamic Aspiration Windows.
- **Selectivity & Reductions:**
  - Late Move Reductions (LMR) scaled by depth, move count, and quiet history scores
  - Null-Move Pruning (NMP) with dynamic depth reduction
  - ProbCut capture pruning at higher depths
  - Reverse Futility Pruning (RFP) & Futility Pruning (FP)
  - Late Move Pruning (LMP) & Static Exchange Evaluation (SEE) capture/quiet pruning
  - Internal Iterative Reductions (IIR) when no transposition table move is present
- **Extensions:** Singular Extensions on verified transposition table moves and check extensions.
- **Move Ordering & History Heuristics:**
  - Lockless shared Transposition Table (`TTEntry`) with exact/lower/upper bound flags and mate-distance normalization
  - MVV-LVA capture scoring + Static Exchange Evaluation (SEE)
  - Killer Moves (2 slots per ply), Countermove heuristic, Quiet History, 1-Ply Continuation History (`contHist`), and Static Eval Correction History (`corrHist`)
- **Quiescence Search:** Tactical capture/promotion search with Delta Pruning and SEE filtering to eliminate horizon-effect blunders.
- **Endgame Tablebases:** Integrated Fathom probing for 5-man Syzygy WDL/DTZ tablebases at root and interior nodes.

---

## Parallelism
- **Lazy SMP:** Multi-threaded shared transposition table search supporting **1 to 32 threads** with staggered depth offsets and per-thread history tables.

---

## Installation & Quick Start
1. Download **`Maestro.exe`** and **`maestro_gen8_qat.nnue`** from the [Releases](../../releases) page and place them in the **same folder**.
2. Open your preferred UCI chess GUI (**En Croissant**, **CuteChess**, **Arena**, **BanksiaGUI**, or **Fritz**).
3. Register **`Maestro.exe`** with Protocol set to **`UCI`** and set the working directory to the folder containing `maestro_gen8_qat.nnue`.
4. *(Optional)* Configure `SyzygyPath` to point to your local 3-4-5 man Syzygy tablebase directory.

---

## UCI Options

| Option | Type | Default | Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`Hash`** | `spin` | `256` | `16` – `16384` | Transposition table size in megabytes (MB). |
| **`Threads`** | `spin` | `1` | `1` – `32` | Number of Lazy SMP search threads. |
| **`Contempt`** | `spin` | `0` | `-100` – `200` | Draw avoidance factor in centipawns (positive values discourage early repetitions). |
| **`SyzygyPath`** | `string` | `C:\Chess\Syzygy` | Path | Directory path containing `.rtbw` and `.rtbz` Syzygy tablebase files. |

---

## Self-Play Data Generation (CLI)
Maestro includes a built-in multi-threaded self-play generator for NNUE training pipelines:
```bash
Maestro.exe datagen <num_positions> <search_depth> <num_threads>
```
Example:
```bash
Maestro.exe datagen 1000000 6 12
```

---

## Building from Source
Compiled on Windows using LLVM `clang++` with AVX2 + FMA hardware acceleration:
```bash
clang++ -O3 -march=native -mavx2 -mfma -std=c++20 -Xlinker /STACK:16777216 main_v10.cpp tbprobe.o -lwinhttp -o Maestro.exe
```

---

## License
Distributed under the terms of the `LICENSE` file in this repository.
