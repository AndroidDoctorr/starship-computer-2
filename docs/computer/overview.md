# Computer Overview (v0)

This is the first practical model of the ship computer for this repo.

It is based on prior Unity-oriented notes, but reframed as engine-agnostic documentation so implementations can vary without losing behavior consistency.

## What this computer should feel like

- A centralized authority with distributed execution points
- Capable of broad administrative override when credentials allow
- Able to lock down narrow scopes (single function, console, subsystem, or area)
- Able to accept natural-language requests and translate them into safe structured commands
- Able to transfer control context to almost any authorized I/O device

## Primary design goals

1. **Consistency**: same command should produce equivalent outcomes regardless of input channel
2. **Security**: every non-trivial action is authorized, policy-checked, and logged
3. **Composability**: devices and systems expose clear interfaces instead of one-off behavior
4. **Portability**: model is stable across implementation languages and engines
5. **Simulation utility**: behavior supports roleplay, ops training, and systems testing scenarios

## Core domains

- Identity and authorization
- Command interpretation and execution
- Network addressing and routing
- Device registration, capabilities, and state
- Console and UI mediation
- Logging, monitoring, and failure handling

## Source lineage

This v0 model pulls from `old-docs` materials on:

- structure
- devices
- authorization and MFA
- command encapsulation and verification
- network hierarchy and address matching
- centralized and local UI controllers
