# network/wireless

**Status** · Proposed, awaiting student implementation under [WP07 — Wireless communications](../../docs/work-packages/WP07.md).

**Purpose** · Represent distance and interference with stated assumptions.

**Responsibilities and expected behavior** · Compute radio delivery and delay from a selected channel model. Reject invalid input with a diagnostic before changing state.

**Public contract** · `transmit(frame, context) → outcome` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP06. Coordinate sibling interfaces within WP07.

**Deliverables** · Student implementation, a documented example of `transmit`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — reproduce all outcomes for 100 seeded transmissions and demonstrate the configured cutoff.
