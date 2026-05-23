# Starship Computer v2

Starship Computer v2 is a documentation-first reboot of a larger Unity/C# starship project.

The immediate goal is to design a realistic, internally consistent simulation model for a starship computer system, then implement code from that model in a portable way. Game and simulation use cases are the primary target, but the architecture should remain general enough to support other future-facing applications.

## Project purpose

This project aims to recreate the practical behavior of a Star Trek-style ship computer in a way that is useful for builders, modders, and researchers.

That includes capabilities like:

- High-authority administrative override for almost any function
- Fine-grained lockout of functions, consoles, and physical areas
- Interpreting natural language commands into explicit executable actions
- Dynamic transfer of control between consoles and other I/O devices
- Centralized command verification with strong auditability

The point is not only "show-accurate flavor." The point is a coherent computer model that can power simulation scenarios and eventually real code implementations.

## Long-term direction

- Open-source architecture that others can adopt, fork, and extend
- Engine-agnostic design that is not tied to Unity
- Clear interfaces so implementations can be built in different languages (C#, Rust, C, and others)
- Plausible engineering interpretations of fictional capabilities

Some future use cases might go beyond game simulation. That is intentionally left open, but the near-term roadmap is focused on starship simulation fidelity and modularity.

## Why this reboot exists

- The original Unity project grew quickly and became hard to reason about
- The core theory and architecture were not centralized enough
- This repo starts by building the conceptual and documentation foundation first

## Current priorities

1. Define the starship computer model (core concepts, behavior, interfaces)
2. Define how device control and console I/O integrate with that model
3. Capture assumptions, terminology, and cross-cutting engineering rules
4. Track unknowns, inconsistencies, and unresolved design decisions
5. Treat individual ship systems as secondary integrations to the computer core

## Documentation map

- `LLM-entry.md` - role and behavior prompt for guided worldbuilding
- `docs/computer/` - primary architecture and behavior of the ship computer
- `docs/devices/` - device and console model used by the computer
- `docs/systems/` - secondary ship systems and how they connect to computer services
- `docs/reference/` - shared reference material (terms, rules, unresolved questions, data tables)

## Working style

- Documentation before implementation
- Prefer explicit assumptions over vague canon hand-waving
- Keep Star Trek flavor, but map to plausible engineering where possible
- Update docs when better explanations or more consistent models emerge
- Allow AI/NLP interpretation layers, but keep final command execution deterministic and auditable
