# Dependency-driven roadmap

Milestones are integration gates. A package can contribute a minimal slice first. Full package acceptance may follow later.

| Phase | Prerequisites and sequence | Demonstrator and exit gate |
|---|---|---|
| 1 · Foundation | WP03 descriptors → WP01 scheduler and WP02 editor → WP04/05 devices and WP06 basic forwarding → WP08 MQTT → WP11 rules and WP12 traces → WP15 saved home and WP14 manual pilot | [Hybrid smart home](RELEASE.md). Reload graph without lost edges, repeat seeded baseline twice and complete a physical substitution with zero physical commands |
| 2 · Platform expansion | Stable phase 1 contracts → advanced WP06 routing and WP07 radio, WP08 CoAP/HTTP/Modbus/OPC UA, WP09 programmable controllers, WP10 environment → WP15 city and industry fixtures | Compare two coverage profiles for street lighting and close a factory cooling loop. Pass protocol fixture sets, reproduce both seeded traces and meet WP10 reference tolerance |
| 3 · Advanced hybrid experimentation | Apply WP13 resilience suite, WP16 enrollment → WP17 bridge → WP18 clock grants → WP19 twins, WP20 emulation, WP21 HIL and WP22 replay → WP23 coordination | Run virtual, physical and mixed inventories under authorization. Demonstrate stale twin detection, reversible link loss, ten safe cutoffs, offline replay without writes and complete cleanup after three faults |

Baseline safety is mandatory in every phase. WP14 owns the paired experiment, then reuses WP17 for production of normalized events. WP15 owns shared scenario format and fixtures. WP23 owns execution coordination. See [dependencies](work-packages/README.md) for parallel work.

## Early integration slice

Before the phase-one demo, agree on [contracts](contracts/README.md), prepare SP-WP03-04 fixtures, use SP-WP15-01 for graph import, SP-WP01-03 for local lifecycle and SP-WP18-01 for clock mapping. Phase three extends these capabilities. Follow the [independent acceptance rules](INTEGRATION_RULES.md).
