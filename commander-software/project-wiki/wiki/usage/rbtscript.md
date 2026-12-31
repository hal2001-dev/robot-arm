# RBTscript 메모

**상태**: active
**마지막 업데이트**: 2026-12-31
**관련 페이지**: [../architecture/code-map.md](../architecture/code-map.md)

## 요약
GUI 의 프로그램 언어. 전체 설명은 `docs/docs/programming/03-commander/rbtscript.md`.

## 예시 (`GUI/files/Programs/example_2.txt` 앞부분)
```
Begin()
Delay(1)
MoveJoint(89.209,-35.021,174.356,-1.463,-28.645,85.972,t=4)
Delay(1)
Gripper(255,20,120)
```

## 주의할 명령
| 명령 | 문제 | 대신 |
|---|---|---|
| `Output(2,HIGH)`, `Output(2,LOW)` | 검사 오류로 프로그램이 멈춤 (KI-3) | 출력 1 사용 |
| `SpeedJoint()`, `Input()`, `Home()` | 검사는 통과하지만 그 줄에서 멈춤 (KI-4) | 쓰지 않는다. 호밍은 버튼으로 먼저 한다 |
| `SpeedCart()`, `Get_data`, `Timeouts` | 검사에서 거부됨 (KI-5) | 쓰지 않는다 |
| `"trap"`, `func=trap` | 경고 없이 무시됨 (KI-6) | 마지막 인자로 `trap` 또는 `poly` |

화면의 회전 조그 버튼은 월드 좌표계(WRF)에서 동작하지 않는다. 공구 좌표계(TRF)로 바꿔 쓴다 (KI-7).

## 출처
- `docs/known_issues.yml` KI-3~KI-7
