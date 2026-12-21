# Hybrid experimentation policy proposal

## Execution dimensions

| Concept | Meaning | Boundary |
|---|---|---|
| Simulation | Execute an abstract model with explicit assumptions | Accuracy depends on validation against a reference |
| Emulation | Run firmware or traffic against a substitute machine or network interface | Peripheral and timing coverage must be measured |
| Physical execution | Acquire or actuate real equipment under a lease | Wall time and side effects cannot be rolled back |
| Digital twin synchronization | Reconcile a representation with reported physical state | Orthogonal to execution mode. Desired state is never confirmation |

Assign each node simulated, emulated or physical mode in a run overlay. All-virtual runs use no physical nodes. All-physical runs bind every experimental node to equipment while observation services remain external. Mixed runs cross at an explicit bridge. Record actual network segments separately. Hardware-in-the-loop closes a feedback path through real equipment under timing and safety constraints.

## Provisioning and substitution

1. Discover candidates passively or add an inventory reference manually. Quarantine unknown identities. Verify ownership, firmware, supported schemas, calibration, transport and allowed operations.
2. Match type version, direction, payload, units, range, sample period, timing uncertainty, quality and permissions. Require explicit validated conversions. Reject ambiguous matches and absent capabilities.
3. Auto-provision only preapproved profiles under policy. For manual overrides record the operator role, effective settings and expiry. Acquire exclusive output leases. Keep credentials external.
4. Bind the logical port through the protocol adapter and bridge. Preserve identity and provenance. Stop before exchanging providers. Verify unchanged graph and rule digests and repeat preflight.
5. For twins, track source revision, observation age, desired revision and divergence. Quarantine conflicting updates and resynchronize from reported state after reconnect. Never replay pending commands automatically.

## Time and evidence

Record tick duration, wall epoch, clock offset estimate and error bound. Map elapsed monotonic time to ticks at the chosen rate. In a live loop permit at most real-time progression and grant only horizons supported by the slowest required participant. Buffer out-of-order input within a declared window. Quarantine late observations without rewriting history. Pause and disarm on exceeded drift, lost heartbeat or unknown uncertainty in a safety-critical path.

Capture raw observations where authorized, normalized envelopes, clock mappings, decisions, adapter versions, loss markers and seeds. Replay in an isolated virtual run with outbound hardware routes disabled. Compare logical traces and report deviations. Physical measurements need not repeat exactly.

## Failure containment

Default to read-only. Require explicit lab authorization, bounded commands, independent watchdog, local emergency stop and a verified safe state before enabling any physical write. On disconnect revoke authority, expire queued commands and rely on a local cutoff independent of the bridge. Require manual rearming. Confine network emulation and reversible fault profiles to isolated test links with automatic cleanup. Never impair a physical safety channel.

The [binding](contracts/PROVIDER_BINDING_CONTRACT.md), [runtime](contracts/RUNTIME_CONTRACT.md) and [network](contracts/NETWORK_CONTRACT.md) contracts specify the minimum early interfaces. Apply [IR13 and IR17](INTEGRATION_RULES.md) for all modes.
