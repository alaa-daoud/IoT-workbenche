# Protocols module group

Proposed, awaiting student implementation. Coordinate the following responsibilities through the [common contracts](../docs/INTERFACE_CONTRACTS.md). No separate group API is planned.

| Module | Responsibility and expected behavior | Public interface | Assignment | Depends on |
|---|---|---|---|---|
| [protocols/mqtt](mqtt/README.md) | map subscriptions and publications to envelopes | `publish(topic, message) → receipt` | [WP08](../docs/work-packages/WP08.md) | WP03, WP06 |
| [protocols/coap](coap/README.md) | map constrained resource exchanges and retries | `request(resource, message) → response` | [WP08](../docs/work-packages/WP08.md) | WP03, WP06 |
| [protocols/http](http/README.md) | map HTTP resources and status codes | `exchange(request) → response` | [WP08](../docs/work-packages/WP08.md) | WP03, WP06 |
| [protocols/modbus](modbus/README.md) | translate register widths and byte order | `decode(registers, map) → values` | [WP08](../docs/work-packages/WP08.md) | WP03, WP06 |
| [protocols/opc-ua](opc-ua/README.md) | translate typed node updates and quality | `observe(node) → stream` | [WP08](../docs/work-packages/WP08.md) | WP03, WP06 |

Deliver individual modules with fixtures and an integration report. Accept the group when each linked assignment passes its component criteria and an independent team reproduces the combined scenario.
