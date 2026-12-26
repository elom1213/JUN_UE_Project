---
name: reference-pie-diagnosis-safe-reads
description: PIE 진단 스크립트에서 call_method 로 GetCurrentStateName 등에 번호를 훑어 넣으면 에디터가 크래시한다. 변수 · 커브 값만 읽는다
metadata:
  type: reference
---

에디터 Python 에서 `anim_instance.call_method("GetCurrentStateName", (i,))` 처럼 **MachineIndex 를 훑으면 언리얼이 크래시한다.**
이 함수는 그 번호의 노드가 상태기계인지 검사하지 않는다 (UE 5.8 `AnimInstance.cpp`, Shipping/Development 에서 `checkSlow` 는 빠진다).
2026-12-26 에 실제로 사용자의 에디터를 죽였다. 그때 템플릿 애님 블푸가 저장 안 된 상태였다.

**How to apply:**
- 상태는 간접으로 읽는다 — 애님 블푸 변수(`get_editor_property`)와 클립마다 다른 커브(`get_curve_value`). 멈춤 클립은 `Distance`, 걷기 · 뛰기 루프는 `enable_orientationwarping`.
- `BlueprintInternalUseOnly` 함수를 `call_method` 로 부르지 않는다.
- PIE 를 돌리기 전에 저장 안 된 패키지를 확인하고, 있으면 사용자에게 저장을 먼저 부탁한다.
- 상태기계의 전이 연결 · 우선순위 · 별칭 목록은 `ObjectExporterT3D` 로 스크래치패드에 내보내면 읽힌다 (MCP 의 노드 읽기로는 안 나온다). [[reference-graph-dsl-drops-added-pins]]
