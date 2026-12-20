# security

**Status** · Proposed, awaiting student implementation under [WP13 — IoT cybersecurity and resilience](../docs/work-packages/WP13.md).

**Purpose** · Enforce least privilege across shared labs.

**Responsibilities and expected behavior** · Define access policies, audit decisions and resilience checks. Reject invalid input with a diagnostic before changing state.

**Public contract** · `authorize(subject, action, target) → decision` under the [shared contracts](../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP03, WP08. Coordinate sibling interfaces within WP13.

**Deliverables** · Student implementation, a documented example of `authorize`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — deny every write in a ten-case observer matrix and log decisions without secrets.
