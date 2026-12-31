# Code Map

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../overview.md](../overview.md), [../usage/rbtscript.md](../usage/rbtscript.md)

## 요약
프로세스 3개가 공유 메모리(`multiprocessing.Array`)로 상태를 주고받는다. 시리얼 통신과 명령 계산은 첫 번째 프로세스의 스레드 3개가 맡는다.

## 프로세스
| 프로세스 | 진입점 | 역할 |
|---|---|---|
| 1 | `Serial_sender_good_latest.py` `Main` | 스레드 3개로 제어와 통신 |
| 2 | `GUI_PAROL_latest.py` `GUI` | 화면, 버튼, 프로그램 편집기 |
| 3 | `SIMULATOR_Robot.py` `GUI` | 3D 시뮬레이터 창 |

## 프로세스 1 의 스레드
| 스레드 | 역할 |
|---|---|
| `Task1` | 10 ms 주기로 명령 계산(조그, 프로그램 실행) 후 패킷 전송, 연결이 끊기면 재연결 |
| `Task2` | 보드에서 온 패킷 수신(`Get_data` → `Unpack_data`) |
| `Task3` | 바이트 변환 함수를 시험하며 터미널에 출력하는 코드. 제어에는 쓰이지 않는다 |

`Task1` 이 가장 크다. RBTscript 명령의 해석과 궤적 계산이 이 함수 안에 함께 있다.

## 파일
| 파일 | 줄 수 | 내용 |
|---|---|---|
| `Serial_sender_good_latest.py` | 2,734 | 실행 파일, 통신, 명령 실행 |
| `GUI_PAROL_latest.py` | 1,607 | 화면 |
| `PAROL6_ROBOT.py` | 242 | 치수, 감속비, 한계, 단위 변환, 명령 목록 |
| `SIMULATOR_Robot.py` | 169 | 시뮬레이터 |

## 로봇 상수 (`PAROL6_ROBOT.py`)
- 감속비: 6.4 / 20 / 20×(38/42) / 4 / 4 / 10
- 대기 자세(도): 0, −90, 180, 0, 0, 180
- 이전 로봇 모델 기준이라 좌표 위치가 최대 약 0.65 mm 어긋난다 (KI-2)

## 출처
- `commander-software/GUI/files/*.py`, `docs/known_issues.yml`
