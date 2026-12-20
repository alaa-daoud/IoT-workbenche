# Scenarios module group

Proposed, awaiting student implementation. Coordinate the following responsibilities through the [common contracts](../docs/INTERFACE_CONTRACTS.md). No separate group API is planned.

| Module | Responsibility and expected behavior | Public interface | Assignment | Depends on |
|---|---|---|---|---|
| [scenarios/hybrid](hybrid/README.md) | assemble a manually bound read-only pilot and document the swap | `compare(runA, runB) → report` | [WP14](../docs/work-packages/WP14.md) | WP04, WP05, WP06, WP08, WP11, WP12 |
| [scenarios/smart-home](smart-home/README.md) | specify the baseline domestic fixture | `home(profile) → scenario` | [WP15](../docs/work-packages/WP15.md) | WP02, WP06, WP11, WP12 |
| [scenarios/smart-city](smart-city/README.md) | compose street sensing and lighting | `city(profile) → scenario` | [WP15](../docs/work-packages/WP15.md) | WP02, WP06, WP11, WP12 |
| [scenarios/smart-industry](smart-industry/README.md) | compose a monitored production cell | `plant(profile) → scenario` | [WP15](../docs/work-packages/WP15.md) | WP02, WP06, WP11, WP12 |

Deliver individual modules with fixtures and an integration report. Accept the group when each linked assignment passes its component criteria and an independent team reproduces the combined scenario.
