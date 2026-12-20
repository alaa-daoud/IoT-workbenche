# tests

**Status** · Proposed, awaiting student implementation under [WP15 — Scenario management and integration testing](../docs/work-packages/WP15.md).

**Purpose** · Package portable scenarios with explicit run provenance.

**Responsibilities and expected behavior** · Maintain shared integration fixtures and regression checks. Reject invalid input with a diagnostic before changing state.

**Public contract** · `verify(scenario, oracle) → report` under the [shared contracts](../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP02, WP06, WP11, WP12. Coordinate sibling interfaces within WP15.

**Deliverables** · Student implementation, a documented example of `verify`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — reload three scenario families with unchanged semantic hashes and reject one missing plugin.
