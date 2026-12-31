# robot-arm — Project Wiki Schema & Operations

이 파일은 LLM 이 본 저장소의 위키를 어떻게 구축·유지할지 정의합니다.
**모든 세션 시작 시 이 파일을 먼저 읽고, `wiki/index.md` 와 `wiki/log.md` 최근 항목을 확인하세요.**

> 3-layer 구조: **raw/** (immutable) / **wiki/** (LLM 관리) / **CLAUDE.md** (schema).
> 형식은 형제 프로젝트의 `project-wiki/` 와 동일하게 맞춘다.

프로젝트: **robot-arm** — PAROL6 6축 로봇 팔의 하드웨어·펌웨어, 데스크톱 GUI, Python API, 매뉴얼을 한 저장소로 관리.

---

## 위키 계층 (상위 1 + 하위 4)

| 위키 | 담당 범위 |
|---|---|
| `project-wiki/` (여기) | 저장소 전체: 구성 결정, 로드맵, 프로젝트 간 관계, 공통 용어, 두 개 이상에 걸친 이슈 |
| `desktop-robot-arm/project-wiki/` | 기구·BOM·출력·펌웨어 |
| `commander-software/project-wiki/` | 데스크톱 GUI, RBTscript |
| `python-api/project-wiki/` | `parol6` 패키지, 컨트롤러, UDP 프로토콜 |
| `docs/project-wiki/` | 매뉴얼 사이트(MkDocs) 빌드·동기화 |

### 어디에 쓰는가
1. 한 폴더 안에서 끝나는 내용 → **그 하위 위키에만** 쓴다
2. 두 폴더 이상에 걸친 내용 → **상위 위키에만** 쓰고 하위에서는 가리킨다
3. 같은 내용을 두 위키에 복사하지 않는다
4. 이슈·ADR 번호는 위키마다 따로 매긴다. 다른 위키 것을 부를 때는 `python-api/ISSUE-001` 처럼 폴더명을 붙인다

---

## 디렉토리 구조 (공통)

```
project-wiki/
├── CLAUDE.md                 ← 스키마 (하위 위키는 도메인 규칙만)
├── raw/                      ← 원본 (절대 수정 금지)
│   └── requirements/ research/ meetings/ issues/ reviews/
└── wiki/
    ├── index.md              ← 전체 페이지 카탈로그
    ├── log.md                ← 작업 이력 (append-only, 최신이 위)
    ├── overview.md           ← 요약 + 현재 상태 + 할 일
    ├── architecture/         ← decisions.md(ADR), stack.md 또는 code-map.md
    ├── issues/{open,resolved}/
    └── (필요한 주제 폴더)     ← 내용이 생길 때 만든다. 빈 페이지는 만들지 않는다
```

상위 위키에만 있는 것: `roadmap.md`, `changelog.md`, `glossary.md`, `references.md`, `related-projects.md`

---

## 페이지 공통 형식

```markdown
# 페이지 제목

**상태**: [active|draft|deprecated]
**마지막 업데이트**: YYYY-MM-DD
**관련 페이지**: 링크

## 요약
## 본문
## 출처
```

- **ISSUE-NNN**: 증상 / 원인 분석 / 해결 방법 / 재발 방지
- **ADR-NNN**: 배경 / 선택지 / 결정 / 결과

---

## Operations

### 1. Ingest (새 정보 추가)
1. 원본을 해당 위키의 `raw/` 에 저장 → 2. 관련 페이지 갱신 → 3. `index.md` 갱신 → 4. `log.md` 추가
   ```
   ## [YYYY-MM-DD] ingest | 제목
   - 영향받은 페이지: ...
   - 주요 변경: 한 줄 요약
   ```
5. `overview.md` 현재 상태 갱신

### 2. Query
`index.md` → 관련 페이지 → 답변 + 출처. 새 인사이트면 페이지로 저장 제안.

### 3. 구현 기록 (코드·설정을 바꿀 때마다)
1. 바뀐 폴더의 하위 위키 `log.md` 에 무엇을·왜·무엇이 실패했는지 기록
2. 저장소 구조나 여러 폴더에 영향이 있으면 상위 `log.md`·`changelog.md` 에도 한 줄
3. 설계가 바뀌면 해당 위키의 `decisions.md` 에 ADR 추가

### 4. Issue
- 등록: `issues/open/ISSUE-NNN.md` / 해결: `resolved/` 로 이동 + 재발 방지

### 5. Lint — `"wiki lint 해줘"`
- [ ] 5개 위키의 overview 현재 상태가 최신인가
- [ ] 끊어진 링크 / 고아 페이지는 없는가
- [ ] 같은 내용이 두 위키에 중복되어 있지 않은가
- [ ] 문서의 경로·상수가 실제 코드와 일치하는가
- [ ] `docs/known_issues.yml` 과 각 위키의 이슈가 어긋나지 않는가

---

## 도메인 특화 규칙

- **실물 안전**: 로봇을 움직이는 코드·펌웨어 변경은 시뮬레이터에서 먼저 확인하고, 실물 확인 여부를 로그에 구분해 적는다. "시뮬레이터 통과"를 "동작 확인"으로 쓰지 않는다
- **원본 출처**: 네 폴더는 외부 오픈소스에서 가져왔다. 루트 `README.md` 의 출처 표와 각 `LICENSE` 를 지우지 않는다
- **공개 저장소**: 위키도 공개된다. 비밀번호·키·개인 정보·내부 주소를 쓰지 않는다
- **시리얼 포트는 한 프로그램만**: GUI 와 Python API 를 실물 로봇에 동시에 연결하지 않는다
- **원본 문서는 복사하지 않는다**: 매뉴얼·README 에 있는 내용은 경로로 가리키고, 위키에는 요약과 우리 쪽 판단만 쓴다

## 진행 상태 레이블
`todo` · `in-progress` · `done` · `blocked` · `experimental` · `deprecated` · `needs-review`

## 세션 시작 루틴
1. 이 파일 → 2. 상위 `wiki/log.md` 최근 5개 → 3. 작업할 폴더의 `project-wiki/CLAUDE.md` 와 `overview.md` →
4. 해당 `issues/open/` → 5. 브리핑 후 작업 시작
