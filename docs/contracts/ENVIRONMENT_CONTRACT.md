# Environment · proposed 1.0.0

**Owner** · WP10. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Integrate one declared effect into the next field sample. Use the [record schema](environment.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. Match units before applying the effect. For this reference linear field add rate times step in seconds. Expect 24 °C after one second. Zero-step loops are forbidden. Publish solver and calibration limits.

## Failure and acceptance tests

Reject with `INVALID_STEP` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"field": "room", "unit": "Cel", "value": 25, "ratePerSecond": -1, "stepMs": 1000}
```

### Invalid

```json
{"field": "room", "unit": "Cel", "value": 25, "ratePerSecond": -1, "stepMs": 0}
```
