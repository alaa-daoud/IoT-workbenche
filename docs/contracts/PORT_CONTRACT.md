# Port · proposed 1.0.0

**Owner** · WP03. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Check a named endpoint against a peer and return a compatible edge or a diagnostic. Use the [record schema](port.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. Match kind, output to input, value type and unit. Require producer range inside consumer range, sufficient cardinality and a delivery guarantee accepted by the consumer. Enforce maximum connections per endpoint. Check sample period and worst-case latency against the receiver budget. Scalar numeric bounds are inclusive. Use unit 1 for dimensionless values and null bounds for nonnumeric types. Require a reviewed explicit adapter for conversions.

## Failure and acceptance tests

Reject with `PORT_MISMATCH` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"id": "reading", "kind": "telemetry", "direction": "out", "valueType": "number", "unit": "Cel", "bounds": [-10, 50], "periodMs": 1000, "deadlineMs": 1500, "maxConnections": 1, "delivery": "ordered"}
```

### Invalid

```json
{"id": "reading", "kind": "telemetry", "direction": "both", "valueType": "number", "unit": "Cel", "bounds": [-10, 50], "periodMs": 1000, "deadlineMs": 1500, "maxConnections": 1, "delivery": "ordered"}
```

## Endpoint profiles

| Kind | Source → sink | Semantics |
|---|---|---|
| Telemetry | reading → observation | Quality and sample time travel with values |
| Command | demand → actuator | Validate expiry and deduplicate before applying |
| Network | egress → ingress | Frame delivery only, no implied subscription |
| Environment | heat effect → room model | Apply at the next positive integration step |
| Management | configuration request → manager | Authorize and validate before committing |

Period zero means event-driven. At-least-once allows duplicates. Ordered refers to per-source order and does not guarantee receipt. Reject reversed bounds and incompatible periods. Test one matching pair and one unit mismatch for every kind.
