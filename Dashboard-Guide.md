# A2A 통신 대시보드

> 원본 문서의 읽기용 복사본입니다. 관련 코드와 현재 기관별 실행 명령은 [프로젝트 개요](Project-Overview)에서 확인하세요.

Supervisor를 실행한 뒤 `http://127.0.0.1:9000/dashboard`를 엽니다. 기본 주소 `/`에서도 같은 화면이 열립니다. Supervisor 포트를 바꾸었다면 브라우저 주소에도 같은 포트를 사용합니다.

## 실행

로컬 CAU·SKKU·Supervisor를 함께 실행하려면 프로젝트 폴더에서 다음 명령을 사용합니다.

```powershell
uv run python -m super_agent.supervisor.run_stack
```

중앙대 Agent가 다른 PC에서 실행 중이라면 Supervisor PC의 `.env`에 `CAU_AGENT_URL=http://중앙대_PC_IP:9002`를 설정하고 SKKU와 Supervisor만 각각 실행합니다.

```powershell
uv run python -m skku.app
uv run python -m super_agent.supervisor.app
```

Twinverse와 Unity는 기존 실행 절차대로 준비합니다. 두 서버가 준비되지 않아도 대시보드와 CAU 요청은 동작하며, SKKU 작업의 실패 원인을 화면에서 확인할 수 있습니다.

## 화면 사용

1. **에이전트 네트워크**와 **통신 기록·상세**를 한 화면에서 확인합니다. **현재 처리**는 선택한 작업에서 처리 중인 Agent 또는 Unity를, **최근 Agent 응답**은 실제 응답의 발신자·수신자·기능·수신 시각을 표시합니다. 응답이 빠르게 끝나도 발신자와 시각은 남습니다. 에이전트 카드를 누르면 서버 주소, Agent Card의 지원 기능과 통신 인터페이스를 볼 수 있습니다.
2. 화면 상단에서 Agent·기능을 선택하고 **입력·Unity 설정**을 눌러 부품·출발 개체·목적 설비·목표를 입력합니다. 기본값은 이전에 확인한 SKKU RobotRoom의 `skku/workpiece_01`, `skku/work_table_01`입니다. 현재 Unity 장면의 개체 ID와 맞춰 사용하고 **설정 완료**로 닫습니다.
3. **실행 방식**의 기본값은 **Agent·기능 직접 실행**입니다. Agent와 지원 기능을 선택하고 **작업 실행**을 누릅니다. 기존 순서를 사용하려면 **공정 계획 → 로봇 경로**를 선택합니다. 요청을 접수하면 화면은 작업이 끝나기를 기다리지 않고 기록을 갱신합니다.
4. **통신 기록**에서 Agent Card 조회, A2A 메시지 전송과 응답, 공정 계획 저장, 로봇 요청 변환을 선택합니다. 주황색은 요청, 초록색은 응답이며, 선택한 기록의 통신 방향을 네트워크에서도 강조합니다. 오른쪽 **데이터** 탭에 실제 요청·응답 JSON이 표시됩니다. 기본 **실시간 따라가기 ON**은 최근 A2A 메시지와 반환 결과를 자동 선택합니다. 기록이나 결과물을 직접 선택하면 OFF로 전환해 선택을 유지하고, 버튼을 누르면 다시 최신 통신을 따라갑니다.
5. **작업 상태** 탭에서 T1·T2의 상태와 A2A Task ID를, **결과물** 탭에서 `process_plan`, `robot_plan`, `unity_preview`를 각각 선택해 확인합니다. CAU가 성공한 뒤 SKKU 또는 Unity가 실패해도 공정 계획과 이미 생성한 로봇 계획은 남습니다.
6. **통신 기록** 옆 작업 선택 목록에서 다른 실행을 선택하거나 **JSON 내보내기**로 요청·상태·전체 통신 기록을 저장합니다.

연결 상태는 `/health`와 Agent Card가 응답하는지를 확인합니다. SKKU 서버가 연결되어 있어도 Twinverse·Unity가 준비되지 않았으면 작업은 실패할 수 있습니다. CAU는 현재 Dummy 백엔드이며, 로봇 워크플로는 기존 `plan_only` 범위를 사용합니다.

CAU가 응답하면 **중앙대 공정 계획** 카드에 실제 반환된 공정 단계와 예상 시간을 표시합니다. 현재 Dummy 예제는 투입 30초·가공 300초·배출 30초를 반환하며, 실제 가공 시간 측정이나 설비 최적화 결과는 아닙니다. 목적 설비는 사용자가 입력한 값입니다. CAU 단독 실행에서는 공정 계획만 반환합니다. 협업 실행에서는 반환된 `machine_id`와 실제 SKKU 전송 JSON의 `input.destination`을 나란히 표시하고, 값이 일치할 때 **동일 설비 전송 확인**을 표시합니다. **계획 JSON** 버튼으로 CAU 응답 방향과 원본 공정 계획을 함께 확인합니다.

## Unity 승인과 로컬 시뮬레이션

`src/unist/unity/A2APathPreview.cs`를 Twinverse Unity 프로젝트의 `Assets` 아래에 복사하고 `SKKU_RobotRoom` 장면을 Play합니다. Twinverse의 UnityRuntime 패키지와 `SceneAuthorityController`, `TwinObjectBinding`, `UrdfRobotTwinAdapter`가 필요합니다. 이 PC의 시연용 복사본에는 이미 설치했습니다. Supervisor와 Unity는 같은 PC에서 실행하며 브리지는 `http://127.0.0.1:9000`을 사용합니다. 이 스크립트는 Play 시작 시 자동으로 생성되고 물리 로봇용 `SkkuGp25RosbridgeGateway`를 비활성화합니다.

현재 Twinverse 버전의 개체 앵커 캐시와 Unity 런타임 재연결 보정은 `tools/twinverse_anchor_patch.py`에 있습니다. 다음 래퍼로 MCP를 시작해야 이 보정이 적용됩니다. Kafka 이벤트 수집은 제외하고 HTTP/MQTT를 실행합니다. 이 PC에 준비된 분리 환경의 실행 명령은 다음과 같습니다.

```powershell
.\.twinverse-venv\Scripts\python.exe tools/run_twinverse_http.py
```

다른 환경에서는 Twinverse MCP의 의존성이 설치된 Python으로 같은 파일을 실행합니다. 래퍼는 기본적으로 sibling `..\twinverse\.env`를 읽습니다. 그 뒤 별도 터미널에서 `python -m super_agent.supervisor.run_stack`을 실행합니다. 기존 `--start-twinverse`는 Twinverse의 원래 CLI를 실행하므로 이 래퍼와 함께 사용하지 않습니다.

Unity의 MQTT/UDP 런타임 발견 설정과 MCP의 tenant·scene·broker 설정이 일치해야 합니다. 개체 ID는 `skku/workpiece_01`, `skku/work_table_01`, 타깃 로봇은 `skku/gp25_target`입니다. 브리지는 해당 작업의 MQTT 명령 ID 5개(경로 초기화 1개, 앵커 4개)가 Unity에서 승인됐는지 확인하고, Unity가 계산한 실제 좌표 네 개를 Supervisor에 반환합니다. 누적 명령 수를 승인 증거로 사용하지 않습니다. 재연결 후 새 계획을 만들 때 런타임 코드를 다시 발견합니다.

대시보드에서 **Unity에서 경로 확인·재생**을 선택해 실행하면 **공정 계획 → 경로 발행 → Unity 승인 → 경로 재생**의 진행 상황을 확인할 수 있습니다. Unity의 재생이 끝나야 워크플로가 완료됩니다. 승인 불일치나 시간 초과는 실패로 남습니다. REST/A2A 요청에서는 `metadata: {"unity_preview": true}`로 같은 동작을 선택합니다. 선택하지 않은 요청은 경로 계획과 발행까지만 수행합니다.

관절 해석에 성공한 경우 `playback_kind`는 `joint_waypoint_simulation`, TCP 위치 표시만 가능한 경우 `tcp_path_preview`입니다. 재생은 타깃 로봇의 관절각을 로컬에서 보간합니다. 작업물을 집거나 실물 로봇을 움직이는 단계는 포함하지 않습니다. 충돌 검사를 수행하지 않으므로 `robot_plan.status`는 `planned`, `validation.collision_free`는 `null`, `collision_check`는 `not_performed`입니다. `publication_verified`는 MCP의 발행 결과이며 Unity 승인·재생 결과는 별도의 `unity_preview`에 저장합니다.

반복 재생에서는 매 작업의 관절 해석을 시작하기 전에 타깃 로봇의 자세를 관측된 로봇의 관절각으로 맞춥니다. 이전 재생의 종료 자세를 다음 작업의 관절 해석 초기값으로 사용하지 않으며, 관측 로봇과 물리 로봇에는 이동 명령을 보내지 않습니다.

직전 타깃 자세에서 관절 해석이 실패하면 관측 자세와 중립 관절각을 초기값으로 한정 재시도합니다. 위치 오차 4mm·회전 오차 2도의 허용 범위와 관절 한계는 그대로 적용합니다. 모두 실패하면 `tcp_path_preview`로 표시하며 관절 재생 성공으로 처리하지 않습니다.

촬영용 화면은 `http://127.0.0.1:9000/dashboard?presentation=1` 또는 **촬영 보기** 버튼으로 엽니다. 기본 화면과 촬영 화면 모두 네트워크·현재 처리·최근 Agent 응답·실행 단계·통신 기록·JSON을 함께 표시합니다. 촬영 화면은 기록과 JSON 글자를 조금 키웁니다. 데스크톱에서는 기록과 JSON 패널 내부만 스크롤하며, 좁은 모바일 화면에서는 세로로 배치합니다. Agent 서버의 연결 상태와 업무 요청의 처리 상태는 별도로 표시하며, Agent 응답 후 Unity 재생 중이면 현재 처리에 Unity를 표시합니다.

## 기록과 실시간 갱신

화면은 Supervisor의 실제 A2A 클라이언트에서 발생한 HTTP 요청과 응답을 기록합니다. 요청 본문에는 Message의 Parts, 응답 본문에는 Task와 Artifact가 포함됩니다. HTTP 요청 기록은 전송 직전의 요청이며, 전송 실패 시 응답 대신 실패 기록이 뒤따릅니다.

대시보드 전용 SSE가 브라우저에 새 기록을 알립니다. 에이전트의 A2A streaming 설정은 기존대로 유지됩니다. SSE 연결이 끊어지면 재연결하고 서버의 최신 스냅샷을 다시 조회합니다. 기존 `/workflow` 또는 Supervisor A2A API로 실행한 작업도 같은 대시보드에 표시됩니다.

최근 100개 워크플로와 3,000개 이벤트를 프로세스 메모리에 보관합니다. 오래된 완료 작업과 이벤트는 제거되고 서버 재시작 시 초기화됩니다. 장기 보관할 기록은 JSON으로 내보냅니다. 인증 헤더는 기록하지 않으며 일반적인 비밀번호·토큰·API 키 필드는 가립니다. 기본 서버는 로컬 주소에 바인딩됩니다.

## API

| 경로 | 용도 |
|---|---|
| `GET /dashboard` | 브라우저 화면 |
| `GET /dashboard/api/agents` | 등록된 에이전트 연결 확인 |
| `GET /dashboard/api/snapshot` | 최근 워크플로·상태·통신 기록 |
| `POST /dashboard/api/workflows` | 비동기 작업 접수, HTTP 202 반환 |
| `GET /dashboard/api/events` | 새 기록 알림 SSE, `Last-Event-ID` 재연결 지원 |
| `GET /dashboard/api/unity/job` | 같은 PC의 Unity 브리지용 대기 작업·세션 ID·연결 확인 |
| `POST /dashboard/api/unity/report` | 작업별 키로 승인·재생 진행률·완료 보고 |

기존 `/workflow`, `/workflow/{global_task_id}`, Agent Card와 A2A REST API는 계속 사용할 수 있습니다. 실행 중이거나 보관된 작업 ID를 중복 제출하면 HTTP 409를 반환하므로 새 ID를 사용합니다.

## 검증

```powershell
uv run python -m unittest discover -s tests -v
```

대시보드 통합 테스트는 실제 A2A HTTP 서버를 실행해 요청·응답 기록, 비동기 접수, 중복 ID, SSE 재연결, 결과 보존, 에이전트 연결 실패를 확인합니다. 성공 테스트의 Twinverse MCP는 테스트용 서버입니다.

`tools/verify_dashboard_ui.cjs`는 로컬 stack과 Chrome, Playwright가 있을 때 실행할 수 있는 브라우저 검증 스크립트입니다. 화면에서 작업을 실행해 JSON 선택, 필터, 복사·내보내기, 모바일 배치, 새로고침 후 기록 복구를 확인합니다. 결과는 `runtime-verification/direct-mode-ui`에 저장합니다. `tools/verify_communication_view.cjs`는 촬영용 1040×890 화면과 더 큰 데스크톱 화면에서 네트워크·기록·상세가 함께 보이는지, 실제 중앙대·성균관대 응답의 방향, 수동 선택 유지, 실시간 따라가기, Agent 처리와 Unity 재생 구분을 검증합니다. 결과는 `runtime-verification/communication-view`에 저장합니다.

## 직접 실행 모드

기본 모드는 등록된 Agent의 한 기능을 실행합니다. 기능 목록은 Registry의 등록 정보를 읽습니다. 중앙대 공정 정보·설비 선택·공정 계획 또는 성균관대 상태 조회·경로 검증·경로 계획을 단독 실행할 수 있습니다. 직접 로봇 경로는 입력한 출발·목적 개체를 사용하며 공정 결과를 요구하지 않습니다.

**추가 입력 JSON**에는 선택한 기능의 업무 입력을 넣습니다. 예를 들어 중앙대 설비 선택은 `{"process_type":"machining"}`, 공정 정보 조회는 `{"topic":"materials"}`입니다. 새 기관의 등록된 기능도 해당 Agent의 입력 규격에 맞는 JSON으로 실행할 수 있으며, 반환된 결과물을 이름별로 보관합니다. 등록된 기능이 실제 서버에서 제공되는지와 업무 데이터 규격은 별도로 일치해야 합니다.

현재 실행 모드와 실제 작업 노드를 기준으로 경로·단계를 표시합니다. 직접 SKKU 실행에서는 중앙대 노드가 이번 작업에 참여하지 않았다고 표시합니다. Unity 재생 옵션은 로봇 경로 계획에서만 사용할 수 있습니다.

REST/A2A 입력 필드: `workflow_mode`는 `direct`(기본) 또는 `process_then_robot`, `capability`는 직접 실행 기능, `agent_id`는 선택할 등록 Agent, `input`은 기능별 JSON입니다. 직접 로봇 경로의 목적지는 `destination` 또는 기존 `requested_machine_id`를 사용합니다. 모드를 생략한 기존 요청도 이제 직접 실행이므로, 기존 두 단계가 필요하면 모드를 명시해야 합니다.
