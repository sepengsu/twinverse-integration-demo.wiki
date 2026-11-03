# Super Agent Architecture Graph

> 이 페이지는 설계 당시의 구조도 복사본입니다. 현재 실행 방식은 [프로젝트 개요](Project-Overview)와 [Supervisor 안내](Supervisor-Agent)를 우선 확인하세요.

이 문서는 현재 `super-agent`에 직접 구현된 Phase 1~3 구조를 graph 형태로 정리한 문서입니다.

흰 배경 이미지 버전:

![Super Agent Architecture Graph - White](https://raw.githubusercontent.com/wiki/sepengsu/twinverse-integration-demo/assets/architecture_graph_white.svg)

## 1. 전체 실행 흐름

```text
User
  ↓
Supervisor :9000
  ↓
DeterministicPilotPlanner
  ↓
TaskGraph
  ↓
Capability Registry
  ↓
CAU Process Agent :9002
  ↓
ProcessPlanArtifact
  ↓
Task Transformer
  ↓
SKKU Robot Agent :9001
  ↓
Twinverse FastMCP :8000/mcp
  ↓
RobotPlanArtifact
  ↓
SharedTaskState
```

## 2. Pilot Task Graph

```mermaid
flowchart TD
    START([Start])

    T1["T1. Process Planning<br/>(CAU Agent)<br/>capability: process_planning"]
    A1["ProcessPlanArtifact<br/>part_id: Part_A<br/>machine_id: Machine_01<br/>operations: load / machining / unload"]

    TF["Task Transformer<br/>ProcessPlanArtifact → RobotTaskRequest"]

    T2["T2. Robot Path Planning<br/>(SKKU Agent)<br/>capability: robot_path_planning"]
    A2["RobotPlanArtifact<br/>path_id / validation / plan_only"]

    END([End])

    START --> T1
    T1 --> A1
    A1 --> TF
    TF --> T2
    T2 --> A2
    A2 --> END

    T2 -. depends_on .-> T1
```

## 3. Capability Registry Mapping

```mermaid
flowchart LR
    SUP[Supervisor]
    REG[Capability Registry]

    SUP -->|"resolve('process_planning')"| REG
    REG -->|"cau_process"| CAU["CAU Process Agent<br/>http://127.0.0.1:9002"]

    SUP -->|"resolve('robot_path_planning')"| REG
    REG -->|"skku_robot"| SKKU["SKKU Robot Agent<br/>http://127.0.0.1:9001"]

    CAU --> PP[ProcessPlanArtifact]
    PP --> TF[Task Transformer]
    TF --> RREQ["RobotTaskRequest<br/>execution_mode: plan_only"]
    RREQ --> SKKU
    SKKU --> RP[RobotPlanArtifact]
```

현재 registry는 `config/agents.yaml` 기반입니다.

```text
process_planning       → cau_process
equipment_selection    → cau_process
process_information    → cau_process

robot_path_planning    → skku_robot
robot_state_query      → skku_robot
path_validation        → skku_robot
```

## 4. Shared Task State

Supervisor는 `global_task_id` 기준으로 workflow 상태를 관리합니다. A2A SDK의 `task.id`는 각 `TaskNode.a2a_task_id`에 따로 저장됩니다.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running: task started
    Running --> Completed: artifact returned
    Running --> InputRequired: missing or invalid input
    Running --> Failed: agent/backend error
    Failed --> Blocked: downstream dependency blocked
    Completed --> [*]
    InputRequired --> [*]
    Blocked --> [*]
```

## 5. Safety Boundary

현재 SKKU 요청은 항상 `plan_only`입니다.

허용된 계획 단계:

```text
make_path
make_object_anchor_target
connect_targets
```

자동 실행 금지:

```text
start_path
real_start
simulation_start
move_tcp*
physical robot motion
homing
gripper execution
```

## 6. 관련 파일

```text
config/agents.yaml
src/super_agent/supervisor/registry.py
src/super_agent/supervisor/workflow.py
src/super_agent/supervisor/requests.py
src/super_agent/supervisor/
Wiki: assets/architecture_graph_white.svg
```
