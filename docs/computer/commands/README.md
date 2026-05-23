# Command Pipeline

How a command moves from intake to verified execution.

This section is the runtime spine of the computer: the lifecycle, how commands address their targets, how multi-endpoint orchestration handles partial success, and how priority arbitrates concurrent work.

## Pages

- `lifecycle.md` - intake, normalization, interpretation, verification, planning, execution, audit
- `verification-evidence.md` - minimum machine-verifiable evidence bundles per criticality class (C0–C3)
- `addressing.md` - hierarchical address format and routing flow
- `multi-endpoint-orchestration.md` - staged commit, cohort thresholds, compensation, outcome contract
- `preemption.md` - criticality-driven preemption, safe boundaries, resume policy

## How this section relates to others

- Authority (`../authority/`) decides whether a command may execute.
- Operating state (`../operations/`) gates which commands are admissible at the current ship state.
- Resources (`../resources/`) limits what fan-out and execution can demand.
