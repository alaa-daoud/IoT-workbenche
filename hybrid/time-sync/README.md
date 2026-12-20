# hybrid/time-sync

**Status** · Proposed, awaiting student implementation under [WP18 — Hybrid time synchronization](../../docs/work-packages/WP18.md).

**Purpose** · Respect wall deadlines while advancing virtual time.

**Responsibilities and expected behavior** · Pace virtual time and classify late observations. Reject invalid input with a diagnostic before changing state.

**Public contract** · `align(timestamp, clock) → tick and uncertainty` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP01, WP17. Coordinate sibling interfaces within WP18.

**Deliverables** · Student implementation, a documented example of `align`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — classify all ten injected late samples and pause on a simulated drift limit breach.
