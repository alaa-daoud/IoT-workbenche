# Components module group

Proposed, awaiting student implementation. Coordinate the following responsibilities through the [common contracts](../docs/INTERFACE_CONTRACTS.md). No separate group API is planned.

| Module | Responsibility and expected behavior | Public interface | Assignment | Depends on |
|---|---|---|---|---|
| [components/sensors](sensors/README.md) | emit temperature and motion samples from seeded inputs | `sample(tick) → observation` | [WP04](../docs/work-packages/WP04.md) | WP01, WP03 |
| [components/actuators](actuators/README.md) | model virtual lights and fans with range checks | `apply(command) → state` | [WP05](../docs/work-packages/WP05.md) | WP01, WP03 |
| [components/controllers](controllers/README.md) | host bounded logic and optional emulated firmware behind controller ports | `step(inputs, budget) → outputs` | [WP09](../docs/work-packages/WP09.md) | WP01, WP03 |

Deliver individual modules with fixtures and an integration report. Accept the group when each linked assignment passes its component criteria and an independent team reproduces the combined scenario.
