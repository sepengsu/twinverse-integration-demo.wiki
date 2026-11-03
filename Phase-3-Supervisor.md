# Phase 3 Supervisor Integration 구현 문서

> 이 페이지는 Phase 3 당시의 기록입니다. 현재 실행 방식은 [Supervisor 안내](Supervisor-Agent)와 [대시보드·Unity 시연](Dashboard-Guide)을 우선 확인하세요. 아래의 `docs/...` 표기는 원본 문서 경로입니다.

> 현재 기본 실행 방식은 Agent·기능 직접 실행(`workflow_mode: "direct"`)입니다. 이 문서의 공정 계획 → 로봇 경로 시나리오는 `workflow_mode: "process_then_robot"`로 선택하는 옵션입니다. 최신 사용법은 [프로젝트 개요](Project-Overview)와 [대시보드 안내](Dashboard-Guide)를 참고하세요.

이 문서는 프로젝트 최상위 폴더를 기준으로 Phase 3에서 구현한 Supervisor 기반 CAU-SKKU 연동 내용을 정리합니다.

Phase 3의 목적은 한 문장짜리 제조 목표를 Supervisor가 작은 작업 그래프로 분해하고, Capability Registry로 CAU/SKKU Agent를 동적으로 찾아, 각 작업을 A2A로 위임한 뒤 결과 artifact를 공통 상태로 통합하는 것입니다.

## 1. 구현 결과 요약

구현된 흐름은 다음과 같습니다.

```text
User / Official A2A Client
  |
  v
Supervisor :9000
  |
  v
DeterministicPilotPlanner
  |
  v
TaskGraph
  |
  v
CapabilityRegistry
  |
  +--> CAU Process Agent :9002
  |      |
  |      +--> ProcessPlanArtifact
  |
  +--> Task Transformer
         |
         v
      SKKU Robot Agent :9001
         |
         +--> Twinverse FastMCP :8000/mcp
         |
         +--> RobotPlanArtifact
  |
  v
SharedTaskState
```

Supervisor는 CAU/SKKU backend를 직접 import하지 않습니다. CAU와 SKKU 호출은 `A2AAgentClient`를 통해 공식 A2A SDK로만 수행합니다.

## 2. 추가된 파일

Phase 3에서 새로 추가한 주요 파일은 다음입니다.

```text
src/super_agent/supervisor/a2a_client.py
src/super_agent/supervisor/workflow.py
src/super_agent/supervisor/requests.py
src/super_agent/supervisor/registry.py
src/super_agent/supervisor/run_stack.py
src/super_agent/supervisor/send_workflow.py

src/super_agent/supervisor/__init__.py
src/super_agent/supervisor/app.py
src/super_agent/supervisor/executor.py

tests/test_phase3_supervisor.py
docs/phase3_supervisor_integration.md
```

## 3. 수정된 파일

수정한 기존 파일은 다음입니다.

```text
src/agent_shared/config.py
config/agents.yaml
README.md
docs/implementation_summary.md
```

변경 목적은 다음과 같습니다.

- `src/agent_shared/config.py`
  - `RegistryConfig` 추가
  - `PilotConfig` 추가
  - `AppConfig.registry`, `AppConfig.pilot` 추가

- `config/agents.yaml`
  - `registry.allow_first_candidate_for_duplicates` 추가
  - `pilot.default_source` 추가
  - Twinverse-compatible `llm.supervisor_agent_model`, `llm.supervisor_agent_kwargs` 추가
  - SKKU capability를 실제 Phase 2 Agent Card와 맞게 수정
    - `robot_path_planning`
    - `robot_state_query`
    - `path_validation`

- `README.md`
  - Supervisor 실행 방법, local stack runner, `/workflow` client 예시 추가

- `docs/implementation_summary.md`
  - Phase 3 구현 완료 상태와 실제 구동 코드 반영

## 4. 기관별 독립 실행 파일

CAU와 SKKU의 A2A 서버 경계는 유지합니다. Agent Card는 각 서버 파일에 있습니다.

```text
src/cau/contracts.py
src/cau/backend.py
src/cau/dummy_backend.py
src/cau/a2a_executor.py
src/cau/a2a_server.py

src/skku/models.py
src/skku/backend.py
src/skku/prompts.py
src/skku/executor.py
src/skku/app.py
src/skku/backends/twinverse_mcp.py
```

즉, Phase 3는 기존 standalone CAU/SKKU Agent 위에 Supervisor 계층만 얹는 방식입니다.

## 5. Capability Registry

Registry는 `config/agents.yaml`의 `agents` 설정에서 enabled agent와 capability를 읽습니다.

현재 registry entry는 다음과 같습니다.

```text
cau_process
  endpoint: http://127.0.0.1:9002
  capabilities:
    - process_planning
    - equipment_selection
    - process_information

skku_robot
  endpoint: http://127.0.0.1:9001
  capabilities:
    - robot_path_planning
    - robot_state_query
    - path_validation
```

해결 규칙은 다음입니다.

- 후보가 0개이면 `UnsupportedCapabilityError`
- 후보가 1개이면 해당 `AgentEndpoint` 반환
- 후보가 여러 개이면 기본적으로 `AmbiguousCapabilityError`
- 단, `registry.allow_first_candidate_for_duplicates: true`인 경우 deterministic first candidate 반환

Supervisor는 `CapabilityRegistry.resolve(capability)`로 endpoint를 찾습니다.

## 5.1 Twinverse-compatible LLM env 설정

Sibling `twinverse` repo의 MCP Client Agent는 다음 env 키를 사용합니다.

```text
SUPERVISOR_AGENT_MODEL="openrouter:gemini-3-flash-preview"
SUPERVISOR_AGENT_KWARGS='{"reasoning_effort":"minimal"}'
```

super-agent도 같은 키를 읽도록 맞췄습니다. 내부 config에서는 다음 위치로 병합됩니다.

```yaml
llm:
  supervisor_agent_model: openrouter:gemini-3-flash-preview
  supervisor_agent_kwargs:
    reasoning_effort: minimal
```

Generic override도 가능합니다.

```text
SUPER_AGENT_LLM__SUPERVISOR_AGENT_MODEL=openrouter:gemini-3-flash-preview
SUPER_AGENT_LLM__SUPERVISOR_AGENT_KWARGS='{"reasoning_effort":"minimal"}'
```

Provider API key는 config dump나 health 응답에 노출하지 않습니다. 실제 LLM-backed planner/client를 켤 때만 로컬 `.env` 또는 OS 환경변수에 둡니다.

```text
OPENROUTER_API_KEY=...
OPENAI_API_KEY=...
```

현재 Phase 3 execution loop는 여전히 deterministic planner를 사용합니다. 이 LLM 설정은 Phase 4의 `LLMTaskPlanner`가 기존 Twinverse Agent와 같은 model/env naming을 쓰도록 미리 맞춘 것입니다.

## 6. Agent 주소 선택

현재 구조는 다음입니다.

```text
SupervisorWorkflowExecutor
  |
  v
CapabilityRegistry
```

별도 resolver 계층 없이 설정 기반 `CapabilityRegistry`를 Supervisor가 직접 사용합니다.

## 7. Task Graph 구조

Phase 3의 deterministic pilot planner는 아래 그래프만 생성합니다.

```text
T1
  capability: process_planning
  depends_on: []

T2
  capability: robot_path_planning
  depends_on: [T1]
```

`TaskGraph`가 제공하는 기능은 다음입니다.

- task 추가
- dependency 조회
- ready task 계산
- working/completed/failed/input_required 상태 반영
- upstream 실패 시 downstream task를 `blocked` 처리

`global_task_id`와 A2A SDK의 `task.id`는 분리했습니다. `global_task_id`는 전체 workflow ID이고, 각 A2A 응답의 `task.id`는 `TaskNode.a2a_task_id`에 따로 저장됩니다.

## 8. Shared Task State schema

Supervisor가 반환하는 공통 상태는 `SharedTaskState`입니다.

예시 구조:

```json
{
  "global_task_id": "TASK-001",
  "user_goal": "Generate a process plan for Part_A and create the required robot handling plan.",
  "status": "completed",
  "tasks": {
    "T1": {
      "task_node_id": "T1",
      "capability": "process_planning",
      "status": "completed",
      "depends_on": [],
      "assigned_agent_id": "cau_process",
      "a2a_task_id": "..."
    },
    "T2": {
      "task_node_id": "T2",
      "capability": "robot_path_planning",
      "status": "completed",
      "depends_on": ["T1"],
      "assigned_agent_id": "skku_robot",
      "a2a_task_id": "..."
    }
  },
  "artifacts": {
    "process_plan": {},
    "robot_plan": {}
  },
  "errors": [],
  "metadata": {
    "request_id": null,
    "schema_version": "1.0"
  }
}
```

현재 저장소는 `InMemoryStateStore`입니다. Redis나 DB는 아직 도입하지 않았습니다.

## 9. CAU → SKKU transformation logic

변환은 `src/super_agent/supervisor/requests.py`에 있습니다.

입력:

```text
CAU ProcessPlanArtifact
```

출력:

```text
SKKU RobotTaskRequest
```

현재 규칙:

- `ProcessPlanArtifact.machine_id` → `RobotTaskRequest.input.destination`
- `ProcessPlanArtifact.machine_id` → `RobotTaskRequest.input.target_equipment_id`
- `ProcessPlanArtifact.part_id` → `RobotTaskRequest.input.part_id`
- source 우선순위
  1. `WorkflowRequest.source`
  2. process operation parameter의 `source`
  3. load operation parameter의 `station`
  4. `config/agents.yaml`의 `pilot.default_source`
- `execution_mode`은 항상 `plan_only`
- `constraints.collision_free`는 `true`
- `constraints.known_objects`는 `[source, destination]`

필수 정보가 없으면 `TransformationInputError`를 발생시킵니다.

## 10. Supervisor execution loop

Supervisor 실행 순서는 다음입니다.

1. `WorkflowRequest` 수신
2. `SharedTaskState` 생성
3. `DeterministicPilotPlanner`로 `TaskGraph` 생성
4. ready task 조회
5. `CapabilityRegistry`로 capability endpoint 확인
6. 공식 A2A SDK client로 downstream agent 호출
7. A2A task 상태와 artifact 수신
8. artifact를 기존 CAU/SKKU Pydantic model로 검증
9. `SharedTaskState.artifacts`에 저장
10. task 완료 처리
11. dependent task unlock
12. 필요 시 `ProcessPlanArtifact → RobotTaskRequest` 변환
13. 다음 A2A agent 호출
14. 최종 상태 통합
15. workflow 완료/실패/input_required 처리

## 11. Supervisor API

Supervisor는 두 가지 진입점을 제공합니다.

### REST API

```text
POST /workflow
GET  /workflow/{global_task_id}
GET  /health
```

예시:

```powershell
Invoke-RestMethod `
  -Method Post `
  -Uri http://127.0.0.1:9000/workflow `
  -ContentType "application/json" `
  -Body '{
    "global_task_id": "TASK-001",
    "goal": "Generate a process plan for Part_A and create the required robot handling plan.",
    "part_id": "Part_A"
  }'
```

### A2A API

Supervisor 자체도 A2A Agent입니다.

```text
GET  /.well-known/agent-card.json
POST /message:send
POST /message:stream
GET  /tasks/{id}
GET  /tasks
POST /tasks/{id}:cancel
```

A2A artifact 이름은 `shared_task_state`입니다.

## 12. Failure propagation

구현된 실패 전파 규칙은 다음입니다.

### CAU 실패

```text
T1 = failed
T2 = blocked
workflow = failed
```

SKKU는 호출되지 않습니다.

### CAU input_required

```text
T1 = input_required
T2 = blocked
workflow = input_required
```

오류 artifact는 `SharedTaskState.artifacts.error`와 `errors`에 저장됩니다.

### SKKU 실패

```text
T1 = completed
T2 = failed
workflow = failed
```

CAU의 `ProcessPlanArtifact`는 유지됩니다.

### unsupported capability

`CapabilityRegistry`가 `UnsupportedCapabilityError`를 발생시키고, workflow는 명확한 오류와 함께 실패합니다.

## 13. Safety guarantees

Phase 3는 계획과 검증에서 끝납니다.

Supervisor가 SKKU에 보내는 robot request는 항상 다음 조건을 만족합니다.

```json
{
  "execution_mode": "plan_only",
  "capability": "robot_path_planning"
}
```

Supervisor는 다음을 호출하지 않습니다.

- `start_path`
- `real_start`
- `simulation_start`
- `move_tcp*`
- physical robot motion
- physical trajectory
- gripper execution
- homing

SKKU Phase 2의 `TwinverseMcpBackend` safety policy도 그대로 유지됩니다.

테스트에서는 fake Twinverse MCP에 실제 호출된 `manage_path` action을 기록해서 다음만 호출되는지 검증했습니다.

```text
make_path
make_object_anchor_target
connect_targets
```

## 14. 실행 방법

의존성 설치:

```powershell
uv sync
```

실제 Twinverse MCP를 쓸 경우 먼저 sibling `twinverse` 프로젝트에서 MCP 서버를 실행합니다.

```powershell
cd ..\twinverse
uv run --package twinverse-mcp-server twinverse-mcp-server http
```

이 프로젝트에서 CAU, SKKU, Supervisor를 각각 실행합니다.

```powershell
uv run python -m cau.a2a_server
```

```powershell
uv run python -m skku.app
```

```powershell
uv run python -m super_agent.supervisor.app
```

기본 주소:

```text
Supervisor: http://127.0.0.1:9000
SKKU:       http://127.0.0.1:9001
CAU:        http://127.0.0.1:9002
Twinverse:  http://127.0.0.1:8000/mcp
```

### 14.1 전체 stack runner

Phase 3부터는 실제 구동 편의를 위해 local stack runner를 제공합니다.

```powershell
uv run python -m super_agent.supervisor.run_stack
```

이 명령은 다음 3개 프로세스를 현재 설정 기준으로 실행합니다.

```text
CAU A2A Agent        :9002
SKKU A2A Agent       :9001
Supervisor A2A/REST  :9000
```

실제 Twinverse FastMCP까지 함께 시작하려면 sibling `..\twinverse` repo가 있는 상태에서 다음을 사용합니다.

```powershell
uv run python -m super_agent.supervisor.run_stack --start-twinverse
```

Twinverse 경로가 다르면 다음처럼 지정합니다.

```powershell
uv run python -m super_agent.supervisor.run_stack `
  --start-twinverse `
  --twinverse-dir ..\twinverse
```

stack runner는 각 A2A service의 `/health`가 정상 응답할 때까지 기다린 뒤 URL을 출력합니다. 중지는 `Ctrl+C`입니다.

간단한 workflow까지 바로 한 번 보내려면 다음을 사용합니다.

```powershell
uv run python -m super_agent.supervisor.run_stack --start-twinverse --run-sample
```

### 14.2 실행 중인 Supervisor에 workflow 보내기

별도 터미널에서 다음 client를 사용할 수 있습니다.

```powershell
uv run python -m super_agent.supervisor.send_workflow `
  --global-task-id TASK-001 `
  --part-id Part_A
```

전체 JSON 응답을 보고 싶으면 `--pretty`를 붙입니다.

```powershell
uv run python -m super_agent.supervisor.send_workflow `
  --global-task-id TASK-001 `
  --part-id Part_A `
  --pretty
```

장비나 source를 명시하려면 다음처럼 전달합니다.

```powershell
uv run python -m super_agent.supervisor.send_workflow `
  --global-task-id TASK-002 `
  --part-id Part_A `
  --source InputStation `
  --requested-machine-id Machine_01 `
  --pretty
```

## 15. 테스트

실행한 테스트:

```powershell
$env:UV_CACHE_DIR='.\.uv-cache'
uv run python -m unittest tests.test_phase3_supervisor -v
uv run python -m unittest discover -s tests -v
```

결과:

```text
Phase 3 tests: Ran 8 tests OK
All tests:     Ran 17 tests OK
```

검증한 항목:

- P3-T1 Capability Registry resolution
- P3-T2 Task Graph dependency
- P3-T3 Artifact Transformation
- P3-T4 CAU → SKKU full orchestration through Supervisor A2A
- P3-T5 CAU failure blocks SKKU
- P3-T6 SKKU failure retains ProcessPlanArtifact
- P3-T7 Unsupported capability
- P3-T8 Physical execution safety

기존 Phase 1/2 테스트도 모두 통과했습니다.

## 16. 남은 제한사항

현재 Phase 3는 연구 prototype의 최소 성공 조건에 집중했습니다.

- planner는 `DeterministicPilotPlanner` 하나입니다.
- workflow는 `process_planning → robot_path_planning` pilot graph만 생성합니다.
- state store는 process-local in-memory입니다.
- registry는 YAML snapshot 기반입니다.
- 여러 후보 agent ranking은 없습니다.
- Federation Agent는 없습니다.
- Redis, Kafka orchestration, distributed workflow engine은 없습니다.
- CAU real backend는 없습니다.
- 인증/권한/멀티테넌시 처리는 없습니다.
- Supervisor UI는 없습니다.

## 17. 추천 Phase 4 작업

Phase 4에서 확장한다면 다음 순서를 권장합니다.

1. `LLMTaskPlanner` 추가
2. 더 풍부한 process artifact schema와 transformation rule 확장
3. real CAU backend adapter 추가
4. persistent `StateStore` 추가
5. registry hot-reload 또는 Agent Card 기반 discovery
6. observability/log correlation 추가
7. retry/backoff policy 개선
8. authentication/authorization 추가
9. optional Federation Agent 도입

Phase 3에서는 위 항목을 의도적으로 구현하지 않았습니다.
