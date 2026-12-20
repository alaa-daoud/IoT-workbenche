# Hybrid module group

Proposed, awaiting student implementation. Coordinate the following responsibilities through the [common contracts](../docs/INTERFACE_CONTRACTS.md). No separate group API is planned.

| Module | Responsibility and expected behavior | Public interface | Assignment | Depends on |
|---|---|---|---|---|
| [hybrid/device-manager](device-manager/README.md) | discover, register and provision approved devices manually or automatically | `provision(candidate, policy) → binding` | [WP16](../docs/work-packages/WP16.md) | WP03, WP13 |
| [hybrid/bridge](bridge/README.md) | normalize device payloads and route authorized outbound commands | `translate(binding, message) → event` | [WP17](../docs/work-packages/WP17.md) | WP08, WP16 |
| [hybrid/time-sync](time-sync/README.md) | pace virtual time and classify late observations | `align(timestamp, clock) → tick and uncertainty` | [WP18](../docs/work-packages/WP18.md) | WP01, WP17 |
| [hybrid/digital-twins](digital-twins/README.md) | maintain reported state, desired state and freshness | `reconcile(snapshot, observation) → revision` | [WP19](../docs/work-packages/WP19.md) | WP16, WP17, WP18 |
| [hybrid/hardware-in-the-loop](hardware-in-the-loop/README.md) | gate bench I/O with interlocks and an independent cutoff | `arm(permit, bounds) → lease` | [WP21](../docs/work-packages/WP21.md) | WP13, WP17, WP18 |
| [hybrid/replay](replay/README.md) | capture normalized traces with provenance and replay offline | `replay(recording, clock) → stream` | [WP22](../docs/work-packages/WP22.md) | WP12, WP17, WP18 |
| [hybrid/orchestration](orchestration/README.md) | coordinate preflight, start barriers, rollback and teardown | `launch(scenario, bindings) → run` | [WP23](../docs/work-packages/WP23.md) | WP14, WP15, WP18, WP19, WP20, WP21, WP22 |

Deliver individual modules with fixtures and an integration report. Accept the group when each linked assignment passes its component criteria and an independent team reproduces the combined scenario.
