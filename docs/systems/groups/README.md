# System Group Folders (v0)

This folder holds one subfolder per major ship system group.

These are rough starting points and should stay class-agnostic.

## Group folders

- `power-generation/`
- `propulsion/`
- `flight-operations/`
- `sensors/`
- `life-support/`
- `command-security/`
- `comms-data/`
- `mission-payload/`

Each group can grow from one short overview page into deeper docs as needed (for example `power-generation/` for fuel and cooling, `flight-operations/` for layered guidance and constraint volumes (`flight-guidance-paths-and-safe-volumes.md`), `sensors/` for the sensor data plane and truth layers (`sensor-data-architecture-pipeline-and-truth-layers.md`), `life-support/` for habitat architecture and procedural hooks (`life-support-architecture-procedures-and-supervision.md`), `mission-payload/transporters/` for beam ops, `mission-payload/tactical-weapons/` for shields and offensive fire control, `command-security/` for zone architecture, `comms-data/` for fleet messaging).
