# 설치와 실행

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../config/environment.md](../config/environment.md)

## 요약
README 와 개발 규칙의 절차를 이 저장소 구조에 맞춘 것. **아직 실행해 보지 않았다.**

## 설치
```bash
cd python-api
python3 -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
```
- Python 3.11 이상. macOS 는 Apple Silicon 만 지원하며, `pinokin` 은 3.11~3.14 용 파일이 있다
- `pinokin` 과 `waldoctl` 을 GitHub 에서 받으므로 인터넷이 필요하다
- 버전을 git 태그에서 만든다(`setuptools-scm`). 이 저장소에는 태그가 없고 git 루트도 상위 폴더라 **설치가 버전 오류로 실패할 수 있다**. 그때는 `SETUPTOOLS_SCM_PRETEND_VERSION=0.9.1` 을 지정해 본다

## 시뮬레이터로 실행
```bash
PAROL6_FAKE_SERIAL=1 parol6-server --host 127.0.0.1 --log-level=INFO
# 다른 터미널에서
python examples/sync_client_quickstart.py
```

## 실물 연결
```bash
parol6-server --serial=<포트 이름> --host 127.0.0.1 --log-level=INFO
```
GUI 를 먼저 끈다. 비상정지 버튼을 바로 누를 수 있는 상태에서 시작한다.

## 테스트
```bash
pytest
```
시뮬레이터 설정은 `tests/conftest.py` 가 한다. 결과는 `test-results.xml` 에도 저장된다.

## 출처
- `python-api/README.md`, `python-api/CLAUDE.md`, `python-api/pyproject.toml`
