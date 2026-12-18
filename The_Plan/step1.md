**Goal:** before any code, decide what fits on the 21.3 GiB GPU, pre-write every fallback, set storage/time budgets, and open a locked experiment ledger so no change is ever silent.

## Micro-steps

**1.1 — Hardware facts (measure, don’t assume)**
Record: GPU **RTX PRO 4000 Blackwell**, VRAM **21.3 GiB total**; free VRAM to **0.1 GB**; CPU cores/RAM; `/workspace` **80 GB volume**, currently **~61 GB used / ~19 GB free**; container disk **20 GB**; CUDA/driver, torch, MuJoCo versions; headless renderer (EGL/OSMesa) yes/no.
**Done when:** all fields filled with measured values.

**1.2 — VRAM budget**
Hard ceiling: **16.0 GB peak** (leaves **5.3 GB** headroom).
- Backbone training: batch **64–128**, chunk **8**, future horizon **25 steps**, **2 latent future frames**; estimate **2–4 GB**.
- Gate-policy training: **8–32 episodes**, estimate **~2 GB**.
- Eval rollouts: **1 env** or vector **8**, estimate **~1 GB**.
- Expert data generation: **CPU**.
If any run exceeds **16.0 GB** → halve batch and log it.

**1.3 — Storage budget**
Project artifacts ≤ **10 GB** on `/workspace`:
- expert trajectories ≤ **2 GB**
- checkpoints ≤ **4 GB** (keep last **3**, delete older)
- logs/plots/videos ≤ **1 GB**
- scratch ≤ **3 GB**
Total `/workspace` used never above **70 GB** (minimum **10 GB** free).

**1.4 — Fit substitutions**
- Wan2.2-TI2V-5B → **2 latent future tokens**
- 4×B200 → **1× RTX PRO 4000 21.3 GiB**
- pixel future → **latent future**
- dual-arm RoboTwin **50 tasks** → single-arm MuJoCo **Stack Bowls Three**
- published baseline table → **4 baselines**: γ=0, γ=1, per-task oracle, adaptive
- 50-task benchmark → **1 task + 1 stress task**
**Done when:** every paper element is marked kept or substituted with a reason.

**1.5 — Fallback ladder**
- RGB **84×84** too slow → proprio + object pose only
- latent future validation MSE within **5%** of mean-predictor → predict next object pose instead
- H1 no show → per-phase γ* **95% CIs overlap all phases** and best fixed within **5 points** of oracle → diagnose, do not build gate
- GRPO unstable → global ξ oscillates **>20% for 3 consecutive evals** or **std(u) > 4** → REINFORCE or supervised gate
- eval > **30 min per condition** → vectorize or **50 episodes/condition** with CI note
- no headless renderer → EGL/OSMesa or proprio-only fallback

**1.6 — Risk register (≥6, with visible triggers)**
1. Future tokens uninformative — trigger: future MSE within **5%** of mean predictor.
2. H1 fails — trigger: all per-phase γ* CIs overlap and best fixed within **5 points** of oracle.
3. GRPO instability — trigger: ξ oscillates **>20% for 3 evals** or **std(u) > 4**.
4. Eval cost blowup — trigger: **>30 min per condition**.
5. Task too easy/hard — trigger: random success **>10%** or expert **<90%**.
6. Silent change drift — trigger: any run without a pre-registered row.
7. Resource breach — trigger: peak VRAM **>16.0 GB** or `/workspace` used **>70 GB**.

**1.7 — Pre-register 18 experiments**
IDs **EXP-001…EXP-018**:
001 environment sane; 002 expert **≥90%**; 003 random **<10%**; 004 endpoint training loss drops; 005 attention share matches **m(γ)**; 006 endpoints exact within noise; 007 interpolation monotone **0→1**; 008 **H1**: ≥2 phases distinct γ*, oracle ≥ best fixed **+5 points**; 009 gate beats both endpoints; 010 ξ smooth, **std(u) ≤ 4**, no saturation; 011 **H2**: adaptive > both endpoints and **≥ oracle − 2 points**; 012–017 ablations (per-layer gate, remove `min`, additive gate, uncertainty gate, MoE, pose future) marked **TBD**; 018 Isaac Lab port ranking reproduces.
**Done when:** all 18 rows exist before any run.

**1.8 — Edit discipline**
IDs **EXP-001…018**; one change per row; filled row never edited — append a correction row; every run logs config hash, seed, commit; result references row ID; **no run without a pre-registered row**.

**1.9 — Time budget**
Total **16–18 working days**:
Step 2 **0.5 d**, Step 3 **1 d**, Step 4 **0.5 d**, Step 5 **1.5 d**, Step 6 **1.5 d**, Step 7 **1 d**, Step 8 **1 d**, Step 9 **1 d**, Step 10 **2–3 d**, Step 11 **1 d**, Step 12 **2 d**, Steps 13–15 **2 d**.
If **2× over** → cut ablations from **7 to 3**, never the falsifier.

**1.10 — Freeze v1.0**
Date **2026-12-18**, version **1.0**; any later change needs a new version entry.

**Step 1 is complete when:** all numbers above are measured/filled, all 18 rows are pre-registered, fallbacks and risks are written, and v1.0 is dated and locked.
