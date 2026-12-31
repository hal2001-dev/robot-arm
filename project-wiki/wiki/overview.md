# Overview — robot-arm

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [roadmap.md](roadmap.md), [architecture/system-map.md](architecture/system-map.md), [log.md](log.md)

## 요약
PAROL6(3D 프린팅 6축 로봇 팔, 도달 거리 408 mm, 가반 하중 0.5~1 kg)의 오픈소스 프로젝트 네 개를 한 저장소로 모은 개인 프로젝트.

## 구성
| 폴더 | 역할 | 언어·도구 | 가져온 커밋 |
|---|---|---|---|
| `desktop-robot-arm/` | STL, BOM, 조립 자료, 제어 보드 펌웨어 | C++ / PlatformIO (STM32F446RE) | `bfa5555` |
| `commander-software/` | 조그·프로그램·시뮬레이션 GUI | Python 3.10~3.11 / customtkinter | `34e8364` |
| `python-api/` | 제어 API 와 컨트롤러 | Python 3.11 이상 | `6f17f41` |
| `docs/` | 매뉴얼 사이트 | MkDocs Material | `4f0630a` |

## 현재 상태 (2026-12-31)
- 네 프로젝트를 합치고 폴더 이름을 정리해 GitHub `main` 에 올림
- 폴더 이름 변경에 따른 링크·스크립트 경로 수정 완료
- 문서 도구 테스트(`docs/tools/test_tools.py`)만 실행해 통과. **GUI·API·펌웨어는 아직 실행·빌드하지 않음**
- 실물 로봇 보유 여부와 최종 목표는 **미정**

## 할 일
- [ ] 목표와 하드웨어 계획 정하기 (제작 / 시뮬레이션 우선)
- [ ] `python-api` 시뮬레이터 모드 실행
- [ ] CI 를 루트로 옮길지 결정 ([ISSUE-001](issues/open/ISSUE-001.md))

## 출처
- 루트 `README.md`, `desktop-robot-arm/README.md`
- `raw/requirements/2026-12-31-user-requests.md`
