# scenarios/hybrid

**Status** · Proposed, awaiting student implementation under [WP14 — Initial physical–virtual integration](../../docs/work-packages/WP14.md).

**Purpose** · Prove substitution before building automated provisioning.

**Responsibilities and expected behavior** · Assemble a manually bound read-only pilot and document the swap. Reject invalid input with a diagnostic before changing state.

**Public contract** · `compare(runA, runB) → report` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP04, WP05, WP06, WP08, WP11, WP12. Coordinate sibling interfaces within WP14.

**Deliverables** · Student implementation, a documented example of `compare`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — complete two runs with identical graph and rule hashes and zero physical writes.
