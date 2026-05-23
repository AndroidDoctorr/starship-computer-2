# Cross-channel capability grounding (v0)

## Purpose

Keep the **same abstract command intent** (voice, LCARS, API, automation) from turning into **different real effects** on heterogeneous hardware. The computer must discover what each endpoint can do, converge on a safe plan, or refuse with an explicit reason.

## Where this fits

- After **interpretation** produces a catalog action and parameters (see `../commands/lifecycle.md`).
- During **planning**, when addresses resolve to one or more device instances.

## Capability manifest

Each device publishes a machine-readable manifest, refreshed on registration and after major maintenance:

- supported **catalog action ids** (subset of the ship-wide catalog)
- per-action **parameter schema** with units, ranges, enumerations, and rate limits
- **latency class** and **maximum safe fan-out** for grouped commands
- **degraded abilities** when local hardware is faulted (for example voice-only confirm on a minimal panel)

Manifests are cached with a **short TTL** and **invalidated** on device swap, firmware change, or trust downgrade.

## Negotiation contract

1. Planner resolves candidate endpoints for the target address expression.
2. Planner sends a **capability probe**: proposed action id, normalized parameters, and effective criticality class.
3. Each endpoint returns **one** of:
   - `ACCEPT` with optional bound-truncation notes (values clamped to local maxima)
   - `DEGRADE` with a safe subset (for example coarser pitch steps on a backup helm encoder)
   - `DENY` with `CAPABILITY_GAP` codes (unknown action, missing hardware, policy lock, assurance too weak)

4. Aggregator applies **multi-endpoint orchestration** rules when endpoints disagree (see `../commands/multi-endpoint-orchestration.md`).

## Uniform denial and fallback messaging

All channels must surface the **same outcome class** to the operator:

- no silent reroute to a different device without an explicit confirmation when the blast radius crosses subsystem boundaries
- voice and LCARS both read structured denial strings derived from the same `CAPABILITY_GAP` codes (avoid chatty paraphrase that hides the reason)

## Voice and low-bandwidth paths

Voice may only confirm **pre-rendered** choices or numeric parameters that already passed schema validation on a richer display when available. If the device cannot show the panel, the computer falls back to **spoken read-back** plus a confirmation token for C2 and below; C3 still requires the assurance stack defined in `../authority/authorization.md`.

## Testing implication

Simulation harnesses should record **manifest version ids** in audit bundles so regressions in device capability drift are reproducible.
