# Proposed interface contracts

Language-neutral signatures describe obligations only. Package briefs name specialized operations. Every result carries either a value or a structured error. Control requests include run ID, request ID, principal and deadline. Duplicate requests with the same body return the original result within a declared retention window. Reject conflicting reuse.

| Operation | Preconditions and outcome |
|---|---|
| configure(profile, overrides) | New or stopped. Stage merged settings without I/O |
| validate(descriptor, context) | Pure check returning field issues, compatibility and effective configuration |
| initialize(context) | Validated. Reserve resources atomically or release partial acquisitions |
| start(clock) | Ready. Begin processing on the run barrier |
| stop(reason) | Running or faulted. Disarm, drain and enter stopped. Repetition is safe |
| reset(seed) | Stopped. Clear transient model state and return to configured. Never reset hardware implicitly |
| dispose() | Inactive. Release handles and enter terminal state, idempotently |
| handleEvent(event) | Running. Return state changes and scheduled effects |
| sendMessage(port, envelope) | Check direction, schema and authority. Return transport receipt only |
| receiveMessage(port, envelope) | Validate source, freshness and duplicate key before event submission |
| getState(revision) | Return immutable observable snapshot and revision or stale revision error |
| getMetrics(window) | Return timestamped counters, units and missing intervals |

## Data plane

An envelope requires schema version, run ID, event ID, logical source and port, kind, typed payload, unit, quality, clock ID, tick and correlation ID. Include parent ID for derived events. Preserve physical source time, ingress time and uncertainty when available. Commands also require expiry and target. A receipt does not establish physical effect. Require independent state confirmation for that conclusion.

See the [canonical event record](contracts/EVENT_CONTRACT.md).

Use (run, source, id) for deduplication. Order accepted events by ascending (tick, numeric priority, insertion sequence). Persist sequence at single-writer ingress. Within a tick, process the minimum pending key after each callback. Reject past virtual ticks. Bound queues and same-tick work per run. Overflow faults control paths and marks telemetry gaps. Never retry expired commands.

## Control plane

Scenario export separates graph, layouts, rules, version pins and binding overlays. Resolve exact plugin versions at preflight. Compare graph and rules separately using the same recorded canonical JSON encoding and digest algorithm. A run receipt identifies the manifest, clock policy, seed, provider versions and evidence location.

Errors include code, field path, logical ID, retryability and a sanitized diagnostic. Distinguish invalid configuration, incompatible port, unavailable provider, unauthorized action, missed deadline and internal fault. Retry transient reads within a bounded budget. Faulted providers stop accepting commands and require review before restart.

Use semantic versions for contracts independently of releases. Optional additive fields require a minor bump, incompatible semantics a major bump and clarifications a patch. Reject unsupported majors and unknown required features. Preserve old fixtures for migration tests.

The [contract registry](contracts/README.md) governs record shapes. Treat these operations as service semantics. Apply [mandatory rules](INTEGRATION_RULES.md) to all providers.
