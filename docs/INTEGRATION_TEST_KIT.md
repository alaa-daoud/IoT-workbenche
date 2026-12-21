# Integration Test Kit · proposed

[SP-WP03-04](student-projects/WP03/SP-WP03-04.md) owns the foundational kit and generic conformance reports. WP15 owns complete scenario regression datasets. WP03 model validators own schema semantics. The kit consumes those definitions. No mock services or executable tests are shipped here.

## Independent use

1. Pin the [contract registry](contracts/README.md) revision and copy references to the valid component definition and the [sampling cases](../integration-kit/fixtures/sampling.json). Preserve the expected rejection.
2. Select local doubles from the [boundary inventory](../integration-kit/mocks/README.md). If a double is unavailable, supply a project-local deterministic table with matching requests, replies and failure cases. Reset counters and time between trials.
3. Feed the [reference scenario](../integration-kit/examples/home.json) or a minimal project-specific equivalent through the student module. Compare the transcript with the declared expectation and rerun after reset. Include a bad profile, an incompatible endpoint and a missing provider.
4. Publish sanitized cases and a [report](../integration-kit/validators/README.md) under [IR01–IR20](INTEGRATION_RULES.md). Record the actual origin of observations. Keep absent live provider checks pending.

## Kit acceptance

All ten schema pairs must classify correctly. The registry double returns only requested pins. Clock grants never regress. Test duplicate event delivery, missing transport receipt and denied physical write with no external I/O. Detect a reordered sequence even if values match. A second team must reproduce the results from saved cases without a network or another team's implementation.
