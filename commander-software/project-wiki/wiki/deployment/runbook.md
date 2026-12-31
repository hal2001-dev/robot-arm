# 설치와 실행

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../issues/open/ISSUE-001.md](../issues/open/ISSUE-001.md)

## 요약
README 의 절차를 이 저장소 폴더 구조에 맞춘 것. **아직 실행해 보지 않았다.**

```bash
cd commander-software
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cd GUI/files
python Serial_sender_good_latest.py
```

- 이 컴퓨터에는 Homebrew Python 3.14 만 확인됐다. README 는 macOS 에서 python.org 의 3.11 을 권장한다
- Mac 은 Apple Silicon 인데, README 의 확인된 Mac 은 Intel 이다. 고정된 패키지 버전이 설치되는지 먼저 확인한다
- 제어 창과 시뮬레이터 창이 뜨면 정상이다
- 터미널의 `Time between 2 commands in ms` 값이 0.010 근처면 PC 속도가 충분하다

## 출처
- `commander-software/README.md`, `requirements.txt`
