# python-api — Project Wiki (하위)

`parol6` Python 패키지. 로봇 컨트롤러(`parol6-server`)와 동기·비동기 클라이언트.

**공통 규칙(페이지 형식, 작업 절차, 이슈·ADR 형식)은 상위 `../../project-wiki/CLAUDE.md` 를 따른다.**
이 위키에는 `python-api/` 안에서 끝나는 내용만 쓴다. 다른 폴더에 영향이 있으면 상위 위키에 쓴다.

## 도메인 규칙
- **코드를 고치기 전에 `../CLAUDE.md`(원본 개발 규칙)를 먼저 읽는다.** 테스트·성능·코드 스타일 규칙은 그 파일이 기준이며 여기에 복사하지 않는다
- 100 Hz 로 도는 코드(`execute_step`, `tick`)에서는 새 객체를 만들지 않는다
- 테스트는 `pytest` 로 바로 실행한다. 환경 변수를 앞에 붙이지 않는다
- 클라이언트와 컨트롤러는 같은 버전만 호환된다. 프로토콜을 바꾸면 `PROTO_VERSION` 을 확인한다
- 패키지 이름 `parol6` 는 바꾸지 않는다

## Lint 추가 항목
- [ ] `config/environment.md` 의 기본값이 `parol6/config.py` 와 같은가
