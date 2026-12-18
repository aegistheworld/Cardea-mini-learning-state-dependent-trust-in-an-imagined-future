**Project:** Cardea-mini — learning state-dependent trust in an imagined future
**Date:** 2026-12-18 · **Version:** 1.0 · **Changes after this point require a new version entry**

---

## 1. Thesis
A robot policy that can dial how much it trusts its own predicted future — and learns that dial from success alone — beats policies that always trust it or never trust it.

## 2. Hypotheses
- **H1 (founding observation):** the optimal reliance γ* on the imagined future varies across states/phases within one task; it is not a constant.
- **H2 (learned gate):** a gate policy learned only from binary episode success beats the best fixed γ and at least matches a per-task oracle fixed γ.

## 3. Operational definitions
- **State (c_k):** observation at the start of an action chunk.
- **Imagined future (F):** the model's own predicted latent tokens, generated from current observation.
- **Reliance γ:** scalar ∈ [0,1]; attention share from action tokens A to future tokens F. γ=0 → never looks (video-free). γ=1 → full attention (joint-modeling).
- **Success:** binary predicate at episode end (defined in §4).

## 4. Testbed — Stack Bowls Three (single-arm MuJoCo)

**Environment.** MuJoCo; one 7-DOF arm (Franka Panda, menagerie model); three identical bowls (rim-graspable, radius 7.5 cm, height 5 cm) on a table; one target pad (15 cm square) marked at a fixed location.

**Objects & order.** Fixed order: bowl A → B → C. Stack = A rests on the target pad; B supported by A; C supported by B (nesting or rim-stack both allowed).

**Observation.** Low-res RGB frame (84×84×3) + proprioceptive vector (joint positions, gripper state, end-effector pose). Fixed instruction string: “stack the three bowls”.

**Action.** 7-DOF joint-position deltas + 1 gripper command; control rate 20 Hz; **action chunk = 8 steps (0.4 s)**; future prediction horizon = **25 steps (1.25 s)**, represented as **2 predicted latent future frames**.

**Horizon.** 600 control steps (30 s). Episode ends at success or horizon.

**Phases (analysis labels only, never gate supervision):** reach → grasp → lift → transport → align → place → release → retreat, repeated ×3. Phase labels derived heuristically from gripper state + object height + contact — used only for diagnostics.

**Success predicate (binary, formal):**
Stacked iff for i ∈ {B, C}:
1. lateral offset between bowl i and bowl i−1 centers ≤ **0.025 m**,
2. bowl i base z ≥ bowl i−1 base z + **0.01 m**,
3. tilt of bowl i ≤ **10°**,
4. bowl i in contact with bowl i−1 and **not** in contact with the table.

Plus: bowl A center within **0.02 m** of target pad center and in table contact.
**Stability:** predicate holds for the final **20 consecutive control steps (1 s)**.
**Success = all above true at episode end.**

**Task validity check (Step 3):** random-policy success must be ~0%; scripted expert must reach ≈100%; phase histogram must be non-degenerate. If random > 10%, task is void.

## 5. Baselines
1. Fixed γ = 0 (never trust)
2. Fixed γ = 1 (always trust)
3. **Oracle fixed γ** per task, chosen with hindsight on evaluation scenes
4. **Adaptive gate** (ours)

Diagnostic stress task (later): a precision task analogous to Press Stapler, where the fixed-video-free policy should dominate.

## 6. Falsifiers (pre-registered, not edited later)
- **H1 rejected** if, across the 5-point sweep γ ∈ {0, 0.25, 0.5, 0.75, 1}, the per-phase optimal γ has overlapping 95% bootstrap CIs across all phases **and** a single best global fixed γ is within 5 points of the per-phase oracle. → Do not build the gate; diagnose (future quality, phase observability).
- **H1 supported** if ≥2 phases have distinct optimal γ (non-overlapping CIs) **and** per-phase oracle exceeds the best single fixed γ by ≥ 5 points.
- **H2 rejected** if adaptive ≤ best fixed endpoint, or adaptive < oracle by > 5 points (CIs non-overlapping).
- **H2 supported** if adaptive > both endpoints (non-overlapping CIs) **and** adaptive ≥ oracle − 2 points (non-inferiority).
- **Inconclusive** counts as failure to reject; written as such, never massaged.

## 7. Metrics & statistics
- Primary: binary success rate, **≥3 seeds**, **100 eval episodes per condition per seed** (=300 per condition), mean ± std with bootstrap 95% CIs; paired comparisons use identical eval scenes.
- Secondary: measured attention share vs closed-form `m(γ)`; interpolation monotonicity across γ; phase-γ curves; gate trajectory over episodes.

## 8. Not in scope (declared)
Wan2.2-TI2V-5B backbone; 4×B200 training; real dual-arm robot; published-baseline table (SFT, flow-RL, Temporal Ratio, NoiseGate, CFG-between-ends); pixel-space future video.

## 9. Deliverables
`CHARTER.md` · repo + README (stranger-runnable) · plots (attention share, action interpolation, per-phase γ*, adaptive vs fixed) · short report with limitations · evidence video with γ overlaid across phases.

## 10. Change log
- v1.0 — §4 testbed + success predicate fixed (Stack Bowls Three, thresholds above); §6 falsifiers fixed.

---

**Next move = Step 1:** resource & risk plan + the `EXPERIMENTS.md` ledger skeleton (pre-registered rows for the Step 7 sweep and the Step 9 comparison). Say **Step 1** and I'll write it.
