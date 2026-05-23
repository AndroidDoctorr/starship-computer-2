# Ship-to-ship and fleet communications (v0)

## Purpose

Define how the ship **talks outward** to other vessels and fleet nets in a way that is **simulation-friendly**, **policy-aware**, and aligned with **degraded modes**—without inventing a full subspace-Einstein mess. Focus on **channels, routing, QoS, crypto posture, and logging** the computer can implement.

Internal ship networking stays in `../../../computer/network-topology.md`. This page is the **external-facing** companion.

## Design stance

- The **transport** is abstracted: “subspace RF” is modeled as **latency, jitter, drop, and capacity** parameters on logical links. Episode canon can stay vague; **our** job is **deterministic behavior under stress**.
- The **computer** owns **prioritization, encryption, recordkeeping, and coupling** to alert posture—all comms paths are **commands and data** subject to authorization classes.

## Layered model (implementation-agnostic)

| Layer | Responsibility |
| --- | --- |
| **Bearer** | Physical or exotic channel (subspace, tight-beam, relay hop count); exposes bitrate, error, delay |
| **Link** | Session establishment, heartbeat, re-key, point-to-point integrity |
| **Network** | Ship identity, addressing, fleet net membership, routing via relays or bouy |
| **Transport** | Reliable delivery option, congestion reaction, prioritization hooks |
| **Application** | Voice, structured messages, bulk log sync, sensor share packages |

Simulators can collapse layers; the important part is **which failures map to which user-visible symptoms**.

## Addressing and identity

- Each ship exposes a **fleet address** and **cryptographic ship identity** (key rotation policy is fleet-defined).
- **Friendly association** (IFF, squadron membership) is a **policy table** the computer consults before auto-routing sensitive traffic.
- **Unknown contact** traffic gets **quarantine handling**: scrubbed storage, human ack for previews, no auto-exec attachments.

## Channel families

| Family | Typical use | Default priority vs internal Command traffic |
| --- | --- | --- |
| **Command / control** | orders, acknowledgments, coordinated fire datalinks (when modeled) | high—may preempt logistics bulk |
| **Tactical voice** | bridge-to-bridge urgency | high latency sensitivity |
| **Operations data** | telemetry swap, formation nav | medium |
| **Logistics / bulk** | mail, replimat manifests, holonovel catalogs | low—first shed in `M3` per mission matrix guidance |
| **Distress / guard** | automated SOS, beacon, mandatory guard listen | policy: may open **protected carve-out** that survives partial shedding |

## QoS and fleet nets

- **Fleet broadcast** nets (squadron) share one **logical RF domain** with configurable **join rules**.
- **Directed** messages use **explicit route policy** (shortest path vs stealthy low-probability path—modeled as latency/visibility trade, not magic).
- **Relay nodes** (ships, stations, satellites) decrement **TTL** and add **verifiable hop metadata** for audit.

## Encryption and authenticity (v0 posture)

- Default: **authenticate everything fleet-internal**; encrypt **at least** command, custody, medical, and classified streams.
- **Keys** come from fleet PKI or shipboard hardware trust module; detailed PKI is out of scope—expose **key epoch** and **attestation health** to the computer.
- **Downgrade events** (rotor failure, battle damage) may force **plaintext guard channels only**—must be **explicit** in audit with cause.

## Recordkeeping and evidence

- **Message-of-record** types (orders, surrender terms, treaty pings) append to **tamper-evident logs** suitable for later legal or fleet replay.
- **Retention** tiers: operational (days–months), legal (years), intelligence (compartmented). The computer enforces **who can retrieve** via authorization scopes.
- Coupling to **verification evidence** for commands: external orders may need **signature validation** before they become internal `C2+` actions.

## Degraded and hostile operation

- **M2/M3**: follow `../../../computer/operations/m3-survival-matrix.md`—distress and minimum reporting may remain; bulk and recreation drop.
- **Comms partition** interacts with **lockout policy** (`../../../computer/authority/overrides-and-lockouts.md`): do not auto-trust cached “fleet orders” without freshness guarantees.
- **EW / jamming** modeled as **elevated error**, **cap reduction**, or **flapping links**—computer surfaces **confidence**, not binary silence.

## Computer integration (contracts)

**Publish**

- per-link health, queue depths, key epoch, distress carve-out status, fleet net membership

**Accept**

- route policy updates within authority class, priority overrides for watch officers, guarded manual send for first-contact templates (see `first-contact-and-translation.md`)

**Audit**

- security-relevant sends and receives (metadata at minimum; payload hashes for classified)

## Related docs

- `README.md` (comms-data group)
- `first-contact-and-translation.md` — unknown species, ULN-style negotiation, decode vs semantics, translation confidence
- `../../../computer/network-topology.md`
- `../../../computer/operations/alert-posture.md`
