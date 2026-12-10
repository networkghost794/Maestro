# Maestro Chess Engine (`v58.0`)

**Maestro** is a UCI-compatible chess engine (`~3,050 – 3,150 Elo` depending on time control and thread count) written in C++20 and powered by a custom AVX2-vectorized quantized NNUE neural network (`maestro_gen8_qat.nnue`), multi-threaded Lazy SMP search, and 5-man Syzygy endgame tablebases.

---

## Playing Strength & Performance
- **Estimated Playing Strength:** **~3,050 – 3,150 Elo** (blitz/rapid on multi-threaded AVX2 hardware)
- **Tactical & Positional Style:** Concrete alpha-beta tactical calculation paired with neural network positional evaluation and tablebase-perfect 5-man endgames.
- **Supported Time Controls:** Bullet (`10s+0.1s`, `1+0`), Blitz (`3+0`, `3+2`), Rapid (`10+0`, `15+10`), and Infinite Analysis.

---

## Technical Specifications

| Specification | Details |
| :--- | :--- |
| **Protocol** | Universal Chess Interface (`UCI`) |
| **Platform** | Windows x86-64 (requires `AVX2` + `FMA` CPU support) |
| **Evaluation Architecture** | Quantization-Aware Trained (QAT) 4-Layer Deep NNUE (`16` king buckets, `1024 -> 16 -> 32 -> 1`) |
| **SIMD Acceleration** | Hand-tuned 256-bit `AVX2` intrinsics with incremental accumulator updates |
| **Search Framework** | Iterative Deepening Principal Variation Search (`PVS`) with dynamic Aspiration Windows |
| **Pruning & Reductions** | Late Move Reductions (`LMR`), Null-Move Pruning (`NMP`), `ProbCut`, Reverse Futility Pruning (`RFP`), Futility Pruning, Late Move Pruning (`LMP`), Static Exchange Evaluation (`SEE`) Pruning, Internal Iterative Reductions (`IIR`) |
| **Extensions** | Singular Extensions & Check Extensions |
| **Move Ordering & Heuristics** | Lockless Shared Transposition Table, MVV-LVA, SEE, Killer Moves, Countermove Table, Quiet History, Continuation History (`1-ply`), Static Eval Correction History |
| **Quiescence Search** | Tactical capture & promotion search with Delta Pruning and SEE filtering |
| **Multi-Threading** | Shared-hash `Lazy SMP` scaling from **1 to 32 CPU threads** |
| **Endgame Tablebases** | Native 3-4-5 man **Syzygy** `WDL` and `DTZ` tablebase probing |
| **Opening Book** | Built-in opening repertoire for varied competitive play |

---

## How to Play & Analyze
1. Download **`Maestro.exe`** and **`maestro_gen8_qat.nnue`** from the [Releases](../../releases) page and place both files in the **same folder**.
2. Open your preferred chess GUI (**En Croissant**, **CuteChess**, **Arena**, **BanksiaGUI**, or **Fritz**).
3. Add **`Maestro.exe`** as a new engine with Protocol set to **`UCI`** (set the working directory to the folder containing `maestro_gen8_qat.nnue`).
4. Adjust **`Threads`** and **`Hash`** in the engine settings and start playing or analyzing.

---

## UCI Engine Settings

| Option | Type | Default | Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`Hash`** | `spin` | `256` | `16` – `16384` | Transposition table memory size in MB (`512`–`2048` MB recommended for rapid/analysis). |
| **`Threads`** | `spin` | `1` | `1` – `32` | Number of CPU threads used for `Lazy SMP` parallel search. |
| **`Contempt`** | `spin` | `0` | `-100` – `200` | Draw avoidance adjustment in centipawns (`0` for objective play, `15`–`30` to avoid early draws against weaker opponents). |
| **`SyzygyPath`** | `string` | `C:\Chess\Syzygy` | Folder Path | Path to your local 3-4-5 man Syzygy endgame tablebase files (`.rtbw` / `.rtbz`). |
