# Resources

How constrained resources are allocated across systems and devices, and how configuration defaults, factory reset, and manual setup behave.

## Pages

- `allocation-and-config.md` - resource profile contract, allocator policy, layered config, factory reset, manual configuration

## How this section relates to others

- Operating state (`../operations/`) drives mode-aware shedding and protective allocation.
- Command pipeline (`../commands/`) runs against allocator-granted budgets at execution time.
- Device-side concerns live in `../../devices/`.
- Payload runtimes (for example holodeck) declare named resource facets; see `../../systems/groups/mission-payload/holodeck/simulation-library-and-resource-model.md`.
