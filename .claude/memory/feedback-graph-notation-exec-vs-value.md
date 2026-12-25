---
name: feedback-graph-notation-exec-vs-value
description: "블루프린트 연결을 글로 적을 때 \"Set A ← B → C\" 처럼 방향이 섞인 화살표를 쓰지 말고 실행 선과 값 선을 나눠 핀 이름까지 적는다"
metadata:
  node_type: memory
  type: feedback
  originSessionId: a685f5b0-03b7-4346-8b1a-ea793fb0cae2
  modified: 2026-12-25T16:37:59.303Z
---

계획서 · 피드백 · 답변에서 블루프린트 연결을 적을 때 `Set ZoomTarget ← CameraBoom → Target Arm Length` 처럼
**방향이 다른 화살표를 한 줄에 섞은 축약 표기를 쓰지 않는다.** 아래처럼 구체적으로 적는다. (2026-12-26 사용자 지정)

```
실행 선 :  Set Max Walk Speed ─► Set ZoomTarget ─► Branch
값 선   :  Get CameraBoom ─► Get Target Arm Length ─► Set ZoomTarget 의 ZoomTarget 핀
```

지금 카메라 거리(400)를 읽어서 `ZoomTarget` 에 적어 두는 것이다. `CameraBoom` 의 길이는 바꾸지 않는다.

**Why:** 두 화살표의 뜻("넣는다" 와 "에서 꺼낸다")이 달라, 사용자가 맞게 만들고도 맞는지 알 수 없었다 (A000090-plan Z3, B000230-review).

**How to apply:**
- **실행 선(흰 선)과 값 선을 줄을 나눠** 적는다. 화살표는 `─►` 한 방향, 선이 흐르는 순서대로.
- 노드는 에디터에 놓이는 단위로 하나씩 적고(`Get CameraBoom`, `Get Target Arm Length`), 값 선의 끝은 **어느 노드의 어느 핀**인지 적는다.
- 헷갈릴 만한 줄에는 무슨 일을 하는지, 읽기만 하는지 바꾸는지를 한 문장으로 덧붙인다.
- 차례로 실행되는 것을 `├─►` 갈래로 그리지 않는다. 갈래는 `Branch` · `Sequence` 처럼 정말 갈라질 때만.
- 커밋 전에 문서에서 `←` 를 검색해 남은 것이 없는지 본다. 값 표기는 [[feedback-setting-value-format]].
