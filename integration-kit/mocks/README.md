# Proposed deterministic doubles

Each double exposes the [public boundary](../../docs/contracts/README.md) only. Reset to an empty history, tick zero and denied writes before each test.

| Boundary | Normal response | Negative fixture |
|---|---|---|
| Registry and configuration | Exact descriptor and merged profile | Unknown version or invalid override |
| Scheduler and clock | Ordered ticket and bounded horizon | Past tick |
| Bus | Per-source sequence and correlation | Duplicate ID or gap |
| Network transport | Receipt after fixed delay | Missing route |
| Protocol adapter | Topic and typed payload round trip | Unsupported encoding |
| Sensor and actuator | Scripted sample and virtual confirmation | Invalid quality or excessive demand |
| Physical device | Synthetic binding status and telemetry | Lost heartbeat or write denial |
| Environment | Fixed field sample per tick | Missing units |
| Scenario and manifest | Indexed graph, pins and run phase | Missing reference or start failure |

Never open a physical connection. Use an in-memory table for project-specific dependencies, keyed by operation and input with a predefined response and error.
