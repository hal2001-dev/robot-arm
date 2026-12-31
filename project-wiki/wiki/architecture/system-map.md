# System Map — 네 프로젝트의 연결

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [decisions.md](decisions.md), [../glossary.md](../glossary.md)

## 요약
로봇을 움직이는 PC 프로그램은 GUI 와 Python API 두 가지이고, 둘 다 같은 시리얼 프로토콜로 제어 보드와 통신한다. **실물에는 한 번에 하나만 연결한다.**

```mermaid
flowchart LR
    APP[내 Python 프로그램] -->|UDP 5001| CTRL[python-api<br/>parol6-server]
    CTRL -->|상태 멀티캐스트 50510| APP
    CTRL -->|USB 시리얼 100 Hz| FW
    CTRL -.->|시뮬레이터 모드| SIM[MockSerial]
    GUI[commander-software] -->|USB 시리얼 100 Hz| FW[desktop-robot-arm<br/>제어 보드 펌웨어]
    FW --> ARM[모터 6개 · 입출력]
    FW -->|CAN| GRIP[전동 그리퍼]
    DOCS[docs] -.->|BOM·출력표 복사| HW[desktop-robot-arm]
    DOCS -.->|릴리스 태그에서 API 정보| API[python-api 원본]
```

## 통신·포트
| 경로 | 값 | 정의 위치 |
|---|---|---|
| PC ↔ 보드 | USB 가상 시리얼, 3,000,000 baud, 100 Hz 주기 | 펌웨어 `src/main.cpp`, GUI `Serial_sender_good_latest.py` |
| 클라이언트 → 컨트롤러 | UDP 5001 | `python-api/parol6/config.py` |
| 컨트롤러 → 클라이언트 | 멀티캐스트 239.255.0.101:50510 | `python-api/parol6/config.py` |
| 매뉴얼 미리보기 | HTTP 8000 (MkDocs 기본값) | `docs/README.md` |

- `commander-software/Examples/Commander_minimal_version.py` 도 UDP 5001 을 쓰므로 `parol6-server` 와 함께 켜면 충돌한다
- 8000 은 형제 프로젝트 `knowledge-rag` 가 쓴다. 겹치면 `mkdocs serve -a 127.0.0.1:<다른 포트>`

## 함께 바꿔야 하는 것
| 바꾸는 것 | 확인할 곳 |
|---|---|
| 시리얼 패킷 형식 | 펌웨어, GUI, Python API, `docs/docs/board/10-serial-protocol.md` |
| 관절 한계·링크 길이·감속비 | 펌웨어 `motor_init.cpp`, GUI 와 API 의 `PAROL6_ROBOT.py`(각각 따로 있음), `docs/docs/03-technical-data/` |
| BOM | `desktop-robot-arm/BOM/README.md` 수정 후 `docs/tools/sync_bom.py` |

GUI 와 API 는 이전 로봇 모델의 관절 한계·치수를 쓴다 (매뉴얼의 KI-2, KI-10).

## Python 환경은 나눈다
GUI 는 numpy 1.23.4, API 는 numpy 2 이상이 필요해 한 가상 환경에 설치할 수 없다.

## 출처
- `python-api/README.md`, `python-api/parol6/config.py`, `commander-software/README.md`
- `docs/docs/board/10-serial-protocol.md`, `docs/known_issues.yml`
