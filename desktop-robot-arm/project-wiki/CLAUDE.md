# desktop-robot-arm — Project Wiki (하위)

PAROL6 의 기구 설계 파일, 부품 목록, 조립 자료, 제어 보드 펌웨어.

**공통 규칙(페이지 형식, 작업 절차, 이슈·ADR 형식)은 상위 `../../project-wiki/CLAUDE.md` 를 따른다.**
이 위키에는 `desktop-robot-arm/` 안에서 끝나는 내용만 쓴다. 다른 폴더에 영향이 있으면 상위 위키에 쓴다.

## 도메인 규칙
- 펌웨어의 모터 전류(`constants.h`)·핀(`iodefs.h`)·호밍 로직을 바꾸면 ADR 을 남기고, 실물 확인 여부를 적는다
- 테스트 펌웨어는 전원이 들어오면 명령 없이 모든 모터를 돌린다. 조립된 로봇에 올리지 않는다 (KI-8)
- BOM 은 `BOM/README.md` 를 고치고 `docs/tools/sync_bom.py` 로 매뉴얼에 반영한다
- `lib/` 은 외부 라이브러리다. 직접 고치지 않는다

## Lint 추가 항목
- [ ] `architecture/firmware.md` 의 상수·핀이 `constants.h`, `iodefs.h` 와 같은가
