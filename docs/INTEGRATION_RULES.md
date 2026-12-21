# Mandatory integration rules

MUST is required, SHOULD indicates a recommended practice with a documented exception and MAY permits an option. Teams SHOULD reuse [kit fixtures](INTEGRATION_TEST_KIT.md) and MAY supply equivalent local doubles. Use [shared contracts](contracts/README.md). For inapplicable evidence explain why in the review. Unavailable peer software never waives standalone verification.

## IR01 — Compliance with the Common IoT Component Model.

Teams MUST keep type, instance, binding and state separate to preserve logical identity.

- Verification — Swap a compatible provider.
- Pull request evidence — Unchanged graph digest.

## IR02 — Compliance with documented and versioned public interfaces.

Teams MUST pin all exposed operations and schema versions to prevent silent drift.

- Verification — Check producer and consumer fixtures.
- Pull request evidence — Version table and results.

## IR03 — No dependency on another team's private implementation.

Teams MUST use only public boundaries to allow independent cohorts.

- Verification — Inspect imports and build in isolation.
- Pull request evidence — Dependency map.

## IR04 — Mock implementations for unavailable dependencies.

Teams MUST supply deterministic local doubles for each missing service to avoid blocked development.

- Verification — Remove live endpoints and inject failure.
- Pull request evidence — Fixture inventory and diagnostics.

## IR05 — Standalone execution and demonstration.

Teams MUST provide an offline launch and demo procedure to make evaluation independent.

- Verification — Repeat in a clean environment.
- Pull request evidence — Commands and transcript.

## IR06 — Automated unit and contract tests.

Teams MUST automate unit and contract checks to catch regressions.

- Verification — Run positive and negative cases.
- Pull request evidence — Case names and outcomes.

## IR07 — Standardized configuration schemas.

Teams MUST validate effective settings before applying them to prevent invalid state.

- Verification — Submit an out-of-range override.
- Pull request evidence — Schema and rejection record.

## IR08 — Standardized runtime event and message formats.

Teams MUST use the canonical event envelope and typed payloads to correlate traces.

- Verification — Check ordering and duplicate handling.
- Pull request evidence — Sample trace and validation report.

## IR09 — Common error handling and diagnostics.

Teams MUST return sanitized codes, field paths and retry status to support recovery.

- Verification — Trigger malformed input.
- Pull request evidence — Redacted error record.

## IR10 — Explicit external dependency declarations.

Teams MUST declare versions, origins, licenses and runtime needs to allow reproducible review.

- Verification — Compare inventory with imports.
- Pull request evidence — Dependency inventory.

## IR11 — Supervisor approval for shared interface modifications.

Teams MUST obtain supervisor sign-off before changing shared contracts to protect parallel projects.

- Verification — Inspect linked decision and consumer review.
- Pull request evidence — Approval reference.

## IR12 — Reviewed pull requests for all contributions.

Teams MUST use reviewed pull requests even for documentation to retain accountability.

- Verification — Confirm independent review before merge.
- Pull request evidence — Issue and review links.

## IR13 — Hybrid experimentation, cybersecurity and physical safety compliance.

Teams MUST default to isolated read-only operation and require approved binding and independent cutoff for actuation to protect people and equipment.

- Verification — Exercise denial and disconnect with doubles first.
- Pull request evidence — Safety checklist and authorization status.

## IR14 — Reproducible demonstration scenarios.

Teams MUST pin scenarios, seeds, clock policy and expected outputs to enable repetition.

- Verification — Replay twice from reset.
- Pull request evidence — Manifest and trace comparison.

## IR15 — Technical documentation and handover.

Teams MUST document setup, teardown, ownership and gaps to support successors.

- Verification — Follow the guide in a clean checkout.
- Pull request evidence — Handover notes and reproduction log.

## IR16 — Backward compatibility or documented migration.

Teams MUST preserve supported behavior or provide a versioned migration to avoid breaking consumers.

- Verification — Exercise prior fixtures.
- Pull request evidence — Compatibility matrix or migration example.

## IR17 — Separation of simulated, emulated and physical observations.

Teams MUST tag original execution mode and replay separately to avoid false physical claims.

- Verification — Mix three origins in one trace.
- Pull request evidence — Annotated observations.

## IR18 — Explicit model assumptions and fidelity limitations.

Teams MUST state assumptions, units, validity range and fidelity limits to bound research conclusions.

- Verification — Compare with a declared reference.
- Pull request evidence — Error table and limitations.

## IR19 — No credentials, private device identifiers or sensitive experimental data in GitHub.

Teams MUST exclude secrets, private identifiers and sensitive observations to prevent disclosure.

- Verification — Review staged content and attachments.
- Pull request evidence — Redaction confirmation using synthetic data.

## IR20 — Isolation of module-specific changes from shared platform contracts.

Teams MUST keep project changes inside allocated paths and separate shared proposals to avoid ownership collisions.

- Verification — Inspect changed paths.
- Pull request evidence — Scope list and any separate contract pr.
