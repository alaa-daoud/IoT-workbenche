# Proposed requirements and traceability

Use the [integration rules](INTEGRATION_RULES.md) and distinguish [module assessment](STUDENT_PROJECT_GUIDELINES.md) from platform release gates.

Each row specifies a required outcome at the indicated maturity. Evaluate using the [validation plan](TESTING_STRATEGY.md).

| ID | Required behavior | Evidence | Lead | Phase |
|---|---|---|---|---|
| R01 | Register reusable typed plugins, select defaults and validate manual overrides | Reject invalid profiles before activation | WP03 | 1 |
| R02 | Drag, connect, configure and save components | Round-trip logical IDs and port edges | WP02 | 1 |
| R03 | Schedule reproducible virtual devices | Repeat seeded trace including ties | WP01, WP04, WP05 | 1 |
| R04 | Carry observations through a network and MQTT into rules and charts | Correlate source, decision and effect | WP06, WP08, WP11, WP12 | 1 |
| R05 | Substitute an authorized physical input without changing application logic | Paired home runs | WP14, WP15 | 1 |
| R06 | Support radio, additional protocols, programmable controllers and environmental feedback | City and factory reference traces | WP07–WP10 | 2 |
| R07 | Discover and provision approved equipment, normalize messages and align clocks | Reject unknown devices and flag stale data | WP16–WP18 | 3 |
| R08 | Reconcile twins and reproduce captured observations | Detect divergence and replay offline | WP19, WP22 | 3 |
| R09 | Isolate faults and bound bench outputs | Denial, cutoff and recovery records | WP13, WP20, WP21 | 3 |
| R10 | Coordinate all-virtual, all-physical and mixed component runs | Validate manifests and release leases on abort | WP23 | 3 |

Across phases, fail closed for hardware, retain versioned evidence, keep secrets out of scenarios and document latency, resource limits and model uncertainty. Safety applies from the first experiment.
