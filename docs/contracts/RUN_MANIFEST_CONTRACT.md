# Run Manifest · proposed 1.0.0

**Owner** · WP15. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Freeze the resolved inputs for a run and return an immutable manifest reference. Use the [record schema](run_manifest.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. Resolve immutable graph, rule, effective profile, binding, clock policy and version references. Record seed and evidence location. Compare graph and rule digests separately across swaps. Refuse missing pins. Preserve sanitized references only. Replaying a recording cannot authorize external writes.

## Failure and acceptance tests

Reject with `INCOMPLETE_MANIFEST` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"run": "trial-a", "graphDigest": "graph-A", "ruleDigest": "rules-A", "profilesRef": "profiles-A", "bindingsRef": "virtual-A", "clockPolicy": "ticks-ms", "seed": 42, "versionsRef": "pins-A", "evidenceRef": "trace-A"}
```

### Invalid

```json
{"run": "trial-a", "graphDigest": "graph-A", "ruleDigest": "rules-A", "profilesRef": "profiles-A", "bindingsRef": "virtual-A", "clockPolicy": "ticks-ms", "seed": -1, "versionsRef": "pins-A", "evidenceRef": "trace-A"}
```
