# Documentation philosophy (for humans and agents)

## What this repo is optimizing for

A **single, inspectable story** of how the **ship’s computer** interacts with the rest of the ship—stable enough to implement or simulate, flexible enough to feel like Trek.

The user does not have to micromanage **where** each idea lands. Agents (and contributors) are expected to **refine docs in place** as understanding improves.

## The improvement loop

1. **Read** existing pages that touch the topic (computer, systems, devices, reference).
2. **Reconcile:** If two sections disagree, treat that as a bug. Pick one model or merge them; don’t leave parallel “forked canon.”
3. **Write** the smallest change that restores consistency (prefer editing an existing page over spawning duplicates).
4. **Record physics** only when you introduce a *new* cross-cutting constraint: add a short numbered line to `physics-assumptions.md` and point affected system docs at it.
5. **Trim or extend** `open-questions.md`: close rows by documenting answers; add crisp new rows for real gaps, not general curiosity.

This is the “compete against yourself” standard: a later pass should be able to **delete complexity** because the model got clearer—not because answers were forgotten.

## Layers of truth (where ideas belong)

| Layer | Folder | Put it here when… |
| --- | --- | --- |
| Vocabulary | `reference/terminology.md` | You need one definition everyone uses. |
| Minimal “new laws” | `reference/physics-assumptions.md` | You need Trek-flavored tech that isn’t ordinary 21st-century engineering, and it constrains **multiple** systems. |
| Ship machinery | `systems/` | You’re describing tanks, thrusters, sensors, etc. **Also** state telemetry, safety envelopes, and command surface where relevant. |
| Endpoints | `devices/` | You’re describing consoles, panels, voice paths as **computer-attached** devices. |
| Computer proper | `computer/` | Authority, commands, modes, networks, LCARS, resource allocation, audit. |

If unsure, default to **`computer/`** for behavioral/policy truth and **`systems/`** for physical or plant truth—but **link both ways** when a subsystem doc describes something operators do through the computer.

## “Better explanation” rubric

A stronger write-up usually:

- **Binds to interfaces:** What does the computer **publish** and **accept**? What **degraded mode** changes?
- **Reduces magic:** Lore flavor on top; underneath, **conservation, latency, failure, and authority** behave predictably.
- **States falsifiable tradeoffs:** e.g. power vs cooling, speed vs assurance—not “it’s advanced.”
- **Uses one naming scheme:** Match `terminology.md` and cross-link rather than inventing synonyms.

## Open questions file

`open-questions.md` is a **backlog of intentional unknowns**, not a transcript of every chat. Keep the table **short**; resolved history can be summarized in prose there while the real answer lives in the appropriate doc.

## Related

- `open-questions.md` — current gaps
- `physics-assumptions.md` — explicit speculative physics budget
- `../computer/README.md` — computer section index
- `../systems/README.md` — systems section index
