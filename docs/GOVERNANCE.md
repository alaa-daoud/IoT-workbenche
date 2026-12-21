# Academic governance proposal

The personal repository remains the shared integration point. Each cohort inherits the same contracts and decision history.

| Role | Accountability |
|---|---|
| Student group | Own one student project, negotiate fixtures with consumers, maintain issues, provide evidence and teach the successor team |
| Supervisor | Approve allocation, scope, research ethics, safety, licensing, architectural changes and release gates |
| Integration lead | Maintain the dependency matrix, coordinate versions, repeat cross-team tests and report regressions |
| Consumer reviewer | Verify compatibility using an independent fixture and review migration impact |

At allocation, agree on a minimal integrated path and identify blocked dependencies. At each integration checkpoint review failures before extending scope. Escalate contested interfaces through an ADR with competing examples. Supervisors decide unresolved conflicts. Only authorized maintainers merge after review.

## Current allocation policy

Assign individual [student projects](student-projects/README.md) within parent packages. Use the [proposed independent assessment](STUDENT_PROJECT_GUIDELINES.md) and [mandatory rules](INTEGRATION_RULES.md). A contract-compliant team incurs no penalty for absent peers. Integration leads track platform readiness separately.

## Historical evaluation proposal (superseded for student grading)

| Evidence | Weight |
|---|---|
| Integrated demonstration with upstream and downstream teams | 35% |
| Correctness, contract compatibility and negative tests | 20% |
| Reproducible experiments and critical analysis | 15% |
| Documentation and independent handover | 15% |
| Collaboration and peer review | 10% |
| Safety and data handling evidence | 5% |

Assess individual contributions through review records and a short oral defense. Unsafe work cannot enter the platform regardless of score. Document unavailable hardware separately from failed experiments. Agree on any alternative academic assessment with the supervisor while leaving hardware gates explicitly open.
