# hybrid/bridge

**Status** · Proposed, awaiting student implementation under [WP17 — Physical–virtual interoperability bridge](../../docs/work-packages/WP17.md).

**Purpose** · Map physical endpoints without leaking transport details into rules.

**Responsibilities and expected behavior** · Normalize device payloads and route authorized outbound commands. Reject invalid input with a diagnostic before changing state.

**Public contract** · `translate(binding, message) → event` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP08, WP16. Coordinate sibling interfaces within WP17.

**Deliverables** · Student implementation, a documented example of `translate`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — map 20 unique readings once each despite five duplicates and flag incompatible units.
