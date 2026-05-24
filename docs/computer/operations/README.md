# Operating State

Ship-state axes the computer must reason about: how impaired the ship is, how immediate the threat is, and what's still safe to execute.

Two independent axes run in parallel:

- **Degraded mode** (`M0` to `M4`) - "How impaired is the ship?"
- **Alert posture** (Normal / Yellow / Red) - "How immediate is the threat?"

Effective policy is the pair `(AlertPosture, DegradedMode)`.

## Pages

- `degraded-modes.md` - mode ladder, class-based shedding, scenarios, recovery sequencing
- `mode-transitions.md` - subsystem trigger bands and ship-level mode arbiter
- `alert-posture.md` - posture state machine, command/auth/UI overlays, declare/clear authority
- `m3-survival-matrix.md` - per-subsystem allow/conditional/deny matrix in M3 Survival, plus class/mission overlays
- `diagnostics.md` - L1–L4 model, Diagnostic Profiles, run lifecycle, operator surfaces, automation triggers

## How this section relates to others

- Authority (`../authority/`) thresholds tighten under elevated posture or deep degradation.
- Command pipeline (`../commands/`) gates admission and preemption by current state.
- Resources (`../resources/`) shedding policy keys off mode transitions.
