# Configuration · proposed 1.0.0

**Owner** · WP03. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Resolve a profile and explicit overrides to an effective sampling configuration. Use the [record schema](configuration.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. This initial profile covers sampling only. Validate overrides against the selected type schema, apply them over defaults and validate again. Store the immutable effective result with the run. The example resolves to 500 ms. Other component families need their own approved schemas.

## Failure and acceptance tests

Reject with `INVALID_PROFILE` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"profile": "standard", "defaults": {"periodMs": 1000}, "overrides": {"periodMs": 500}}
```

### Invalid

```json
{"profile": "standard", "defaults": {"periodMs": 1000}, "overrides": {"periodMs": 0}}
```

## Four configuration levels

1. Off-the-shelf components use a pinned, validated default profile.
2. Automatic configuration can allocate virtual addresses and select unique compatible defaults. Physical provisioning additionally requires approved inventory, operator authority and bounded grants. Discovery alone grants nothing.
3. Manual field overrides pass the same checks and record provenance. Reject unknown keys and ambiguous choices.
4. Programmable behavior references a reviewed logic artifact with a resource budget and restricted operations. Logic cannot override safety or permissions.
