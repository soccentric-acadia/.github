# Acadia

Open-source embedded Linux platform for **Raspberry Pi 5 and Compute Module 5**, from [SOCCENTRIC](https://github.com/Soccentric).

Acadia-OS builds the device image from meta-acadia. On the device, Acadia-Client uses Acadia-HAL to check the hardware and reports to Acadia-Server, which Acadia-Dashboard displays. Acadia-Configuration and Acadia-Instrumentation manage the device, and Acadia-HQ manages a fleet.

Start with [Acadia-OS](https://github.com/soccentric-acadia/Acadia-OS), which builds and flashes the image. Its README lists the known gaps.

Project site: https://soccentric-acadia.github.io/

## Repositories

| Repository | Purpose |
|---|---|
| [Acadia-OS](https://github.com/soccentric-acadia/Acadia-OS) | Builds the Linux image, SDKs and update packages (Yocto, kas) |
| [meta-acadia](https://github.com/soccentric-acadia/meta-acadia) | Yocto layer with the image recipes and board configuration |
| [Acadia-HAL](https://github.com/soccentric-acadia/Acadia-HAL) | Hardware abstraction library and gRPC definitions (C++) |
| [Acadia-Client](https://github.com/soccentric-acadia/Acadia-Client) | On-device client that runs hardware checks (C++) |
| [Acadia-Server](https://github.com/soccentric-acadia/Acadia-Server) | Collects and manages test data (C++, PostgreSQL) |
| [Acadia-Dashboard](https://github.com/soccentric-acadia/Acadia-Dashboard) | Web console for the server |
| [Acadia-PySDK](https://github.com/soccentric-acadia/Acadia-PySDK) | Python SDK for the client |
| [Acadia-Configuration](https://github.com/soccentric-acadia/Acadia-Configuration) | WebConfig, the on-device configuration service |
| [Acadia-Instrumentation](https://github.com/soccentric-acadia/Acadia-Instrumentation) | On-device management and observability services |
| [Acadia-HQ](https://github.com/soccentric-acadia/Acadia-HQ) | Fleet management |
| [Acadia-Hardware-Reference-Design](https://github.com/soccentric-acadia/Acadia-Hardware-Reference-Design) | Reference board and enclosure |

## Licensing

Free under AGPL-3.0 for personal use, education, research and prototyping. For closed-source products, contact info@soccentric.com for a production license.

Contributions are welcome: see the [contributing guide](https://github.com/soccentric-acadia/.github/blob/master/CONTRIBUTING.md). Report security problems as described in the [security policy](https://github.com/soccentric-acadia/.github/blob/master/SECURITY.md), not in a public issue.
