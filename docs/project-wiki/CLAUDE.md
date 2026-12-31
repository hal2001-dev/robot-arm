# docs — Project Wiki (하위)

PAROL6 매뉴얼 사이트(MkDocs Material). 이 위키는 사이트를 **빌드·유지하는 방법**을 다룬다.

**공통 규칙(페이지 형식, 작업 절차, 이슈·ADR 형식)은 상위 `../../project-wiki/CLAUDE.md` 를 따른다.**
이 위키에는 `docs/` 안에서 끝나는 내용만 쓴다. 다른 폴더에 영향이 있으면 상위 위키에 쓴다.

## 도메인 규칙
- 위키(`docs/project-wiki/`)와 매뉴얼 본문(`docs/docs/`)은 다르다. 사이트에는 `docs/docs/` 만 들어간다
- 생성 파일은 직접 고치지 않는다: `docs/includes/generated/`, `docs/build/bill-of-materials.md`, `docs/assets/bom/`, `docs/assets/print_table.webp`
- 버전 정보는 페이지가 아니라 `versions.yml` 에서 고친다
- 알려진 문제는 `known_issues.yml` 에 적고 번호를 재사용하지 않는다
- 본문은 CC-BY-SA-4.0 이다. 고쳐서 공개하면 출처를 밝히고 같은 라이선스를 쓴다

## Lint 추가 항목
- [ ] `architecture/site-build.md` 의 도구 설명이 `tools/` 와 같은가
