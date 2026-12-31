# 환경 변수와 포트

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../deployment/runbook.md](../deployment/runbook.md)

## 요약
자주 쓰는 것만 적었다. 전체는 `parol6/config.py` 와 README 의 Environment variables.

| 변수 | 기본값 | 용도 |
|---|---|---|
| `PAROL6_FAKE_SERIAL` | 0 | 1 이면 시뮬레이터 |
| `PAROL6_COM_PORT` | 없음 | 시리얼 포트. `PAROL6_SERIAL` 도 같은 역할 |
| `PAROL6_CONTROL_RATE_HZ` | 100 | 제어 주기 |
| `PAROL6_STATUS_RATE_HZ` | 50 | 상태 전송 주기. 제어 주기의 약수여야 한다 |
| `PAROL6_MCAST_GROUP` / `PAROL6_MCAST_PORT` | 239.255.0.101 / 50510 | 상태 멀티캐스트 |
| `PAROL6_STATUS_TRANSPORT` | MULTICAST | 멀티캐스트가 안 되면 `UNICAST` |
| `PAROL6_COLLISION_CLEARANCE_M` | 0.005 | 충돌 검사 여유 거리(m) |

명령 수신 포트는 UDP **5001**(`SERVER_PORT`).

`parol6-server` 는 기본으로 `0.0.0.0` 에 바인딩한다. 같은 네트워크의 다른 기기도 명령을 보낼 수 있으므로, 이 PC 에서만 쓸 때는 `--host 127.0.0.1` 을 붙인다.

## 출처
- `python-api/parol6/config.py`
