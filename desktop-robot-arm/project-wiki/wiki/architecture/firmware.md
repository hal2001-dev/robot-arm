# 펌웨어 구조

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../overview.md](../overview.md)

## 요약
PC 가 보내는 패킷 하나가 제어 한 주기다. 보드는 패킷을 받으면 명령을 적용하고 상태를 돌려준다. 패킷이 없으면 마지막 속도로만 동작한다.

## 프로젝트 두 개
| 폴더 | 용도 |
|---|---|
| `control board main software/` | 로봇 운용. GUI·Python API 와 함께 사용 |
| `control board test code/` | 조립 전 보드·배선 점검. 시리얼 터미널로 조작 |

둘 다 PlatformIO `genericSTM32F446RE`, Arduino 프레임워크, ST-Link 업로드. `platformio.ini` 의 `COM8` 은 원작자의 Windows 포트라 바꿔야 한다.

## 메인 펌웨어 `src/`
| 파일 | 내용 |
|---|---|
| `main.cpp` | `setup`, `loop`, 패킷 처리(`Get_data`, `Unpack_data`, `Pack_data`), `home_all`, `Handle_gripper` |
| `motor_init.cpp` | 관절별 초기값 |
| `constants.h` / `iodefs.h` | 버전·전류·마이크로스텝 / 핀 배치 |
| `hw_init.cpp`, `adc_init.c` | 입출력·ADC 초기화 |
| `CAN.cpp`, `coms_CAN.cpp` | 그리퍼 CAN 통신 |

## 명령 번호
| 값 | 동작 |
|---|---|
| 255 | 대기 (진행 중인 호밍은 계속) |
| 123 | 조그 |
| 156 | 위치 이동 |
| 100 | 호밍 시작 |
| 101 / 102 | 활성화 / 비활성화 (비활성화해도 모터는 위치를 유지) |
| 103 | 오류 해제 |
| 69 | 반복 정밀도 시험 동작 |

펌웨어는 호밍을 했는지 **확인하지 않는다**. 이동 가능 여부는 PC 프로그램이 판단해야 한다.

## 주요 설정 (`constants.h`)
- 펌웨어 버전 1, 마이크로스텝 32
- 모터 전류(mA): J1 2000, J2 2000, J3 1900, J4 1700, J5 1700, J6 965

## 주요 핀 (`iodefs.h`)
비상정지 PB14 · 입력 PB6, PB5 · 출력 PC13, PB7 · 드라이버 전체 활성화 PA3(LOW 일 때 켜짐)

`CAN1TX`/`CAN1RX` 가 두 번 정의되어 있고 뒤의 값(PB13/PB12)이 적용된다.

## 출처
- `control board main software/src/`
- `docs/docs/board/08-firmware.md`, `docs/docs/board/10-serial-protocol.md`
