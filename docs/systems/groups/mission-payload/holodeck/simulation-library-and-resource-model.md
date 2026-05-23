# Holodeck: simulation runtime, content libraries, and resource model (v0)

## Purpose

Define how **holodeck-class spaces** behave for **simulation, games, and VR-style experiences** in this repo—not a canonical theory of holographic matter. Show mechanics are **inconsistent** on purpose in-universe; here we only need **rules the ship computer can allocate against**, **audit**, and **simulate deterministically**.

**Design stance**

- The holodeck subsystem is a **managed workload** like any other mission payload: it consumes **power, cooling, processing, memory, storage, and internal bandwidth**, publishes health, and respects **mode and posture** policy.
- **Internal physics** of visuals, haptics, and “solidity” are intentionally **abstracted** behind a **program contract** and **safety envelope**. Engines may swap implementations (raymarch, meshes, procedural) without changing the computer-facing contract.

For minimal background “physics” shared with replicators and other speculative payload, see `../../../reference/physics-assumptions.md` item **12**.

## Computer-facing resource facets

Holodeck workloads declare a **resource profile** compatible with `../../../computer/resources/allocation-and-config.md`. To keep LCARS and logs readable, expose **named facets** that map onto the generic dimensions:

| Facet (telemetry key) | Maps to allocator dimension | Notes |
| --- | --- | --- |
| `holodeck.compute` | processing capacity | Interactive frame/sim timestep budget; may be GPU-weighted in implementation |
| `holodeck.memory` | memory capacity | Working set for active scene, participants, and physics proxy state |
| `holodeck.storage` | memory capacity and/or network-backed store | Program assets, user saves, shared libraries—policy defines what counts as “local” |
| `holodeck.io` | network/control bandwidth | Loading/unload bursts, sync for multi-participant state |
| `holodeck.power` | power | Volume drivers, cooling pumps, field actuator plant—abstract total draw |
| `holodeck.coolant` | coolant / heat-rejection | Coupled to power and compute; thermal trips shed facet first |

**Rule:** facets are **not a parallel economy**—they must reconcile to ship-wide allocator math each cycle so M2/M3 shedding stays honest.

## Program and library model (“OneDrive-ish,” but ship-shaped)

Think in **four storage scopes**; each is a **catalog** the computer indexes and **entitlements** protect.

| Scope | Typical use | Entitlement |
| --- | --- | --- |
| **Personal** (`crew:<id>`) | Private holonovels, saves, workouts | Owner + medical/legal overrides |
| **Department** (`dept:<name>`) | Training sims, certification packs | Role + department membership |
| **Ship** (`ship:shared`) | Shipboard entertainment, morale sim | Publish workflow + security review flag |
| **External** (`fleet:*`, `dock:*`) | Delivered updates, leased titles | Cryptographic package trust + policy |

### Program package (content unit)

A **program** is a **versioned package** with:

- manifest id, semver, author, declared **safety class** (`S0` calm … `S3` restricted/combat training)
- declared **resource profile** (`min` / `nominal` / `max` per facet)
- **capability requests** (replicated matter touches, participant cap, off-ship network—each policy-gated)
- optional **dependency graph** (textures, AI modules, plug-in runtimes)

Packages are **installed** to scopes by **entitled actors**; execution always binds a **lease** against declared `nominal`.

### Sharing semantics

- **Share link**: grant read/run on a personal item to another identity or group (time-bounded, revocable).
- **Fork**: copy-on-write derivative in personal space (audit trail points to parent id).
- **Collaborative run** (“shared world”): multiple participants bind to one **session** with a single **state authority** (host console or redundant service) and conflict rules (lock-step or soft-merge by policy).

This gives “private vs shared” without requiring a specific cloud metaphor—**catalog + ACL + session** is enough for games and simulations.

## Session state machine (computer-centered)

Minimal states for deterministic simulation glue:

1. **Idle** — no lease; facets near zero except standby
2. **Load** — assets pulled, memory reserved, safety checks pass
3. **Run** — compute lease active, participants bound
4. **Pause** — lease retained, IO reduced, emergency path still open
5. **Teardown** — flush working set, release facets, persist saves if policy allows
6. **Fault** — supervisor-driven wind-down; may jump to **Teardown** or **Pause**

Transitions emit **audit events** suitable for replication to forensic stores.

## Safety and policy (operational, not metaphysical)

**Hard guarantees the runtime must enforce (simulation contract):**

- **Emergency stop**: unconditional path to safe lighting, unlocked egress, and compute shed—usable from inside space and from engineering override.
- **Safety class ceiling**: program cannot request capabilities above its class without **re-signing** and **elevated approval**.
- **Force and motion bounds**: manifest declares max kinetic hazard proxy; computer rejects or throttles runs that exceed **thermal**, **power**, or **injury-risk** budget (implementation maps “force” to measurable actuator drive limits).
- **Posture/mode**: under **red alert** or **M3**, holodeck is **denied by default** per `../../../computer/operations/m3-survival-matrix.md`; only explicit life-critical medical sims may be **conditionally** allowed.

**Deliberately unspecified**

- How photons become “solid” in lore. Replace with: **bounded actuator and field plant output** + **injury sensor fusion** if medical flags demand stop.

## Integration with authority and commands

- **Holodeck start / load / invite** are **catalog operations**: C1–C2 typical; **S3** content may require stronger assurance.
- **Publish to ship shared** may require **dual auth** or security review bit per `../../../computer/authority/authorization.md` posture overlays.
- **Voice and consoles** ground to the same **action catalog** as other systems—no magic execution channel.

## Telemetry the computer expects (minimum)

- per-session lease ids, participant ids, safety class, facet utilization, thermal coupling
- catalog inventory checksums, pending installs, failed integrity checks
- emergency stop latch state, door interlock state, last supervisor trip cause

## What this enables for an engine / simulator

- Swap **rendering backend** (VR/desktop/Unity/Unreal) while keeping **leases, ACLs, and allocator** stable.
- Treat holodeck as a **plug-in domain** with declared profiles—same pattern as other mission payload.
- Scale ambition toward “data-center grade” control software: **quotas, audit, deterministic shedding** are already the right shape.

## Related docs

- `../../../computer/resources/allocation-and-config.md`
- `../../../computer/operations/m3-survival-matrix.md`
- `../../../computer/interfaces/capability-grounding.md`
- `../../devices/device-model.md`
- `../../../reference/physics-assumptions.md`
- `../README.md` (mission payload group)
