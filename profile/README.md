# Acadia

Open-source embedded Linux platform for **Raspberry Pi 5**, from [SOCCENTRIC](https://github.com/Soccentric). It covers the whole path from board to fleet: Yocto image, hardware abstraction layer, on-device services, test server, dashboard, Python SDK and cloud management.

**Project site:** https://soccentric-acadia.github.io/ · **Target:** Raspberry Pi 5 and CM5; the default Yocto board is `rpi5`

## Start here

| If you want to | Go to |
|---|---|
| Build and flash an image | [Acadia-OS: getting started](https://github.com/soccentric-acadia/Acadia-OS/blob/master/docs/getting-started.md) |
| Use or extend the hardware APIs | [Acadia-HAL: getting started](https://github.com/soccentric-acadia/Acadia-HAL/blob/master/docs/getting-started.md) |
| Collect and view test results | [Acadia-Server: getting started](https://github.com/soccentric-acadia/Acadia-Server/blob/master/docs/getting-started.md) |
| Script a board from Python | [Acadia-PySDK: getting started](https://github.com/soccentric-acadia/Acadia-PySDK/blob/master/docs/getting-started.md) |
| Look at the board design | [Acadia-Hardware-Reference-Design](https://github.com/soccentric-acadia/Acadia-Hardware-Reference-Design) |

## How it fits together

```mermaid
flowchart LR
  PySDK["Acadia-PySDK"] -->|gRPC| Client["Acadia-Client"]
  Client["Acadia-Client"] -->|gRPC results| Server["Acadia-Server"]
  Dashboard["Acadia-Dashboard"] -->|REST| Server["Acadia-Server"]
  Client["Acadia-Client"] -->|built on| HAL["Acadia-HAL"]
  Configuration["Acadia-Configuration"] -->|gRPC| HQ["Acadia-HQ"]
  Configuration["Acadia-Configuration"] -->|gRPC| Instrumentation["Acadia-Instrumentation"]
```

Only connections confirmed in the code are drawn. Server and PySDK generate their gRPC code from the HAL `protos/`, and `Acadia-OS` builds the image through `meta-acadia`.

## Repositories

### Image build

| Repository | What it does |
|---|---|
| [Acadia-OS](https://github.com/soccentric-acadia/Acadia-OS) | Yocto/kas build that produces the Linux image, SDK and SWUpdate (OTA) packages |
| [meta-acadia](https://github.com/soccentric-acadia/meta-acadia) | Yocto layer with the Acadia recipes and images. It builds HAL, Client, Configuration, Instrumentation |

### On the device

| Repository | What it does |
|---|---|
| [Acadia-HAL](https://github.com/soccentric-acadia/Acadia-HAL) | C++ hardware abstraction and validation library; holds the Protobuf/gRPC contracts (`protos/`) |
| [Acadia-Client](https://github.com/soccentric-acadia/Acadia-Client) | C++ daemon on the board: runs hardware tests through the HAL, streams results to the server and serves `HalService` |
| [Acadia-Configuration](https://github.com/soccentric-acadia/Acadia-Configuration) | WebConfig: on-device configuration daemon (`webconfigd`) with a web UI |
| [Acadia-Instrumentation](https://github.com/soccentric-acadia/Acadia-Instrumentation) | On-device management and observability: the `istate` hub and its spoke daemons |

### Server, tools and fleet

| Repository | What it does |
|---|---|
| [Acadia-Server](https://github.com/soccentric-acadia/Acadia-Server) | C++ backend that collects results from devices and stores them in PostgreSQL |
| [Acadia-Dashboard](https://github.com/soccentric-acadia/Acadia-Dashboard) | Next.js operator console for runs, results, logs and reports |
| [Acadia-PySDK](https://github.com/soccentric-acadia/Acadia-PySDK) | Typed Python client (`acadia-sdk`) for running hardware tests from your own machine |
| [Acadia-HQ](https://github.com/soccentric-acadia/Acadia-HQ) | Fleet management: API, agent gateway and web app |

### Hardware

| Repository | What it is |
|---|---|
| [Acadia-Hardware-Reference-Design](https://github.com/soccentric-acadia/Acadia-Hardware-Reference-Design) | CM5 carrier board and DIN-rail enclosure, revision A (KiCad, FreeCAD) |

### Website

| Repository | What it is |
|---|---|
| [soccentric-acadia.github.io](https://github.com/soccentric-acadia/soccentric-acadia.github.io) | Source of the project site |

## Contributing and support

- **Bugs and ideas:** open an issue in the repository concerned, before starting significant work.
- **Pull requests:** fork, branch from `master`, keep each one to a single change, and say how you tested it. See the [contributing guide](https://github.com/soccentric-acadia/.github/blob/master/CONTRIBUTING.md). SOCCENTRIC may ask you to sign a contributor license agreement before merging.
- **Security problems:** do not open a public issue. Follow the [security policy](https://github.com/soccentric-acadia/.github/blob/master/SECURITY.md).
- **Contact:** hello@soccentric.com

## License

Free under AGPL-3.0 for personal use, education, research and prototyping; for closed-source products, contact info@soccentric.com for a production license. Software is dual licensed: [AGPL-3.0-only](https://github.com/soccentric-acadia/.github/blob/master/LICENSE), or a [proprietary license](https://github.com/soccentric-acadia/.github/blob/master/LICENSE-PROPRIETARY.md) for use on other terms, such as keeping your source closed. The hardware design repositories state their own license. Third-party code keeps its own license.
