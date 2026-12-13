# GenAI Automotive Gateway Studio

A Node-RED-based research prototype for Generative AI (GenAI)-assisted configuration of automotive signal gateways for heterogeneous Software-Defined Vehicle (SDV) platforms. The tool uses COVESA Vehicle Signal Specification (VSS) as an intermediate semantic representation, separating requirements interpretation and signal mapping from target-specific message encoding.

Developed at the Chair of Robotics, Artificial Intelligence and Real-Time Systems, Technical University of Munich (TUM).

## Overview

```mermaid
flowchart LR
    A[Text and image requirements] --> B[LLM / VLM extraction]
    C[VSS catalog] --> B
    B --> D[VSS signal model]
    S[Source values / DBC payload] --> D
    D --> E[Interactive mapping]
    F[Target interface definition] --> E
    E --> G[Deterministic adapter generation]
    G --> H[CAN FD / AVTP handoff / ROS 2 / MQTT / HTTP]
```

The generated mapping logic does not require runtime LLM inference. AI-generated signal candidates must be reviewed before deployment.

## Features

- Textual and visual requirements extraction through OpenAI-compatible inference endpoints.
- VSS catalog upload, lexical retrieval and catalog-grounded signal extraction.
- Interactive VSS explorer, source and target mappings, scaling and offsets.
- Platform profiles for zonal controllers, central processing servers, digital twins, testbenches and custom applications.
- Importable Node-RED mapping flows and message previews.
- Definition-driven Python code generation for supported target protocols.
- Mixed-endian CAN FD encoding and decoding using DBC definitions.
- Restricted JSON contract validation and optional sample timestamp, freshness and quality checks.

## Protocol support

| Protocol | Implemented functionality | Integration requirements |
|---|---|---|
| CAN FD | DBC encoding/decoding, binary preview, Python encoder | Linux SocketCAN and compatible CAN FD hardware for transmission |
| IEEE 1722 AVTP | CAN FD payload and stream/destination handoff metadata | External AVTP serialization and transmission, e.g. Open1722 |
| ROS 2 | Logical mapping and Python publisher for supported `.msg` definitions | Installed ROS 2 and built message package |
| MQTT | JSON mapping and Python publisher | MQTT broker and Paho MQTT |
| HTTP | JSON mapping and Python HTTP client | Receiving HTTP endpoint |
| Eclipse KUKSA | Logical VSS update representation | External Databroker client integration |

AVTP handoff is **not** a serialized IEEE 1722 PDU. The generated Node-RED mapping flow and the protocol-specific Python code generator are distinct outputs; a logical CAN FD mapping preview is not itself a binary encoder.

## Installation

Install a supported Node.js release and Node-RED:

```bash
npm install -g node-red
node-red
```

1. Clone the repository: `git clone https://github.com/np-tum-air/genai_automotive_gateway_studio.git`.
2. Open the Node-RED editor at http://127.0.0.1:1880/.
3. Select **Menu → Import** and import the supplied gateway flow JSON (the documented revision is `vss-gateway-targets-standard.json`; use the corresponding filename if renamed in the repository).
4. Remove or disable previous gateway flows using the same HTTP routes, then click **Deploy**.
5. Open http://127.0.0.1:1880/vss-gateway.

No separate web application is required. The HTML interface and REST endpoints are embedded in the flow.

## Inference configuration

Set environment variables before starting Node-RED. Use the exact model identifier served by your inference endpoint. Keep API keys outside the repository.

### Linux / macOS

```bash
export OPENAI_MODE=online
export OPENAI_BASE_URL=https://api.openai.com/v1
export OPENAI_API_KEY='YOUR_API_KEY'
export OPENAI_MODEL='YOUR_MODEL_ID'
export OPENAI_TIMEOUT_MS=300000
export OPENAI_VISION_ENABLED=true
export OPENAI_JSON_MODE=false
node-red
```

### Windows CMD (self-hosted endpoint example)

```bat
set "OPENAI_MODE=online"
set "OPENAI_BASE_URL=http://localhost:8000/v1"
set "OPENAI_API_KEY=YOUR_API_KEY"
set "OPENAI_MODEL=YOUR_SERVED_MODEL_ID"
set "OPENAI_TIMEOUT_MS=300000"
set "OPENAI_VISION_ENABLED=true"
set "OPENAI_JSON_MODE=false"
node-red
```

The flow appends `/chat/completions` to `OPENAI_BASE_URL`. Use the base path required by your server; `/v1` is not universal. Image extraction requires a vision-capable model. Prefer HTTPS for remote inference. Optional variables include `OPENAI_TEMPERATURE`, `OPENAI_MAX_TOKENS` or `OPENAI_MAX_COMPLETION_TOKENS` (not both). `OPENAI_MODE=offline` enables lexical catalog retrieval or keyword extraction without an LLM; image extraction is unavailable in offline mode.

## Usage

1. Upload a compatible VSS JSON catalog if available.
2. Enter requirements, e.g. `Extract vehicle speed, longitudinal acceleration and cabin temperature from a synthetic telemetry interface.` Optionally upload an image.
3. Extract and review VSS candidates in the VSS Explorer.
4. Select a deployment platform and target transport independently as appropriate. CAN FD and IEEE 1722 AVTP are protocol choices, not deployment platform names.
5. Configure source fields, target names, scale and offset in the Mapping Editor.
6. Inspect the message preview and export the generated Node-RED adapter.
7. In **Message definition and protocol code generator**, supply the target DBC, ROS 2 message definition or JSON schema and mapped physical values. Generate and download the protocol-specific artifacts.

## Reproducible CAN FD example

Target DBC fragment:

```dbc
BO_ 802 Telemetry: 12 ECU
 SG_ speed : 0|16@1+ (0.01,0) [0|100] "m/s" ECU
 SG_ acc : 23|16@0- (0.01,0) [-20|20] "m/s2" ECU
```

For a complete DBC file used by external tools, include appropriate DBC headers and node declarations. In the prototype, the fragment above is sufficient.

Mapped target values: `{"speed":20,"acc":-1.25}`. The speed is in m/s (72 km/h converted using a scale of 1/3.6).

```bash
curl -X POST http://127.0.0.1:1880/vss-api/protocol \
  -H 'Content-Type: application/json' \
  -d '{"protocol":"canfd","definition":"BO_ 802 Telemetry: 12 ECU\n SG_ speed : 0|16@1+ (0.01,0) [0|100] \"m/s\" ECU\n SG_ acc : 23|16@0- (0.01,0) [-20|20] \"m/s2\" ECU","values":{"speed":20,"acc":-1.25}}'
```

Expected frame ID: `0x322` (802); expected payload:

```text
D0 07 FF 83 00 00 00 00 00 00 00 00
```

For decoding, submit the same `protocol` and `definition` with `sourceHex` set to the hexadecimal payload instead of `values`. The response contains `preview.decoded` with the physical signal values. Map these values to the VSS paths using the source field configuration.

For AVTP, select `avtp` instead of `canfd` and provide the intended `stream` and `destination` metadata. The response includes `avtp-handoff.json` for external integration.

## Sample metadata

The protocol endpoint accepts an optional `metadata` object containing `timestamp_ms` (Unix epoch milliseconds), `max_age_ms` and `quality` (currently must be `valid`). Use the actual acquisition timestamp, not a fixed historical example. Future timestamps and stale samples are rejected. During encoding, accepted metadata is exported separately from the payload; it is not automatically inserted into the target frame. These checks are generation-time checks, not continuous runtime enforcement.

## REST API

Base URL: `http://127.0.0.1:1880`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/vss-gateway` | Embedded web interface |
| POST | `/vss-api/extract` | Extract signals from `requirements` and optional data-URL `image` |
| POST | `/vss-api/catalog` | Import nested VSS JSON via `catalog` |
| POST | `/vss-api/suggest` | Suggest mapping adjustments from signals and target requirements |
| POST | `/vss-api/save` | Validate and store mapping configuration |
| POST | `/vss-api/generate` | Generate logical mapping preview and Node-RED adapter |
| POST | `/vss-api/protocol` | Encode/decode and generate protocol-specific artifacts |

JSON POST requests use `Content-Type: application/json`. The protocol endpoint returns `preview` and `files` on success, or an `error` message on validation failure.

## Running generated Python examples

For CAN FD, install `python-can` and `cantools` and keep `adapter.py` beside `telemetry.dbc`. Run `python adapter.py` to inspect the sample encoding. The optional `--send` flag requires a configured Linux SocketCAN interface (`CAN_CHANNEL`, default `vcan0`). Use a virtual or isolated testbench interface first. MQTT requires `paho-mqtt`; HTTP uses Python's standard library; ROS 2 requires its own environment and message package. Generated scripts use sample values and are not complete continuously operating gateways.

## Validation and limitations

Backend tests in the enhanced implementation covered the mixed-endian known vector, decoding round trip, freshness and quality checks, schema ranges and required fields. These are functional checks, not end-to-end vehicle interoperability tests.

- DBC support is restricted to one standard-ID message, non-multiplexed integer signals of 1–32 bits, and supported lengths of 8, 12, 16, 20, 24, 32, 48 or 64 bytes.
- JSON Schema validation covers a restricted subset of flat primitive properties, required fields, numerical ranges, enumerations and string lengths.
- Full VSS metadata conformance, dimensional consistency and complete mapping coverage are not guaranteed.
- Native AVTP transmission, continuous metadata enforcement, scheduling, and native SOME/IP/DDS adapters remain external or future work.
- Do not deploy on safety-critical vehicle networks without independent verification, security hardening and testbench validation. The prototype does not establish functional safety or cybersecurity compliance. Restrict access to the Node-RED editor and HTTP endpoints; do not expose an unsecured instance publicly.

## Screenshots

If publishing the supplied screenshots, place the following files alongside this README:

- `node_red_flow_updated.png` — Node-RED implementation.
- `vss_studio_updated.png` — VSS Gateway Studio interface.
- `generated_adapter_flow.png` — generated adapter with AVTP integration point.

## Research and citation

Nenad Petrovic, Chengdong Wu, Jiajie Zhang, Vahid Zolfaghari, and Alois Knoll, *GenAI-Assisted Configuration of Automotive Signal Gateways for Heterogeneous Software-Defined Vehicle Platforms*, manuscript.

Related research and technologies:

- [Cross-view interface alignment (planned integration)](https://arxiv.org/abs/2608.08038)
- [LLM-empowered event-chain driven code generation](https://arxiv.org/abs/2511.21877v1)
- [Req2Road](https://doi.org/10.1007/978-3-032-28110-4_20)
- [COVESA VSS](https://github.com/COVESA/vehicle_signal_specification)
- [COVESA Open1722](https://github.com/COVESA/Open1722)
- [Eclipse KUKSA Databroker](https://github.com/eclipse-kuksa/kuksa-databroker)
- [Node-RED](https://nodered.org/)

## License

See the repository's license, if provided. Public availability does not by itself grant redistribution or modification rights. Third-party components and standards are subject to their respective licensing and access terms.
