# Siqoq Contract Specifications

**English** | [한국어](README.ko.md)

Siqoq should remain small at the implementation core and explicit at its boundaries. This directory holds the evolving contracts that let simulation, laptops, edge devices, and physical systems interoperate.

## Current implementation skeleton

The code-level contract skeleton is implemented in:

- `src/siqoq/sensors.py` — `SensorSample` and the `SensorAdapter` protocol
- `src/siqoq/inference.py` — `Detection` and the `InferenceAdapter` protocol
- `src/siqoq/events.py` — versioned `SemanticEvent` envelope
- `src/siqoq/transport.py` — event publisher protocol and transports
- `src/siqoq/policy.py` — policy decision and safety gate
- `src/siqoq/actuation.py` — `ActionResult` and the actuator adapter protocol
- `src/siqoq/capabilities.py` — best-effort runtime capability discovery
- `src/siqoq/scenario.py` — fixture-driven scenario pipeline

These are intentionally minimal scaffolds, not frozen public APIs. Versioned v0 drafts of the individual contracts live alongside this file.

## Planned specifications

### Sensor Contract

Defines normalized sensor samples and lifecycle behavior independent of simulator/vendor APIs.

Initial scope:

- source identity and capability metadata
- timestamps and sequence numbers
- image/frame metadata without forcing one image transport
- health/readiness states
- simulated vs physical provenance
- optional calibration metadata

### Semantic Event Contract

Defines model-independent perception events such as detection, classification, tracking, anomaly, and state-change events.

Initial scope:

- versioned envelope
- event ID, type, and source
- confidence and model provenance
- correlation/trace identifiers
- timestamps and source sequence
- optional references to large/raw artifacts rather than embedding them by default

### Action Contract

Defines requests and results crossing from reasoning/policy into potential physical execution.

```text
Decision
  ↓
ActionRequest
  ↓
SafetyGate
  ↓
ActionAdapter
  ↓
Physical hardware
```

The current skeleton is safe-by-default and mock-only: `policy.decide()` maps an event to a `MockAction` (`mock=True`) and falls back to `noop` for unmapped event types or low confidence, `SafetyGate` can only downgrade an action to `noop`, and `MockActuatorAdapter` (the only `ActuatorAdapter`) never touches hardware. `ActionRequest` and `ActionAdapter` in the diagram above are planned names, not code; see [Action Contract v0](action-contract.md).

Initial scope:

- action type and target
- requested parameters
- constraints and expiration
- policy/safety decision
- execution status/result
- correlation and audit metadata

### Runtime Manifest

Defines a portable declaration for a Siqoq workload.

Potential fields:

- sensor requirements
- model/runtime requirements
- CPU/GPU/accelerator constraints
- transport configuration
- telemetry configuration
- action capabilities
- deployment profile

A first declarative workload format is implemented as `siqoq.workload.WorkloadSpec` (see [Workload Spec](workload-spec.md) and `siqoq workload validate`); the broader manifest is still an outline, see [Runtime/Capability Contract outline](runtime-capability-outline.md). Best-effort host capabilities can be printed with `siqoq capabilities`.

### Capability Contract

Describes what an edge node, simulator, or adapter can provide without exposing vendor-specific APIs to the core scheduler/runtime.

The dependency-free bootstrap (`siqoq.capabilities.discover()`) reports OS and architecture, whether each optional extra (vision, NATS, MQTT, observability) is importable, and whether a GPU probe tool (`nvidia-smi`) is on `PATH` without running it; sensor/actuator discovery stays empty until adapter-specific probes are added.

## Versioning principles

- contracts are versioned independently of implementation packages where useful
- additive compatible changes are preferred
- vendor SDK types do not appear in core schemas
- large binary sensor payloads should normally be referenced, not embedded in semantic events
- safety-sensitive action fields require explicit compatibility review
- simulator and physical implementations should share conformance tests

## Conformance philosophy

An adapter is not considered supported merely because it compiles. A supported adapter should pass a shared conformance suite for its contract.

```text
RecordedVideoAdapter ─┐
WebcamAdapter ────────┼─→ Sensor Contract Conformance
IsaacSimAdapter ──────┤
ROS2CameraAdapter ────┘
```

This is the basis for Siqoq's simulation-to-reality portability goal.
