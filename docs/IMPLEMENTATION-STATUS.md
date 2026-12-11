# Implementation Status

Last verified: 2026-12-11 against `main` (`ce73e0a`; last change under `src/` on 2026-09-29)

This snapshot records the executable scope currently present on the default branch. Siqoq is still an early-bootstrap / architecture-validation project; the target architecture and planned capabilities in `README.md` and `docs/roadmap.md` are not implementation claims. "Implemented" below means the code path exists on `main` and is covered by the base test suite; it does not mean the path has been exercised on real devices, accelerators, brokers, or clusters (see AGENTS.md "Verification").

## Implemented

### CLI (`siqoq`, `src/siqoq/cli.py`)

- `demo` — hardware-free semantic-event demo, published through `StdoutTransport` inside an optional telemetry span.
- `capabilities` — best-effort runtime capability report as JSON.
- `scenario run --config` — fixture-driven scenario run (CI runs it with `examples/scenario.json`).
- `workload validate --spec` — validate a declarative workload spec against this node's capabilities.
- `fleet list|query|observe` — local, file-backed fleet inventory and per-node result aggregation.
- `placement check --nodes --require` — capability-based placement of a workload onto nodes.
- `skills list|classify` — built-in semantic skill catalog.
- `trace build` — assemble a decision trace from an event and an optional action result.
- `ui serve` — local read-only web dashboard (see below).

### Contracts and adapters (base install, stdlib-only)

- Semantic events: versioned `SemanticEvent` envelope (`events.py`).
- Event-level sensors: `SensorAdapter` protocol with `GeneratedSensorAdapter` and JSONL `FixtureSensorAdapter` (`sensors.py`).
- Frame-level sensors: `FrameSensor` protocol, `RecordedVideoFileSensor` (replays a JSONL frame fixture; it does not decode real video containers) and `MockWebcamFrameSensor` (`video_sensors.py`).
- Spatial sensors: generic `SpatialSensor[T]` protocol with mock and JSONL-fixture LiDAR, depth, and IMU sensors (`spatial_sensors.py`).
- Inference: `Detection`, the `InferenceAdapter` protocol and a deterministic `MockInferenceAdapter` (`inference.py`); a local/cloud/auto `InferenceRouter` with a network-free `MockCloudInferenceAdapter` (`routing.py`).
- Event transports: `EventPublisher` protocol with `InMemoryTransport`, `StdoutTransport`, and JSONL `FileTransport` (`transport.py`).
- Policy and actuation, mock-only: `decide()` → `MockAction` behind `SafetyGate` (`policy.py`); the `ActuatorAdapter` protocol, `MockActuatorAdapter`, and `decide_and_execute()` returning `ActionResult` (`actuation.py`); `MockGpioAdapter` (`gpio.py`).
- Scenario path: `ScenarioConfig`/`run_scenario()` (sensor adapter → mock policy → optional JSONL event output, plus a summary with type/action counts and a sequence hash) and a scenario/benchmark catalog runner (`scenario.py`, `examples/scenarios/`).
- Capability discovery (`capabilities.py`), declarative workload spec (`workload.py`), fleet inventory and observability summary (`fleet.py`), placement (`placement.py`), skill catalog (`skills.py`), and decision traces with event metadata redacted by default (`trace.py`).
- Web dashboard: stdlib `http.server`, bound to localhost by default, read-only, serving live data from the modules above, with a `/guide` page and ko/en static assets (`ui.py`, `ui_page.html`, `guide_page.html`, `assets/`).

### Optional extras (code present; the base CI install covers these only through fakes or import-guard tests, never real libraries or devices)

- `vision`: `UsbWebcamFrameSensor` (OpenCV `cv2.VideoCapture`; unit-tested with a fake `cv2`) and `OnnxCvInferenceAdapter` (OpenCV resize + ONNX Runtime session). The ONNX adapter's output parsing is a deliberate stub that returns no detections; concrete models must wrap or subclass it.
- `transport`: `NatsTransport` (async `publish_async` only; the sync `publish` raises) and `MqttTransport`, both wrapping a caller-supplied, already-connected client.
- `observability`: OpenTelemetry spans, an events-emitted counter, and a GPU utilization gauge that currently reports no observations (presence check only, no `nvidia-smi` parsing) (`telemetry.py`). Every entry point degrades to a no-op without the extra.

### Stubs that raise `NotImplementedError`

- `RealLidarSensor` (`spatial_sensors.py`) — no approved LiDAR driver dependency yet.
- `RealGpioAdapter` (`gpio.py`) — no approved GPIO dependency yet; real actuator authority needs explicit authorization.

### Build, CI, and documentation

- Unit tests under `tests/` with JSONL/JSON fixtures. CI runs Ruff, pytest, the example scenario, and the package build, then builds a multi-arch (amd64/arm64) container image and runs `siqoq demo` in the amd64 image (`.github/workflows/ci.yml`, `Dockerfile`).
- Makefile/development workflow, contribution/security guidance, and repository-level agent instructions.
- Architecture, principles, roadmap, contract specs (`docs/specs/`), and evaluation notes (`docs/evaluations/`) for the simulation-first Physical AI direction.

## Planned / not yet claimed

- Isaac Sim/Gazebo integration beyond documented direction and evaluation notes.
- Real LiDAR/depth/IMU and GPIO hardware backends; real video-container decoding.
- Model-specific ONNX output parsing, TensorRT/Jetson optimization, and evidence from real accelerator or USB camera runs.
- A real cloud inference backend, NATS/MQTT broker deployment, K3s/Kubernetes deployment, ROS 2 bridge, real actuator control, and GitOps-driven fleet management.
- One end-to-end perception → action runtime: the scenario path stops at the mock policy decision and does not yet wire in inference, transports, or the actuator adapter.
- Production readiness or hardware coverage beyond paths backed by executable evidence on `main`.

## Evidence

- `README.md` — explicitly labels the project `Early bootstrap / architecture validation`.
- `src/siqoq/` — the modules named above.
- `tests/` and `tests/fixtures/`
- `examples/`
- `.github/workflows/ci.yml`, `Dockerfile`, `Makefile`
- `docs/specs/`, `docs/architecture.md`, `docs/roadmap.md`
