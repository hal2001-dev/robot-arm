# 미리보기와 검사

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../architecture/site-build.md](../architecture/site-build.md)

## 요약
`test_tools.py` 만 실행해 봤고, 나머지는 원본 README 기준이다.

```bash
cd docs
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve          # http://127.0.0.1:8000/PAROL-docs/
```

변경 후 검사:
```bash
.venv/bin/python tools/test_tools.py
.venv/bin/python tools/test_site_features.py
.venv/bin/mkdocs build --strict
```

- Python 3.11 이상. `test_tools.py` 는 3.14 에서 통과했다
- 8000 포트가 사용 중이면 `mkdocs serve -a 127.0.0.1:<다른 포트>`
- `mkdocs gh-deploy` 와 `publish.yml` 은 원본 사이트 배포용이다. 배포를 결정하기 전에는 쓰지 않는다

## 출처
- `docs/README.md`, `docs/.github/workflows/build.yml`
