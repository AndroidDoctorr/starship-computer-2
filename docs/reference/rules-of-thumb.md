# Rules of Thumb and Cross-Cutting Clarifications

Use this file for principles that should apply in multiple docs or implementation areas.

## Modeling principles

- Computer-first framing: define computer behavior before subsystem behavior
- Prefer explicit interface contracts over implicit assumptions
- Separate "canon flavor" from "engineering mechanism"
- Write assumptions down as soon as they are introduced
- Design for degraded operation, not only perfect conditions
- Design dangerous systems for containment, modular isolation, and fast repair
- Prefer redundancy and graceful failure over single-point optimization

## Documentation conventions

- If a page introduces new terms, add them to `terminology.md`
- If a page leaves unresolved issues, add them to `open-questions.md`
- If a concept appears in multiple domains, capture the shared rule here
- When a better model is found, update old docs rather than layering contradictions

## Simulation clarifications

- "Realistic" means internally consistent and physically/engineering plausible enough for simulation
- If canon and realism conflict, document the tradeoff and chosen interpretation
- Keep deterministic behavior where possible so scenarios are reproducible
- Iconic franchise tech can be modeled with explicit assumptions even when speculative
- A good simulation rule beats perfect realism if the rule is consistent and testable

## Safety culture assumptions

- Ship engineering safety standards should be treated as stricter than modern industrial norms
- High-energy infrastructure should default to conservative control limits
- Diagnostics should be first-class: if a failure cannot be quickly identified, the model is incomplete — see `../computer/operations/diagnostics.md`
- Thermal margin is a first-order control variable, not an afterthought
- Automation is foundational: normal operation should be autonomous with human supervision and exception handling
