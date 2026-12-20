# frontend/workspace

**Status** · Proposed, awaiting student implementation under [WP02 — Graphical IoT workbench](../../docs/work-packages/WP02.md).

**Purpose** · Keep layout independent of device bindings.

**Responsibilities and expected behavior** · Place, connect and serialize logical nodes by drag and drop. Reject invalid input with a diagnostic before changing state.

**Public contract** · `edit(graph, action) → graph` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP03. Coordinate sibling interfaces within WP02.

**Deliverables** · Student implementation, a documented example of `edit`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — save and reload ten nodes with all port IDs intact and reject two direction errors.
