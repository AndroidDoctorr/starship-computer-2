# Personnel locating and privacy (v0)

## Purpose

Answer **Q-047**: where **personnel locating** lands relative to **privacy**—combadge routing, Sickbay fidelity, biometric pads, corridor imaging—and what **products** exist, how long they are **retained**, and what **emergency override** posture applies.

Binds to authorization presence corroboration (`../../../computer/authority/authorization.md`) and security zone policy (`../command-security/command-security-architecture.md`). Does not introduce entertainment-grade surveillance by default.

---

## Design stance

- **Two tiers:** **presence-class** (anonymous occupancy) vs **identified tracking** (named or counted individuals).
- Default ship operation optimizes **authorization plausibility** and **casualty accounting**, not continuous crew GPS.
- **Medical** and **security emergency** paths may temporarily elevate fidelity under **ethical logging** modes with explicit audit.

---

## Product catalog

| Product ID | Tier | Typical sources | Default subscribers | Content |
| --- | --- | --- | --- | --- |
| `PRES_ZONE_CLASS` | presence-class | door differentials, PIR-style motion, deck pressure trends | life-support **sec**, security **gate** (aggregate) | `UNOCCUPIED`, `LOW_CONFIDENCE_PRESENCE`, `OCCUPIED_UNIDENTIFIED`, `OCCUPIED_IDENTIFIED_COUNT` |
| `PRES_CHOKEPOINT` | presence-class | turbolift ingress, bridge ready room chokepoints | auth **pri**, security **pri** | directional flow, not identity |
| `LOC_COMBADGE_HINT` | identified (weak) | combadge RF mesh, last ack station | comms routing, auth **sec** | last known **volume** + confidence; not centimeter track |
| `LOC_BIOMETRIC_PAD` | identified (strong local) | transporter pads, secure vault entries, selected consoles | auth **pri** at pad | identity binding event, not continuous track |
| `LOC_SICKBAY_BED` | identified (clinical) | biobed manifold, sterile field sensors | medical **pri**, auth **sec** | patient identity + vitals context; minimum necessary |
| `LOC_CORRIDOR_IMAGING` | identified (restricted) | corridor adjunct cameras / volumetric hints | security **only** by default | **derived** presence / abnormal-motion events—not raw feed to general LCARS |
| `LOC_CUSTODY` | identified (policy-bound) | brig, escort mode | security **pri** | detainee volume + escort linkage |

Naming aligns with `obs.` / `prod.` prefixes during schema churn; these are **`prod.`** class summaries.

---

## Source behavior

### Comb-badge routing

- Communicator acts as **possession factor** and ** coarse loc hint** (`LOC_COMBADGE_HINT`).
- Mesh triangulation resolves to **zone or corridor segment**, not continuous path history in **T-warm** unless alert trigger fires.
- Divergence from claimed console location reduces identity confidence (`authorization.md`).

### Sickbay

- **Clinical minimum necessary:** biobed products identify **patient under care**; corridor imaging **off** inside treatment volumes by default.
- Triage overflow may enable **`PRES_ZONE_CLASS`** only in waiting areas—still not public broadcast.

### Biometric pads

- **Event-based:** pad read creates **`LOC_BIOMETRIC_PAD`** at pad volume; no retroactive corridor reconstruction from pad alone.

### Corridor imaging adjuncts

- Front-end may capture imagery; **policy gate** publishes only **`PRES_*`** or **`LOC_CORRIDOR_IMAGING`** **events** (abnormal motion, tailgating, forced door) to security subscribers.
- Raw imagery retention = **T-hot** seconds unless incident promotion; **L-large** ships with `KIT-INTERNAL-PRESENCE-DENSE` still obey this gate.

---

## Retention by tier

| Tier | Default **T-hot** | **T-warm** on trigger | **T-cold** |
| --- | --- | --- | --- |
| presence-class summaries | 5–15 min ring | alert, lockdown, medical mass-casualty | aggregate statistics only unless legal hold |
| combadge hints | 30 min rolling | auth failure spikes, impossible movement | incident bundles with identity refs redacted where policy demands |
| biometric pad events | 24 h ring | always on C2+ auth use | security / legal class years |
| Sickbay clinical loc | per medical record policy | malpractice / outbreak investigation | medical legal hold |
| corridor imaging events | 15 min raw max | breach, intruder, custody | signed incident packages; raw imagery compartmented |

Couples to retention tiers in `sensor-retention-replay-evidence-and-fleet-tracks.md`.

---

## Emergency and override posture

| Posture | Presence products | Identified locating | Audit |
| --- | --- | --- | --- |
| **Routine** | `PRES_*` wide; `LOC_*` event/local | combadge hint **sec** only | standard |
| **Yellow alert** | chokepoint **pri** rates up | combadge hint may feed **casualty muster** rolls | posture start/end logged |
| **Red alert / intruder** | full chokepoint + zone class | **`LOC_COMBADGE_HINT`** for muster; corridor imaging **events** to security | **`ethical_logging_mode=SECURITY_EMERGENCY`** |
| **Medical triage (Sickbay)** | waiting zones only | **`LOC_SICKBAY_BED`** **pri**; optional temporary **`PRES_ZONE_CLASS`** in triage volumes | medical officer declaration + expiry |
| **Custody / brig** | custody volumes | **`LOC_CUSTODY`** continuous while detainee flagged | immutable custody log |

**Override rule:** widening identified tracking beyond table requires **declaring authority**, **scope** (zones, duration), and **purpose**—mirrors guest manifest widening in `../command-security/guest-access-and-quarters.md`.

Lockdown never publishes crew locations to **guest** or **public** LCARS tiers.

---

## Ethical logging modes

Explicit computer modes—not silent capability creep:

| Mode | Enables | Requires | Auto-expiry |
| --- | --- | --- | --- |
| `ROUTINE` | default row above | — | — |
| `SECURITY_EMERGENCY` | corridor imaging events, tighter combadge polling | red alert or security officer **C2** declare | posture end + 24 h max |
| `MEDICAL_TRIAGE` | elevated Sickbay + waiting zone presence | CMO or delegate **C2** | incident end + medical sign-off |
| `INVESTIGATION` | retained **`LOC_*`** slices for named subjects | **dual auth** security + legal or CO | court order or case closure |

Mode transitions append to **T-cold** with signer ids.

---

## Authorization binding

Identity assurance consumes products conservatively:

| Command class | Typical loc products |
| --- | --- |
| **C0–C1** | optional `PRES_*`; combadge hint **sec** |
| **C2** | `PRES_CHOKEPOINT` or pad event **pri** where policy mandates physical presence |
| **C3** | multi-signal including pad or chokepoint; **never** voice-only + stale combadge hint alone |

Impossible movement detection uses **`LOC_COMBADGE_HINT`** + turbolift / transporter logs—not continuous video track.

---

## Computer integration (contracts)

**Publish**

- `privacy.locating.mode` — active ethical logging mode + expiry
- `presence.deck_summary` — public-safe aggregate for casualty boards (counts, not names, unless auth scope)

**Accept**

- mode declare / expire (**C2** per table)
- investigation scope packages (**C3** dual auth)

**Verifier**

- LCARS panes declare required tier; UI cannot render raw corridor feeds without mode + role

---

## Related docs

- Command security architecture — `../command-security/command-security-architecture.md`
- Authorization — `../../../computer/authority/authorization.md`
- Turbolift mobility graph — `../command-security/turbolifts-and-corridor-routing.md`
- Sensor pipeline — `sensor-data-architecture-pipeline-and-truth-layers.md`
- Retention — `sensor-retention-replay-evidence-and-fleet-tracks.md`
