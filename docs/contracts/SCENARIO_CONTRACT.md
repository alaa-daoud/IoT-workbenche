# Scenario · proposed 1.0.0

**Owner** · WP15. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Load a logical node list and directed view edges into a consistent graph. Use the [record schema](scenario.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. Resolve each endpoint against exactly one node and a compatible port. Reuse IDs across layers. Deployment describes placement and cabling, network edges describe forwarding, application edges describe information flow, environment edges couple fields and management edges grant no authority by themselves. Never infer a packet route from an application edge.

## Failure and acceptance tests

Reject with `INVALID_GRAPH` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"nodes": ["room.temp", "policy"], "edges": [{"layer": "application", "source": "room.temp", "outPort": "reading", "target": "policy", "inPort": "input"}]}
```

### Invalid

```json
{"nodes": ["a", "a"], "edges": [{"layer": "application", "source": "room.temp", "outPort": "reading", "target": "policy", "inPort": "input"}]}
```
