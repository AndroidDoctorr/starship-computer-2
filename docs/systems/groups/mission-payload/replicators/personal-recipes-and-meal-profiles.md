# Personal recipes and meal profiles (v0)

## Purpose

Extend the routine replicator path (`tea-order-lifecycle.md`) to **custom meals**: how natural-language specificity becomes **executable parameters**, when the computer **asks instead of guessing**, and how a guest or crew member **saves** a personal profile for repeat orders.

## Catalog action

Custom food requests ground to:

- **`REP.PRODUCE.MEAL`** — structured meal fabrication with a **recipe profile** reference and/or inline parameter overrides

Related:

- **`REP.PRODUCE.BEVERAGE`** — beverages (tea example in `tea-order-lifecycle.md`)
- **`REP.RECIPE.SAVE`** — persist or update a named personal profile (C1; requires identity binding)
- **`REP.RECIPE.DELETE`** — revoke personal profile (owner or admin)

Default criticality: **`C1` routine operational** in normal posture. Assurance: typically **`A1`** (voice at table or suite with presence + token).

## Recipe profile model

A **meal profile** is a versioned object in **personal scope** (`guest:<id>` or `crew:<id>`), analogous to holodeck personal catalogs:

| Field | Role |
| --- | --- |
| `profile_id` | Stable id (e.g. `guest:you:eggs_benedict_usual`) |
| `display_name` | “My eggs benedict”, “Sunday benedict”, etc. |
| `base_dish` | Taxonomy anchor (`eggs_benedict`) for nutrition/allergen templates |
| `components[]` | Ordered layers with quantities and prep hints |
| `egg_layout` | Structural rule for multi-egg presentations (see below) |
| `sauce_overrides` | Hollandaise (or other) sub-recipe parameters |
| `garnish[]` | Post-assembly toppings |
| `portion_class` | `standard` / `large_egg` / custom mass bounds |
| `resource_envelope` | Declared energy/feedstock band for allocator preflight |

**Rule:** the replicator executes **profiles + validated overrides**, not free-form matter poetry. Natural language is intake; **structured binding** is authority.

## Parameter binding (voice and LCARS)

### First-time or one-off order

Pipeline matches `lifecycle.md`:

1. transcribe → intent `REP.PRODUCE.MEAL`
2. bind parameters from utterance
3. if confidence low or schema incomplete → **clarify** (low-impact, concise)
4. emit command envelope → verify → plan → execute

The computer should **not** silently drop named components. It may:

- **confirm** unusual combinations once (“Confirm: gochujang in hollandaise, Hawaiian Texas toast base?”)
- **reject** only when a component violates **safety class**, **allergen lockout**, **feedstock policy**, or **portion envelope**—with nearest supported alternative

### Repeat order

Utterances like “Computer, my eggs benedict” or “usual benedict” resolve **`profile_id`** first, then apply optional inline deltas (“extra paprika”, “three large eggs today”).

## Example: high-specificity eggs benedict

The following illustrates **binding**, not a mandatory menu item.

| Spoken / intended | Bound parameter (conceptual) |
| --- | --- |
| Hawaiian Texas toast | `base.carrier: bread.hawaiian_texas_toast` |
| Avocado slices | `layer: avocado.slice, count: policy default or stated` |
| Thai basil | `garnish: herb.thai_basil` |
| Gochujang in hollandaise | `sauce.hollandaise.variant: fusion.gochujang, concentration: stated or profile default` |
| Potatoes O'Brien (no relation) | `side: potato.obrien_style` — **note field** stored to avoid wrong template |
| Bacon crumbles over everything | `top: pork.bacon.crumbled, coverage: full` |
| Hollandaise poured over everything | `sauce.application: pour_over_all` |
| Smoked paprika, parsley | `garnish: spice.paprika.smoked`, `garnish: herb.parsley` |
| Big eggs | `egg.size_class: large` |
| Three eggs, split one between the other two | `egg_layout: three_large_split_one` — two full portions each carrying half of the third white/yolk allocation per profile geometry rules |

**`egg_layout` semantics (v0):** for `three_large_split_one`, the pattern buffer assembles **two benedict stacks** on the carrier, each with one whole large egg, plus **half-egg equivalent** distributed per profile geometry (yolk split policy: even, or user-specified “split one between the two others” stored as `yolk_split: even_across_two`).

If the user’s description is ambiguous on *which* two stacks get the split half, the computer asks **once**, then stores the answer in the profile.

## Saving years of refinement

After a successful fabrication—or explicitly on request—the user may **`REP.RECIPE.SAVE`**:

- “Computer, save that as my eggs benedict.”
- LCARS: **Save as personal recipe** on the meal confirmation pane

Saved profiles are **private** (`guest:<id>` / `crew:<id>`) unless shared via ship policy (morale catalog curation is separate workflow).

**Versioning:** each save bumps `profile_version`; audit retains prior versions for dispute (“it tasted different Tuesday”).

## Where fabrication runs

| Location | Endpoint resolution |
| --- | --- |
| Guest suite | nearest suite replicator |
| Ten Forward | bar or galley replicator behind service; table voice routes to **zone replicator** with same profile |
| Holodeck | **deny** food fabrication unless program explicitly requests replicated matter and policy allows—default: use lounge/suite |

Same profile, same command envelope; only **target endpoint** changes.

## Denials guests still hit

- **M3 survival** or **red-alert** paired restrictions: morale meals denied; survival catalog only (`m3-survival-matrix.md`)
- **Allergen / medical** flags on identity: override components unless medical clears
- **Feedstock unavailable** or **power shed**: denial with retry guidance
- **Safety class**: raw unsafe consumables, toxic combinations, or portion beyond replicator envelope

Guests may save profiles; they may **not** publish to ship-wide morale catalog without catering/security review (holodeck “ship:shared” pattern analogue).

## Audit

Each run logs: `profile_id` or inline hash, parameter snapshot, policy decision, endpoint, outcome. Replicator disputes trace to **profile version**, not “the computer felt creative.”

## Related docs

- `tea-order-lifecycle.md` — reference flow for `REP.PRODUCE.BEVERAGE`
- `../../../computer/commands/lifecycle.md` — catalog grounding and ambiguity
- `../../command-security/guest-access-and-quarters.md` — guest morale catalog scope
- `../holodeck/simulation-library-and-resource-model.md` — personal scope pattern
