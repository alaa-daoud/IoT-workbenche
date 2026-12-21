# Architecture decision records

No decision has been ratified. Propose a numbered file such as `0001-clock-policy.md`. Include status, owner role, context, constraints, options, evidence, decision, consequences, migration and superseded records. Move from proposed to accepted or rejected after supervisor and affected team review. Supersede accepted records without rewriting their history.

| Open decision | Assumption and risk | Evidence to request |
|---|---|---|
| Runtime and plugin isolation | Trusted student plugins could still stall execution | Compare process isolation and bounded callbacks |
| Time coordination | Wall jitter may exceed device deadlines | Measure uncertainty and missed grants under load |
| Profile compatibility | Matching units may hide calibration differences | Compare board profiles against a reference instrument |
| Model fidelity | Radio and thermal models may mislead outside calibration | Publish error bounds and validity regions |
| Storage and privacy | Long traces could expose occupancy | Approve retention, redaction and access rules |
| Hardware authority | Lab inventory and cutoff equipment may be unavailable | Verify inventory, safe limits and independent interlocks |
| Governance | Ownership and redistribution rights vary by institution | Obtain supervisor and institutional licensing review |

- [0001 · Component types, instances and execution bindings](0001.md) — proposed

- [0002 · Structured ports and compatibility](0002.md) — proposed

- [0003 · Multi-layer topology](0003.md) — proposed

- [0004 · Simulation and wall-clock semantics](0004.md) — proposed

- [0005 · Network simulation and physical transport boundaries](0005.md) — proposed

- [0006 · Shared platform service ownership](0006.md) — proposed

- [0007 · Automatic and manual configuration](0007.md) — proposed

- [0008 · Minimal hybrid experimentation](0008.md) — proposed

- [0009 · Initial technology stack](0009.md) — proposed

- [0010 · Plugin isolation and trust](0010.md) — proposed

- [0011 · Experiment manifests and reproducibility](0011.md) — proposed

- [0012 · Independent testing and integration](0012.md) — proposed
