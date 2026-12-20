# protocols/coap

**Status** · Proposed, awaiting student implementation under [WP08 — IoT protocol adapters](../../docs/work-packages/WP08.md).

**Purpose** · Preserve payload semantics across protocol boundaries.

**Responsibilities and expected behavior** · Map constrained resource exchanges and retries. Reject invalid input with a diagnostic before changing state.

**Public contract** · `request(resource, message) → response` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP03, WP06. Coordinate sibling interfaces within WP08.

**Deliverables** · Student implementation, a documented example of `request`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — round-trip ten valid fixtures per selected adapter with units intact and reject all ten malformed fixtures.
