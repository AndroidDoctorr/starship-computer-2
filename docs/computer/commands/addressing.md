# Network Addressing and Routing (v0)

## Addressing goal

Use a hierarchical addressing model that is readable, composable, and compatible with group targeting.

## Proposed format

`ShipSection:DeviceDomain:Location:DeviceId`

Examples:

- `Engineering:Power:WarpCore:ControlUnit01`
- `Deck10:Lighting:ConferenceRoom:*`

## Addressing properties

- supports precise and broad targeting
- aligns naturally with ship organization
- enables policy checks at multiple hierarchy levels

## Matching behavior

- exact segment match by default
- wildcard support for group commands
- optional partial address matching for broad operations

## Routing flow

1. parse target address into segments
2. resolve candidate endpoints from registry
3. filter candidates by policy and operational state
4. dispatch command plan to approved endpoints
5. collect per-endpoint results and aggregate outcome

## Security notes

- address ownership and registration must be controlled
- endpoint identity should be cryptographically verified in networked deployments
- privileged targets should have non-spoofable unique identifiers beyond friendly names
