# 중앙대 CAU Agent 원격 PC 설치 방법

이 ZIP은 CAU 공정 Agent를 별도 PC에서 실행하고 기존 Super Agent의 Supervisor가 A2A로 호출할 수 있게 구성한 소스 배포본입니다. 기본 포트는 TCP 9002이며, 현재 CAU 백엔드는 샘플 YAML을 사용하는 더미 구현입니다. 제조 공정 계획, 설비 선택, 공정 정보 조회를 제공하고 실제 설비를 구동하지 않습니다.

Windows 10 또는 11의 PowerShell을 기준으로 설명합니다. Python 3.13은 설치 스크립트가 uv를 통해 준비합니다. 처음 설치할 때 인터넷 연결이 필요하며, Python과 의존성 바이너리는 ZIP에 포함하지 않습니다. CAU PC에는 Supervisor, SKKU, Twinverse, Unity, MQTT, Kafka 또는 LLM API 키가 필요하지 않습니다.

## 두 PC의 역할과 주소

아래 IP는 설명용 예시입니다. 실제 LAN 또는 VPN 주소로 바꾸십시오.

| PC | 실행할 프로그램 | 예시 주소 |
| --- | --- | --- |
| 기존 Supervisor PC | Supervisor와 SKKU 및 기존 Twinverse 환경 | 192.168.10.10 |
| 중앙대 CAU PC | 이 ZIP의 CAU Agent | 192.168.10.20 |

```text
Supervisor PC → A2A HTTP → CAU PC의 TCP 9002
```

같은 네트워크라면 CAU PC의 LAN IP를 사용합니다. 두 기관처럼 서로 다른 네트워크라면 두 PC가 서로 접근할 수 있는 기관 VPN 또는 별도 사설 VPN을 먼저 연결하고, CAU PC의 VPN IP를 사용합니다. 양쪽의 사설 IP를 알고 있는 것만으로는 다른 네트워크를 연결할 수 없습니다. 기관 방화벽에서도 Supervisor에서 CAU 방향의 TCP 9002 통신이 허용돼야 합니다.

현재 서버에는 인증과 TLS가 구현되어 있지 않으므로 사설망 또는 VPN에서 사용합니다. 인터넷에서 직접 접근하는 구성이 필요하면 인증과 TLS를 제공하는 별도 게이트웨이 구성이 필요합니다.

## CAU PC에 설치

ZIP을 CAU PC로 복사한 뒤 PowerShell에서 압축을 풉니다.

```powershell
Expand-Archive -LiteralPath .\cau-process-agent.zip -DestinationPath C:\CAUAgent
Set-Location C:\CAUAgent\cau-process-agent
```

uv가 없다면 다음 공식 설치 명령을 한 번 실행합니다. [uv 공식 설치 문서](https://docs.astral.sh/uv/getting-started/installation/)에서 제공하는 Windows 명령입니다.

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

PowerShell을 새로 열고 압축 해제 폴더로 이동한 뒤 설치합니다. `Install.ps1`은 Python 3.13과 `uv.lock`에 고정된 패키지로 이 폴더의 `.venv`를 만듭니다. 시스템 Python 환경을 사용하지 않습니다. uv의 Python 자동 설치는 [Python 관리 문서](https://docs.astral.sh/uv/guides/install-python/)에 설명되어 있습니다.

```powershell
Set-Location C:\CAUAgent\cau-process-agent
powershell -ExecutionPolicy Bypass -File .\Install.ps1
```

설치가 끝나면 `CAU dependencies installed successfully.`가 표시됩니다. 인터넷이나 프록시 때문에 패키지를 내려받지 못하면 서버 실행 전에 설치 오류를 해결해야 합니다. 회사 지정 경로의 uv를 쓰려면 `Install.ps1 -UvPath "C:\도구\uv.exe"`를 사용합니다.

## CAU 서버 실행

CAU PC의 주소를 확인합니다.

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -ne '127.0.0.1' -and $_.IPAddress -notlike '169.254.*' } | Select-Object InterfaceAlias,IPAddress
```

Supervisor가 접근할 수 있는 LAN 또는 VPN 주소를 선택합니다. 여러 주소가 있다면 두 PC가 통신하는 인터페이스의 주소를 사용하십시오.

CAU PC 주소가 `192.168.10.20`인 경우:

```powershell
powershell -ExecutionPolicy Bypass -File .\Start-Agent.ps1 -AdvertiseHost 192.168.10.20 -Port 9002
```

이 터미널을 열어 둡니다. 종료할 때는 Ctrl+C를 누릅니다. PC 재부팅 후에는 이 명령을 다시 실행합니다. 이 배포본은 Windows 서비스나 자동 시작 작업을 설치하지 않습니다.

서버는 기본적으로 `0.0.0.0:9002`에서 요청을 받지만, Agent Card에는 `http://192.168.10.20:9002`를 등록합니다. `0.0.0.0`은 수신 주소이므로 `-AdvertiseHost`에 넣으면 안 됩니다. `127.0.0.1`이나 `localhost`를 등록하면 Supervisor PC가 자기 자신을 호출하게 됩니다. IP가 바뀌면 CAU 실행 주소와 Supervisor의 URL을 함께 변경합니다.

| 확인 항목 | 예시 URL |
| --- | --- |
| 서버 상태 | http://192.168.10.20:9002/health |
| A2A Agent Card | http://192.168.10.20:9002/.well-known/agent-card.json |

## CAU PC 방화벽 설정

다른 PC에서 접속이 차단되면 CAU PC에서 관리자 PowerShell을 열고 다음 명령을 실행합니다. `-SupervisorAddress`에는 서버를 호출하는 Supervisor PC의 LAN 또는 VPN IP를 넣습니다.

```powershell
Set-Location C:\CAUAgent\cau-process-agent
powershell -ExecutionPolicy Bypass -File .\Open-Firewall.ps1 -SupervisorAddress 192.168.10.10 -Port 9002
```

스크립트는 지정한 Supervisor 주소에서 들어오는 TCP 9002만 허용합니다. 기본 적용 프로필은 Private와 Domain입니다. Windows 네트워크 프로필은 `Get-NetConnectionProfile`로 확인할 수 있습니다. 해당 VPN 인터페이스가 Public으로 분류됐다면 `-Profile Public`을 추가할 수 있으며, 이때도 지정한 Supervisor 주소로 제한됩니다. 스크립트는 [Microsoft New-NetFirewallRule 문서](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule)에 있는 포트, 원격 주소, 프로필 설정을 사용합니다.

이미 같은 이름의 규칙이 있으면 덮어쓰지 않고 중단합니다. 기존 규칙을 확인하려면 다음 명령을 사용합니다.

```powershell
Get-NetFirewallRule -Name CAU-Process-Agent-TCP-9002 | Get-NetFirewallPortFilter
Get-NetFirewallRule -Name CAU-Process-Agent-TCP-9002 | Get-NetFirewallAddressFilter
```

이 배포용 규칙을 제거할 때는 관리자 PowerShell에서 `Remove-NetFirewallRule -Name CAU-Process-Agent-TCP-9002`를 실행합니다. 설치 스크립트는 방화벽을 자동으로 변경하지 않습니다.

## Supervisor PC에서 연결 확인

먼저 기존 Supervisor PC에서 TCP와 HTTP 통신을 확인합니다.

```powershell
Test-NetConnection 192.168.10.20 -Port 9002
Invoke-RestMethod http://192.168.10.20:9002/health
Invoke-RestMethod http://192.168.10.20:9002/.well-known/agent-card.json
```

`TcpTestSucceeded: True`, 상태 `ok`, CAU의 세 가지 skill이 보여야 합니다. Agent Card의 `supportedInterfaces`에 있는 URL도 `http://192.168.10.20:9002`여야 합니다.

세 기능에 실제 A2A 요청을 보내려면 ZIP을 Supervisor PC에도 압축 해제한 뒤, 기존 Super Agent의 Python을 지정해 점검합니다. 아래 Python 경로는 기존 프로젝트 위치에 맞게 변경합니다. Supervisor PC에 CAU 서버를 추가로 실행할 필요는 없습니다.

```powershell
powershell -ExecutionPolicy Bypass -File C:\CAUAgent\cau-process-agent\Test-Agent.ps1 -AgentUrl http://192.168.10.20:9002 -PythonPath "D:\SuperAgent\.venv\Scripts\python.exe"
```

CAU PC에서는 설치된 자체 가상환경으로 같은 점검을 할 수 있습니다.

```powershell
powershell -ExecutionPolicy Bypass -File .\Test-Agent.ps1 -AgentUrl http://192.168.10.20:9002
```

정상 결과는 `status: passed`이며 `process_planning`, `equipment_selection`, `process_information`이 모두 `completed`입니다. 이 점검은 로봇이나 설비에 명령을 보내지 않습니다.

## 기존 Supervisor에 원격 CAU 주소 등록

기존 Super Agent 프로젝트의 `.env`에서 다음 값을 추가하거나 수정합니다. 이 파일은 CAU ZIP의 파일이 아니라 Supervisor PC의 설정입니다.

```text
CAU_AGENT_URL=http://192.168.10.20:9002
```

또는 기존 `config/agents.yaml`의 `agents.cau_process.a2a.base_url`을 같은 URL로 변경합니다. OS 환경변수와 `.env`가 YAML보다 우선하므로 이전 localhost 설정이 남아 있으면 함께 수정해야 합니다. `SUPER_AGENT_AGENTS__CAU_PROCESS__A2A__BASE_URL`이 설정되어 있다면 이 값도 원격 주소로 맞춥니다.

Twinverse와 Unity는 기존 Supervisor/SKKU PC에서 실행합니다. CAU PC에 복사하지 않습니다. 기존 Super Agent 프로젝트에서 SKKU와 Supervisor를 각각 별도 터미널로 실행합니다.

```powershell
uv run python -m skku.app
```

```powershell
uv run python -m super_agent.supervisor.app
```

현재 `super_agent.supervisor.run_stack`은 로컬 CAU까지 자동 실행하므로, 원격 CAU 구성에서는 위처럼 SKKU와 Supervisor를 개별 실행하십시오. Supervisor의 `/health`는 서버와 registry가 준비됐다는 의미이며, 원격 CAU의 통신 성공은 앞의 A2A 점검 또는 실제 workflow로 확인합니다.

기존 Twinverse 장면이 준비되면 기존 프로젝트에서 workflow를 보냅니다. 로봇 목적지 이름은 실제 장면의 개체 ID와 일치해야 합니다. 이전에 검증한 SKKU RobotRoom 장면이라면 다음과 같습니다.

```powershell
uv run python -m super_agent.supervisor.send_workflow --workflow-mode process_then_robot --part-id skku/workpiece_01 --source skku/workpiece_01 --requested-machine-id skku/work_table_01 --pretty
```

완료 결과에는 `tasks.T1.assigned_agent_id: cau_process`와 `process_plan`이 포함됩니다. SKKU 단계까지 성공하려면 기존 Twinverse 환경도 정상이어야 합니다. 원격 CAU 설치만으로 SKKU 환경까지 준비되지는 않습니다.

## 문제 해결과 실제 CAU 백엔드 교체

| 증상 | 확인할 내용 |
| --- | --- |
| `uv was not found` | uv 설치 후 새 터미널을 열거나 `Install.ps1 -UvPath`로 경로 지정 |
| 로컬 health는 되지만 다른 PC에서는 실패 | LAN 또는 VPN 라우팅, CAU PC 방화벽, 기관 방화벽, 적용 프로필 |
| TCP는 성공하지만 A2A 실패 | Agent Card의 광고 URL이 실제 CAU 주소와 같은지 확인 |
| 포트 사용 중 | `Get-NetTCPConnection -LocalPort 9002`로 확인하고 `-Port` 및 Supervisor URL을 함께 변경 |
| `.env` 변경이 반영되지 않음 | 서버 재시작과 OS의 이전 `CAU_AGENT_URL` 또는 generic 환경변수 확인 |
| 공정 계획은 성공하지만 로봇 계획 실패 | 기존 SKKU와 Twinverse/Unity 연결 확인 |

이 ZIP은 기존 DummyCauBackend를 그대로 포함합니다. 실제 중앙대 계획 시스템을 연결하려면 `src/cau/backend.py`의 `CauBackend` 인터페이스에 맞춰 `create_process_plan`, `select_equipment`, `get_process_information`을 구현하고 `a2a_server.py`에서 사용하는 백엔드를 교체해야 합니다. `contracts.py`의 요청과 결과 형식을 유지하면 Supervisor와의 A2A 연결을 재사용할 수 있습니다.

## 배포본 검증 범위

이 ZIP을 새 폴더에 압축 해제하고 새 가상환경에 설치한 뒤, 기존 Supervisor 프로젝트의 Python과 Windows PowerShell 점검 스크립트로 세 A2A 기능이 모두 완료되는 것을 확인했습니다. 서버 수신 주소와 Agent Card의 광고 주소를 분리했고, 실제 PC 인터페이스 주소로 호출해 광고 URL도 확인했습니다. ZIP 무결성과 파일별 SHA256도 확인합니다.

이 검증은 같은 PC 안의 독립 환경에서 수행했습니다. 실제 다른 CAU PC의 라우팅과 방화벽은 설치 후 Supervisor PC에서 이 문서의 연결 확인 명령으로 검증해야 합니다.

## Linux 실행

동일한 Python 소스를 Linux에서도 사용할 수 있습니다. PowerShell 설치·방화벽 스크립트는 Windows용입니다. Linux에서는 [uv 공식 설치 방법](https://docs.astral.sh/uv/getting-started/installation/)으로 uv를 준비한 뒤 압축 해제 폴더에서 실행합니다.

```bash
uv sync --frozen --python 3.13
.venv/bin/python start_cau.py --advertise-host 192.168.10.20 --port 9002
```

별도 터미널에서 `.venv/bin/python check_agent.py --url http://192.168.10.20:9002`로 점검합니다. Linux 배포판과 기관 정책에 맞춰 Supervisor 주소에서 오는 TCP 9002를 허용해야 합니다. 이 배포본의 설치·실행 검증은 Windows에서 수행합니다.
