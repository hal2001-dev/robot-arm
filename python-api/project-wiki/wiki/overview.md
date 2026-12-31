# Overview — python-api

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [architecture/code-map.md](architecture/code-map.md), [deployment/runbook.md](deployment/runbook.md)

## 요약
직접 만든 프로그램으로 로봇을 제어할 때 쓰는 패키지. 시뮬레이터가 들어 있어 **실물 없이 시작하기 가장 좋은 곳**이다.

## 제공하는 것
| 이름 | 용도 |
|---|---|
| `Robot` | 컨트롤러 시작·종료, 기구학 |
| `RobotClient` | 일반 스크립트용 클라이언트 |
| `AsyncRobotClient` | 비동기 클라이언트, 상태 스트리밍 |
| `DryRunRobotClient` | 컨트롤러 없이 궤적 계산 |
| `parol6-server` | 컨트롤러 단독 실행 명령 |

## 현재 상태 (2026-12-31)
- 원본 커밋 `6f17f41` 그대로. 수정 없음
- 아직 설치·실행·테스트하지 않음

## 알려진 문제 (원본 매뉴얼)
- KI-10: 이전 로봇 모델의 관절 한계·치수 사용. 공구 위치가 최대 약 14 mm 어긋날 수 있다
- KI-11: 공구 좌표계의 Y·Z 가 GUI 와 반대 → [ISSUE-001](issues/open/ISSUE-001.md)

## 할 일
- [ ] 가상 환경을 만들어 설치하고 시뮬레이터로 예제 실행
- [ ] `pytest` 전체 결과 기록

## 출처
- `python-api/README.md`, `docs/known_issues.yml`
