# Resource Allocation and Configuration Model (v0)

## Purpose

Define how the computer allocates constrained resources across systems/devices, and how configuration defaults, factory reset, and manual setup behave.

## Core model

Every managed system (and optionally each device) declares a resource profile with at least:

- minimum requirement (`min`) to remain operational
- nominal target (`nominal`) for stable performance
- maximum usable (`max`) beyond which extra allocation has little or no benefit
- priority and criticality class

Primary resource dimensions:

- power
- coolant and heat-rejection budget
- plasma flow (where relevant)
- processing capacity
- memory capacity
- network/control bandwidth

Complex subsystems (for example holodeck runtimes) may expose **named facets** of these same dimensions (such as `holodeck.compute`, `holodeck.memory`) for clearer accounting and shedding policy, but grants must still reconcile to the ship-wide budget each cycle.

## Allocation contract

For each control cycle, allocator receives:

- total available budget per resource dimension
- current system/device demand vector
- mode constraints (`M0` to `M4`)
- policy constraints and lockouts

Allocator returns per-domain grants with states:

1. **satisfied** (`grant >= nominal`)
2. **throttled** (`min <= grant < nominal`)
3. **shed** (`grant < min`, domain paused or shut down)

## Degradation behavior

When budget is insufficient:

1. allocate to safety-critical domains first
2. reduce lower-priority domains toward `min`
3. if still over budget, shed domains whose throttled grant would be below `min`
4. preserve a small reserve for transient spikes and fault response

This should be deterministic and auditable.

## Allocator objective policy (v0 default)

Use **strict priority across classes** plus **weighted fairness within the same class**.

Policy:

1. satisfy Class A minimums before allocating Class B/C/D
2. satisfy Class B minimums before allocating Class C/D
3. within each class, distribute remaining budget by weighted fairness
4. weights are mission-phase aware but bounded by policy limits

Why this default:

- strict class boundaries preserve safety guarantees
- weighted fairness avoids brittle all-or-nothing starvation among peers
- bounded mission-phase weighting enables tactical flexibility without policy chaos

## Weighted fairness inputs (same-class domains)

Suggested normalized weight components:

- mission relevance
- current fault burden
- recovery leverage (helps restore broader system health)
- operator-declared temporary priority (time-bounded and audited)

Final weight should remain within fixed min/max ratio to prevent hidden overrides.

## System vs device configuration

Use layered config:

1. **platform defaults** (ship class baseline)
2. **system profile overrides** (mission role, hardware fit, subsystem tuning)
3. **device profile overrides** (console type, local capabilities, trust tier)
4. **runtime temporary overrides** (time-bounded, audited, policy-constrained)

Lower layers override upper layers only within allowed policy bounds.

## Plug-and-play expectation

Most components should be plug-and-play by shipping with:

- a default capability declaration
- default resource profile
- default control and telemetry bindings
- default trust/bootstrap posture

On registration, the computer should auto-apply matching baseline profile and validate compatibility.

## Factory reset model

Factory reset restores a component to signed baseline defaults:

- clears local overrides and volatile runtime tuning
- restores default resource profile and safety limits
- preserves immutable identity and hardware attestation data
- emits audit event and requires controlled re-commissioning

Factory reset is a recovery mechanism, not an authority bypass.

## Manual configuration (including unpowered consoles)

Manual setup should exist for resilience, even when primary power/control paths are unavailable.

Use an offline-safe configuration path (trust ladder and evidence rules: `../authority/bootstrap-trust.md`):

- local maintenance interface with physical access requirement
- limited parameter subset (identity, address, trust bootstrap, safe-mode profile)
- cryptographic config token or signed maintenance package when available
- anti-tamper logging once system power and links return

Unpowered/manual mode must never permit high-risk operational command enablement by itself.

## Automation baseline

Automation should perform normal allocation continuously:

- demand prediction and pre-allocation
- thermal-aware throttling
- mode-aware shedding
- compatibility checks on newly attached devices

Humans should mainly set policy and exception intent.

## Integration points

- `../operations/mode-transitions.md`
- `../operations/degraded-modes.md`
- `../operations/m3-survival-matrix.md`
- `../../devices/device-model.md`
- `../../devices/consoles-and-io.md`

## Open tuning areas

- allocator objective function (strict priority vs weighted fairness among same class)
- reserve budget percentages by ship class
- exact device-level autonomy when disconnected from central authority
