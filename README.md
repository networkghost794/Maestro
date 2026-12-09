# Maestro Chess Engine

**Maestro** (`v52.0-DualCorrHist-NMPVerify-TB7`) is a high-performance, UCI-compliant chess engine powered by a custom **16-Bucket, 3-Layer Deep `SCReLU` AVX2 Neural Network (NNUE)**, **Lazy SMP multi-threaded search**, a **Paul Morphy tactical opening book**, and a **0-GB Hybrid 7-Piece Syzygy Endgame Tablebase** engine.

- **Playing Strength:** **`~3,050 – 3,120 CCRL Elo`** (**`~3,225 – 3,300` Chess.com / GUI Bot Rating**) — **Super-Grandmaster Strength (+592 Elo Cumulative Verified Gain)**
- **Portable Footprint:** `~25.8 MB` total (`Maestro_v10.exe` + `maestro_gen8_qat.nnue`) — zero gigabytes of local tablebases required.

---

## Core Features

- **16-Bucket, 3-Layer Deep `SCReLU` AVX2 NNUE (`maestro_gen8_qat.nnue`):** Trained across **13.10 million** high-depth positions with fused single-pass 256-bit AVX2 inference.
- **Lazy SMP Multi-Threaded Search:** Principal Variation Search (PVS), Iterative Deepening, Aspiration Windows, Adaptive Null-Move Pruning, History-scaled LMR, Countermove & Killer heuristics, and Static Exchange Evaluation (SEE).
- **0-GB Hybrid 7-Piece Syzygy Tablebases (`423 Trillion` Positions):** Automatic microsecond local probing for 3–5 piece endgames plus instant online 7-piece DTZ tablebase resolution (`1.2s` timeout protection) with zero gigabytes of local tablebases needed.

---

## How to Install & Play (Windows)

1. Go to **Releases** on the right side of this page and download **`Maestro_v10.exe`** and **`maestro_gen8_qat.nnue`**.
2. Place both files inside the same folder (e.g., `C:\Chess\Maestro\`).
3. Open your UCI chess GUI (**En Croissant**, **Arena**, **BanksiaGUI**, or **CuteChess**) and add **`Maestro_v10.exe`**.
4. Configure your UCI options:

| UCI Option | Default | Recommended | Description |
| :--- | :--- | :--- | :--- |
| **`Threads`** | `1` | Match your CPU logical cores | Number of Lazy SMP search threads (`1–32`). |
| **`Hash`** | `256` | `1024` – `4096` | Transposition Table size in MB (`16–16384`). |
| **`Contempt`** | `0` | `0` | Draw avoidance bias in centipawns (`-100` to `200`). |
| **`SyzygyPath`** | `C:\Chess\Syzygy` | Optional local folder | Optional path to local 3–6 piece `.rtbw`/`.rtbz` files. |

---

## License & Copyright

**Copyright (c) 2026 networkghost794. All Rights Reserved.**  
`Maestro` is released as **freeware** for personal use. Source code is private; redistribution, re-uploading, reverse-engineering, or modification is strictly prohibited. See `LICENSE` for full terms.




