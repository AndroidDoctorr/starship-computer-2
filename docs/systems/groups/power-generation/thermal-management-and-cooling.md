# Thermal management and cooling (v0)

## Purpose

Define how the ship **moves heat from hostile sources** (main reactor, fusion plants, EPS conversion losses, deflector loads) to **ultimate rejection**—mostly radiators to space—while staying compatible with Trek’s “engineering saves the day” stories *and* real thermodynamics.

## Lore bridge

- Engineering crawls **Jeffries tubes** next to **coolant feeds**; gel packs are a joke until they aren’t.
- The **warp core** glows because power systems are **always leaking photons and secondary heat** somewhere—your job is to steer that somewhere safely.
- **EPS** converts colossal plasma power to “ordinary” electricity; that process is **not lossless** (see manifold model in `../../power-and-propulsion-basics.md`).

## Real-world physics marriage

1. **First law**: energy in minus useful work becomes **heat**.
2. **Second law**: you cannot refrigerate for free; moving heat uphill costs **work** (more electrical load on fusion/auxiliary systems).
3. **Radiation**: rejection scales roughly with radiator temperature and effective area (**Stefan–Boltzmann** intuition: push heat to as high a radiator temperature as materials allow to shrink area—until material limits bite).
4. **Latency**: fluid loops and structures store heat; **transients** are as dangerous as steady overload (real plants have the same issue).

Future-tech assumptions (materials, fluid stability at absurd power density) live in `../../../reference/physics-assumptions.md`; this doc describes the **control architecture**, not new fundamental physics.

## Layered cooling model

Think in **four layers** from source to sink:

### Layer A — local pickup (milliseconds)

- **cold plates and spray** on injector tips, dilithium conditioning manifolds, high-gradient magnet buses
- fast **vaporizable buffer volumes** (lore-friendly: “flash sinks”) that absorb short spikes when radiators cannot react instantly

### Layer B — primary coolant loops (seconds)

One or more **ship-wide primary coolant** types (implementation choice):

- **liquid metal or eutectic salt analog** for extreme heat flux pickup (high thermal conductivity, scary plumbing)
- **high-pressure water / organic fluid analog** for secondary zones where metal loops are overkill

**Rule:** primary loops are **redundant** and **section-isolatable** (ties to EPS isolation policy).

### Layer C — heat transport and elevation (tens of seconds)

- **heat exchanger farms** move energy from pickup loops to **rejection loops**
- **heat pumps / topping cycles** (abstracted) let the ship trade electrical power for better rejection temperature when maneuvering or when radiators are partially occluded

### Layer D — ultimate rejection (minutes)

- **main radiators** (deployed or hull-embedded)
- emergency **thermal dumping** to internal thermal mass (structure, dedicated “thermal banks”) when radiators must be stowed or battle-shorted

## Source-specific notes

### Main matter/antimatter train

- dominance: **extreme local heat** near moderation and plasma conditioning
- cooling must track **reactor mode**; protective down-mode often *reduces* load faster than radiators can shed accumulated storage

### Backup fusion and breeder plants

- dominance: **converted fusion power + neutron** heating in shielded vaults (use a **neutron heating proxy** in simulation rather than full neutronics)
- often prioritized as **steady baseload heat**—easier to schedule than core spikes

### EPS manifolds and distribution

- dominance: **conversion losses** and **ohmic analog losses** in trunk segments (see `Q_waste` model)
- thermal informs **manifold η_conv** derating when coolant is stressed

### Deflector and warp interfaces

- dominance: **high surge, mission-variable** load (see deflector power curve in `../propulsion/warp-geometry-and-coils.md`)
- supervisor must prevent **deflector thermal trips** from masquerading as warp faults and vice versa

## Control strategy (what the computer does)

### Margin-based supervision

Publish fleet-standard margins:

- **thermal margin** (distance to any protected hotspot limit)
- **rejection margin** (radiator capacity headroom vs committed load)
- **storage margin** (internal thermal bank headroom—running out is a countdown, not a single number)

### Load shedding coupling

When thermal margin falls, the allocator sheds **electrical** and **plasma** consumers in policy order—already aligned with degraded modes in `../../../computer/operations/degraded-modes.md`.

### Cross-mode behavior

- **Yellow/Red alert** may **pre-cool** (load banks early) or **restrict surge missions**—exposed as posture overlays on engineering LCARS.

## Operational stories this enables

- “We’re fine on power but **not** on cooling” becomes a **coherent** scenario: plenty of fusion output, clogged rejection path, or radiator battle damage.
- “**Thermal buffer**” explains short heroic burns without rewriting thermodynamics: you paid into storage earlier—you are not inventing perpetual motion.

## Computer integration (contracts)

**Publish**

- loop temperatures, flow rates, pump states, heat exchanger effectiveness estimates, radiator projected capacity, thermal storage state, margin breakdown by layer

**Accept**

- cooling mode selection within policy (`normal`, `aggressive_rejection`, `conserve_internal_mass`, `battle_stow`)
- maintenance bleed procedures (requires engineering authority)

**Audit**

- any command that trades **electrical power for cooling work** must log **both** sides of the trade (no hidden air conditioning)

## Related docs

- `../../power-and-propulsion-basics.md` — core thermal evaluation, manifold waste heat
- `matter-antimatter-fuel-injection.md` — cryostat and injector thermal pickup
- `fusion-and-breeder-plants.md` — steady vault heat and breeder duty cycles
- `cryo-and-magnetic-plant-bus.md` — compressor and magnet lead loads on the same rejection budget
