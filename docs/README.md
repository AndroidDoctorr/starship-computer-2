# Documentation Index

## Computer (`computer/`)

See `computer/README.md` for the full sectioned index. Top-level pages and subsections:

- `computer/overview.md` - baseline computer model and goals
- `computer/architecture.md` - logical components, compute substrate, control boundary
- `computer/redundancy-and-failover.md` - core redundancy and failover behavior
- `computer/network-topology.md` - shipboard data network topology and re-routing
- `computer/authority/` - identity, criticality, overrides, lockouts, control transfer
- `computer/commands/` - lifecycle, addressing, orchestration, preemption
- `computer/operations/` - degraded modes, mode transitions, alert posture, M3 matrix, diagnostics
- `computer/resources/` - allocation and configuration model
- `computer/interfaces/` - LCARS and operator-facing surfaces

## Devices (`devices/`)

- `devices/README.md` - devices and I/O docs index
- `devices/device-model.md` - device taxonomy and lifecycle
- `devices/consoles-and-io.md` - console behavior and control transfer
- `devices/unity-voice-output-majel-options.md` - Unity setup paths for Majel-style computer voice output

## Systems (`systems/`)

- `systems/README.md` - secondary ship systems and integrations
- `systems/overview.md` - generic cross-class ship systems map
- `systems/power-and-propulsion-basics.md` - starter reactor/fuel/power model
- `systems/groups/README.md` - starter folder scaffold by system group
- `systems/groups/propulsion/warp-geometry-and-coils.md` - warp geometry scaling model
- `systems/groups/mission-payload/holodeck/simulation-library-and-resource-model.md` - holodeck libraries, sessions, allocator facets (simulation-first)
- `systems/groups/command-security/command-security-architecture.md` - physical zones, brig, lockdown vs computer authority
- `systems/groups/comms-data/ship-to-ship-and-fleet-comms.md` - external comms, QoS, crypto posture, degraded behavior
- `systems/groups/comms-data/first-contact-and-translation.md` - cross-species negotiation, decode vs semantics, translator policy
- `systems/groups/mission-payload/transporters/transport-cycle-and-pattern-buffers.md` - transporter state machine and pattern buffers
- `systems/groups/mission-payload/transporters/safety-reliability-and-interlocks.md` - transport reliability, shields/weapons interlocks
- `systems/groups/mission-payload/tactical-weapons/shields-and-defensive-fields.md` - combat shields vs navigational deflector, harmonics, transport windows
- `systems/groups/mission-payload/tactical-weapons/offensive-weapons-and-fire-control.md` - beams, torpedoes, fire control, EMC vs transport
- `systems/groups/flight-operations/flight-guidance-paths-and-safe-volumes.md` - flight intent layers, safe volumes / ATC constraints, docking, interstellar leg graphs, verifier coupling to propulsion
- `systems/groups/sensors/sensor-data-architecture-pipeline-and-truth-layers.md` - OBS/PROD/tracks pipeline, stamping, confidence, truth layers, distribution/QoS, posture shedding
- `systems/groups/life-support/life-support-architecture-procedures-and-supervision.md` - zones/islands/redundancy, survivability floor, containment ladder, Allocator coupling, M3 + procedures

- `reference/documentation-philosophy.md` - how docs evolve, layers of truth, consistency loop (for contributors and agents)
- `reference/terminology.md` - shared vocabulary and definitions
- `reference/rules-of-thumb.md` - cross-cutting guidelines and clarifications
- `reference/open-questions.md` - unresolved questions, gaps, inconsistencies
- `reference/data-tables.md` - structured reference tables and templates
- `reference/physics-assumptions.md` - minimal physics extensions and constraints
