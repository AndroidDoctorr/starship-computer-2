# Offensive weapons and fire control (v0)

## Purpose

Describe **tactical offensive systems**—directed energy, torpedoes, magazines, and **fire control**—as **computer-mediated** subsystems with explicit **power, thermal, EMC, and authorization** behavior. Defensive shields sit in `shields-and-defensive-fields.md`.

## Weapon families (class-tunable)

| Family | Role | Simulation knobs |
| --- | --- | --- |
| **Phaser / beam** | precision engagement, shuttle disable, surgical strikes | charge time, sustained vs burst, thermal recovery, `FIRE_SYNC` with own shields |
| **Torpedo / missile** | heavy impulse, area denial, hardened targets | magazine count, load-sequence latency, **`LAUNCH_GAP`** EMC, guidance bus |
| **Point defense** (optional) | intercept incoming small craft / warheads | high duty cycle, lower transport EMC coupling |

Exact counts and mount layouts are **ship-class data**; this doc defines the **control pattern**.

## Power and plasma

- **Heavy beams** may tap **dedicated direct-plasma branches** or high-current EPS arms (same family as transport/tactical trunks in `../../../power-and-propulsion-basics.md`).
- Each bank publishes **`P_charge`**, **`P_fire` peak**, **coolant demand**; allocator can **throttle** charge rate before fire authorization fails softly.

## Fire control loop (closed loop)

Minimal **deterministic** pipeline the main computer supervises:

1. **Cue** — sensor/track inputs (interface contract; modality catalog **Q-043**, baseline data plane `../../sensors/sensor-data-architecture-pipeline-and-truth-layers.md`).
2. **Solution** — ballistic / beam laying solution with **confidence** and **rule-of-engagement** gate (ROE from posture + mission packet).
3. **Enable** — weapons **safe-to-arm** interlocks: doors, containment, **shield `FIRE_SYNC`** where required, transport **EMC** state.
4. **Discharge** — timed energy or **torpedo `LAUNCH_GAP`** request to shield grid.
5. **Aftermath** — thermal recovery, magazine decrement, audit block.

States must be **observable** and **logged** as discrete transitions for sim replay.

## Torpedo magazine and launch

- Magazine objects are **inventory + environmental** (cryo, containment class).
- **Load train** moves ordnance to tube; **misload** faults stall enable path.
- **Launch** asserts **high EMC** class: ties to **transporter inhibit** in `../transporters/safety-reliability-and-interlocks.md` (abort sensitive transport phases unless battle override).

## Authorization and criticality

- Routine targeting and **low-yield** demonstration discharges: **`C2`** with strong identity assurance under yellow/red.
- **Mass-impact** actions (planetary bombardment class, scuttling pulses, wide-area overload): **`C3`** + **dual authorization** per `../../../../computer/authority/authorization.md`.
- **Override** paths use existing override classes with **stricter** audit for weapons than most subsystems.

## Alert posture interaction

- **Red alert**: faster enable paths **may** be permitted **only** where ROE and training profiles say so—increase **accidental fire** scrutiny flags in sims if desired.
- **M3 survival**: weapons matrix remains **tight** per `../../../../computer/operations/m3-survival-matrix.md` (survival ≠ unrestricted offense).

## EMC and transport / sensors

Publish **`weapons_emc_regime`**: `QUIET`, `CHARGE`, `DISCHARGE`, `LAUNCH`, `BATTLE_NOISE`.

Transporter and **sensitive science** subsystems subscribe—default policy already blocks fragile ops during `LAUNCH` and heavy `DISCHARGE`.

## Computer integration (contracts)

**Publish**

- bank/tube state, charge %, time-to-ready, magazine ordnance tallies (class-dependent detail), EMC regime, last fire cause code

**Accept**

- target designations (schema-bound), arm/disarm, fire commands with **ROE token**, `LAUNCH_GAP` requests coordinated with shields

**Audit**

- every **enable** and **discharge** records actor, rule id, track id hash, and interlock snapshot id (matches shield/transport snapshots)

## Related docs

- `shields-and-defensive-fields.md`
- `../transporters/safety-reliability-and-interlocks.md`
- `../../../power-and-propulsion-basics.md`
- `../../../../computer/commands/lifecycle.md`
- `../../../../computer/operations/alert-posture.md`
