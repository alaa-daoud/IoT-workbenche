# Frontend module group

Proposed, awaiting student implementation. Coordinate the following responsibilities through the [common contracts](../docs/INTERFACE_CONTRACTS.md). No separate group API is planned.

| Module | Responsibility and expected behavior | Public interface | Assignment | Depends on |
|---|---|---|---|---|
| [frontend/workspace](workspace/README.md) | place, connect and serialize logical nodes by drag and drop | `edit(graph, action) → graph` | [WP02](../docs/work-packages/WP02.md) | WP03 |
| [frontend/component-library](component-library/README.md) | search registry entries by capability | `browse(filter) → manifests` | [WP02](../docs/work-packages/WP02.md) | WP03 |
| [frontend/configuration-panel](configuration-panel/README.md) | show defaults and validate manual overrides | `preview(profile, overrides) → issues` | [WP02](../docs/work-packages/WP02.md) | WP03 |

Deliver individual modules with fixtures and an integration report. Accept the group when each linked assignment passes its component criteria and an independent team reproduces the combined scenario.
