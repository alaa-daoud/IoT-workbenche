# hybrid/digital-twins

**Status** · Proposed, awaiting student implementation under [WP19 — Digital twin management](../../docs/work-packages/WP19.md).

**Purpose** · Track divergence between desired and reported device state.

**Responsibilities and expected behavior** · Maintain reported state, desired state and freshness. Reject invalid input with a diagnostic before changing state.

**Public contract** · `reconcile(snapshot, observation) → revision` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP16, WP17, WP18. Coordinate sibling interfaces within WP19.

**Deliverables** · Student implementation, a documented example of `reconcile`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — flag stale state within one configured timeout and ignore five older revisions after reconnect.
