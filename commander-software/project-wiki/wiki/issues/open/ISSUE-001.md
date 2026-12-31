# ISSUE-001: macOS 에서 실물 로봇에 연결할 수 없음 (코드 분석)

**상태**: open (needs-review)
**등록일**: 2026-12-31
**관련**: [../../deployment/runbook.md](../../deployment/runbook.md)

## 증상
macOS 에서 **Connect** 를 눌러도 연결되지 않을 것으로 보인다. 실행해서 확인한 것은 아니다.

## 원인 분석
- `Serial_sender_good_latest.py` 의 연결 코드 세 곳(52, 1843, 1913행 부근)이 Windows 와 Linux 만 처리한다
- macOS 에서는 `com_port` 가 정해지지 않아 예외가 나고, `except` 가 이를 숨긴 채 재연결만 반복한다
- GUI 의 포트 입력(`Set_comm_port`)은 숫자만 저장하므로 `/dev/cu.usbmodem…` 같은 macOS 포트 이름을 넘길 수 없다
- README 는 macOS 에서 Linux 절차를 따르라고 하지만 포트 이름은 다루지 않는다

## 해결 방법
- [ ] 포트를 숫자가 아닌 전체 이름으로 넘기도록 수정하거나, `serial.tools.list_ports` 로 찾기
- 대안: Mac 에서는 포트 이름을 그대로 받는 `python-api` 사용 (`parol6-server --serial=/dev/cu.usbmodem…`)

## 재발 방지
운영체제별 분기에는 지원하지 않는 경우의 오류 메시지를 넣는다.
