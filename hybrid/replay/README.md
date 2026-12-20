# hybrid/replay

**Status** · Proposed, awaiting student implementation under [WP22 — Physical data recording and replay](../../docs/work-packages/WP22.md).

**Purpose** · Replay observations without repeating physical effects.

**Responsibilities and expected behavior** · Capture normalized traces with provenance and replay offline. Reject invalid input with a diagnostic before changing state.

**Public contract** · `replay(recording, clock) → stream` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP12, WP17, WP18. Coordinate sibling interfaces within WP22.

**Deliverables** · Student implementation, a documented example of `replay`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — preserve IDs and order for 100 observations with zero outbound writes and detect truncation.
