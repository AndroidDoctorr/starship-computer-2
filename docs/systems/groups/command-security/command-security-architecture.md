# Command and security architecture (v0)

## Purpose

Describe **end-to-end command security** as the ship practices it: **physical zones**, **credentials and sessions**, **tactical consoles**, **brig and lockdown**, and how all of that feeds the **computer’s** authorization, lockouts, and audit—not a separate “movie security” silo.

Canonical computer references:

- `../../../computer/authority/authorization.md`
- `../../../computer/authority/overrides-and-lockouts.md`
- `../../../computer/authority/control-transfer.md`
- `../../../computer/operations/alert-posture.md`

## Design stance

- **Physical security** is enforced by **doors, corridors, secured spaces, custody, and watch practices**, but the **computer is the single policy arbiter** for who may issue which commands from which interface when a zone is in a given posture.
- Everything a security officer touches should **resolve to policy objects** the verifier already understands: scopes, criticality, lockouts, identity assurance, and audit events.

## Security zones (physical → policy)

Zones are **named volumes** of the ship (compartment, deck section, corridor span) with a **default security label**. Labels drive **baseline** access and command posture; alerts and lockouts **narrow** them further.

| Label | Typical spaces | Baseline intent |
| --- | --- | --- |
| **Public / routine** | crew quarters corridors, mess, lower-traffic labs | normal identity assurance for operational commands from general consoles |
| **Operational** | bridge, main engineering, sickbay treatment | stronger console trust tiers; some functions require watch role |
| **Restricted** | armories, sensitive labs, auxiliary craft prep | area-scoped permissions; entry and command both gated |
| **Secure / vault** | computer cores (physical), crypto material handling, classified storage | strongest factors; dual auth for high blast radius |
| **Custody / brig** | detention | identity lockout patterns for detainees; egress interlocks |

**Rule:** zone label sets the **default**; **active lockouts** and **alert posture** override defaults without duplicating a second security stack.

## Devices and sensors (what the computer sees)

Security-relevant **devices** publish state and accept constrained commands:

- **door and hatch controllers** (locked, forced, maintenance dogged, breach alarm)
- **internal force-field emitters** (armed, collapsed, faulted)
- **secure storage** (weapons lockers, sensitive material bays)
- **surveillance adjuncts** (corridor presence-class sensors—not raw voyeur footage in policy by default, but **presence/abnormal-motion** events for identity assurance; see `../sensors/personnel-locating-and-privacy.md`)

Each device has a **zone binding** and **trust tier**. The computer uses their telemetry in **authorization** (for example “must be present in zone Z to arm force field F”) and **incident logging**.

## Credential lifecycle (ties to identity assurance)

- **Issuance**: role bundles and delegation chains are provisioned per person (starbase, shipboard admin).
- **Binding**: ongoing assurance uses the multi-factor model in `authorization.md` (biometrics, communicator, location plausibility).
- **Revocation**: lost communicator, compromise suspicion, brig intake → **identity lockout** or **session down-scope** per `overrides-and-lockouts.md`.
- **Temporary elevation**: watch transfer, battle bridges, and **control transfer** must leave a **straight audit trail**—no anonymous tactical mode.

## Tactical and command consoles

- **Tactical / security consoles** are **high-trust device classes** with faster paths to **C2/C3** *when* identity assurance and zone checks pass.
- **Weaponization commands** (arming, targeting, firing chains—when modeled) remain subject to **criticality**, **alert posture overlays**, and **dual auth** rules already defined for catastrophic classes.
- ** Supervisor-forced transfer** can re-seat fire-control authority without bypassing logging.

## Brig, custody, and personnel restrictions

- **Detainee identities** carry **command denial profiles**: cannot authenticate to operational consoles except explicit **legal/medical** breakouts defined in policy.
- **Companion escort mode** (optional): escorting officer’s assurance can unlock **narrow** medical or movement-related commands without restoring full operational rights to the detainee.
- **Physical interlocks**: brig doors default **fail-secure** on power loss to custody-safe state (policy constant per class).

## Ship-wide lockdown linkage

Security declares **posture intents** (“intruder containment”, “mutiny response”, “cyber compromise”) that the computer maps to:

- **area and function lockouts** (see lockout scopes in `overrides-and-lockouts.md`)
- **interface lockouts** for untrusted or foreign devices
- **optional** fleet notification via comms (see `../comms-data/ship-to-ship-and-fleet-comms.md`)

Lockdown **never** silently disables **life-support floors**, **containment hard-limits**, or **audit integrity**—those categories stay in the non-overridable set unless a higher fleet policy explicitly replaces defaults (rare, always logged).

## Incident and audit minimums

Security events worth **immutable or WORM-biased** retention:

- lockdown start/end, cause, declaring authority
- override and co-approval packages tied to security classes
- failed auth spikes, impossible movement patterns, compartment breach alarms
- weapons arming state changes (when subsystem exists)

## Computer integration (contracts)

**Publish (examples)**

- zone labels, active lockout bitmap per zone, door/field device health, custody flags per identity (privacy-minimal)

**Accept**

- lockdown requests within policy class, device commands (door cycle, field arm) as **C2+** with zone checks

**Verifier**

- every command evaluates **effective zone** of actor, **device trust**, and **subsystem lockout** before execution

## Related docs

- `guest-access-and-quarters.md` — guest bundles, quarters LCARS, embarkation manifests
- `../../../devices/consoles-and-io.md`
- `../../../devices/device-model.md`
- `../mission-payload/holodeck/simulation-library-and-resource-model.md` (content safety class vs physical security)
- `../../../computer/network-topology.md` (security-relevant when intruder model includes network isolation)
