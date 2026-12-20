# sdk/component-model

**Status** · Proposed, awaiting student implementation under [WP03 — Component SDK and registry](../../docs/work-packages/WP03.md).

**Purpose** · Resolve compatible plugins without executing untrusted descriptors.

**Responsibilities and expected behavior** · Define versioned descriptors and profile constraints. Reject invalid input with a diagnostic before changing state.

**Public contract** · `validate(descriptor) → issues` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · Initial SDK design review. Coordinate sibling interfaces within WP03.

**Deliverables** · Student implementation, a documented example of `validate`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — resolve both exact versions and reject duplicate keys and one malformed port.
