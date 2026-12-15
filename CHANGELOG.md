# Changelog

All notable changes to Siqoq will be documented in this file.

## Unreleased

### Added

- Initial project vision and architecture
- Simulation-first roadmap
- OpenForge-aligned engineering principles
- Python package skeleton and hardware-free semantic event demo
- CI, contribution, security, issue, PR, and dependency-maintenance baseline
- Versioned semantic event schema and pluggable event transports (in-memory, stdout, JSONL file; optional NATS/MQTT)
- Portable inference adapter interface with a mock backend and an optional OpenCV + ONNX Runtime backend (output parsing still a stub)
- Frame sensor adapters (recorded JSONL frame fixture, mock webcam, optional USB/UVC webcam via OpenCV) and mock/fixture LiDAR, depth, and IMU sensors
- Fixture-driven scenario runner (`siqoq scenario run`), deterministic test scenes, and a scenario/benchmark catalog
- Mock-only policy safety gate, mock actuator adapter with traceable action results, and a mock GPIO adapter (real GPIO and LiDAR backends are `NotImplementedError` stubs)
- Optional OpenTelemetry tracing/metrics and a GPU telemetry interface (presence check only)
- Runtime capability discovery (`siqoq capabilities`)
- Declarative workload spec, local fleet inventory and observability, and capability-based placement (`siqoq workload`, `siqoq fleet`, `siqoq placement`)
- Semantic skill catalog, local-versus-cloud inference routing (mock cloud only), and decision traces with metadata redaction (`siqoq skills`, `siqoq trace`)
- Local read-only web dashboard with a guide page and ko/en text (`siqoq ui serve`)
- Multi-arch (amd64/arm64) container build

### Changed

- Raise the dev tool floors to the versions verified in the 2026-12 refresh (build 1.6.1, pytest 9.2, ruff 0.17.6) and the build backend floor to hatchling 1.33; the optional extras were verified against opencv-python-headless 5.1, onnxruntime 1.32, nats-py 2.17, paho-mqtt 2.2 and OpenTelemetry 1.45 without changing their floors.

### Fixed

- `GET /api/snapshot` no longer writes scenario output files
- Re-opening `UsbWebcamFrameSensor` no longer leaks the previous capture handle
