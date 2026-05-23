# Sensors Group (v0)

Scope:

- long-range and local sensors
- anomaly and target tracking
- environmental and structural telemetry (zones, Sickbay manifold, corridors)
- engineering and powerplant instrument chains (thermal, plasma, fields)
- tactical cueing interfaces (tracks, EW, EMC)—not fire-control logic itself
- internal presence-class summaries for authorization and casualty accounting

Prefer clear separation between **sensing / data plane**, **interpretation**, and **command actions**.

## Core pages

- `sensor-data-architecture-pipeline-and-truth-layers.md` — **baseline** pipeline: observations vs products vs tracks, stamping, confidence, truth layers, distribution/QoS, posture shedding, cross-links; leaves class matrices and evidence retention to **Q-043–Q-049** (`../../../reference/open-questions.md`)
- `sensor-modality-consumer-matrix.md` — **modality family × consumer domain** sanity matrix (**Q-043** adds per-hull required/optional instrumentation)

## Related computer docs

- `../../../computer/architecture.md` — vector/signal compute for fusion
- `../../../computer/redundancy-and-failover.md` — mirrored telemetry ingest
- `../../../computer/network-topology.md` — Class A fabric vs bulk
- `../../../computer/authority/authorization.md` — presence corroboration
- `../../../computer/interfaces/lcars.md` — subscription-driven UX
