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
