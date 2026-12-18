**Project:** Cardea-mini — learning state-dependent trust in an imagined future
**Date:** 2026-12-18 · **Version:** 1.0 · **Changes after this point require a new version entry**

# Cardea-mini — Big Steps

> Order rationale: Steps 0–2 are foundations; 3–4 are the world; 5–6 are the machine; **7 is the scientific gate**; 8–9 are the proof; 10–12 are the mastery; 13–15 are the legend layer.

---

## Big Step 0 — Project charter (problem statement)

Write the one-page falsifiable claim: "optimal reliance γ is state-dependent; a gate learned from binary success captures it; adaptive beats fixed γ." Define metrics, falsifier, deliverables, and what counts as failure. Nothing runs before this exists.

---

## Big Step 1 — Resource & risk plan + experiment log

Decide what fits the 21 GB card; lock fallbacks (latent future not pixels, small model); create `EXPERIMENTS.md` — every change gets: plain description, reason, prediction, result. No silent changes, ever.

---

## Big Step 2 — Environment verification

Confirm `env_isaacsim6`, MuJoCo, torch, CUDA, GPU memory in practice. Run a trivial sim step + a trivial forward pass. Nothing about Cardea yet — just prove the floor is solid.

---

## Big Step 3 — Testbed task construction

Pick one task (arm push-to-goal or Push-T-like), define binary success, define the phase structure (reach → contact → push → align), run a scripted/random baseline and record its success rate. The task must be hard enough that phases matter.

---

## Big Step 4 — Expert trajectories

Generate demonstrations from a scripted expert (not learned). These are the training data for the action head. Check coverage of all phases and failure modes.

---

## Big Step 5 — Model architecture v1

Build the small joint model: context tokens `C`, predicted future tokens `F` (the "imagination"), action chunk `A`, the Cardea attention mask, and the gate `γ` as a log-bias on `A→F`. Keep it minimal and readable.

---

## Big Step 6 — Endpoint training + mechanism verification

Train backbone only at γ∈{0,1} (p=0.5). Then verify the mechanism: attention-share formula `m(γ)`, exact endpoint equivalence, interpolation probe (actions move smoothly from γ=0 to γ=1). If the math doesn't match reality, stop and fix.

---

## Big Step 7 — Founding observation test (the critical gate)

Sweep γ∈{0, 0.25, 0.5, 0.75, 1} per state/phase and map optimal γ. **Does optimal γ actually vary?** If no → diagnose (task too flat? future too weak?) and fix before building the gate. This is the make-or-break step.

---

## Big Step 8 — Gate policy training

Tiny two-level gate (`sigmoid(ξ)·min(1,e^u)`), trained on frozen backbone from binary success (GRPO/REINFORCE). Verify stability (global term learns, chunk term doesn't drift/saturate).

---

## Big Step 9 — Main evaluation

Compare adaptive γ vs fixed γ=0, γ=1, and per-task oracle fixed γ, across multiple seeds. Report mean ± variance, per-task and per-phase. This is the headline result.

---

## Big Step 10 — Ablations / breaking matrix

One change at a time, logged: per-layer gate vs single scalar; remove the `min` asymmetry; different gate functions; different training schedules; gate from uncertainty instead of RL; MoE swap; future representation variants. Each with a prediction and a verdict.

---

## Big Step 11 — Diagnostics

Analyze when imagination is wrong: correlate future-prediction error/uncertainty with success; failure taxonomy; phase-γ curves. This is the deepest scientific output.

---

## Big Step 12 — Isaac Lab scale validation

Port the working mechanism to a Franka task in Isaac Lab (GPU-parallel envs) — confirms it isn't a toy artifact and gives stable RL groups.

---

## Big Step 13 — Reproducibility packaging

Repo, README a stranger can run, configs, seeds, logs, scripts, results tables, plots. Nothing exists unless a stranger can re-run it.

---

## Big Step 14 — Write-up + evidence video

Short report: claim, method, results, ablations, limitations. Video shows the arm actually doing the task and the γ moving with phases — evidence, not a stunt.

---

## Big Step 15 — Publish & iterate

GitHub + video + short post. Collect feedback, note what surprised us, pick the next paper.
