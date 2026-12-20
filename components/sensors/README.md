# components/sensors

**Status** · Proposed, awaiting student implementation under [WP04 — Virtual sensors](../../docs/work-packages/WP04.md).

**Purpose** · Generate repeatable observations with explicit units.

**Responsibilities and expected behavior** · Emit temperature and motion samples from seeded inputs. Reject invalid input with a diagnostic before changing state.

**Public contract** · `sample(tick) → observation` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP01, WP03. Coordinate sibling interfaces within WP04.

**Deliverables** · Student implementation, a documented example of `sample`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — same seed reproduces 60 readings and both motion edges exactly.
