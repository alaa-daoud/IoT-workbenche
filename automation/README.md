# automation

**Status** · Proposed, awaiting student implementation under [WP11 — IoT application and automation engine](../docs/work-packages/WP11.md).

**Purpose** · Express policy independently of sensor origin.

**Responsibilities and expected behavior** · Evaluate bounded rules over logical IDs and suppress duplicates. Reject invalid input with a diagnostic before changing state.

**Public contract** · `evaluate(rule, event) → commands` under the [shared contracts](../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP03, WP04, WP05. Coordinate sibling interfaces within WP11.

**Deliverables** · Student implementation, a documented example of `evaluate`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — inputs 25,29,27,25 produce exactly one on and one off command from off.
