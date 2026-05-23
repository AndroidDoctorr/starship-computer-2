# Transport safety, reliability, and system interlocks (v0)

## Purpose

Quantify **how good** transport must be under nominal conditions, how it **fails safely** when stressed, and how **shields, weapons, deflector demand, and posture** interact so the computer **never** “accidentally” beams through an unsafe condition without an explicit, auditable path.

Tactical detail: `../tactical-weapons/shields-and-defensive-fields.md`, `../tactical-weapons/offensive-weapons-and-fire-control.md`.

## Reliability target (v0 nominal)

Use an **explicit fault budget** so games and simulations can tune drama without lying:

- **Nominal success rate**: **≥ 99.97%** per completed `COMPLETE` session under `M0/M1`, healthy EPS tap, green interlocks, trained operator profile (`≤ 30` failed completions per **100,000** attempts—adjust constants per ship class in data files).
- **Degraded (`M2`)**: target **≥ 99.9%** with **reduced parallelism** (single active site-to-site, no concurrent off-ship).
- **`M3`**: transport is **denied by default** except **life-critical medical evac** when matrix allows (`../../../../computer/operations/m3-survival-matrix.md`).

**Reporting**: every `FAULT` or `ABORT` emits **cause class** (`INTERLOCK`, `BUFFER`, `EPS`, `COORD`, `REMOTE_DENY`, …) for trending.

## Contingency hold and purge

- **Hold**: pattern retained with **countdown**; medical or engineering may **resume** to safe emit or **redirect** to sickbay pattern.
- **Purge**: irreversible discard with **radiation-safe routing** to reclaim buffer (implementation-specific dumping path); must be **dual-confirmed** for personnel-class unless automatic life-safety rule fires.

## Shield and transport interlock (default policy)

The show wobbles on “beaming with shields up.” For **one coherent model**:

### Local combat shields

When **ship combat shield** emitters on the **affected arc** are at **combat-rated power** (policy threshold, not a viewer shimmer):

- **Outbound** transport **through** that arc: **withheld** by default (`TRANSPORT_SHIELD_BLOCK`).
- **Inbound** from exterior to interior through blocked arc: **withheld** by default.
- **Internal** transport **within** the same shield volume (pad to pad, both inside envelope): **may remain allowed** if policy class permits—useful for battle bridge evacuations.

### Synchronized transport window (dramatic exception path)

Two cooperating vessels may declare a **time-bounded window** where:

- matched **modulation / harmonic exchange** occurs over **authenticated comms** (never silent magic),
- both sides publish **`window_id`**, expiry, and **clearance tokens**.

The computer treats this as **`INTERLOCK_EXTERN_COORDINATED`**. Windows are **narrow**, **logged**, and **rate-limited** to prevent “always on loopholes.”

### Navigational deflector vs combat shields

- **Navigational deflector** (forward field management for impulse/warp hazards) is **not** the same subsystem as **combat shields** in this model. It **does** compete for **direct-plasma trunk** budget with transporters (`../../power-and-propulsion-basics.md`).
- High **deflector** draw can cause **EPS soft withhold** on transport (thermal or allocator), even when shields do not block.

## Weapons and transport

These defaults align with **`weapons_emc_regime`** in `../tactical-weapons/offensive-weapons-and-fire-control.md`:

| Weapon / tactical state | Default transport effect |
| --- | --- |
| **Heavy energy weapons** charging or firing (`CHARGE` / `DISCHARGE` on shared high-power bus) | **Inhibit initiate** for new off-ship transports; **abort** sensitive phases (`SCAN`/`EMIT`) if discharge begins mid-cycle unless battle override policy |
| **Torpedo** launch sequencing (`LAUNCH`) | Same as above—**EMC trip** |
| **Point-defense only** (`QUIET` or low coupling mode) | may allow transport under **reduced confidence**—ship class constant |

These are **safety policies**, not Starfleet ethics—the computer still logs **who** disabled inhibition.

## Alert posture

- **Red alert**: transport defaults **stricter** confirmation; off-ship may require **tactical + command** acknowledgment.
- **Lockout scopes** (`../../../../computer/authority/overrides-and-lockouts.md`) may **area-lock** pads during intruder containment.

## Computer integration

**Verifier** must evaluate **interlock vector** atomically before `LOCK` → `SCAN`:

```text
interlocks := f(shield_arc[], weapons_bus, deflector_margin, posture, mode, remote_clearance, eps_transport_headroom)
```

**Publish** `interlocks` snapshot hash on each state transition for forensic replay.

## Related docs

- `transport-cycle-and-pattern-buffers.md`
- `../tactical-weapons/shields-and-defensive-fields.md`
- `../tactical-weapons/offensive-weapons-and-fire-control.md`
- `../../command-security/command-security-architecture.md`
- `../../../comms-data/ship-to-ship-and-fleet-comms.md`
- `../../../comms-data/first-contact-and-translation.md` (coordination with unknown contacts)
