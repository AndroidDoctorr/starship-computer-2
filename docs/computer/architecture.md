# Computer Architecture (v0)

This page covers the logical service model and compute substrate.  
For core redundancy and failover, see `redundancy-and-failover.md`.

## Top-level model

The system follows a **central command authority** model with many distributed device endpoints.

- Consoles and other I/O devices are interfaces, not final authorities
- Commands are verified and resolved centrally
- Target devices execute only approved actions

## Compute substrate model (v0)

At a hardware-architecture level, model the main computer as a future evolution of a large mission-critical data center:

- geographically distributed shipwide endpoints
- a few very high-capacity core complexes
- deterministic real-time networks linking compute, storage, and control domains

So yes, the "many small units contribute specialized resources" analogy is correct.

### Processing topology

Treat each main core as a dense heterogeneous compute fabric composed of many processing modules, where modules specialize by workload class:

- real-time deterministic control compute (tight latency, strict scheduling)
- general logic and service compute (policy, routing, orchestration)
- vector/signal compute (sensor fusion, estimation, filtering)
- AI inference compute (language, intent interpretation, advisory prediction)
- memory-centric modules for high-bandwidth state workloads

This is closer to a coordinated cluster of specialized accelerators than one monolithic CPU.

### Memory and storage model

Use a tiered memory/storage model:

- ultra-fast working memory for control loops and active command state
- high-capacity operational memory for subsystem models and mission data
- durable event and audit storage for replay, forensics, and compliance

Data movement policy should prioritize deterministic control paths over bulk workloads.

### Scheduling and isolation model

Safety depends on workload isolation as much as raw compute power.

Define compute classes:

1. **Class A: safety-critical real-time**
   - reactor, propulsion stabilization, containment, flight safety loops
   - highest priority and strict latency budget

2. **Class B: mission-critical operations**
   - command verification, routing, tactical and navigation core services

3. **Class C: advisory and support**
   - NLP/AI interpretation, planning aids, analytics

4. **Class D: discretionary/recreational**
   - holodeck-class and non-essential comfort workloads

Under resource contention, lower classes are throttled or suspended before A/B degradation is allowed.

### AI/ML placement

AI is part of the computer, but not the final authority for privileged execution.

- inference modules can propose interpretations and plans
- deterministic verifier/planner and policy services remain authoritative
- AI workloads are preemptible so they cannot starve safety-critical loops

### Practical answer to "is each chip like a tiny server?"

Conceptually: mostly yes.

Better framing:

- each module contributes a constrained resource profile (compute type, memory bandwidth, storage, latency behavior)
- orchestration software composes many modules into higher-level services
- critical services are replicated across modules so single-module faults do not break control authority

## Logical components

1. **Identity and Auth Service**
   - Validates user identity and context
   - Supports role-based policies and step-up authentication

2. **Policy and Access Control Service**
   - Evaluates command permissions by role, device group, area, and function
   - Supports temporary lockouts and emergency policy changes

3. **Command Gateway**
   - Accepts command submissions from voice, console, API, and automation channels
   - Normalizes inputs into a shared command envelope

4. **Intent Interpreter**
   - Optional AI/NLP layer that converts free-form language to structured commands
   - Must produce explicit target, action, and parameter output for review/verification

5. **Command Verifier and Planner**
   - Performs final checks (authorization, safety envelope, resource constraints)
   - Produces executable plan or rejection reason

6. **Execution and Routing Layer**
   - Sends approved actions to addressed devices/subsystems
   - Tracks completion, partial failures, retries, and compensation actions

7. **Telemetry and Audit Layer**
   - Stores command events, auth decisions, and state transitions
   - Supports forensic review and simulation playback

## Control boundary rule

No endpoint device should be able to bypass central verification for privileged operations.  
Local controls can handle immediate interaction, but authoritative execution remains centralized.

## Degraded mode expectation

When central services are partially degraded:

- non-critical actions may queue or reject gracefully
- critical safety functions should have constrained local fallback paths
- all degraded decisions must still be logged

For the full degraded-mode ladder, see `operations/degraded-modes.md`.  
For core-level redundancy and failover behavior, see `redundancy-and-failover.md`.
