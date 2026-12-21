# Event · proposed 1.0.0

**Owner** · WP01. [Common compatibility and review policy](README.md) applies.

## Purpose, inputs and outputs

Publish a normalized event and return an acceptance ticket. Use the [record schema](event.schema.json) for the input data model. The schema lists required fields and conditional requirements. Examples are independent records.

## Preconditions and postconditions

Validate the shape and resolve referenced IDs against the pinned fixture before accepting input. Deduplicate on run, source and ID. Check payload against the port. Preserve original execution origin during replay and mark playback separately. Map physical time before dispatch. Correlate derived events by parent ID. Commands require target and expiry before routing.

## Conditional records and ordering

For every physical origin include ingressTime and uncertaintyMs. Preserve sourceTime where available. Use RFC 3339 timestamps for wall observations. Derivations carry parent. Commands require target and expiry in the selected clock ticks. Reject expiry at or before dispatch. Source sequence is distinct from the scheduler insertion counter. Numeric priority and insertion order belong to the scheduler ticket. Require a separate replay run identifier and refuse physical routing on playback.

## Failure and acceptance tests

Reject with `INVALID_EVENT` and the failing field path. Leave the prior revision unchanged. In a matching context accept the first record and check the stated outcome. Reject the second at schema validation. Also test a missing reference and an unsupported major version under the [integration rules](../INTEGRATION_RULES.md).

### Valid

```json
{"schema": "1.0.0", "run": "trial-a", "id": "e7", "source": "room.temp", "port": "reading", "kind": "observation", "payload": 29, "unit": "Cel", "quality": "good", "clock": "virtual", "tick": 7000, "correlation": "cycle7", "origin": "simulated", "replay": false, "sequence": 7}
```

### Invalid

```json
{"schema": "1.0.0", "run": "trial-a", "id": "e7", "source": "room.temp", "port": "reading", "kind": "observation", "payload": 29, "unit": "Cel", "quality": "good", "clock": "virtual", "tick": -1, "correlation": "cycle7", "origin": "simulated", "replay": false, "sequence": 7}
```
