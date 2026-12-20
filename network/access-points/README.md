# network/access-points

**Status** · Proposed, awaiting student implementation under [WP06 — Network infrastructure](../../docs/work-packages/WP06.md).

**Purpose** · Separate forwarding decisions from application protocols.

**Responsibilities and expected behavior** · Manage association and uplink forwarding. Reject invalid input with a diagnostic before changing state.

**Public contract** · `associate(station) → link` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP01, WP03. Coordinate sibling interfaces within WP06.

**Deliverables** · Student implementation, a documented example of `associate`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — deliver ten addressed packets once each on a lossless path and drop an unknown route.
