# Guest access, quarters, and residential LCARS (v0)

## Purpose

Define what **non-crew guests** (diplomats, civilians, family, exchange students, short-term specialists) can **reach physically**, **authenticate as**, and **see on LCARS** in quarters—without a second security stack. Policy objects here feed the same verifier described in `../../../computer/authority/authorization.md` and zone model in `command-security-architecture.md`.

## Guest identity bundles (policy roles)

Guests are not “anonymous users.” Each embarkation receives a **guest bundle** provisioned at boarding (starbase manifest, shipboard admin, or CO order). Bundles are **time-bounded**, **revocable**, and **audited**.

| Bundle class | Typical embark reason | Baseline assurance for routine use | Notes |
| --- | --- | --- | --- |
| **G0 — courtesy** | Family, morale visitors, short shore leave | **A0** presence + guest token | Narrowest physical and LCARS scope |
| **G1 — mission guest** | Diplomat, scientist, contractor, conference attendee | **A0–A1** | Standard VIP/civilian package; escort rules optional per manifest |
| **G2 — exchange / training** | Cadet exchange, observer, embedded specialist | **A1** for scheduled activities | Adds **calendar-bound zone grants** and richer residential LCARS |
| **G3 — flagged VIP** | Head of state, fleet liaison, protected witness | **A1–A2** on approved surfaces only | Pre-approved corridor graph; security escort often mandatory |

**Rule:** bundle class sets **defaults**; the **embarkation manifest** (CO or delegated authority) can **widen or narrow** scopes explicitly. Widening always logs **declaring authority** and **expiry**.

## Physical access (what guests can typically reach)

Zone labels from `command-security-architecture.md` still apply. Guests interact mostly with **Public / routine** volumes; everything else is **deny unless granted**.

### Default reach (G0 / G1 — “typical guest”)

| Reach | Default | Mechanism |
| --- | --- | --- |
| Assigned **guest suite** and adjoining head | allow | suite door bound to guest identity + token |
| **Guest corridor** and turbolift stops on guest deck | allow | corridor graph in manifest; see `turbolifts-and-corridor-routing.md` |
| **Mess / lounge** (e.g. Ten Forward class space) | allow | public-routine zone |
| **Holodeck** (reserved slot) | allow with reservation | program class capped at **S1** unless elevated |
| **Sickbay** (walk-in or appointment) | allow | medical intake overrides narrow custody rules |
| **Public recreation** (gym, arboretum, selected labs on tour) | conditional | tour schedule or escort flag in manifest |
| **Crew quarters** (other people’s rooms) | deny | unless explicit escort + host invite event |
| **Bridge, main engineering, tactical, armory, secure vault** | deny | escorted observation only if manifest adds **time-boxed zone grant** |
| **Restricted labs, shuttlebay, transporter pads** (operational) | deny | same as above |

### Exchange / observer additions (G2)

Typical **G2** manifest adds **scheduled** access, not free roaming:

- escorted or badge-granted blocks on **operational** zones (e.g. main engineering observation gallery, astrometrics, selected lab) during posted windows
- **read-only** LCARS on approved surfaces during those windows (see below)—never weaponization or propulsion command paths

### Alert posture interaction

- **Yellow alert:** guest corridor graph may **shrink** (mess/holodeck may close); residential LCARS shows **posture banner** and muster guidance; new zone grants suspended unless security approves
- **Red alert:** guests **confined to suite + designated shelter route** unless crew escort or medical evacuation; holodeck and recreation **denied**; replicator limited to **survival catalog** per `../../../computer/operations/m3-survival-matrix.md` when mode pairs demand it
- Guests **never** receive tactical fire-control or lockdown declaration rights at default bundles

## Residential LCARS — station profile `quarters:residential`

Guest suites mount **wall and desk LCARS** using the **residential** station profile (Phase 2 template set in `../../../computer/interfaces/lcars.md`). It is deliberately **not** a stripped bridge panel—it is a **bounded lifestyle + safety** surface.

### Typical guest suite LCARS (G0 / G1)

**Always visible (C0 read, no step-up):**

| Pane / workflow | Content | Command class |
| --- | --- | --- |
| **Suite environment** | Temperature, lighting scenes, ambient sound, window opacity (if applicable) | **C1** bounded local actuation only |
| **Ship status (public tier)** | Alert posture color, “all hands” summary, ETA/next stop, shuttle/traffic advisories | **C0** |
| **Schedule & notices** | Mess hours, holodeck reservation, tours, department open houses | **C0** |
| **Communications** | Ship directory (public entries), shipboard messages to self, guest services queue | **C1** non-operational |
| **Replicator / food** | Morale catalog (beverages, meals); personal meal profiles (`../mission-payload/replicators/personal-recipes-and-meal-profiles.md`); follows `tea-order-lifecycle.md` assurance (**A1** voice/touch) | **C1** |
| **Entertainment** | Ship shared holodeck catalog browse, in-suite media, game launchers (holodeck books session) | **C1**; holodeck obeys program safety class |
| **Medical & emergency** | Sickbay call, allergy profile (if provided), shelter-in-place card, emergency stop | **C1** medical triage paths; emergency always routed |

**Hidden or hard-blocked at UI layer (verifier would deny anyway):**

- propulsion, weapons, reactor, internal security lockdown, compartment force-field control
- crew rosters with sensitive billets, internal security incidents, classified science products
- transporter **destination programming** beyond guest-approved pads (usually **deny**)
- engineering diagnostics above **public summary** tier

**Voice:** “Computer, …” works for residential intents (environment, replicator, comms, holodeck booking) with **guest bundle** scope; critical ship commands are not in guest vocabulary.

### G2 exchange suite deltas

When manifest class is **G2**, residential LCARS may also include:

- **Training calendar** with linked **observation session** workflows (read-only telemetry panes unlocked only during booked windows)
- **Course materials** and department library slices (entitlement `dept:*` read scopes)
- **Limited engineering literacy** panes: EPS **summary** graph, “how to read” reactor margin glyphs—not setpoint control
- Optional **personalization** (layout presets) within policy—see LCARS customization boundaries

### G3 VIP deltas

- concierge queue, priority holodeck slots, expanded comms (encrypted diplomatic channels when provisioned)
- still **no** silent widening into tactical or engineering command without explicit **control-transfer** or escorted console session

## Non-typical quarters (why yours may differ)

Standard guests are billeted in the **guest deck wing**: smaller suites, **G0/G1** bundles, residential LCARS only.

Quarters are **non-typical** when any of the following appear on the embarkation manifest (common for **temporal exchange**, **flagged observer**, or **senior diplomatic**):

| Signal | Typical effect |
| --- | --- |
| **Billet override** | Larger multi-room suite, officer-adjacent deck, or protected corridor isolation |
| **Bundle G2+** | Residential LCARS includes training/observation modules even when you are “off watch” |
| **Time-boxed zone grants** | Turbolift may list engineering or science stops you alone can request during windows |
| **Escort mode vs solo grant** | Solo grant is rarer; escort logs chaperone identity on every restricted entry |
| **Device trust tier** | Desk console may be **elevated-trust residential+** (still not bridge tactical class) for richer read-only feeds |
| **Extended comms** | Subspace or fleet-facing channels—not given to G0 family visitors |

**Temporal exchange** (per ship practice): treated as **G2** minimum with **manifest wideners** for engineering observation. You may be in a **near-engineering guest suite** or **officer-corridor billet** so you can reach observation galleries on schedule without crossing the entire ship. Your LCARS still **looks** like residential LCARS—it gains **extra panes**, not bridge authority.

## Computer integration (contracts)

**Publish**

- `guest.posture` — effective bundle class, manifest expiry, active zone graph, alert-specific confinement flag
- `quarters.lcars.profile` — active template id (`quarters:residential` + optional suffix)

**Accept**

- environment and morale commands within suite scope
- holodeck reservation requests within safety class and posture
- medical and emergency intents (always routed, never queued behind recreation)

**Verifier**

- evaluate **guest bundle** + **zone grant** + **alert posture** + **interface trust** before any command binding from residential LCARS

## Related docs

- `command-security-architecture.md` — zone labels and lockdown
- `../../../computer/authority/authorization.md` — assurance tiers and criticality
- `../../../computer/interfaces/lcars.md` — station profiles and capability gating
- `../../../devices/consoles-and-io.md` — console trust tiers
- `../mission-payload/holodeck/simulation-library-and-resource-model.md` — program classes and reservations
- `../mission-payload/replicators/tea-order-lifecycle.md` — routine replicator command path
