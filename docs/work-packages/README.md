# Student work package catalogue

Read the [allocation rules](../GOVERNANCE.md) and [roadmap](../ROADMAP.md). Dependencies mean agreed contracts and fixtures first, integrated providers at acceptance.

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

## Direct dependency matrix

Rows consume columns. X means required. Dots omit transitive dependencies. Numbers denote WP IDs.

|WP|01|02|03|04|05|06|07|08|09|10|11|12|13|14|15|16|17|18|19|20|21|22|23|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|WP01|.|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP02|.|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP03|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP04|X|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP05|X|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP06|X|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP07|.|.|.|.|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP08|.|.|X|.|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP09|X|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP10|X|.|.|X|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP11|.|.|X|X|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP12|X|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP13|.|.|X|.|.|.|.|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|
|WP14|.|.|.|X|X|X|.|X|.|.|X|X|.|.|.|.|.|.|.|.|.|.|.|
|WP15|.|X|.|.|.|X|.|.|.|.|X|X|.|.|.|.|.|.|.|.|.|.|.|
|WP16|.|.|X|.|.|.|.|.|.|.|.|.|X|.|.|.|.|.|.|.|.|.|.|
|WP17|.|.|.|.|.|.|.|X|.|.|.|.|.|.|.|X|.|.|.|.|.|.|.|
|WP18|X|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|X|.|.|.|.|.|.|
|WP19|.|.|.|.|.|.|.|.|.|.|.|.|.|.|.|X|X|X|.|.|.|.|.|
|WP20|.|.|.|.|.|X|.|.|.|.|.|.|X|.|.|.|.|X|.|.|.|.|.|
|WP21|.|.|.|.|.|.|.|.|.|.|.|.|X|.|.|.|X|X|.|.|.|.|.|
|WP22|.|.|.|.|.|.|.|.|.|.|.|X|.|.|.|.|X|X|.|.|.|.|.|
|WP23|.|.|.|.|.|.|.|.|.|.|.|.|.|X|X|.|.|X|X|X|X|X|.|
