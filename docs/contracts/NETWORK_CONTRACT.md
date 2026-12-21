# Network · proposed 1.0.0

**Owner** · WP06. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Resolve a link policy and return delivery evidence for a frame. Use the [record schema](network.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. Abstract simulation applies aggregate loss and delay. Packet simulation schedules individual frames and queue events. Emulation carries real traffic on isolated lab links under wall time. Physical transport uses approved real interfaces. Attribute delay once per segment and record the boundary. Delivery never proves application processing.

## Failure and acceptance tests

Reject with `INVALID_LINK` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"link": "uplink", "model": "packet", "clock": "virtual", "delayMs": 2}
```

### Invalid

```json
{"link": "uplink", "model": "packet", "clock": "virtual", "delayMs": -1}
```
