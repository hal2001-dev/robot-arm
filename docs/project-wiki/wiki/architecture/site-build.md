# 사이트 빌드 구조

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../deployment/runbook.md](../deployment/runbook.md)

## 요약
Markdown 본문에 훅이 버전·API·알려진 문제를 채워 넣고 MkDocs 가 사이트를 만든다.

## 데이터 파일
| 파일 | 내용 |
|---|---|
| `versions.yml` | 릴리스, 소프트웨어 버전, 문서 개정 정보 |
| `compatibility.yml` | 함께 쓸 수 있는 버전 표 |
| `known_issues.yml` | 알려진 문제 KI-1~KI-11 (모두 open) |

## 훅 (`hooks/`)
`versions.py` 버전 · `api_pages.py` API 참조 · `known_issues.py` 문제 목록 · `llms.py` Markdown 사본 · `figures.py` 그림 번호 · `pdf.py` PDF

## 동기화 도구 (`tools/`)
| 도구 | 하는 일 | 이 저장소에서 |
|---|---|---|
| `sync_bom.py` | BOM 을 매뉴얼로 복사 | 동작. `../desktop-robot-arm` 을 자동으로 찾는다 |
| `sync_print_table.py` | 출력표 PDF 를 그림으로 변환 | 동작. PyMuPDF, Pillow 필요 |
| `sync_api.py` | API 정보를 릴리스 태그에서 추출 | **동작하지 않음** → 상위 위키 ISSUE-002 |
| `build_model.py` | 3D 모델 생성 | `robot_descriptions` clone 필요 |

- `sync_bom.py --check` 는 본문이 같아도 "OUT OF DATE" 로 나온다. 머리말에 적힌 커밋 번호까지 비교하기 때문이다
- `sync_bom.py` 를 실행하면 머리말에 통합 저장소의 커밋 번호가 적히지만 링크는 원본 저장소를 가리킨다. 실행 후 확인한다
- `sync_print_table.py --check` 는 파일 시간과 커밋 시간을 비교하므로 통합 직후에는 "바뀜" 으로 나온다

## 출처
- `docs/README.md`, `docs/tools/`, `docs/hooks/`
