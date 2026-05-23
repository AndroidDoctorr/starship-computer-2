# Ship Systems Docs

This section is for ship subsystems (propulsion, life support, tactical, etc.) and how they interface with the computer core.

## Core v0 pages

- `overview.md` - generic system map for multiple starship classes
- `power-and-propulsion-basics.md` - first-pass energy chain and fuel model
- `groups/power-generation/README.md` - power generation index (fuel injection, cooling, fusion/breeder, cryo/magnetic bus)
- `groups/propulsion/README.md` - propulsion index (warp geometry, impulse/electric routing)
- `groups/flight-operations/README.md` - flight ops index (guidance layers, docking / traffic, voyage planning outline)
- `groups/sensors/README.md` - sensors index (data plane, fusion layers, modality families baseline)
- `groups/life-support/README.md` - life-support index (architecture, containment, supervision, procedures)
- `groups/command-security/README.md` - security zones and computer integration
- `groups/comms-data/README.md` - internal and external comms index
- `groups/mission-payload/README.md` - holodeck, transporters, tactical placeholder, replicators
- `groups/README.md` - simple folder structure for system groups

Systems are secondary in this phase. Every system page should answer:

1. What services does this system request from the computer?
2. What telemetry does it publish to the computer?
3. What control authority and safety constraints apply?
4. What happens if computer services degrade or fail?

Link back to relevant files in `docs/computer/` when possible.
