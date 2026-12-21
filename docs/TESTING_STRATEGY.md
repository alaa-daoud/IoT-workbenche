# Proposed validation strategy

Use the [integration rules](INTEGRATION_RULES.md) and distinguish [module assessment](STUDENT_PROJECT_GUIDELINES.md) from platform release gates.

Each team supplies expected results before running its experiment. A reviewer repeats the demonstration from a clean scenario import.

| Level | Fixture and oracle | Required evidence |
|---|---|---|
| Unit | Valid and invalid boundary inputs, reset and duplicate calls | State before and after each operation |
| Contract | Versioned producer and consumer examples, wrong units and incompatible majors | Both parties agree on acceptance and diagnostic codes |
| Integration | Seeded graph from editor through registry, rules and monitor | Ordered event IDs, graph digest and final states |
| Hybrid | [Paired home trial](RELEASE.md) and authorized disconnect | Source identity, timing uncertainty, safe state and write count |
| Resilience | Isolated missing messages, partial startup and expired leases | Gap markers, denial records and restored resources |
| Research | Independent analytical or measured reference under declared conditions | Error distribution, sample count and validity limits |

Record revision, configuration, dependency versions, hardware profile, calibration, seed, clock policy, workload, expected and actual outcomes. Distinguish passed, failed, skipped and unavailable checks. Keep sensitive raw data in approved lab storage. Simulator agreement on synthetic fixtures alone cannot establish physical accuracy.

Future CI should run offline unit, contract and integration checks on pull requests. Reserve physical trials for supervised lab sessions with independent safety approval. A skipped lab test leaves its release gate open.
