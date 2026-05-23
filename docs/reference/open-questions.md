# Open Questions and Known Gaps

Use this file to track unresolved design questions, plot holes, and inconsistencies.

## Status legend

- `open` - unknown or undecided
- `blocked` - cannot proceed until another decision is made
- `resolved` - answer exists and docs were updated

## Resolved archive

Items **Q-001–Q-034** were closed during earlier design passes. **Q-035** (holodeck library and simulation resource model) is closed; see `docs/systems/groups/mission-payload/holodeck/simulation-library-and-resource-model.md` and physics assumption **12**. **Q-036** (command security architecture): `docs/systems/groups/command-security/command-security-architecture.md`. **Q-037** (ship-to-ship and fleet comms): `docs/systems/groups/comms-data/ship-to-ship-and-fleet-comms.md`. **Q-038** (first contact / translation): `docs/systems/groups/comms-data/first-contact-and-translation.md`. **Q-039** (flight control stack, docking / bay / starbase traffic, voyaging vs manual, verifier path into propulsion): `docs/systems/groups/flight-operations/flight-guidance-paths-and-safe-volumes.md`. **Q-040** (life-support zones, redundancy, containment, supervision, Allocator/M3 interplay, procedural hooks): `docs/systems/groups/life-support/life-support-architecture-procedures-and-supervision.md`. **Q-041** (transport cycle and pattern buffers): `docs/systems/groups/mission-payload/transporters/transport-cycle-and-pattern-buffers.md`. **Q-042** (transport safety, reliability, interlocks): `docs/systems/groups/mission-payload/transporters/safety-reliability-and-interlocks.md`. **Q-045** (offensive weapons and fire control): `docs/systems/groups/mission-payload/tactical-weapons/offensive-weapons-and-fire-control.md`. **Q-046** (shields and defensive fields): `docs/systems/groups/mission-payload/tactical-weapons/shields-and-defensive-fields.md`; physics assumption **13**. Earlier answers remain under `docs/computer/`, `docs/systems/`, and `docs/reference/physics-assumptions.md`. This table lists **open** work only.

## Questions

| ID | Status | Area | Question | Why it matters | Proposed direction | Owner |
| --- | --- | --- | --- | --- | --- | --- |
| Q-043 | open | Sensors | Beyond the **modality families** baseline (`systems/groups/sensors/sensor-data-architecture-pipeline-and-truth-layers.md`) and the **consumer sanity matrix** (`systems/groups/sensors/sensor-modality-consumer-matrix.md`), what **instrument suites are canonical per ship role or hull class** (including mission kit swaps and era refits)? | Decides defaults for sim scaffolding, retrofit stories, and empty-stub avoidance | Extend modality matrix with class/role rows or columns (“required / optional / mission”), keeping consumer domains stable | TBD |
| Q-044 | open | Sensors | Extend the **baseline pipeline**: **durable retention** policies, forensic **replay** guarantees, cryptographic **evidence bundles** tying sensor products to commanded actions, fleet **cross-ship track handshake**, and **latency SLO tables** per product class | Legal/audit story, MVP vs full fidelity, multiplayer consistency | Anchor on ingest/stamp/confidence contracts already defined; specify ring vs archive tiers + signed bundles | TBD |
| Q-047 | open | Sensors / security | Where do **personnel locating** and **privacy** land (combadge routing, Sickbay fidelity, biometric pads, corridor imaging): what products exist, retention, emergency override posture? | Affects horror/triage gameplay vs creep factor; binds to authorization | Separate **presence-class** vs **identified tracking** tiers; ethics logging modes | TBD |
| Q-048 | open | Sensors / interoperability | What is the **versioned schema registry** for observations and products (namespaces, compatibility rules, serialization on wire vs in sim)? | Unblocks codegen, modding, multiplayer | Pick contract style + evolution policy; defer per-field schemas until Q-044 retention settles | TBD |
| Q-049 | open | Sensors / simulation | What **simulation fidelity tiers** are intentional (full physics vs scripted tiles vs abstract track generator) across solo game, Oberth sandbox, stress-test harness? | Scopes engineering effort and test surfaces | Tier table mapping modality families → implementation classes | TBD |
