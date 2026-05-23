# Command Lifecycle (v0)

## Purpose

Define one consistent path from user intent to verified execution.

## Lifecycle stages

1. **Intake**
   - command enters via voice, console UI, API, script, or automation
   - source context and identity context are attached

2. **Normalization**
   - convert input into a standard command envelope
   - validate required fields are present

3. **Interpretation**
   - for natural language, use deterministic parser and or AI/NLP interpretation
   - emit explicit action, target, parameters, confidence, and assumptions

4. **Verification**
   - determine effective command criticality class from policy + live context
   - run policy checks (role, scope, lockouts, safety)
   - run parameter and target validation

5. **Planning**
   - resolve target addresses to executable endpoints
   - choose execution sequence and fallback behavior

6. **Execution**
   - dispatch to target devices/services
   - collect acknowledgments and status transitions

7. **Audit and Feedback**
   - persist full event trail
   - return outcome to originating interface

## Command envelope fields (v0)

- command id
- timestamp
- source device id
- source address
- actor identity reference
- command type
- base criticality class
- effective criticality class
- target address expression
- parameter set
- priority level
- auth and override metadata

## AI/NLP integration notes

- AI interpretation is allowed to add latency
- AI is not the final authority on execution safety
- interpreted output must be machine-validated before execution
- ambiguous interpretation should trigger clarification request

## Voice intent grounding model (v0)

Voice commands are translated to actions through constrained grounding, not open-ended free execution.

Core rule:

- natural language maps to a finite action catalog plus parameter schemas
- if no valid mapping exists, command is not executed

### Action catalog concept

Maintain a canonical action catalog with entries such as:

- `NAV.SET_COURSE`
- `PROP.SET_WARP_FACTOR`
- `POWER.SET_OUTPUT_CAP`
- `SEC.LOCKOUT.APPLY_SCOPE`
- `COMP.CONTROL_TRANSFER.REQUEST`

Each action entry defines:

- required and optional parameters
- valid target types
- criticality defaults
- preconditions and safety constraints
- confirmation and auth requirements
- allowable side-effect scope

### Voice translation pipeline

1. **speech capture**
   - transcribe audio to text with confidence metadata

2. **intent extraction**
   - parse text into candidate intent frames (action, target, parameters, qualifiers)

3. **catalog grounding**
   - match candidates to action catalog entries
   - reject candidates without schema-compatible mapping

4. **parameter binding**
   - normalize units, resolve references ("that console", "this deck"), validate ranges

5. **confidence and ambiguity check**
   - if confidence is below policy threshold or multiple mappings tie, request clarification

6. **command envelope emission**
   - output explicit structured command for normal verification/planning/execution path

### Ambiguity handling policy

The computer should never guess on high-impact actions.

- low-impact ambiguity: ask concise follow-up question
- high-impact ambiguity: require explicit restatement or structured confirmation
- unresolved ambiguity: deny with actionable guidance

### Out-of-catalog and advisory requests

When user asks for something outside executable catalog:

- if request is informational, route to answer/advisory response path
- if request implies unsupported actuation, deny execution and explain nearest supported actions

This preserves usability without allowing unsafe "do anything" behavior.

### Learning and expansion boundaries

The system may improve language understanding over time, but executable authority expands only when new catalog actions are explicitly defined, reviewed, and policy-attached.
