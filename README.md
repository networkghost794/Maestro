# Maestro Chess Engine (v70.1)

Maestro is a custom C++20 UCI chess engine powered by an AVX2-accelerated NNUE evaluation network (`maestro_gen8_qat.nnue`), Lazy SMP multi-threading, Syzygy endgame tablebases, and modern alpha-beta search pruning.

## Highlights
- **Evaluation:** AVX2-vectorized NNUE (`maestro_gen8_qat.nnue`) with incremental accumulator updates
- **Search:** Principal Variation Search (PVS), Aspiration Windows, Quiescence Transposition Table, 2-Ply Improving Heuristic, Internal Iterative Reductions (IIR), ProbCut, Null-Move Pruning, Singular Extensions, Late Move Reductions (LMR), Futility & SEE Pruning, Continuation History, and Correction History
- **Parallelism:** Multi-threaded Lazy SMP (`1–32` threads)
- **Endgames:** 5-man Syzygy WDL/DTZ tablebase probing
- **UCI Options:** `Hash` (16–16384 MB), `Threads` (1–32), `Contempt`, `SyzygyPath`

## Quick Start
1. Place `Maestro.exe` and `maestro_gen8_qat.nnue` in the same folder.
2. Add `Maestro.exe` in your UCI GUI (En Croissant, CuteChess, Arena, BanksiaGUI) with Protocol `UCI`.
3. Set `Threads` and `Hash` to match your system.
