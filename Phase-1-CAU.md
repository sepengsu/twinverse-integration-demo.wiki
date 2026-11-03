# Phase 1 CAU Dummy A2A Agent 구현 문서

> 이 페이지는 Phase 1 당시의 기록입니다. 현재 소스 구조·실행 명령은 [CAU 공정 Agent 안내](CAU-Agent)를 우선 확인하세요.

이 문서는 Phase 1 CAU 구현 당시의 내용을 설명합니다. 현재 소스 구조와 실행 명령은 `README.md`를 기준으로 확인합니다.

현재 목표는 전체 Super Agent 시스템을 한 번에 만드는 것이 아니라, 먼저 CAU 쪽 공정 Agent를 독립 A2A Agent로 세우는 것입니다. 즉, `Super -> A2A -> CAU Agent` 경로에서 CAU Agent가 공식 A2A SDK 기반으로 통신되고, 추후 실제 CAU REST/MQTT/A2A backend로 바꿀 수 있도록 내부 경계를 잡아두는 단계입니다.

## 현재 구현 범위

구현된 범위는 Phase 1입니다.

- CAU Dummy A2A Agent
- 공식 `a2a-sdk` 기반 HTTP/JSON A2A 서버
- CAU 기능 3개 노출
  - `process_planning`
  - `equipment_selection`
  - `process_information`
- deterministic dummy backend
- YAML/env 기반 설정
- Pydantic 기반 request/artifact contract
- 공식 A2A client를 사용한 end-to-end 테스트

아직 구현하지 않은 범위는 다음과 같습니다.

- Supervisor Agent
- Capability Registry
- SKKU Twinverse A2A wrapper
- Twinverse MCP 직접 호출
- 실제 CAU REST/MQTT/A2A backend 연결
- 물리 로봇 또는 Unity/Twinverse 실행 명령

## 전체 목표 아키텍처

최종적으로 바라보는 구조는 다음과 같습니다.

```text
User
  |
  v
Supervisor Agent
  |
  v
Capability Registry
  |
  +-----------------------------+
  |                             |
  v                             v
SKKU Robot Agent          CAU Process Agent
  |                             |
  v                             v
Twinverse MCP             CAU Backend
  |                             |
  v                             v
Unity / Twinverse          Process planning data
```

현재 구현된 것은 오른쪽의 `CAU Process Agent` 부분입니다.

```text
A2A Client
  |
  | HTTP+JSON A2A
  v
CAU Process Agent :9002
  |
  v
CauA2AExecutor
  |
  v
CauBackend Protocol
  |
  v
DummyCauBackend
  |
  v
config/fixtures/cau_process_plan.yaml
```

## 디렉터리 구조

현재 주요 소스 구조는 다음과 같습니다.

```text
src/
  agent_shared/
    config.py
    a2a.py
    demo_pacing.py
  cau/
    contracts.py
    backend.py
    dummy_backend.py
    a2a_executor.py
    a2a_server.py
  skku/
    app.py
    backends/
  unist/
    unity/A2APathPreview.cs
  super_agent/
    supervisor/
      app.py
      registry.py
      workflow.py
  ui/
    index.html
    app.js
    styles.css
    monitor.css
```

CAU와 SKKU 구현은 각각의 기관 패키지에 있고, Supervisor 구현은 `src/super_agent/supervisor`에 있습니다. UNIST는 현재 Unity 연동 스크립트만 있으며 A2A Agent는 아직 없습니다.

## 패키징 및 의존성

`pyproject.toml`에서 프로젝트를 실제 Python package로 빌드되도록 변경했습니다.

주요 의존성은 다음과 같습니다.

```toml
dependencies = [
    "a2a-sdk[http-server]>=1.1.2,<2",
    "fastmcp>=4.0.3,<5",
    "pydantic>=2.12,<3",
    "python-dotenv>=1.2,<2",
    "pyyaml>=6.0,<7",
    "uvicorn>=0.30,<1",
]
```

중요한 점은 `a2a-sdk[http-server]`입니다. A2A REST route를 공식 SDK의 Starlette route로 만들기 위해 필요합니다. 서버 실행에는 `uvicorn`을 사용합니다.

package 설정은 다음과 같습니다.

```toml
[tool.uv]
package = true

[tool.uv.build-backend]
module-name = "super_agent"
```

따라서 실행 모듈은 `super_agent` 기준입니다.

## 설정 구조

기본 설정 파일은 `config/agents.yaml`입니다.

현재 설정은 크게 세 부분입니다.

- `environment`
- `supervisor`
- `agents`

현재 agent는 두 개가 정의되어 있습니다.

- `skku_robot`
- `cau_process`

`skku_robot`은 Phase 2 이후를 위한 설정만 있습니다. 실제 호출은 아직 하지 않습니다.

`cau_process`는 현재 구현된 Dummy CAU A2A Agent입니다.

```yaml
agents:
  cau_process:
    name: cau-process-agent
    enabled: true
    mode: dummy
    description: Dummy CAU manufacturing-process agent exposed through A2A
    capabilities:
      - process_planning
      - equipment_selection
      - process_information
    a2a:
      host: 127.0.0.1
      port: 9002
      base_url: http://127.0.0.1:9002
      path_prefix: ""
      timeout_seconds: 60
      retries: 2
      streaming: false
    backend:
      type: dummy
    dummy:
      fixture_file: config/fixtures/cau_process_plan.yaml
    mcp: null
```

## 환경변수 규칙

설정 우선순위는 다음과 같습니다.

1. OS 환경변수
2. `.env`
3. YAML
4. 코드 기본값

기본 prefix는 `SUPER_AGENT_`입니다.

예시는 다음과 같습니다.

```text
SUPER_AGENT_CONFIG_FILE=config/agents.yaml
SUPER_AGENT_ENV_FILE=.env

SUPER_AGENT_SUPERVISOR__PORT=9100
SUPER_AGENT_AGENTS__CAU_PROCESS__A2A__PORT=9002
SUPER_AGENT_AGENTS__CAU_PROCESS__A2A__STREAMING=false
```

짧은 alias도 제공합니다.

```text
SKKU_AGENT_URL=http://127.0.0.1:9001
TWINVERSE_MCP_URL=http://127.0.0.1:8000/mcp
CAU_AGENT_URL=http://127.0.0.1:9002
CAU_AGENT_HOST=127.0.0.1
CAU_AGENT_PORT=9002
```

## CAU 통신 방식

CAU Agent는 공식 A2A SDK의 HTTP+JSON transport로 통신합니다.

기본 주소는 다음과 같습니다.

```text
http://127.0.0.1:9002
```

주요 endpoint는 공식 SDK route를 통해 제공됩니다.

```text
GET  /.well-known/agent-card.json
POST /message:send
POST /message:stream
GET  /tasks/{id}
GET  /tasks
POST /tasks/{id}:cancel
```

현재 `streaming`은 `false`로 설정했습니다. Phase 1에서는 non-streaming request/response 형태로 공정 계획 artifact를 받는 것을 우선 검증했습니다.

Agent Card에는 다음 skill이 노출됩니다.

- `process_planning`
- `equipment_selection`
- `process_information`

## A2A 상태 흐름

CAU executor는 A2A task mode로 동작합니다. 따라서 즉시 단일 message만 반환하지 않고, task 상태와 artifact를 생성합니다.

정상 흐름은 다음과 같습니다.

```text
TASK_STATE_SUBMITTED
  -> TASK_STATE_WORKING
  -> artifact 추가
  -> TASK_STATE_COMPLETED
```

오류 흐름은 다음과 같이 매핑했습니다.

```text
입력 부족/잘못된 JSON/필수 필드 누락
  -> error artifact
  -> TASK_STATE_INPUT_REQUIRED

지원하지 않는 capability
  -> error artifact
  -> TASK_STATE_REJECTED

backend 내부 실패
  -> error artifact
  -> TASK_STATE_FAILED

cancel 요청
  -> TASK_STATE_CANCELED
```

A2A의 `task_id`, `context_id`와 application-level의 `global_task_id`는 분리했습니다. 즉, A2A task 식별자는 protocol 계층의 ID이고, `global_task_id`는 Super Agent 전체 workflow에서 사용할 업무 ID입니다.

또한 `request_id`를 request contract에 넣었습니다. Dummy backend에서는 `(capability, request_id)`를 기준으로 cache를 두어 같은 요청을 반복해도 같은 artifact를 반환하도록 했습니다.

## CAU Request/Artifact Contract

CAU contract는 `src/cau/contracts.py`에 있습니다.

주요 request 모델은 다음과 같습니다.

- `ProcessPlanningRequest`
- `EquipmentSelectionRequest`
- `ProcessInformationRequest`

주요 artifact 모델은 다음과 같습니다.

- `ProcessPlanArtifact`
- `EquipmentSelectionArtifact`
- `ProcessInformationArtifact`
- `ErrorArtifact`

### ProcessPlanningRequest

예시:

```json
{
  "schema_version": "1.0",
  "request_id": "REQ-001",
  "global_task_id": "TASK-001",
  "capability": "process_planning",
  "part_id": "Part_A",
  "requested_machine_id": "Machine_01"
}
```

### ProcessPlanArtifact

Dummy backend는 fixture를 기반으로 다음과 같은 계획을 반환합니다.

```text
global_task_id: TASK-001
plan_id: PP-001
part_id: Part_A
machine_id: Machine_01
operations:
  1. load
  2. machining
  3. unload
```

operation은 `OperationStep`으로 구조화되어 있습니다.

```text
operation_id
name
sequence
part_id
resource_id
description
estimated_duration_seconds
parameters
```

## Dummy Backend

Dummy backend는 `src/cau/dummy_backend.py`에 있습니다.

역할은 다음과 같습니다.

- YAML fixture 로드
- deterministic process plan 반환
- deterministic equipment selection 반환
- deterministic process information 반환
- 같은 `(capability, request_id)` 요청에 같은 결과 반환
- 물리 장비나 외부 서버 호출 없음

fixture 파일은 다음입니다.

```text
config/fixtures/cau_process_plan.yaml
```

현재 fixture에는 다음 데이터가 있습니다.

- process plan
  - `PP-001`
  - `load`
  - `machining`
  - `unload`
- equipment selection
  - `Machine_01`
  - `Robot_01`
  - `Fixture_A`
- process information
  - supported processes
  - supported materials
  - notes

## Backend 교체 지점

실제 CAU 통신으로 바꿀 때는 `CauBackend` Protocol을 구현하는 adapter를 추가하면 됩니다.

현재 interface는 다음과 같습니다.

```python
class CauBackend(Protocol):
    async def create_process_plan(
        self,
        request: ProcessPlanningRequest,
    ) -> ProcessPlanArtifact:
        ...

    async def select_equipment(
        self,
        request: EquipmentSelectionRequest,
    ) -> EquipmentSelectionArtifact:
        ...

    async def get_process_information(
        self,
        request: ProcessInformationRequest,
    ) -> ProcessInformationArtifact:
        ...
```

추후 추가할 수 있는 backend는 다음과 같습니다.

- `RestCauBackend`
- `MqttCauBackend`
- `A2ACauBackend`

중요한 점은 `CauA2AExecutor`는 A2A protocol과 backend protocol 사이를 연결만 한다는 것입니다. 따라서 backend를 바꾸더라도 A2A Agent Card, endpoint, task 상태 흐름은 유지할 수 있습니다.

## A2A Executor

`src/cau/a2a_executor.py`의 `CauA2AExecutor`가 핵심 adapter입니다.

역할은 다음과 같습니다.

1. A2A `Message`에서 payload 추출
2. `capability` 확인
3. capability별 Pydantic request model 검증
4. `CauBackend` 호출
5. 결과를 A2A `Artifact`의 `Part.data`로 반환
6. 상태를 `submitted`, `working`, `completed`, `failed` 등으로 업데이트

SDK v1.1.2 기준으로 별도 `DataPart` class가 아니라 `Part(data=google.protobuf.Value)` 형태를 사용합니다. 그래서 `src/agent_shared/a2a.py`에 dict와 protobuf `Value`를 변환하는 helper를 두었습니다.

## A2A Server

`src/cau/a2a_server.py`가 standalone CAU 서버입니다.

주요 구성 요소는 다음과 같습니다.

- `build_agent_card(agent)`
- `create_cau_app(agent)`
- `main()`

서버 실행 시 내부적으로 다음을 구성합니다.

```text
DummyCauBackend
  -> CauA2AExecutor
  -> DefaultRequestHandlerV2
  -> InMemoryTaskStore
  -> Starlette routes
  -> uvicorn
```

서버 실행:

```powershell
uv run python -m cau.a2a_server
```

host/port override:

```powershell
uv run python -m cau.a2a_server --host 127.0.0.1 --port 9002
```

Agent Card 확인:

```powershell
Invoke-RestMethod http://127.0.0.1:9002/.well-known/agent-card.json
```

Health check:

```powershell
Invoke-RestMethod http://127.0.0.1:9002/health
```

## 테스트

테스트는 `tests` 아래에 있습니다.

```text
tests/test_config.py
tests/test_cau_dummy_backend.py
tests/test_cau_a2a_integration.py
```

### test_config.py

검증 내용:

- YAML 설정 로드
- `.env` override
- OS 환경변수가 `.env`보다 우선되는지
- `super_agent` legacy key와 `supervisor` key 호환

### test_cau_dummy_backend.py

검증 내용:

- Dummy backend가 `PP-001` process plan 반환
- operation 순서가 `load -> machining -> unload`인지
- 같은 request에 같은 artifact를 반환하는지

### test_cau_a2a_integration.py

가장 중요한 end-to-end 테스트입니다.

검증 흐름:

```text
uvicorn으로 CAU A2A app 실행
  -> 공식 A2A client 생성
  -> SendMessageRequest 전송
  -> Task 반환
  -> TASK_STATE_COMPLETED 확인
  -> process_plan artifact 확인
  -> TASK-001 / PP-001 / load-machining-unload 확인
```

테스트 실행:

```powershell
$env:UV_CACHE_DIR='.\.uv-cache'
uv run python -m unittest discover -s tests -v
```

마지막 확인 결과:

```text
Ran 6 tests in 0.948s

OK
```

## 현재 실행 흐름 예시

1. 서버 실행

```powershell
uv run python -m cau.a2a_server
```

2. A2A client가 request 전송

```json
{
  "schema_version": "1.0",
  "request_id": "REQ-001",
  "global_task_id": "TASK-001",
  "capability": "process_planning",
  "part_id": "Part_A",
  "requested_machine_id": "Machine_01"
}
```

3. 서버 내부 처리

```text
CauA2AExecutor
  -> ProcessPlanningRequest 검증
  -> DummyCauBackend.create_process_plan()
  -> ProcessPlanArtifact 생성
  -> A2A artifact로 반환
```

4. 반환 결과 핵심

```json
{
  "artifact_type": "process_plan",
  "request_id": "REQ-001",
  "global_task_id": "TASK-001",
  "plan_id": "PP-001",
  "part_id": "Part_A",
  "machine_id": "Machine_01",
  "operations": [
    {"name": "load"},
    {"name": "machining"},
    {"name": "unload"}
  ],
  "deterministic": true
}
```

## 왜 이 구조로 잡았는가

이 구조의 핵심은 protocol과 domain logic을 분리하는 것입니다.

```text
A2A protocol
  -> CauA2AExecutor
  -> CauBackend Protocol
  -> Dummy or Real backend
```

이렇게 하면 다음 장점이 있습니다.

- CAU 통신 방식이 REST/MQTT/A2A로 바뀌어도 A2A 서버 표면을 유지할 수 있습니다.
- Supervisor는 나중에 CAU Agent를 그냥 A2A Agent로만 보면 됩니다.
- `global_task_id` 같은 application ID와 A2A `task_id`를 섞지 않을 수 있습니다.
- Dummy 단계에서도 실제 protocol 테스트가 가능합니다.
- 물리 장비 실행 없이 공정 계획 contract를 먼저 안정화할 수 있습니다.

## 다음 Phase 제안

다음 구현 순서는 다음이 좋습니다.

1. SKKU Twinverse MCP wrapper Agent 추가
2. Agent capability registry 추가
3. Supervisor Agent 추가
4. Supervisor가 `process_planning` 요청을 CAU로 route
5. Supervisor가 CAU artifact를 바탕으로 SKKU/Twinverse 쪽 robot/digital twin 작업으로 route
6. 실제 CAU backend adapter 추가

Phase 2에서는 SKKU 쪽을 바로 Twinverse MCP에 붙이기보다, CAU처럼 A2A wrapper를 먼저 세우는 편이 좋습니다. 그러면 Supervisor는 CAU와 SKKU를 같은 방식의 A2A Agent로 다룰 수 있습니다.
