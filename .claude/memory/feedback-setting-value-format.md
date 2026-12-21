---
name: feedback-setting-value-format
description: "문서에 노드 · 설정 값을 여러 개 적을 때 \"이름 값 · 이름 값\" 으로 잇지 말고 \"이름 : 값\" 을 한 줄에 하나씩"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 1a1203b0-889d-4c60-ae4a-6fbb03813d69
  modified: 2026-12-21T00:42:16.954Z
---

`docs/` 의 계획서 · 피드백에서 한 칸(또는 한 항목)에 설정 값을 여러 개 적을 때는
`IK Foot ik_foot_l · FK Foot Left_ankle · …` 처럼 `·` 로 잇지 않는다.
**`이름` : 값** 을 한 줄에 하나씩 쓴다 — 표 칸 안이면 `<br>` 로 줄을 바꾼다. (2026-12-21 사용자 지정)

```
| `Legs Definition` [0] | `IK Foot Bone` : `ik_foot_l`<br>`FK Foot Bone` : `Left_ankle`<br>`Num Bones In Limb` : **2** |
```

**Why:** 이름과 값이 같은 모양으로 이어져 어디서 끊기는지 알아보기 어렵다 (A000030 풀이 E 에서 지적).

**How to apply:**
- 이름은 에디터 Details 에 보이는 라벨 그대로 쓴다 (엔진 소스의 `IKFootBone` → `IK Foot Bone`). 줄여 쓰지 않는다.
- 값이 하나뿐인 칸이나, 본문의 일반 나열(`Manny · Quinn`)은 그대로 둔다.
