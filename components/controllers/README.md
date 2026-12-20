# components/controllers

**Status** · Proposed, awaiting student implementation under [WP09 — Virtual controllers and embedded system emulation](../../docs/work-packages/WP09.md).

**Purpose** · Distinguish a behavioral controller from a firmware emulator.

**Responsibilities and expected behavior** · Host bounded logic and optional emulated firmware behind controller ports. Reject invalid input with a diagnostic before changing state.

**Public contract** · `step(inputs, budget) → outputs` under the [shared contracts](../../docs/INTERFACE_CONTRACTS.md).

**Dependencies** · WP01, WP03. Coordinate sibling interfaces within WP09.

**Deliverables** · Student implementation, a documented example of `step`, success and failure fixtures, and integration evidence.

**Acceptance** · Verify both fixture outcomes and demonstrate this module's contribution to the package target — match a reference trace for six pulses and reset counters to zero.
