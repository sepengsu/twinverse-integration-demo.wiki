# Twinverse 통합 데모 Wiki

CAU 공정 Agent, SKKU 로봇 경로 Agent, UNIST Unity 브리지와 Supervisor의 A2A 연동 안내입니다. 원본 프로젝트 문서는 그대로 두고 이 Wiki에 읽기용 복사본을 게시합니다.

## 먼저 읽기

| 문서 | 내용 |
| --- | --- |
| [프로젝트 개요](Project-Overview) | 전체 구조, 설정, 로컬 실행 |
| [Supervisor](Supervisor-Agent) | A2A 위임, 작업 상태, 웹 UI, Kafka 이벤트 복사 |
| [CAU 공정 Agent](CAU-Agent) | 공정 기능과 더미 백엔드 |
| [SKKU 로봇 경로 Agent](SKKU-Agent) | Twinverse MCP 연결과 `plan_only` 경로 발행 |
| [UNIST Unity 연동](UNIST-Unity) | Unity 브리지와 로컬 재생 범위 |

## 설치·시연

| 문서 | 내용 |
| --- | --- |
| [CAU 원격 PC 설치](CAU-Remote-Install) | CAU 서버를 다른 PC에서 실행하고 Supervisor와 연결 |
| [대시보드·Unity 시연](Dashboard-Guide) | 웹 UI 사용과 Unity 명령 승인 확인 |
| [전체 구조 그림](Architecture-Graph) | 구성요소와 작업 흐름 |

## 구현 기록

[구현 요약](Implementation-Summary) · [Phase 1 CAU](Phase-1-CAU) · [Phase 3 Supervisor](Phase-3-Supervisor)

구현 기록은 작성 당시의 구조를 설명합니다. **현재 실행 명령과 지원 범위는 위의 프로젝트·기관별 안내를 우선** 확인하세요. 원본 코드는 [GitHub 저장소](https://github.com/sepengsu/twinverse-integration-demo)에 있습니다.
