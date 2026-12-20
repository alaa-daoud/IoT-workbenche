# network/impairments

**Status** · Proposed, awaiting student implementation under [WP20 — Network emulation and fault injection](../../docs/work-packages/WP20.md).

**Purpose** · Apply reversible impairments inside an isolated test network.

**Responsibilities and expected behavior** · Scope delay, loss and partitions to disposable links and restore them. Reject invalid input with a diagnostic before changing state.

**Public contract** · `attach(link, profile) → lease` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP06, WP13, WP18. Coordinate sibling interfaces within WP20.

**Deliverables** · Student implementation, a documented example of `attach`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — drop exactly ten of 100 numbered frames and restore baseline forwarding on teardown.
