# Authority

Who can do what, when, and how authority moves between operators.

This section covers the policy-evaluation surface: identity assurance, command criticality, exception authority (overrides), containment authority (lockouts), and authority handoff (control transfer).

## Pages

- `authorization.md` - identity assurance, criticality classes, dual auth, step-up, session validation
- `bootstrap-trust.md` - offline/black-start config trust ladder before policy sync
- `overrides-and-lockouts.md` - exception authority, lockout scopes/modes, partition behavior, break-glass
- `control-transfer.md` - active authority handoff between consoles and other interfaces

## How this section relates to others

- Command pipeline (`../commands/`) consumes authority decisions during verification.
- Operating state (`../operations/`) modifies thresholds (alert posture, degraded mode raise assurance bars).
- Interfaces (`../interfaces/`) render authority outcomes (allowed, blocked, step-up needed).
