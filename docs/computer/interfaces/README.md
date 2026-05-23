# Interfaces

The operator-facing surface of the computer: how interaction is composed, gated, and rendered.

## Pages

- `lcars.md` - LCARS as a layered runtime (interaction primitives, workflows, capability gating, command binding, render, audit), plus the maturity progression model
- `capability-grounding.md` - how shared intent maps to heterogeneous device capability manifests and negotiation outcomes

## How this section relates to others

- Authority (`../authority/`) drives capability gating per identity assurance.
- Command pipeline (`../commands/`) is the canonical execution path; interfaces never bypass it.
- Operating state (`../operations/`) drives posture-aware UI behavior and degraded rendering.
- Device-class details (consoles, handhelds, voice endpoints) live in `../../devices/`.
