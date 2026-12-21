# Common IoT Component Model

Every hardware or software node, including a rule, service or network element, has a stable scenario-unique logical ID. Plugin type and semantic version select a contract. Metadata describes provenance and role. Capabilities are explicit promises checked against provider manifests. An edge references logical IDs and port names only.

A descriptor combines the fields below with the common [lifecycle and operations](INTERFACE_CONTRACTS.md). Input and output arrays declare named typed ports, units and direction. Empty arrays mean no ports in that direction. Interfaces name communication families. Require a compatible message schema, range, authority, cadence and delivery policy in addition to matching names.

Resolve the default profile, then apply explicit overrides and validate against the configuration schema. Reject unknown keys and ambiguous automatic matches. Record the result. Internal state is private. Observable state is revisioned. Behavior consumes events and emits typed outputs or diagnostic events. Metrics declare units. A fault invalidates stale outputs and invokes the run safety policy.

## Illustrative descriptors

Compact independent JSON examples. The candidate descriptor contract v1.0.0 is a design reference, not a released SDK. The common profile controls update cadence in milliseconds. Domain constraints would extend this minimal schema.

### Temperature sensor

```json
{
  "id": "room.temp",
  "type": "temperature",
  "version": "1.0.0",
  "metadata": {"label": "Temperature sensor", "origin": "illustrative"},
  "capabilities": ["sample temperature"],
  "schema": {"type": "object", "properties": {"periodMs": {"type": "integer", "minimum": 1}}, "required": ["periodMs"], "additionalProperties": false},
  "profiles": {"default": {"periodMs": 1000}},
  "mode": "simulated",
  "inputs": [],
  "outputs": ["reading:number:Cel"],
  "interfaces": ["MQTT"],
  "internal": ["sequence"],
  "observable": ["lastOutput", "quality"],
  "behavior": "sample temperature",
  "lifecycle": "common-v1",
  "events": ["updated", "fault"],
  "metrics": ["updates:count"],
  "binding": null,
  "onError": "invalidate and stop"
}
```

### Motion sensor

```json
{
  "id": "room.motion",
  "type": "motion",
  "version": "1.0.0",
  "metadata": {"label": "Motion sensor", "origin": "illustrative"},
  "capabilities": ["report occupancy edges"],
  "schema": {"type": "object", "properties": {"periodMs": {"type": "integer", "minimum": 1}}, "required": ["periodMs"], "additionalProperties": false},
  "profiles": {"default": {"periodMs": 1000}},
  "mode": "simulated",
  "inputs": [],
  "outputs": ["motion:boolean:1"],
  "interfaces": ["MQTT"],
  "internal": ["sequence"],
  "observable": ["lastOutput", "quality"],
  "behavior": "report occupancy edges",
  "lifecycle": "common-v1",
  "events": ["updated", "fault"],
  "metrics": ["updates:count"],
  "binding": null,
  "onError": "invalidate and stop"
}
```

### Smart light

```json
{
  "id": "room.light",
  "type": "light",
  "version": "1.0.0",
  "metadata": {"label": "Smart light", "origin": "illustrative"},
  "capabilities": ["confirm light state"],
  "schema": {"type": "object", "properties": {"periodMs": {"type": "integer", "minimum": 1}}, "required": ["periodMs"], "additionalProperties": false},
  "profiles": {"default": {"periodMs": 1000}},
  "mode": "simulated",
  "inputs": ["power:boolean:1"],
  "outputs": ["lit:boolean:1"],
  "interfaces": ["MQTT"],
  "internal": ["sequence"],
  "observable": ["lastOutput", "quality"],
  "behavior": "confirm light state",
  "lifecycle": "common-v1",
  "events": ["updated", "fault"],
  "metrics": ["updates:count"],
  "binding": null,
  "onError": "invalidate and stop"
}
```

### Cooling fan

```json
{
  "id": "room.fan",
  "type": "fan",
  "version": "1.0.0",
  "metadata": {"label": "Cooling fan", "origin": "illustrative"},
  "capabilities": ["bound demand to 0 through 100"],
  "schema": {"type": "object", "properties": {"periodMs": {"type": "integer", "minimum": 1}}, "required": ["periodMs"], "additionalProperties": false},
  "profiles": {"default": {"periodMs": 1000}},
  "mode": "simulated",
  "inputs": ["demand:number:%"],
  "outputs": ["speed:number:%"],
  "interfaces": ["MQTT"],
  "internal": ["sequence"],
  "observable": ["lastOutput", "quality"],
  "behavior": "bound demand to 0 through 100",
  "lifecycle": "common-v1",
  "events": ["updated", "fault"],
  "metrics": ["updates:count"],
  "binding": null,
  "onError": "invalidate and stop"
}
```

### Router

```json
{
  "id": "net.router",
  "type": "router",
  "version": "1.0.0",
  "metadata": {"label": "Router", "origin": "illustrative"},
  "capabilities": ["select next hop"],
  "schema": {"type": "object", "properties": {"periodMs": {"type": "integer", "minimum": 1}}, "required": ["periodMs"], "additionalProperties": false},
  "profiles": {"default": {"periodMs": 1000}},
  "mode": "simulated",
  "inputs": ["in:packet:1"],
  "outputs": ["out:packet:1"],
  "interfaces": ["IP"],
  "internal": ["sequence"],
  "observable": ["lastOutput", "quality"],
  "behavior": "select next hop",
  "lifecycle": "common-v1",
  "events": ["updated", "fault"],
  "metrics": ["updates:count"],
  "binding": null,
  "onError": "invalidate and stop"
}
```

### Access point

```json
{
  "id": "net.ap",
  "type": "access-point",
  "version": "1.0.0",
  "metadata": {"label": "Access point", "origin": "illustrative"},
  "capabilities": ["forward associated frames"],
  "schema": {"type": "object", "properties": {"periodMs": {"type": "integer", "minimum": 1}}, "required": ["periodMs"], "additionalProperties": false},
  "profiles": {"default": {"periodMs": 1000}},
  "mode": "simulated",
  "inputs": ["radio:frame:1"],
  "outputs": ["uplink:frame:1"],
  "interfaces": ["Wi-Fi"],
  "internal": ["sequence"],
  "observable": ["lastOutput", "quality"],
  "behavior": "forward associated frames",
  "lifecycle": "common-v1",
  "events": ["updated", "fault"],
  "metrics": ["updates:count"],
  "binding": null,
  "onError": "invalidate and stop"
}
```

### IoT gateway

```json
{
  "id": "net.gw",
  "type": "gateway",
  "version": "1.0.0",
  "metadata": {"label": "IoT gateway", "origin": "illustrative"},
  "capabilities": ["relay admitted packets"],
  "schema": {"type": "object", "properties": {"periodMs": {"type": "integer", "minimum": 1}}, "required": ["periodMs"], "additionalProperties": false},
  "profiles": {"default": {"periodMs": 1000}},
  "mode": "simulated",
  "inputs": ["in:packet:1"],
  "outputs": ["out:packet:1"],
  "interfaces": ["IP"],
  "internal": ["sequence"],
  "observable": ["lastOutput", "quality"],
  "behavior": "relay admitted packets",
  "lifecycle": "common-v1",
  "events": ["updated", "fault"],
  "metrics": ["updates:count"],
  "binding": null,
  "onError": "invalidate and stop"
}
```

### Physical ESP32 device

```json
{
  "id": "room.temp",
  "type": "temperature",
  "version": "1.0.0",
  "metadata": {"label": "Physical ESP32 device", "origin": "illustrative"},
  "capabilities": ["sample temperature"],
  "schema": {"type": "object", "properties": {"periodMs": {"type": "integer", "minimum": 1}}, "required": ["periodMs"], "additionalProperties": false},
  "profiles": {"default": {"periodMs": 1000}},
  "mode": "physical",
  "inputs": [],
  "outputs": ["reading:number:Cel"],
  "interfaces": ["MQTT"],
  "internal": ["sequence"],
  "observable": ["lastOutput", "quality"],
  "behavior": "sample temperature",
  "lifecycle": "common-v1",
  "events": ["updated", "fault"],
  "metrics": ["updates:count"],
  "binding": {"ref": "lab-approved-temperature", "access": "read-only"},
  "onError": "invalidate and stop"
}
```

## Shared logical interface

The first and last descriptors represent alternative resolutions of one node. Both expose `room.temp.reading` in degrees Celsius at a requested one-second cadence. Keep the logical descriptor fixed and resolve mode, provider metadata and binding from a run overlay. An ESP32 needs an appropriate sensing peripheral, firmware and verified calibration. Reject a board that cannot supply the specified observations. Binding references resolve through an approved inventory and contain no credentials.

## Normalized model

The eight legacy descriptors above are flattened teaching views. At interchange separate [type and instance](contracts/COMPONENT_CONTRACT.md), [structured ports](contracts/PORT_CONTRACT.md), [effective profile](contracts/CONFIGURATION_CONTRACT.md) and [binding](contracts/PROVIDER_BINDING_CONTRACT.md). Runtime state belongs to a run and revision, never the type definition.
