# commander-software — Project Wiki (하위)

PAROL6 데스크톱 GUI. 조그, RBTscript 프로그램, 시뮬레이터, 입출력·그리퍼 제어.

**공통 규칙(페이지 형식, 작업 절차, 이슈·ADR 형식)은 상위 `../../project-wiki/CLAUDE.md` 를 따른다.**
이 위키에는 `commander-software/` 안에서 끝나는 내용만 쓴다. 다른 폴더에 영향이 있으면 상위 위키에 쓴다.

## 도메인 규칙
- Python 3.10 또는 3.11, 전용 가상 환경을 쓴다. `python-api` 와 같은 환경에 설치하지 않는다
- 실행 파일은 `GUI/files/Serial_sender_good_latest.py` 이고 `GUI/files` 안에서 실행한다
- 로봇 치수·한계는 `GUI/files/PAROL6_ROBOT.py` 에 있다. 바꾸면 `python-api` 쪽도 확인한다
- `GUI/files/Programs/execute_script.txt` 는 실행할 때마다 덮어써진다. 의도하지 않은 변경은 커밋하지 않는다

## Lint 추가 항목
- [ ] `usage/rbtscript.md` 의 동작하지 않는 명령 목록이 `docs/known_issues.yml` 과 같은가
