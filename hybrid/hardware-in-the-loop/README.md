# hybrid/hardware-in-the-loop

**Status** · Proposed, awaiting student implementation under [WP21 — Hardware-in-the-loop experimentation](../../docs/work-packages/WP21.md).

**Purpose** · Bound physical output independently of software availability.

**Responsibilities and expected behavior** · Gate bench I/O with interlocks and an independent cutoff. Reject invalid input with a diagnostic before changing state.

**Public contract** · `arm(permit, bounds) → lease` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP13, WP17, WP18. Coordinate sibling interfaces within WP21.

**Deliverables** · Student implementation, a documented example of `arm`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — reach verified safe state within the approved watchdog bound in ten trials including link loss.
