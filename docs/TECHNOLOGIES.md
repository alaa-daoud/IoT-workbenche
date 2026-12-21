# Candidate technology assessment

Use the [integration rules](INTEGRATION_RULES.md) and distinguish [module assessment](STUDENT_PROJECT_GUIDELINES.md) from platform release gates.

No stack is mandated or installed. Compare a minimal prototype against its alternative on the same fixtures, measuring setup effort, timing, memory, portability and licensing obligations. Require an ADR before adoption.

| Candidate | Potential role | Advantage | Limitation | Alternative |
|---|---|---|---|---|
| Python | Models and scripting | Broad scientific ecosystem | Interpreter overhead | Julia |
| FastAPI | Control service | Typed API documentation | Async boundary complexity | Flask |
| SimPy | Virtual processes | Explicit simulation clock | Hybrid pacing needs coordination | Custom priority queue |
| React | Workbench views | Composable UI | State management costs | Vue |
| TypeScript | Editor contracts | Static checks | Runtime validation still needed | JavaScript with schema checks |
| React Flow | Node editor | Reusable graph interactions | Large graph rendering cost | Cytoscape.js |
| JSON | Scenario exchange | Portable and readable | No native units | CBOR |
| JSON Schema | Profile validation | Declarative constraints | Cross-node semantics need extra checks | Pydantic |
| Eclipse Mosquitto | MQTT lab broker | Small operational footprint | Requires ACL configuration | EMQX |
| Node-RED | Rule experiments | Visual flows | External clock semantics | Restricted rule language |
| WebSockets | Live charts | Bidirectional updates | Reconnect and buffering logic | Server-sent events |
| Mininet | Network emulation | Real host stack | Linux privileges and isolation | Container network labs |
| ns-3 | Radio simulation | Detailed channel models | Calibration and coupling effort | OMNeT++ |
| Renode | Firmware emulation | Repeatable virtual machines | Board support varies | QEMU |
| Eclipse SUMO | City mobility | Traffic scenarios | Map and time coupling effort | Recorded mobility traces |
| Eclipse Ditto | Twin state | Structured device representations | Service overhead | Versioned state store |
| W3C Web of Things | Capability descriptions | Standard vocabulary | Local profiles still needed | Custom descriptors |
| HELICS | Clock federation | Coordinated time grants | Integration complexity | Single coordinator |
| FMI/FMU | Exchange physical models | Tool-independent boundary | Solver and binary compatibility | Native equations |
| Docker | Package services | Repeatable user space | Host device access concerns | Podman |
| Docker Compose | Local lab stack | Explicit service topology | Limited distributed scheduling | Native service manager |
| Pytest | Fixture-based tests | Parameterization | Python-specific | unittest |
| GitHub Actions | Offline CI | Pull request feedback | Runner trust and quotas | Local CI runner |
