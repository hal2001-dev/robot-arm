# Glossary — 공통 용어

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [architecture/system-map.md](architecture/system-map.md)

## 요약
네 프로젝트에 공통으로 나오는 용어. 매뉴얼의 용어집은 `docs/docs/terminology.md`.

| 용어 | 뜻 |
|---|---|
| PAROL6 | Source Robotics 의 3D 프린팅 6축 데스크톱 로봇 팔 |
| J1~J6 | 관절 번호. 베이스부터 J1 베이스, J2 어깨, J3 팔꿈치, J4~J6 손목 |
| FK / IK | 순기구학(관절각 → 끝단 위치) / 역기구학(끝단 위치 → 관절각) |
| TCP | 공구 중심점. 좌표 명령의 기준점 |
| WRF / TRF | 월드 좌표계 / 공구 좌표계 |
| 조그(jog) | 버튼을 누르는 동안 관절이나 끝단을 조금씩 움직이는 조작 |
| 호밍(homing) | 리밋 센서로 각 관절의 원점을 찾는 과정 |
| RBTscript | GUI 의 프로그램 언어. `MoveJoint(...)` 같은 명령을 한 줄씩 쓴다 |
| 텔레메트리 | 보드가 PC 로 돌려보내는 위치·속도·입출력 상태 |
| SSG-48 / MSG | Source Robotics 의 전동 그리퍼 두 종류 |

## 출처
- `docs/docs/03-technical-data/joint-limits.md`, `python-api/README.md`, `commander-software/README.md`
