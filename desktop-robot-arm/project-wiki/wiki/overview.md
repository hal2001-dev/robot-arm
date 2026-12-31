# Overview — desktop-robot-arm

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [architecture/firmware.md](architecture/firmware.md), [hardware/files.md](hardware/files.md)

## 요약
로봇 본체를 만드는 데 필요한 파일과, 제어 보드(STM32F446RE)에서 도는 펌웨어. 원본 릴리스 V1.1 이후의 커밋 `bfa5555` 를 가져왔다.

## 사양
축 6개(스테퍼 모터), 도달 거리 408 mm, 가반 하중 0.5~1 kg, 반복 정밀도 0.1 mm, 무게 5.5 kg

## 현재 상태 (2026-12-31)
- 원본 그대로이며 폴더 이름과 README 링크만 수정
- 펌웨어 빌드는 아직 해보지 않음. 출력·조립도 시작 전

## 알려진 문제 (원본 매뉴얼)
- KI-1: 펌웨어가 이전 로봇 모델의 관절 한계를 적용한다
- KI-8, KI-9: 테스트 펌웨어가 켜지자마자 모터를 돌리고, 명령 일부는 동작하지 않는다

## 할 일
- [ ] 제작 여부 결정
- [ ] PlatformIO 로 메인 펌웨어 빌드 확인 (업로드 없이)

## 출처
- `desktop-robot-arm/README.md`, `VERSIONS.md`, `docs/known_issues.yml`
