# Network module group

Proposed, awaiting student implementation. Coordinate the following responsibilities through the [common contracts](../docs/INTERFACE_CONTRACTS.md). No separate group API is planned.

| Module | Responsibility and expected behavior | Public interface | Assignment | Depends on |
|---|---|---|---|---|
| [network/routers](routers/README.md) | select next hops by destination prefix | `route(packet) → hop` | [WP06](../docs/work-packages/WP06.md) | WP01, WP03 |
| [network/switches](switches/README.md) | learn link addresses and forward local frames | `forward(frame) → ports` | [WP06](../docs/work-packages/WP06.md) | WP01, WP03 |
| [network/access-points](access-points/README.md) | manage association and uplink forwarding | `associate(station) → link` | [WP06](../docs/work-packages/WP06.md) | WP01, WP03 |
| [network/gateways](gateways/README.md) | join network segments using existing adapters | `relay(packet) → receipt` | [WP06](../docs/work-packages/WP06.md) | WP01, WP03 |
| [network/wireless](wireless/README.md) | compute radio delivery and delay from a selected channel model | `transmit(frame, context) → outcome` | [WP07](../docs/work-packages/WP07.md) | WP06 |
| [network/impairments](impairments/README.md) | scope delay, loss and partitions to disposable links and restore them | `attach(link, profile) → lease` | [WP20](../docs/work-packages/WP20.md) | WP06, WP13, WP18 |

Deliver individual modules with fixtures and an integration report. Accept the group when each linked assignment passes its component criteria and an independent team reproduces the combined scenario.
