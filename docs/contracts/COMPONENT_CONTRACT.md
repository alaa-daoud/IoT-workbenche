# Component · proposed 1.0.0

**Owner** · WP03. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Resolve an immutable type definition and scenario-local instance into a typed logical node. Use the [record schema](component.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. The registry key is type plus version. Match instance.typeRef exactly. Resolve schema and port references once per type. Store configuration, provider lease and mutable observed state separately. Two instances may share a type but never an ID in one scenario. A new binding preserves instance identity.

## Failure and acceptance tests

Reject with `INVALID_COMPONENT` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"definition": {"type": "temperature", "version": "1.0.0", "schemaRef": "sampling-v1", "portRefs": ["reading"], "capabilities": ["sample"]}, "instance": {"id": "room.temp", "typeRef": "temperature@1.0.0"}}
```

### Invalid

```json
{"definition": {"type": "temperature", "version": "1.0.0", "schemaRef": "sampling-v1", "portRefs": ["reading"], "capabilities": ["sample"]}, "instance": {}}
```
