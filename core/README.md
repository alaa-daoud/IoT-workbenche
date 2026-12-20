# Core module group

Proposed, awaiting student implementation. Coordinate the following responsibilities through the [common contracts](../docs/INTERFACE_CONTRACTS.md). No separate group API is planned.

| Module | Responsibility and expected behavior | Public interface | Assignment | Depends on |
|---|---|---|---|---|
| [core/simulation-engine](simulation-engine/README.md) | advance virtual time and pause at the horizon | `advance(until) → tick` | [WP01](../docs/work-packages/WP01.md) | WP03 |
| [core/event-manager](event-manager/README.md) | queue events by tick, priority and sequence and cancel pending tickets | `schedule(event) → ticket` | [WP01](../docs/work-packages/WP01.md) | WP03 |
| [core/component-registry](component-registry/README.md) | index validated manifests and reject collisions | `resolve(type, version) → manifest` | [WP03](../docs/work-packages/WP03.md) | none |

Deliver individual modules with fixtures and an integration report. Accept the group when each linked assignment passes its component criteria and an independent team reproduces the combined scenario.
