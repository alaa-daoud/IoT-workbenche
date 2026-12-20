# monitoring

**Status** · Proposed, awaiting student implementation under [WP12 — Runtime monitoring and visualization](../docs/work-packages/WP12.md).

**Purpose** · Show causal history without blocking simulation.

**Responsibilities and expected behavior** · Project events into charts, metrics and gap indicators. Reject invalid input with a diagnostic before changing state.

**Public contract** · `subscribe(filter) → stream` under the [shared contracts](../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP01, WP03. Coordinate sibling interfaces within WP12.

**Deliverables** · Student implementation, a documented example of `subscribe`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — display 100 ordered samples under nominal load and flag a deliberately missing sequence.
