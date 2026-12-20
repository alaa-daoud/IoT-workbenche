# hybrid/orchestration

**Status** · Proposed, awaiting student implementation under [WP23 — Hybrid scenario orchestration](../../docs/work-packages/WP23.md).

**Purpose** · Recover consistently from partial run startup.

**Responsibilities and expected behavior** · Coordinate preflight, start barriers, rollback and teardown. Reject invalid input with a diagnostic before changing state.

**Public contract** · `launch(scenario, bindings) → run` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP14, WP15, WP18, WP19, WP20, WP21, WP22. Coordinate sibling interfaces within WP23.

**Deliverables** · Student implementation, a documented example of `launch`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — complete virtual, physical and mixed fixture runs and release all leases after three injected startup failures.
