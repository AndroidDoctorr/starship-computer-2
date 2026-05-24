# Reference Data Tables

Use this file (or split into per-domain files later) for structured data that should remain easy to scan and update.

## Interface inventory template

| Interface ID | Domain | Direction | Input schema | Output schema | Reliability target | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| IF-001 | Computer Core | bidirectional | TBD | TBD | TBD | Starter placeholder |

## Diagnostic profile template

| Profile ID | Domain | Owner service | L1 max duration | L3 requires approval | Current revision | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| DIAG-PWR-REACTOR | Reactor and plasma | Reactor supervisory | 120s | yes | v0 | Full checklist in `../computer/operations/diagnostics.md` |
| DIAG-PWR-FUEL | Fuel injection | Injection coordinator | 90s | yes | v0 | Pre-enable gate with cryo profile |
| DIAG-PWR-CRYO | Cryo / MPB | Cryo plant supervisor | 180s | yes | v0 | Tank feed blocked until L1 pass |
| DIAG-PWR-EPS | EPS distribution | EPS sectional supervisor | 120s | yes | v0 | Outline only |
| DIAG-SEN-SUITE | Sensors | Ingest / fusion services | 60s | yes | v0 | Diagnostics posture for raw OBS |

## Diagnostic run status template

| Field | Type | Description |
| --- | --- | --- |
| run_id | uuid | Unique run identifier |
| profile_id | string | e.g. `DIAG-PWR-REACTOR` |
| level | enum | L1 / L2 / L3 / L4 |
| state | enum | RUNNING / PASS / DEGRADED / FAIL / ABORTED |
| started_at | timestamp | Ship time |
| completed_at | timestamp | Ship time |
| envelope_rec | enum | UNCHANGED / REDUCE / HOLD / RESTORE_CANDIDATE |
| checks[] | array | { check_id, severity, result, detail_ref } |

## Sensor logical stream template

| Logical stream ID | Modality family | Producer | Product kind (`OBS`/`PROD`/`TRACK`) | Nominal latency class | Confidence policy | Persistence hint |
| --- | --- | --- | --- | --- | --- | --- |
| SEN-001 | powerplant/engineering | Reactor supervisory service | PROD (`REACTOR_SUPER_STATE`) | sub-100ms nominal | redundant merge + disagreement codes | ring + incident archive |
| SEN-002 | powerplant/engineering | Diagnostic executor | PROD (`DIAG_RUN_STATUS`) | per-run | full audit on FAIL | ring + incident archive |
| SEN-003 | powerplant/engineering | Diagnostic executor | PROD (`DIAG_CHANNEL_HEALTH`) | 1s nominal | trust-weighted merge | ring |

Latency SLO defaults by product class: `../systems/groups/sensors/sensor-retention-replay-evidence-and-fleet-tracks.md`.

## Life-support procedural template

| Procedure ID | Trigger class | Arbiter linkage | Explicit auth gate | Audit level |
| --- | --- | --- | --- | --- |
| LS-P-xxxx | MINOR_DRIFT / ISOL_SOFT / DECONTAM / … | consumes `health_vector_LS` bands | survivor floor widen / multi-zone HARD | mandatory |

## Device registry template

| Device ID | Address | Device class | Area | Capability set | Trust level | Current state |
| --- | --- | --- | --- | --- | --- | --- |
| DV-001 | Engineering:Power:WarpCore:ControlUnit01 | actuator | Engineering | TBD | TBD | TBD |

## Mode/state template

| State ID | Name | Entry conditions | Exit conditions | Allowed operations | Blocked operations |
| --- | --- | --- | --- | --- | --- |
| ST-001 | Nominal | TBD | TBD | TBD | TBD |

## Failure behavior template

| Failure ID | Trigger | Detected by | Immediate response | Recovery path | Operator visibility |
| --- | --- | --- | --- | --- | --- |
| FL-001 | TBD | TBD | TBD | TBD | TBD |

## Override/lockout policy template

| Policy ID | Type | Scope | Trigger condition | Required auth | Max duration | Renewal allowed | Audit level |
| --- | --- | --- | --- | --- | --- | --- | --- |
| POL-001 | override | subsystem | mission critical event | dual auth | 15m | yes | full |

## EPS segment template

| Segment ID | Segment class | Source | Destination | Max plasma flow | Isolation mode | Redundant path |
| --- | --- | --- | --- | --- | --- | --- |
| EPS-001 | primary trunk | Reactor core | Engineering section hub | TBD | auto | yes |

## Warp geometry tuning template

| Class ID | Nacelle spacing ratio | Coil segment count | Mean coil size index | Deflector aperture index | Nominal intermix ratio | Thermal margin floor |
| --- | --- | --- | --- | --- | --- | --- |
| WRP-001 | TBD | TBD | TBD | TBD | TBD | TBD |

## Reactor phase-coil tuning template

| Profile ID | Intermix ratio | Phase amplitude index | Phase offset index | Target interface area | Efficiency index | Thermal risk index |
| --- | --- | --- | --- | --- | --- | --- |
| RPC-001 | TBD | TBD | TBD | TBD | TBD | TBD |

## Mode trigger tuning template

| Profile ID | Subsystem | M1 enter | M2 enter | M3 enter | M4 enter | Exit hysteresis | Persistence window |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MTR-001 | Power and EPS | reserve < 25% for 30s | reserve < 15% for 15s | reserve < 8% for 10s | islanding active | yes | tuned by class |

## Resource profile template

| Profile ID | Scope (`system`/`device`) | Resource dimension | Min | Nominal | Max | Priority class | Shed allowed |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RES-001 | system | power | TBD | TBD | TBD | A/B/C/D | yes/no |

## Configuration profile template

| Config ID | Layer (`default`/`override`/`runtime`) | Target scope | Source | Signature state | Reset behavior |
| --- | --- | --- | --- | --- | --- |
| CFG-001 | default | system profile | factory baseline | signed | restore on factory reset |
