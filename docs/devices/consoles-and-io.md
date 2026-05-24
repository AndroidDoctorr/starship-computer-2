# Consoles and I/O (v0)

## Role of consoles

Consoles are command and visualization interfaces, not ultimate control authorities.

They should:

- collect user intent
- show state and feedback
- route requests to the computer core
- present authorization outcomes clearly

## Core behaviors

1. **Session-aware interaction**
   - console behavior changes based on authenticated user and role

2. **Dynamic interface composition**
   - UI elements can change based on context, assignment, and privileges

3. **Control transfer**
   - control context can be moved to another console or device with policy checks
   - transfer should preserve command history and active constraints

4. **Scoped lockout response**
   - locked functions should be hidden or explicitly marked unavailable
   - lockouts can target console class, location, or identity

## LCARS UI model (v0)

LCARS should be modeled as an adaptive interaction system, not just a visual theme library.

This page gives the console-focused summary.  
For the full computer-side LCARS architecture and evolution model, see `docs/computer/interfaces/lcars.md`.

It combines:

- a shared visual language and component primitives
- task and subsystem templates
- policy-aware capability gating
- live context binding to ship state, user role, and current mission posture

### Ad-hoc vs generated behavior

Default behavior should be template-driven dynamic composition, not fully ad-hoc screen authoring.

Practical pattern:

- engineering defines reusable interface templates for command classes and subsystem workflows
- LCARS runtime composes an active console view from those templates plus current context
- operators can customize layout and shortcuts within policy-defined limits

Ad-hoc pages are allowed for emergency/diagnostic scenarios, but should still be wrapped in standard command, auth, and audit contracts.

### Runtime inputs to UI composition

LCARS composition should consider:

- authenticated identity and assurance level
- role, delegation, and active control-transfer scope
- console/device trust tier and local capabilities
- subsystem state, alert posture, and fault/lockout status
- mission phase and command-priority posture

### LCARS runtime pipeline (how it works)

Treat LCARS screen generation as a deterministic pipeline, not a freeform renderer.

1. **Context acquisition**
   - collect operator session, identity assurance tier, control-transfer state, and console trust
   - ingest current subsystem telemetry and alert posture

2. **Capability resolution**
   - resolve what actions are allowed at this console for this operator right now
   - compute allowed, blocked, step-up-required, and dual-auth-required capability sets

3. **Template selection**
   - choose workflow templates by task intent (for example navigation update, reactor diagnostic, tactical monitor)
   - select profile variants by station class (bridge, engineering, handheld, wall panel)

4. **Layout composition**
   - assemble panes/widgets from template primitives
   - prioritize information density by current mission phase and threat posture
   - surface lockouts and unavailable actions explicitly, not silently

5. **Binding and guardrails**
   - bind controls to command schemas and validation rules
   - attach required confirmation patterns for high-risk actions
   - attach audit metadata obligations to command-capable controls

6. **Render and synchronize**
   - render via device-local controller
   - stay synchronized with core controller event stream (policy changes, transfer events, alerts)

7. **Continuous re-evaluation**
   - recompute visible/interactive state when identity, authority, lockout, or subsystem posture changes
   - degrade or switch workspaces gracefully instead of hard-dropping operator context

### Interaction contract for command-capable controls

Any control that can issue a real command should have:

- explicit command schema mapping
- pre-submit validation and parameter constraints
- auth posture indicator (allowed, step-up required, blocked)
- deterministic failure feedback path
- audit trace linkage id returned on submission

This keeps UI behavior predictable and testable across devices.

### Degraded mode UI behavior

When computer or network services are degraded, LCARS should shift modes deliberately:

- preserve read visibility for safety-critical telemetry where possible
- disable or queue non-critical command paths with clear operator messaging
- elevate local fallback panels for constrained safety functions only
- record all degraded interactions for later audit/replay

Degraded mode must be obvious to the operator and difficult to misinterpret as nominal operation.

### What remains stable vs what is dynamic

Stable:

- command semantics and safety constraints
- core interaction patterns for high-risk actions
- audit metadata requirements

Dynamic:

- which functions are visible
- which controls are enabled or read-only
- which data panes are foregrounded
- where control context appears after transfer

### Customization policy

Allow personalization of ergonomics, not authority boundaries.

Examples of acceptable customization:

- panel arrangement, density, and preferred telemetry emphasis
- saved task workspaces and shortcut trays
- accessibility and modality preferences (touch, voice, hybrid)

Examples of non-customizable constraints:

- hidden or disabled controls due to auth/lockout policy
- mandatory confirmation flows for high-risk actions
- required operator feedback and audit capture fields

## Engineering station surfaces (Galaxy-class, v0)

Main Engineering exposes **several LCARS surfaces** with different jobs. Do not treat them as one screen.

### Engineering Systems Table (“pool table”)

The large **tactile systems table** in Main Engineering (crew nickname: **pool table**) is a **spatial workflow surface**:

- sectional topology, isolation state, and cross-tie posture (EPS graph, compartment boundaries, selected actuator reach)
- drill-down into subsystem schematics when an operator selects a hull region or trunk segment
- hands-on coordination during damage control (where to vent, which ring to shed, which cross-tie to request)

It is **not** the primary home for millisecond reactor loop variables. You *can* pin a **reactor summary pane** on the table during core work, but that is a **composed workspace**, not the table’s default mode.

### Where phase / intermix telemetry actually lives

Reactor phase and intermix state are published through the **`REACTOR_SUPER_STATE`** product (see `docs/reference/data-tables.md`, sensor stream template). Operators normally see **derived** fields, not raw actuator commands:

| Operator label (typical LCARS) | Internal / model field | Notes |
| --- | --- | --- |
| Phase lock / stream alignment | `q_φ` (normalized phase quality) | Fast loop updates; usually **read-only** unless elevated maintenance mode |
| Interface area index | `A_rel` | Mapped from `q_φ`; shows how “wide” the effective reaction interface is |
| Intermix ratio | `r_intermix` | Paired-metering balance; commandable only inside supervisory envelopes |
| Core efficiency / thermal risk | `η_core`, `Q_para` proxies | Trend and margin indicators, not separate physical dials |
| Stability / thermal / control authority margins | derived supervisory | Gate power and warp staging commands |

**Primary surfaces** for this telemetry:

1. **Warp core pit rail consoles** — address class like `Engineering:Power:WarpCore:ControlUnit01` (device registry template in `docs/reference/data-tables.md`); default **Reactor Diagnostic** workflow (L1–L4) with live margin bands.
2. **Engineering wall LCARS** at the core — same workflow templates, often higher information density during watch.
3. **Engineering Systems Table** — optional pinned **reactor summary** pane when the watch officer composes a “core tuning” workspace; commands still bind through the same command envelope as the rail consoles.
4. **Bridge tactical / ops stacks** — **summarized** reactor health only (posture-colored margins, intermix band in/out of envelope); no direct `q_φ` setpoint control at standard authority.

Direct **phase-coil setpoint** edits are strongly automated and generally require **elevated authority** (see `docs/systems/power-and-propulsion-basics.md`, phase-coil safeguards). Routine ops adjust **envelopes and throughput intent**, not instantaneous coil states.

### Bridge Master Systems Display (MSD)

The bridge **MSD** is a **mission picture** surface (threat picture, hull overview, selected system health). It may show a **single reactor status glyph** or margin bar fed from `REACTOR_SUPER_STATE`, but it does **not** replace engineering’s reactor diagnostic workflow for tuning or L2+ diagnostics.

### Related docs

- `docs/computer/operations/diagnostics.md` — diagnostic levels, profiles, run lifecycle, access tiers, automation triggers
- `docs/systems/power-and-propulsion-basics.md` — phase/interface model, intermix, EPS graph operator view
- `docs/computer/interfaces/lcars.md` — workflow template and station profile model
- `docs/reference/terminology.md` — `REACTOR_SUPER_STATE`, diagnostic levels, phase terminology

## Central and local UI controllers

- **Core controller** handles global state, security gating, and ship-wide events
- **Device-local controller** handles local rendering and interaction details

Both must remain synchronized through defined events and contracts.

## Command source metadata

Every command submitted from a console should include:

- source console id
- source address
- operator identity reference
- session strength/auth level
- UI path or action context

This supports accurate verification and strong audit trails.

## Manual and offline configuration path

Consoles should support a constrained manual configuration path for recovery scenarios, including unpowered or partially powered conditions.

Guidelines:

- require physical maintenance access
- allow only bootstrap-safe parameters (identity/address/trust bootstrap/safe profile)
- do not allow enabling high-risk operational control paths from offline mode alone
- require reconciliation and audit when central authority becomes reachable

See `docs/computer/resources/allocation-and-config.md` for the full model.
