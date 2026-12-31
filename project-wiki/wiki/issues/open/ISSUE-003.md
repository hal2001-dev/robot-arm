# ISSUE-003: wiki-viewer 가 하위 위키를 찾지 못함

**상태**: open
**등록일**: 2026-12-31
**관련**: [ADR-003](../../architecture/decisions.md), [related-projects.md](../../related-projects.md)

## 증상
뷰어 목록에 `robot-arm` 만 나오고 하위 위키 4개는 나오지 않는다. 상위 위키의 하위 위키 링크도 뷰어에서는 깨진다.

## 원인 분석
`wiki-viewer/server.js` 의 `discoverProjects()` 는 최상위 프로젝트 폴더의 `project-wiki` 만 찾고, `resolveWikiDir()` 은 `/` 가 든 프로젝트 이름을 거부한다.

## 해결 방법
- 임시: GitHub 나 에디터에서 연다
- [ ] 뷰어가 한 단계 아래 `project-wiki` 도 찾도록 수정 (다른 프로젝트라 사용자 확인 필요)

## 재발 방지
-
