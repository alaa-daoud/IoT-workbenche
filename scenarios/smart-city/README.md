# scenarios/smart-city

**Status** · Proposed, awaiting student implementation under [WP15 — Scenario management and integration testing](../../docs/work-packages/WP15.md).

**Purpose** · Package portable scenarios with explicit run provenance.

**Responsibilities and expected behavior** · Compose street sensing and lighting. Reject invalid input with a diagnostic before changing state.

**Public contract** · `city(profile) → scenario` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP02, WP06, WP11, WP12. Coordinate sibling interfaces within WP15.

**Deliverables** · Student implementation, a documented example of `city`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — reload three scenario families with unchanged semantic hashes and reject one missing plugin.
