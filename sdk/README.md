# Sdk module group

Proposed, awaiting student implementation. Coordinate the following responsibilities through the [common contracts](../docs/INTERFACE_CONTRACTS.md). No separate group API is planned.

| Module | Responsibility and expected behavior | Public interface | Assignment | Depends on |
|---|---|---|---|---|
| [sdk/component-model](component-model/README.md) | define versioned descriptors and profile constraints | `validate(descriptor) → issues` | [WP03](../docs/work-packages/WP03.md) | none |
| [sdk/interfaces](interfaces/README.md) | specify lifecycle and typed port compatibility | `check(portA, portB) → verdict` | [WP03](../docs/work-packages/WP03.md) | none |
| [sdk/plugin-api](plugin-api/README.md) | define plugin discovery and activation boundaries | `describe(plugin) → manifest` | [WP03](../docs/work-packages/WP03.md) | none |

Deliver individual modules with fixtures and an integration report. Accept the group when each linked assignment passes its component criteria and an independent team reproduces the combined scenario.
