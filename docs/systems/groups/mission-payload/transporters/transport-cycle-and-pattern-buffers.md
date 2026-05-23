# Transport cycle and pattern buffers (v0)

## Purpose

Define the **transporter operating model** the flight computer, chief engineer, and security can reason about: **where matter-energy is**, who authorized it, and which **state** the cycle is in.

## What a pattern buffer is (simulation contract)

A **pattern buffer** is a **finite set** of **high-assurance storage slots** for **matter-stream / pattern data** between acquisition and rematerialization. Each slot has:

- **buffer id**
- **capacity class** (personnel, cargo mass band, hazardous material flag)
- **lease owner** (transport session id)
- **source signature** (origin pad, coordinates, sensor correlation id)
- **destination signature** (pad or external lock)
- **timestamps** and **time-to-live** (TTL)—stale patterns trigger automatic safe dump or hold per policy
- **chain-of-custody refs** (who requested, who confirmed, medical override flags)

Buffers are **not** infinite “save games”: overrun, timeout, and policy **shed** release or escalate to medical/legal workflows.

## Transport session

Every attempt creates a **session** with:

- requesting **identity** and **console trust**
- **targets** (subject ids or cargo manifest ids)
- **route** (site-to-site, ship-to-ship, emergency evac)
- **computed interlock vector** (shields, weapons, posture, EPS headroom—see `safety-reliability-and-interlocks.md`)

No phase advances without session passing **verification** (`../../../../computer/commands/verification-evidence.md` for `C2+` paths).

## Canonical state machine (v0)

States are observable on LCARS and in audit logs:

| State | Meaning |
| --- | --- |
| `INTENT` | Operator selected targets; computer gathering clearances |
| `LOCK` | Target valid, interlocks green or explicitly overridden |
| `SCAN` | Acquisition beams / confinement active; pattern capture in progress |
| `HOLD` | Full or partial pattern in buffer; **no emit** yet (wait, quarantine, dual confirm) |
| `ROUTING` | Validating destination confinement and site readiness |
| `EMIT` | Energy/materialization sequence active |
| `COMPLETE` | Verification passed; session closing |
| `ABORT` | Controlled wind-down; residual pattern disposition per policy |
| `FAULT` | Hardware or safety fault; **contingency hold** or emergency purge |

**Allowed transitions** are policy-defined; jumping `SCAN` → `EMIT` without `HOLD` where `HOLD` is mandatory is a **hard deny**.

## Site-to-site vs ship-to-ship

- **Internal** transport: both ends under **single ship computer** authority—simpler interlock graph.
- **Ship-to-ship** (or base): requires **dual-end agreement** over **authenticated comms** (`../../comms-data/ship-to-ship-and-fleet-comms.md`): remote pad readiness, **shield window** negotiation if applicable, and **identity** cross-check.

## Cargo vs personnel

- **Personnel**: higher assurance; medical flags (pregnancy, implants) may require **extra confirmation** or routing constraints.
- **Cargo**: manifest-driven; hazardous cargo may require **security** and **environmental** class and **single-buffer** exclusivity rules.
- **Prohibited**: covert **split** of contraband across buffers without audit—policy should block “merge from two shadows” patterns.

## Telemetry the computer publishes (minimum)

- per-buffer occupancy, mass proxy, TTL countdown, state, linked session id
- acquisition and emit **power** draw on transport EPS tap
- cross-link health to active **shield arc** and **weapon bus** inhibit flags

## Related docs

- `safety-reliability-and-interlocks.md`
- `../../../../devices/device-model.md`
