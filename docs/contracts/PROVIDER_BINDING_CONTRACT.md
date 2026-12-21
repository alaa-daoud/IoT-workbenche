# Provider Binding · proposed 1.0.0

**Owner** · WP14 initially, WP16 for inventory extensions. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Resolve a compatible provider overlay into a revocable binding. Use the [record schema](provider_binding.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. Verify units, timing, capability and authorization before leasing a source. Use one active publisher per exclusive output. A physical lease starts read-only. Require a separate supervised interlock for writes. Twin synchronization is an independent flag. Disarm before releasing on loss.

## Failure and acceptance tests

Reject with `BINDING_DENIED` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"instance": "room.temp", "provider": "lab-profile", "mode": "physical", "access": "read-only", "twin": true}
```

### Invalid

```json
{"instance": "room.temp", "provider": "lab-profile", "mode": "twin", "access": "read-only", "twin": true}
```
