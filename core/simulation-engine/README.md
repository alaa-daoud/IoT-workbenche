# core/simulation-engine

**Status** · Proposed, awaiting student implementation under [WP01 — Core simulation engine](../../docs/work-packages/WP01.md).

**Purpose** · Order simultaneous events across repeat runs.

**Responsibilities and expected behavior** · Advance virtual time and pause at the horizon. Reject invalid input with a diagnostic before changing state.

**Public contract** · `advance(until) → tick` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP03. Coordinate sibling interfaces within WP01.

**Deliverables** · Student implementation, a documented example of `advance`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — 100 seeded runs yield identical event IDs in order and zero past deliveries.
