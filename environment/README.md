# environment

**Status** · Proposed, awaiting student implementation under [WP10 — Physical environment simulator](../docs/work-packages/WP10.md).

**Purpose** · Close a causal loop between cooling and sensing.

**Responsibilities and expected behavior** · Advance environmental fields and expose values to sensors. Reject invalid input with a diagnostic before changing state.

**Public contract** · `evolve(state, effects, dt) → state` under the [shared contracts](../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP01, WP04, WP05. Coordinate sibling interfaces within WP10.

**Deliverables** · Student implementation, a documented example of `evolve`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — match a declared linear reference within 0.01 °C over ten steps and report step size.
