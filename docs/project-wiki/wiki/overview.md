# Overview — docs

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [architecture/site-build.md](architecture/site-build.md), [deployment/runbook.md](deployment/runbook.md)

## 요약
로봇 매뉴얼, 보드 설명, 프로그래밍 안내, API 참조를 담은 사이트. 원본은 https://docs.source-robotics.com/PAROL-docs/ 에 공개되어 있다.

## 자주 찾는 문서 (`docs/docs/` 기준)
| 주제 | 위치 |
|---|---|
| 처음 시작 | `quick-start/` |
| 제작·조립 | `build/` |
| 관절 한계, 기구학 | `03-technical-data/` |
| 제어 보드, 시리얼 프로토콜 | `board/` |
| Python API, GUI, ROS 2 | `programming/`, `reference/` |
| 문제 해결 | `08-troubleshooting/` |

## 현재 상태 (2026-12-31)
- 원본 커밋 `4f0630a` 에서 동기화 스크립트 두 개의 경로만 수정
- `tools/test_tools.py` 통과. 사이트 전체 빌드는 아직 하지 않음
- 본문의 GitHub 링크와 설치 안내는 원본 저장소 기준 그대로

## 할 일
- [ ] 이 사이트를 직접 배포할지, 참고용으로만 둘지 결정

## 출처
- `docs/README.md`, `docs/versions.yml`
