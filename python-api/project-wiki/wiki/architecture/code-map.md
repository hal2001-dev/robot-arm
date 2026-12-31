# Code Map

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../config/environment.md](../config/environment.md)

## 요약
클라이언트가 UDP 로 명령을 보내면 컨트롤러가 100 Hz 루프에서 실행한다. 궤적 계산은 별도 프로세스에서 한다.

## 명령이 가는 경로
| 종류 | 예 | 경로 |
|---|---|---|
| 계획 이동 | MoveJ, MoveL, MoveC, MoveS, MoveP | UDP → 큐 → 궤적 계산 프로세스 → `SegmentPlayer` → 시리얼 |
| 실시간 이동 | JogJ, JogL, ServoJ, ServoL | UDP → `StreamingExecutor` → 시리얼 |

## 폴더 (`parol6/`)
| 위치 | 내용 |
|---|---|
| `robot.py` | `Robot` 클래스 |
| `client/` | 비동기·동기·드라이런 클라이언트 |
| `server/controller.py` | 100 Hz 제어 루프 |
| `server/motion_planner.py` | 궤적 계산 프로세스 |
| `server/transports/` | 실제 시리얼과 시뮬레이터 |
| `commands/` | 명령 클래스. `@register_command` 로 등록 |
| `motion/` | 궤적 생성, 실시간 실행기 |
| `protocol/wire.py` | 메시지 형식(msgpack)과 명령 구조체 |
| `PAROL6_ROBOT.py`, `tools.py` | 로봇 치수·한계, 공구 정의 |
| `urdf_model/` | 로봇 모델과 메시 |

명령을 추가하는 방법은 `python-api/CLAUDE.md` 의 "Adding a New Command" 참고.

## 출처
- `python-api/README.md`, `python-api/CLAUDE.md`, `python-api/parol6/`
