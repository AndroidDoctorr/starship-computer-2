# Offline and black-start configuration trust (v0)

## Purpose

Describe how much trust the computer grants **local, pre-network** configuration before fleet link and central policy sync return. The goal is recoverability after battle damage or cold dock work **without** turning a maintenance jack into a silent takeover path.

## Scope

Applies to manual setup paths described in `../resources/allocation-and-config.md` (maintenance interfaces, offline-safe parameters, signed packages).

## Trust ladder

Higher rungs are strictly supersets of lower ones for what may be written to durable config.

| Rung | Physical evidence | What may be changed | Operational command impact |
| --- | --- | --- | --- |
| **R0 — observability** | maintenance port detected | read diagnostics, export logs | none; no command enablement |
| **R1 — sealed token** | port access + **tamper-evident hardware seal** intact + short-lived bootstrap token | station identity, addressing, safe-mode network join parameters | none beyond joining a degraded command fabric |
| **R2 — signed package** | R1 + **signed** maintenance image (shipyard chain or CO-issued emergency kit) matching ship class | restore platform defaults, resource profiles, non-security LCARS templates | **still** no C2/C3; allocator may apply **min** grants only until online attestation |
| **R3 — dual maintainer** | two **independent** approved parties (two distinct tokens with separation-of-duty **or** token + biometric maintainer at second physical station per written procedure) | apply R2 plus security **template** imports that are not yet live until online validation | security posture **staging only** until reconnect |
| **R4 — online reconciliation** | restored Tier 0/1 command path + policy server or redundant primaries | full policy, credentials, lockouts, overrides | normal enforcement resumes; offline staging commits or rolls back |

## Token-only policy

**Token-only** (no seal, no dual maintainer) may reach **R1** at most, and only for:

- address and section binding
- “join when safe” mesh parameters
- explicit **black-start** flags that keep high-energy domains in **hardware interlock** until chief engineer release

Token-only must **not** import security roots, audit verifier keys, or override classes.

## Partition and stale config

When reconnect happens after offline edits:

- replay **anti-tamper log** entries created during offline windows
- prefer **newer signed policy revision** from online source; if conflict, **hold staged security changes** and alert command
- never silently drop conflicting lockouts

## Simulation hooks

Record `bootstrap_trust_rung`, `evidence_ids`, and `policy_revision_staged` on every offline write so tests can prove a jack cannot climb from R0 to R4 without the ladder.

## Related systems doc

Hardware sequencing after trust is established (cryo, magnets, fusion before core): `../../systems/groups/power-generation/cryo-and-magnetic-plant-bus.md`.
