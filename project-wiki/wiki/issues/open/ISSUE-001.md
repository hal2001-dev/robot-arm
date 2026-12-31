# ISSUE-001: 하위 폴더의 GitHub Actions 가 실행되지 않음

**상태**: open
**등록일**: 2026-12-31
**관련**: [ADR-001](../../architecture/decisions.md)

## 증상
푸시해도 테스트·문서 빌드가 돌지 않는다.

## 원인 분석
GitHub 는 저장소 루트의 `.github/workflows/` 만 읽는다. 원본 설정은 `python-api/.github/workflows/tests.yml`, `docs/.github/workflows/{build,publish}.yml` 에 있다.

## 해결 방법
- [ ] 루트로 옮기고 `paths` 필터와 `working-directory` 지정
- [ ] `publish.yml` 은 원본 사이트 배포용이므로 옮기지 않는 것을 권장

## 재발 방지
CI 를 옮기기 전까지는 각 폴더에서 테스트를 직접 실행하고 로그에 결과를 남긴다.
