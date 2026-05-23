# Tea Order Lifecycle (v0)

## Purpose

Define one consistent, computer-first flow for a routine beverage replicator request:

> "Computer, tea, Earl Grey, hot."

This maps to the shared command architecture in:

- `docs/computer/commands/lifecycle.md`
- `docs/computer/authority/authorization.md`
- `docs/computer/architecture.md`

## Assumptions

- normal ship posture (`M0` to `M2`)
- local replicator is online and has power budget
- request is non-medical and non-emergency
- no active lockout on replicator production commands

## Step-by-step flow

1. **Voice intake at local interface**
   - nearest trusted microphone/console captures speech
   - source context is attached (device id, location, timestamp)

2. **Identity assurance**
   - computer estimates who is speaking using available factors (voiceprint, presence, communicator, console-contact if available)
   - for routine beverage fabrication, policy usually requires low to moderate assurance (typically `A1` equivalent)

3. **Normalization**
   - request is wrapped into the standard command envelope
   - envelope includes actor reference, source, target expression, and initial command type

4. **Intent grounding and parameter binding**
   - NLP converts phrase into catalog action, for example `REP.PRODUCE.BEVERAGE`
   - parameters are bound and normalized:
     - beverage type: tea
     - subtype: Earl Grey
     - temperature profile: hot
     - serving size: default unless user specified
   - if interpretation is ambiguous, computer asks a follow-up instead of guessing

5. **Verification and policy checks**
   - resolve base and effective criticality (typically `C1` routine operational)
   - run access checks for user, source interface trust, and target scope
   - check lockouts, mode restrictions, and safety constraints
   - in `M3 Survival`, routine replicator requests are denied by default

6. **Planning**
   - resolve target replicator endpoint (closest or requested unit)
   - preflight resource checks:
     - available power headroom
     - feedstock availability and quality constraints
     - local thermal/waste handling acceptance
   - if checks fail, return actionable denial (for example, "replicator unavailable in this mode")

7. **Execution dispatch**
   - command-primary authority sends approved actuation plan to replicator endpoint
   - endpoint executes within bounded safety envelope (pattern, temperature, dispense profile)

8. **Completion and feedback**
   - endpoint returns status transitions (accepted, in-progress, complete or failed)
   - user receives spoken/visual confirmation
   - on failure, user receives reason and nearest valid alternative

9. **Audit trail**
   - computer records the full event chain:
     - who requested
     - from where
     - what action and parameters were executed
     - what policy decision allowed or denied it
     - final outcome

## Common divergence paths

- **Ambiguous request**
  - system asks clarification before execution.
- **Insufficient assurance**
  - system requests step-up identity proof.
- **Lockout active**
  - request denied with lockout rationale and remediation path.
- **Degraded mode (`M3`)**
  - non-critical replicator use denied; only explicitly life-critical medical fabrication may be conditionally allowed.
