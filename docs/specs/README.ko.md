# Siqoq Contract Specification

[English](README.md) | **한국어**

Siqoq은 구현 core는 작게 유지하되 경계는 명확하게 정의하는 것을 목표로 합니다. 이 디렉터리는 simulation, laptop, edge, physical system 사이를 연결하는 **안정적이고 versioned된 contract**를 관리합니다.

## 현재 구현된 스켈레톤

code-level contract skeleton은 다음 파일에 들어가 있습니다.

- `src/siqoq/sensors.py` — `SensorSample` 및 `SensorAdapter` protocol
- `src/siqoq/inference.py` — `Detection` 및 `InferenceAdapter` protocol
- `src/siqoq/events.py` — versioned `SemanticEvent` envelope
- `src/siqoq/transport.py` — event publisher protocol 및 transport
- `src/siqoq/policy.py` — policy decision 및 safety gate
- `src/siqoq/actuation.py` — `ActionResult` 및 actuator adapter protocol
- `src/siqoq/capabilities.py` — best-effort runtime capability discovery
- `src/siqoq/scenario.py` — fixture 기반 scenario pipeline

이 구현들은 향후 public API를 확정한 것이 아니라 **확장 가능한 최소 골격**입니다. 개별 contract의 versioned v0 초안은 이 디렉터리에 함께 있습니다.

## 예정된 명세

### Sensor Contract

Simulator/vendor API에 종속되지 않는 sensor sample과 lifecycle을 정의합니다.

초기 범위:

- source identity / capability metadata
- timestamp / sequence number
- 특정 image transport를 강제하지 않는 frame metadata
- health/readiness state
- simulated/physical provenance
- optional calibration metadata

### Semantic Event Contract

Detection, classification, tracking, anomaly, state change 같은 model-independent perception event를 정의합니다.

초기 범위:

- versioned envelope
- event ID / type / source
- confidence / model provenance
- correlation / trace ID
- timestamp / source sequence
- 큰 raw artifact는 event body에 직접 넣기보다 reference 사용

### Action Contract

Reasoning/policy가 실제 physical execution으로 넘어가기 전에 사용하는 request/result contract를 정의합니다.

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

현재 스켈레톤은 safe-by-default이며 mock 전용입니다. `policy.decide()`는 event를 `MockAction`(`mock=True`)으로 매핑하고, 매핑되지 않은 event type이나 낮은 confidence에는 `noop`을 돌려주며, `SafetyGate`는 action을 `noop`으로 낮출 수만 있고, 유일한 `ActuatorAdapter`인 `MockActuatorAdapter`는 실제 hardware를 전혀 건드리지 않습니다. 위 다이어그램의 `ActionRequest`와 `ActionAdapter`는 코드가 아니라 예정된 이름입니다. [Action Contract v0](action-contract.ko.md)를 참고하세요.

초기 범위:

- action type / target
- requested parameters
- constraints / expiration
- policy/safety decision
- execution status/result
- correlation / audit metadata

### Runtime Manifest

Siqoq workload를 portable하게 선언하는 형식을 정의합니다.

예상 항목:

- sensor requirements
- model/runtime requirements
- CPU/GPU/accelerator constraints
- transport configuration
- telemetry configuration
- action capability
- deployment profile

첫 declarative workload 형식은 `siqoq.workload.WorkloadSpec`으로 구현되어 있습니다([Workload Spec](workload-spec.ko.md), `siqoq workload validate` 참고). 더 넓은 manifest는 아직 개요 단계이며 [Runtime/Capability Contract 개요](runtime-capability-outline.ko.md)를 참고하세요. best-effort host capability는 `siqoq capabilities`로 출력할 수 있습니다.

### Capability Contract

Edge node, simulator, adapter가 무엇을 제공할 수 있는지 vendor-specific API를 core scheduler/runtime에 노출하지 않고 표현합니다.

현재 dependency-free bootstrap(`siqoq.capabilities.discover()`)은 OS와 architecture, 각 optional extra(vision, NATS, MQTT, observability)의 import 가능 여부, GPU probe tool(`nvidia-smi`)이 `PATH`에 있는지(실행하지는 않음)를 보고합니다. sensor/actuator discovery는 adapter별 probe가 추가되기 전까지 비워 둡니다.

## Versioning 원칙

- 필요한 경우 contract version을 implementation package와 독립적으로 관리
- additive/compatible change 우선
- vendor SDK type을 core schema에 포함하지 않음
- 큰 binary sensor payload는 semantic event에 직접 포함하기보다 reference 사용
- safety-sensitive action field는 compatibility review 필수
- simulator와 physical implementation은 같은 conformance test를 공유

## Conformance 원칙

Adapter가 단순히 실행된다고 지원 완료로 보지 않습니다. 공통 contract conformance suite를 통과해야 supported adapter로 간주합니다.

```text
RecordedVideoAdapter ─┐
WebcamAdapter ────────┼─→ Sensor Contract Conformance
IsaacSimAdapter ──────┤
ROS2CameraAdapter ────┘
```

이 구조가 Siqoq의 simulation-to-reality portability를 검증하는 핵심 기반이 됩니다.
