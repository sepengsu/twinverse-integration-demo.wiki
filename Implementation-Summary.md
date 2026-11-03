# Super Agent 구현 사항 정리

> 이 페이지는 구현 당시의 기록입니다. 현재 기본 실행 방식과 설정은 [프로젝트 개요](Project-Overview)를 우선 확인하세요. 아래의 `docs/...` 표기는 원본 문서 경로이며 이 Wiki에서는 [대시보드 안내](Dashboard-Guide)와 [Phase 3 안내](Phase-3-Supervisor)에 해당합니다.

> 현재 기본 실행 방식은 Agent·기능 직접 실행(`workflow_mode: "direct"`)입니다. 이 문서의 공정 계획 → 로봇 경로 시나리오는 `workflow_mode: "process_then_robot"`로 선택하는 옵션입니다. 최신 사용법은 [프로젝트 개요](Project-Overview)와 [대시보드 안내](Dashboard-Guide)를 참고하세요.

이 문서는 현재 `super-agent` 프로젝트에 구현된 내용을 한 번에 확인하기 위한 요약 문서입니다.

현재 구현 범위는 다음 세 단계입니다.

- Phase 1: CAU Dummy Process A2A Agent
- Phase 2: SKKU Twinverse Robot A2A Agent
- Phase 3: Supervisor + Capability Registry + Task Graph + Shared Task State

Supervisor, Capability Registry, CAU-SKKU A2A orchestration은 Phase 3에서 구현되었습니다. 자세한 내용은 [Phase 3 Supervisor](Phase-3-Supervisor)를 기준으로 확인하면 됩니다.

## 1. 프로젝트 개요

이 프로젝트의 목표는 기관별 Agent를 A2A로 독립 실행 가능하게 만들고, 이후 Supervisor가 각 Agent를 조정할 수 있도록 기반 구조를 잡는 것입니다.

현재 구조는 다음과 같습니다.

```text
Official A2A Client
  |
  v
Supervisor A2A/REST Agent :9000
  |
  +--> Capability Registry
  |
  +--> CAU Process A2A Agent :9002
  |      |
  |      +--> CauBackend Protocol
  |             |
  |             +--> DummyCauBackend
  |
  +--> SKKU Robot A2A Agent :9001
         |
         +--> RobotBackend Protocol
                |
                +--> TwinverseMcpBackend
                       |
                       +--> Twinverse FastMCP :8000/mcp
                              |
                              +--> Unity / Twinverse
```

중요한 설계 원칙은 다음입니다.

- CAU와 SKKU는 각각 standalone A2A Agent로 동작합니다.
- A2A executor는 backend protocol만 바라봅니다.
- 실제 backend 구현은 Protocol 뒤로 숨깁니다.
- Supervisor는 CAU/SKKU를 직접 backend import 없이 A2A로만 호출합니다.
- CAU ProcessPlanArtifact는 Task Transformer를 통해 SKKU RobotTaskRequest로 변환됩니다.
- 실제 구동 편의를 위해 local stack runner와 workflow client를 제공합니다.
- Twinverse MCP Client Agent와 같은 `SUPERVISOR_AGENT_MODEL`, `SUPERVISOR_AGENT_KWARGS` env 이름을 지원합니다.
- Federation Agent, Redis, Kafka 등 추가 인프라는 도입하지 않았습니다.

실제 구동용 코드는 다음입니다.

```text
src/super_agent/supervisor/run_stack.py
src/super_agent/supervisor/send_workflow.py
```

`run_stack.py`는 CAU, SKKU, Supervisor를 한 번에 실행하는 local stack runner입니다. `--start-twinverse`를 붙이면 sibling `twinverse` repo의 FastMCP 서버도 함께 시작합니다.

`send_workflow.py`는 실행 중인 Supervisor의 `/workflow` endpoint로 pilot workflow request를 보내는 client입니다.

Twinverse와 맞춘 supervisor LLM 설정은 다음입니다.

```text
SUPERVISOR_AGENT_MODEL="openrouter:gemini-3-flash-preview"
SUPERVISOR_AGENT_KWARGS='{"reasoning_effort":"minimal"}'
```

이 값은 내부적으로 다음 config에 병합됩니다.

```yaml
llm:
  supervisor_agent_model: openrouter:gemini-3-flash-preview
  supervisor_agent_kwargs:
    reasoning_effort: minimal
```

Provider API key는 비밀값이므로 문서/health/config dump에 포함하지 않습니다. 실제 LLM-backed planner/client를 켤 때만 로컬 `.env` 또는 OS 환경변수에 `OPENROUTER_API_KEY`나 `OPENAI_API_KEY`를 둡니다.

## 2. 패키지 및 의존성

프로젝트 패키지 이름은 `super-agent`입니다.

Python import package 이름은 `super_agent`입니다.

주요 의존성은 다음과 같습니다.

```toml
a2a-sdk[http-server]>=1.1.2,<2
fastmcp>=4.0.3,<5
pydantic>=2.12,<3
python-dotenv>=1.2,<2
pyyaml>=6.0,<7
uvicorn>=0.30,<1
```

`a2a-sdk[http-server]`는 공식 A2A SDK의 HTTP/JSON REST route를 사용하기 위해 필요합니다.

`fastmcp`는 SKKU Agent가 Twinverse MCP 서버와 통신할 때 사용합니다.

## 3. 현재 디렉터리 구조

주요 파일 구조는 다음과 같습니다.

```text
super-agent/
  pyproject.toml
  README.md
  .env.example

  config/
    agents.yaml
    fixtures/
      cau_process_plan.yaml

  docs/
    phase1_cau_a2a_implementation.md
    implementation_summary.md

  src/
    agent_shared/
      a2a.py
      config.py
    cau/
      contracts.py
      backend.py
      dummy_backend.py
      a2a_executor.py
      a2a_server.py
    skku/
      models.py
      backend.py
      prompts.py
      executor.py
      app.py
      backends/twinverse_mcp.py
    super_agent/
      supervisor/
        app.py
        executor.py
        workflow.py
        requests.py
        registry.py
        dashboard.py
        a2a_client.py
        run_stack.py
        send_workflow.py
    ui/
      index.html
      app.js
      styles.css
      monitor.css
    unist/unity/A2APathPreview.cs

  tests/
    test_config.py
    test_cau_dummy_backend.py
    test_cau_a2a_integration.py
    test_skku_a2a_integration.py
```

설정 로더는 `src/agent_shared/config.py`입니다.

## 4. 설정 구조

기본 설정 파일은 다음입니다.

```text
config/agents.yaml
```

현재 agent는 두 개입니다.

```yaml
agents:
  skku_robot:
    name: skku-twinverse-agent
    a2a:
      port: 9001
      base_url: http://127.0.0.1:9001
    backend:
      type: mcp
    mcp:
      transport: streamable-http
      url: http://127.0.0.1:8000/mcp

  cau_process:
    name: cau-process-agent
    a2a:
      port: 9002
      base_url: http://127.0.0.1:9002
    backend:
      type: dummy
    dummy:
      fixture_file: config/fixtures/cau_process_plan.yaml
```

설정 우선순위는 다음입니다.

1. OS 환경변수
2. `.env`
3. YAML
4. 코드 기본값

지원하는 주요 환경변수 alias는 다음입니다.

```text
SKKU_AGENT_URL=http://127.0.0.1:9001
SKKU_AGENT_HOST=127.0.0.1
SKKU_AGENT_PORT=9001
TWINVERSE_MCP_URL=http://127.0.0.1:8000/mcp
TWINVERSE_MCP_TIMEOUT_SECONDS=60

CAU_AGENT_URL=http://127.0.0.1:9002
CAU_AGENT_HOST=127.0.0.1
CAU_AGENT_PORT=9002
```

generic override는 `SUPER_AGENT_` prefix와 `__` 중첩 구분자를 사용합니다.

예시:

```text
SUPER_AGENT_SUPERVISOR__PORT=9000
SUPER_AGENT_AGENTS__SKKU_ROBOT__A2A__PORT=9001
SUPER_AGENT_AGENTS__CAU_PROCESS__A2A__PORT=9002
```

## 5. 공통 A2A 유틸리티

공통 A2A helper는 다음 파일에 있습니다.

```text
src/agent_shared/a2a.py
```

역할은 다음입니다.

- Python dict를 A2A `Part.data`로 변환
- A2A `Part.data`를 Python dict로 변환
- protobuf timestamp 생성

A2A SDK v1.1.2 기준으로 별도 `DataPart` class가 아니라 `Part(data=google.protobuf.Value)` 구조를 사용합니다.

## 6. Phase 1: CAU Dummy Process A2A Agent

### 6.1 목표

CAU Agent는 제조 공정 계획을 담당하는 standalone A2A Agent입니다.

현재는 실제 CAU backend가 아니라 deterministic dummy backend를 사용합니다.

경로는 다음과 같습니다.

```text
Official A2A Client
  -> CAU Process A2A Agent :9002
  -> CauA2AExecutor
  -> CauBackend Protocol
  -> DummyCauBackend
  -> config/fixtures/cau_process_plan.yaml
  -> ProcessPlanArtifact
```

### 6.2 노출 capability

CAU Agent는 다음 capability를 A2A skill로 노출합니다.

```text
process_planning
equipment_selection
process_information
```

### 6.3 주요 파일

```text
src/cau/contracts.py
src/cau/backend.py
src/cau/dummy_backend.py
src/cau/a2a_executor.py
src/cau/a2a_server.py
config/fixtures/cau_process_plan.yaml
```

### 6.4 Contract

주요 request 모델은 다음입니다.

- `ProcessPlanningRequest`
- `EquipmentSelectionRequest`
- `ProcessInformationRequest`

주요 artifact 모델은 다음입니다.

- `ProcessPlanArtifact`
- `EquipmentSelectionArtifact`
- `ProcessInformationArtifact`
- `ErrorArtifact`

예시 request:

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

예시 artifact 핵심:

```json
{
  "artifact_type": "process_plan",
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

### 6.5 상태 흐름

정상 흐름:

```text
TASK_STATE_SUBMITTED
  -> TASK_STATE_WORKING
  -> artifact 추가
  -> TASK_STATE_COMPLETED
```

오류 흐름:

```text
invalid input
  -> error artifact
  -> TASK_STATE_INPUT_REQUIRED

unsupported capability
  -> error artifact
  -> TASK_STATE_REJECTED

backend failure
  -> error artifact
  -> TASK_STATE_FAILED

cancel
  -> TASK_STATE_CANCELED
```

### 6.6 실행

```powershell
uv run python -m cau.a2a_server
```

기본 주소:

```text
http://127.0.0.1:9002
```

Agent Card:

```text
http://127.0.0.1:9002/.well-known/agent-card.json
```

## 7. Phase 2: SKKU Twinverse Robot A2A Agent

### 7.1 목표

SKKU Agent는 기존 Twinverse FastMCP 기반 robot planning system을 A2A Agent로 감싸는 standalone Agent입니다.

경로는 다음과 같습니다.

```text
Official A2A Client
  -> SKKU Robot A2A Agent :9001
  -> SkkuA2AExecutor
  -> RobotBackend Protocol
  -> TwinverseMcpBackend
  -> Existing FastMCP Server :8000/mcp
  -> Unity / Twinverse
  -> RobotPlanArtifact
```

### 7.2 Twinverse FastMCP 조사 결과

Twinverse MCP 서버 위치:

```text
../twinverse/twinverse-mcp-server
```

CLI:

```powershell
uv run --package twinverse-mcp-server twinverse-mcp-server http
uv run --package twinverse-mcp-server twinverse-mcp-server stdio
uv run --package twinverse-mcp-server twinverse-mcp-server kafka
```

지원 transport:

```text
stdio
kafka
streamable-http
```

기본 streamable HTTP endpoint:

```text
http://localhost:8000/mcp
```

확인한 MCP tool:

```text
execute_csharp_code
execute_menu_item
get_region_of_interest
manage_asset
manage_editor
manage_gameobject
manage_path
manage_scenario
manage_scene
manage_script
move_tcp_to_object_offset
move_tcp_to_object_offset_by_table
move_tcp_to_object_left_front_corner
read_console
see_physical_world
see_virtual_objects
```

로봇 경로 관련 핵심 tool은 `manage_path`입니다.

`manage_path`는 Twinverse MQTT `TwinCommand`를 publish하여 Unity/Twinverse runtime으로 명령을 전달합니다.

### 7.3 SKKU A2A capability

SKKU Agent는 개별 FastMCP tool을 그대로 A2A skill로 노출하지 않습니다.

시스템 수준 capability만 노출합니다.

```text
robot_path_planning
robot_state_query
path_validation
```

### 7.4 주요 파일

```text
src/skku/models.py
src/skku/backend.py
src/skku/prompts.py
src/skku/executor.py
src/skku/app.py
src/skku/backends/twinverse_mcp.py
tests/test_skku_a2a_integration.py
```

### 7.5 RobotBackend Protocol

`RobotBackend`는 다음 메서드를 정의합니다.

```python
async def plan_robot_task(request: RobotTaskRequest) -> RobotPlanArtifact
async def get_robot_state(request: RobotTaskRequest) -> RobotStateArtifact
async def validate_robot_plan(
    request: RobotTaskRequest,
    plan: RobotPlanArtifact | None = None,
) -> PathValidationArtifact
```

현재 구현체는 다음입니다.

```text
TwinverseMcpBackend
```

추후 가능한 구현체:

```text
RosBackend
SimulationBackend
```

### 7.6 Request Contract

주요 request 모델은 `RobotTaskRequest`입니다.

예시:

```json
{
  "schema_version": "1.0",
  "request_id": "REQ-RP-001",
  "global_task_id": "TASK-001",
  "capability": "robot_path_planning",
  "input": {
    "goal": "Move Part_A from InputStation to Machine_01",
    "part_id": "Part_A",
    "source": "InputStation",
    "destination": "Machine_01",
    "target_equipment_id": "Machine_01",
    "constraints": {
      "collision_free": true,
      "known_objects": ["InputStation", "Machine_01"]
    }
  },
  "execution_mode": "plan_only"
}
```

`global_task_id`는 A2A SDK의 `task_id`와 분리되어 있습니다.

### 7.7 Result Contract

주요 artifact는 다음입니다.

- `RobotPlanArtifact`
- `RobotStateArtifact`
- `PathValidationArtifact`
- `ErrorArtifact`

`RobotPlanArtifact` 예시:

```json
{
  "schema_version": "1.0",
  "artifact_type": "robot_plan",
  "global_task_id": "TASK-001",
  "plan_id": "RP-001",
  "status": "validated",
  "execution_mode": "plan_only",
  "source": "InputStation",
  "destination": "Machine_01",
  "targets": [
    {
      "target_id": "Target_001",
      "object_id": "Machine_01",
      "role": "destination_anchor",
      "anchor": "left_front_top",
      "offset": [0.0, 0.05, 0.0]
    }
  ],
  "path": {
    "path_id": "Path_001",
    "transport": "mcp",
    "tool_actions": [
      "make_path",
      "make_object_anchor_target",
      "connect_targets"
    ]
  },
  "validation": {
    "collision_free": true,
    "checks": [
      "request_schema_valid",
      "execution_mode_plan_only",
      "manage_path_make_path_published",
      "manage_path_make_object_anchor_target_published",
      "no_start_path_or_physical_motion"
    ]
  }
}
```

### 7.8 Safety Policy

Phase 2는 planning/validation only입니다.

허용 흐름:

```text
Plan
  -> Validate
  -> Return Artifact
```

자동 호출 금지:

```text
start_path
simulation_start
real_start
move_tcp
move_tcp_to_object_anchor
move_tcp_to_object_offset
move_tcp_to_object_offset_by_table
move_tcp_to_object_left_front_corner
run_physical_trajectory
start_trajectory
drive_to_object_anchor
homing
execute_menu_item
execute_csharp_code
```

현재 `TwinverseMcpBackend`는 plan-only mode에서 다음 `manage_path` action만 사용합니다.

```text
make_path
make_object_anchor_target
connect_targets
```

따라서 실제 robot motion이나 gripper actuation은 자동 실행하지 않습니다.

### 7.9 Error Handling

SKKU Agent는 다음 오류를 명시적으로 처리합니다.

```text
invalid request schema
unknown source/destination object
unsupported capability
MCP server unavailable
required MCP tool unavailable
path generation failure
path validation failure
timeout or backend failure
blocked execution action
```

A2A 상태 매핑:

```text
invalid schema
  -> TASK_STATE_INPUT_REQUIRED

unknown object
  -> TASK_STATE_INPUT_REQUIRED

unsupported capability
  -> TASK_STATE_REJECTED

blocked execution action
  -> TASK_STATE_REJECTED

MCP unavailable
  -> TASK_STATE_FAILED

path generation / validation failure
  -> TASK_STATE_FAILED

success
  -> TASK_STATE_COMPLETED
```

### 7.10 실행

먼저 Twinverse FastMCP 서버를 실행합니다.

```powershell
cd ..\twinverse
uv run --package twinverse-mcp-server twinverse-mcp-server http
```

그 다음 `super-agent`에서 SKKU A2A Agent를 실행합니다.

```powershell
uv run python -m skku.app
```

기본 주소:

```text
http://127.0.0.1:9001
```

Agent Card:

```text
http://127.0.0.1:9001/.well-known/agent-card.json
```

Health check:

```text
http://127.0.0.1:9001/health
```

## 8. 테스트

테스트 파일은 다음입니다.

```text
tests/test_config.py
tests/test_cau_dummy_backend.py
tests/test_cau_a2a_integration.py
tests/test_skku_a2a_integration.py
```

### 8.1 Config 테스트

검증 내용:

- YAML 설정 로드
- `.env` override
- OS 환경변수가 `.env`보다 우선되는지
- legacy `super_agent` key와 `supervisor` key 호환

### 8.2 CAU 테스트

검증 내용:

- Dummy backend deterministic behavior
- `PP-001` process plan 반환
- `load -> machining -> unload` operation 순서
- 공식 A2A client로 CAU Agent end-to-end 호출

### 8.3 SKKU 테스트

Phase 2 요구 테스트를 포함합니다.

```text
P2-T1 robot_state_query
P2-T2 simple robot_path_planning
P2-T3 invalid object / missing information
P2-T4 FastMCP unavailable
```

테스트는 실제 Unity 없이도 검증할 수 있도록 in-process FastMCP fake server를 사용합니다.

P2-T2는 다음 흐름을 검증합니다.

```text
Official A2A Client
  -> SKKU A2A Agent
  -> TwinverseMcpBackend
  -> FastMCP manage_path tool
  -> RobotPlanArtifact
```

또한 `start_path`, `real_start` 등이 호출되지 않는지도 확인합니다.

### 8.4 테스트 실행

```powershell
$env:UV_CACHE_DIR='.\.uv-cache'
uv run python -m unittest discover -s tests -v
```

마지막 확인 결과:

```text
Ran 17 tests in 20.101s

OK
```

## 9. 실행 명령 요약

CAU Agent:

```powershell
uv run python -m cau.a2a_server
```

SKKU Twinverse FastMCP:

```powershell
cd ..\twinverse
uv run --package twinverse-mcp-server twinverse-mcp-server http
```

SKKU Agent:

```powershell
uv run python -m skku.app
```

Supervisor Agent:

```powershell
uv run python -m super_agent.supervisor.app
```

전체 local stack:

```powershell
uv run python -m super_agent.supervisor.run_stack
```

Twinverse FastMCP 포함 전체 local stack:

```powershell
uv run python -m super_agent.supervisor.run_stack --start-twinverse
```

workflow 요청:

```powershell
uv run python -m super_agent.supervisor.send_workflow --global-task-id TASK-001 --part-id Part_A --pretty
```

설정 출력:

```powershell
uv run python -m agent_shared.config
```

전체 테스트:

```powershell
uv run python -m unittest discover -s tests -v
```

## 10. 현재 남은 제한사항

Phase 3 기준으로 의도적으로 남겨둔 항목은 다음입니다.

- 실제 CAU backend adapter
- 실제 SKKU physical execution approval flow
- LLM 기반 planner
- persistent StateStore
- registry hot-reload / discovery
- 인증/권한 처리
- 관측성/trace correlation
- Redis, Kafka 등 외부 orchestration infrastructure
- Federation Agent

## 11. 다음 단계 제안

Phase 4 구현 순서는 다음이 좋습니다.

1. `LLMTaskPlanner` 추가
2. real CAU backend adapter 추가
3. persistent `StateStore` 추가
4. Agent Card 기반 registry discovery 또는 hot-reload 추가
5. retry/backoff와 observability 보강
6. physical execution은 별도 명시 승인 flow가 생기기 전까지 계속 비활성 유지

현재까지는 CAU와 SKKU가 각각 독립 A2A Agent로 검증되었고, Supervisor가 두 Agent를 A2A로 순차 orchestration하는 Phase 3 경로까지 검증된 상태입니다.
