# Computer Core Docs

This section is the primary design surface for the project.

Focus here on the starship computer itself: architecture, data flow, control models, failure behavior, and operator interaction.

## Layout

The section is organized into a small number of subject areas. Each subfolder has its own README explaining scope.

```
computer/
├── overview.md                  baseline model and design goals
├── architecture.md              logical service model and compute substrate
├── redundancy-and-failover.md   core redundancy, dual-core execution, failover ladder
├── network-topology.md          shipboard data network topology and re-routing
│
├── authority/      who can do what (auth, overrides, lockouts, control transfer)
├── commands/       command pipeline (lifecycle, addressing, orchestration, preemption)
├── operations/     ship state (degraded modes, mode transitions, alert posture, M3, diagnostics)
├── resources/      allocation and configuration model
└── interfaces/     operator-facing surfaces (LCARS)
```

## Top-level pages

- `overview.md` - baseline computer model and design goals
- `architecture.md` - logical components, compute substrate, control boundary
- `redundancy-and-failover.md` - dual-core execution, time/state coherence, failover ladder
- `network-topology.md` - shipboard data network topology, layers, and re-routing behavior

## Sections

### `authority/` - identity, policy, exception authority

- `authority/authorization.md` - identity assurance, criticality classes, dual auth, step-up
- `authority/overrides-and-lockouts.md` - exception authority, lockout scopes, partition behavior, break-glass
- `authority/control-transfer.md` - active authority handoff between interfaces

### `commands/` - command pipeline

- `commands/lifecycle.md` - intake through audit, plus voice intent grounding
- `commands/addressing.md` - hierarchical address format and routing flow
- `commands/multi-endpoint-orchestration.md` - staged commit, cohorts, compensation
- `commands/preemption.md` - criticality-driven preemption and resume policy

### `operations/` - ship state and modes

- `operations/degraded-modes.md` - `M0`-`M4` ladder, class-based shedding, recovery
- `operations/mode-transitions.md` - subsystem trigger bands and ship-level arbiter
- `operations/alert-posture.md` - Normal/Yellow/Red transitions and overlays
- `operations/m3-survival-matrix.md` - per-subsystem allow/deny in M3 Survival
- `operations/diagnostics.md` - diagnostic levels, profiles, lifecycle, LCARS surfaces, telemetry products

### `resources/` - allocation and configuration

- `resources/allocation-and-config.md` - resource profiles, allocator policy, factory reset, manual setup

### `interfaces/` - operator-facing surfaces

- `interfaces/lcars.md` - LCARS as a layered runtime and maturity progression model

## Reading paths

- **First time here**: `overview.md` -> `architecture.md` -> `commands/lifecycle.md` -> `authority/authorization.md`
- **Failure-mode focus**: `redundancy-and-failover.md` -> `network-topology.md` -> `operations/degraded-modes.md` -> `operations/mode-transitions.md` -> `operations/m3-survival-matrix.md`
- **Security focus**: `authority/authorization.md` -> `authority/overrides-and-lockouts.md` -> `authority/control-transfer.md` -> `operations/alert-posture.md`
- **UI/operator focus**: `interfaces/lcars.md` -> `commands/lifecycle.md` -> `operations/alert-posture.md`
- **Diagnostics focus**: `operations/diagnostics.md` -> `devices/consoles-and-io.md` -> `systems/power-and-propulsion-basics.md`

## Scope rule

If a question touches both "the computer" and "a ship system," document the computer behavior first, then the system-specific behavior second.
