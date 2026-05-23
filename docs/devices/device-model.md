# Device Model (v0)

## Base concept

A device is any addressable endpoint that can:

- receive commands
- report state and telemetry
- enforce local safety constraints
- participate in centralized authorization and auditing

## Device taxonomy

1. **Interface devices**
   - consoles, panels, voice terminals, personal interfaces

2. **Sensor devices**
   - passive and active sensing endpoints
   - report measurements and health state

3. **Actuator devices**
   - execute physical or simulated changes
   - expose capability constraints

4. **Composite devices**
   - aggregate multiple internal devices behind one external identity

## Common device fields

- device id
- network address
- device class and capability list
- default resource profile (`min`, `nominal`, `max` where applicable)
- operational state
- trust and security posture
- ownership or area assignment

## Device lifecycle

1. registration
2. capability declaration
3. policy attachment
4. active operation
5. degraded or quarantined operation
6. retirement or replacement

## Design note

The older Unity pattern of base `Device` -> `SensorDevice` -> specific concrete device is still useful, but this documentation keeps the model implementation-agnostic so it can map to multiple language stacks.

For fleet-level allocation/configuration behavior, see `docs/computer/resources/allocation-and-config.md`.
