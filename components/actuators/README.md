# components/actuators

**Status** · Proposed, awaiting student implementation under [WP05 — Virtual actuators](../../docs/work-packages/WP05.md).

**Purpose** · Expose commanded and observed output separately.

**Responsibilities and expected behavior** · Model virtual lights and fans with range checks. Reject invalid input with a diagnostic before changing state.

**Public contract** · `apply(command) → state` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP01, WP03. Coordinate sibling interfaces within WP05.

**Deliverables** · Student implementation, a documented example of `apply`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — confirm both state transitions and reject demands of −1 and 101 percent.
