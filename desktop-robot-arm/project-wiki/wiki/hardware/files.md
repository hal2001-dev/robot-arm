# 하드웨어 파일 위치

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../overview.md](../overview.md)

## 요약
제작에 필요한 파일의 위치. 조립 순서는 매뉴얼 `docs/docs/build/` 를 따른다.

| 필요한 것 | 위치 |
|---|---|
| 출력 파일 | `STL/` — BASE, SHOULDER, UPPER_ARM, ELBOW, FOREARM, WRIST, ESTOP, GRIPPER_ATTACHMENTS, mounting plates, UTILITY |
| 작은 프린터용 분할 파일 | `STL/SMALL_PRINT_BED/`, 설명은 `Building instructions/Parol small print bed modification.pdf` |
| 부품 목록 | `BOM/README.md` (부품별 사진 포함) |
| 출력 설정 | `Print table/Print_table.pdf`, `PR_EXCEL.xlsx` |
| 조립 설명서 | `Building instructions/Parol building instructions.pdf` |
| PETG 출력, 커플러 제작 | `Building instructions/PETG_printing.md`, `custom_couplers.md` |
| 안전 경고 | `SAFETY_WARNING_AND_DISCLAIMER.md` — 제작 전에 반드시 읽는다 |

시뮬레이션용 URDF·MuJoCo 모델 파일은 여기에 없다. `parol6_description/README.md` 에 내려받는 링크가 있다.

## 출처
- `desktop-robot-arm/README.md`
