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

- `sensor-data-architecture-pipeline-and-truth-layers.md` — **baseline** pipeline: observations vs products vs tracks, stamping, confidence, truth layers, distribution/QoS, posture shedding, cross-links
- `sensor-modality-consumer-matrix.md` — **modality family × consumer domain** sanity matrix
- `sensor-instrument-suites-by-class-and-role.md` — **Q-043**: required / optional / kit instrumentation by hull scale and role
- `sensor-retention-replay-evidence-and-fleet-tracks.md` — **Q-044**: retention tiers, forensic replay, evidence bundles, fleet track handshake, latency SLOs
- `personnel-locating-and-privacy.md` — **Q-047**: presence-class vs identified locating, ethical logging modes
- `sensor-schema-registry.md` — **Q-048**: namespaces, schema revision policy, wire vs sim serialization
- `sensor-simulation-fidelity-tiers.md` — **Q-049**: P0–P3 runtime profiles and F0–F4 implementation classes

## Related computer docs

- `../../../computer/architecture.md` — vector/signal compute for fusion
- `../../../computer/redundancy-and-failover.md` — mirrored telemetry ingest
- `../../../computer/network-topology.md` — Class A fabric vs bulk
- `../../../computer/authority/authorization.md` — presence corroboration
- `../../../computer/commands/verification-evidence.md` — command evidence bundles (sensor context adjunct)
- `../../../computer/interfaces/lcars.md` — subscription-driven UX
