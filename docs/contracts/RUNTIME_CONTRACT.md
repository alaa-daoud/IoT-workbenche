# Runtime · proposed 1.0.0

**Owner** · WP01. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Apply a local run action to a phase and return the new phase. Use the [record schema](runtime.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. Preflight validates pins and bindings before ready. Start moves ready to running, pause moves running to paused and resume requires revalidation. Stop or abort enters cleanup then archived. Reject illegal transitions and repeat cleanup safely. In virtual runs order by tick, priority and sequence. A live horizon must not exceed the monotonic wall grant. Pause and disarm on missed safety deadlines.

## Failure and acceptance tests

Reject with `INVALID_TRANSITION` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"run": "trial-a", "phase": "ready", "action": "start", "tick": 0, "clock": "virtual"}
```

### Invalid

```json
{"run": "trial-a", "phase": "ready", "action": "start", "tick": -1, "clock": "virtual"}
```
