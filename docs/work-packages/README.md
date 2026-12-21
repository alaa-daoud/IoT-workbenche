# Student work package catalogue

Read the [allocation rules](../GOVERNANCE.md) and [roadmap](../ROADMAP.md). Select [individual briefs](../student-projects/README.md) under the [integration rules](../INTEGRATION_RULES.md).

| Brief | Lead responsibility | Paths |
|---|---|---|
| [WP01](WP01.md) | Core simulation engine | core/simulation-engine, core/event-manager |
| [WP02](WP02.md) | Graphical IoT workbench | frontend/workspace, frontend/component-library, frontend/configuration-panel |
| [WP03](WP03.md) | Component SDK and registry | sdk/component-model, sdk/interfaces, sdk/plugin-api, core/component-registry |
| [WP04](WP04.md) | Virtual sensors | components/sensors |
| [WP05](WP05.md) | Virtual actuators | components/actuators |
| [WP06](WP06.md) | Network infrastructure | network/routers, network/switches, network/access-points, network/gateways |
| [WP07](WP07.md) | Wireless communications | network/wireless |
| [WP08](WP08.md) | IoT protocol adapters | protocols/mqtt, protocols/coap, protocols/http, protocols/modbus, protocols/opc-ua |
| [WP09](WP09.md) | Virtual controllers and embedded system emulation | components/controllers |
| [WP10](WP10.md) | Physical environment simulator | environment |
| [WP11](WP11.md) | IoT application and automation engine | automation |
| [WP12](WP12.md) | Runtime monitoring and visualization | monitoring |
| [WP13](WP13.md) | IoT cybersecurity and resilience | security |
| [WP14](WP14.md) | Initial physical–virtual integration | scenarios/hybrid |
| [WP15](WP15.md) | Scenario management and integration testing | scenarios/smart-home, scenarios/smart-city, scenarios/smart-industry, tests, deployment |
| [WP16](WP16.md) | Physical device discovery and provisioning | hybrid/device-manager |
| [WP17](WP17.md) | Physical–virtual interoperability bridge | hybrid/bridge |
| [WP18](WP18.md) | Hybrid time synchronization | hybrid/time-sync |
| [WP19](WP19.md) | Digital twin management | hybrid/digital-twins |
| [WP20](WP20.md) | Network emulation and fault injection | network/impairments |
| [WP21](WP21.md) | Hardware-in-the-loop experimentation | hybrid/hardware-in-the-loop |
| [WP22](WP22.md) | Physical data recording and replay | hybrid/replay |
| [WP23](WP23.md) | Hybrid scenario orchestration | hybrid/orchestration |

## Dependency matrix

Rows consume columns. C requires a contract agreement before development, I identifies an optional implementation for integrated operation and V identifies a partner needed only for final scenario validation. A dot means no direct dependency. CI combines both roles. CV adds a validation relationship to a contract. CIV means the same parent supplies a production feature and separately supports scenario validation. V is a test relationship and carries no production dependency. At project level use the specific record subset, doubles and acceptance cases in the linked briefs. Within a package pin sibling contracts and substitute doubles. No team waits for another implementation to start.

| WP |01|02|03|04|05|06|07|08|09|10|11|12|13|14|15|16|17|18|19|20|21|22|23|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|WP01|.|.|CI|.|.|.|.|.|.|.|.|.|.|C|CV|.|.|.|.|.|.|.|.|
|WP02|C|.|CI|.|.|.|.|.|.|.|.|.|.|.|CV|.|.|.|.|.|.|.|.|
|WP03|C|.|.|.|.|C|.|.|.|C|.|.|.|C|CV|.|.|.|.|.|.|.|.|
|WP04|CI|.|CI|.|.|.|.|.|.|.|.|.|.|.|V|.|.|.|.|.|.|.|.|
|WP05|CI|.|CI|.|.|.|.|.|.|.|.|.|.|.|V|.|.|.|.|.|.|.|.|
|WP06|CI|.|CI|.|.|.|.|.|.|.|.|.|.|.|CV|.|.|.|.|.|.|.|.|
|WP07|C|.|C|.|.|CI|.|.|.|.|.|.|.|.|V|.|.|.|.|.|.|.|.|
|WP08|C|.|CI|.|.|CI|.|.|.|.|.|.|.|.|V|.|.|.|.|.|.|.|.|
|WP09|CI|.|CI|.|.|.|.|.|.|.|.|.|.|.|V|.|.|.|.|.|.|.|.|
|WP10|CI|.|.|CI|CI|.|.|.|.|.|.|.|.|.|V|.|.|.|.|.|.|.|.|
|WP11|C|.|CI|CI|CI|.|.|.|.|.|.|.|.|.|V|.|.|.|.|.|.|.|.|
|WP12|CI|.|CI|.|.|.|.|.|.|.|.|.|.|.|CV|.|.|.|.|.|.|.|.|
|WP13|C|.|CI|.|.|.|.|CI|.|.|.|.|.|C|V|.|.|.|.|.|.|.|.|
|WP14|C|.|C|CI|CI|CI|.|CI|.|.|CI|CI|.|.|CV|.|.|.|.|.|.|.|.|
|WP15|C|CI|C|.|.|CI|.|.|.|.|CI|CI|.|.|.|.|.|.|.|.|.|.|V|
|WP16|.|.|CI|.|.|.|.|.|.|.|.|.|CI|C|V|.|.|.|.|.|.|.|.|
|WP17|C|.|C|.|.|.|.|CI|.|.|.|.|.|C|V|CI|.|.|.|.|.|.|.|
|WP18|CI|.|.|.|.|.|.|.|.|.|.|.|.|.|CV|.|CI|.|.|.|.|.|.|
|WP19|C|.|.|.|.|.|.|.|.|.|.|.|.|C|V|CI|CI|CI|.|.|.|.|.|
|WP20|C|.|.|.|.|CI|.|.|.|.|.|.|CI|.|V|.|.|CI|.|.|.|.|.|
|WP21|C|.|.|.|.|.|.|.|.|C|.|.|CI|C|V|.|CI|CI|.|.|.|.|.|
|WP22|C|.|.|.|.|.|.|.|.|.|.|CI|.|.|CV|.|CI|CI|.|.|.|.|.|
|WP23|C|.|.|.|.|.|.|.|.|.|.|.|.|CI|CIV|.|.|CI|CI|CI|CI|CI|.|
