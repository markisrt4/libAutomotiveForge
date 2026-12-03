# Development roadmap

All versions are planned, not released. Each feature branch has one Linear task unless an explicit exception is approved.

| Version | Milestone | Exit criteria |
| --- | --- | --- |
| 0.1.0 | Embedded service foundation | Rust host and ESP32-S3 builds; REST management and interoperable ZeroMQ simulated telemetry; bench validation. |
| 0.2.0 | Classical CAN | Portable CAN traits, ESP32 TWAI adapter, replay tests and protected transceiver; passive parked-vehicle validation. |
| 0.3.0 | ISO-TP | Segmentation, reassembly, timeouts and protocol tests. |
| 0.4.0 | OBD-II | Read-oriented diagnostics, supported PID discovery, decoding and bounded polling. |
| 0.5.0 | Automotive API | Typed normalized signals, capabilities, freshness and health. |
| 0.6.0 | OpenRoadCode integration | Existing automotive service and messaging contracts reused; ELM327 retained. |
| 0.7.0 | Manufacturer-specific decoding | Validated vehicle profiles and passive signal decoding. |
| 0.8.0 | Power management and recovery | Ignition-aware operation, sleep, watchdog and recovery. |

## 0.1.0: Embedded service foundation

Tracking: MAR-102. Branch: `feature/embedded-service-foundation`.

- [ ] Establish Cargo workspace, repository conventions, architecture documentation and licensing decision.
- [ ] Host-native Rust tests, ESP32-S3 ESP-IDF cross-build and Forge CI Rust validation.
- [ ] Deterministic simulated automotive telemetry, explicitly identified as simulation.
- [ ] Wi-Fi station mode, secure provisioning and automatic reconnect.
- [ ] Authenticated REST health, status, device information and acquisition start/stop/restart.
- [ ] Evaluate mzmq and zeromq for embedded ZMTP PUB compatibility, connection direction, multipart framing and bounded buffering.
- [ ] Inspect existing OpenRoadCode automotive schemas and verify Python pyzmq and broker interoperability without publishing simulated data to live topics.
- [ ] Measure RAM, flash, CPU and message loss at 20 Hz nominal and 100 Hz stress; test network recovery and 24-hour bench stability.

The performance figures are proposed targets, not measured results. Confirm the exact ESP32 board before flashing. No vehicle connection is required for this milestone.

## Architecture and constraints

Keep the Rust automotive core independent of networking and hardware. Use platform adapters for TWAI and future SocketCAN support. REST is the management plane; ZeroMQ/ZMTP is the telemetry plane. Preserve existing OpenRoadCode enrichment and messaging responsibilities. Select the embedded ZeroMQ implementation only after interoperability and resource measurements. No arbitrary remote CAN transmission, CAN FD or state-changing vehicle diagnostics in the initial scope. Keep credentials out of source control. Use protected automotive hardware and listen-only acquisition for initial vehicle tests.

## Development validation

Host-native baseline: `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, and `cargo test --workspace`. Embedded cross-builds and physical bench tests are separate. Forge CI Rust integration is planned, not yet implemented.
