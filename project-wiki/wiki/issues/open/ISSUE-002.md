# ISSUE-002: docs 의 sync_api.py 가 통합 저장소에서 동작하지 않음

**상태**: open
**등록일**: 2026-12-31
**관련**: [ADR-001](../../architecture/decisions.md), `docs/project-wiki/`

## 증상
`docs/tools/sync_api.py` 가 API 저장소를 찾지 못한다. `--api ../python-api` 를 줘도 태그를 읽지 못한다.

## 원인 분석
이 도구는 작업 폴더가 아니라 `git show v0.9.1:parol6/...` 로 릴리스 태그의 소스를 읽는다. 통합할 때 태그를 가져오지 않았고, 저장소 안의 경로도 `python-api/parol6/...` 로 다르다.

## 해결 방법
- 임시: 원본을 다른 곳에 clone 하고 `--api <경로>` 지정
- [ ] API 를 직접 고쳐 쓰게 되면 현재 소스를 읽도록 도구 변경 검토

## 재발 방지
이미 생성된 `docs/docs/includes/generated/` 는 커밋되어 있어 사이트 빌드에는 영향이 없다.
