# hybrid/device-manager

**Status** · Proposed, awaiting student implementation under [WP16 — Physical device discovery and provisioning](../../docs/work-packages/WP16.md).

**Purpose** · Separate discovery from trust and enrollment.

**Responsibilities and expected behavior** · Discover, register and provision approved devices manually or automatically. Reject invalid input with a diagnostic before changing state.

**Public contract** · `provision(candidate, policy) → binding` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP03, WP13. Coordinate sibling interfaces within WP16.

**Deliverables** · Student implementation, a documented example of `provision`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — register one approved identity once after two scans and quarantine the other.
