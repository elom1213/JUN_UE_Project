---
id: B000170-review
title: A000030-plan 1.3 피드백 2회차 — Act_Move 입력 핀과 Add Movement Input 연결 · 기존 선을 옮기는 법
type: review
status: 완료
created: 2026-12-19
updated: 2026-12-19
target: A000030-plan
phase: ["1.3"]
round: 2
tags: [unreal, blueprint, custom-event, add-movement-input, enhanced-input, mirror, review]
---

# B000170 — A000030-plan 1.3 피드백 2회차 (`Act_Move` 와 행동 이벤트)

> **상태** 완료 (4회차에서 반영 확인)
> **대상** [A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 1)-(a) · **작업** 사용자, 에디터 · **피드백** 2026-12-19
> **이전 회차** [B000160-review](B000160_warping_compare_p1-3_r1.md) (1회차, 완료) · **다음 회차** [B000180-review](B000180_warping_compare_p1-3_r3.md)

---

## 0. 요청

> A000030_locomotion_warping_compare_plan 의 1.3 풀이 의 a 를 진행중인데 이해가 안가.
> Add Custom Event 를 통해 이벤트 노드를 만들었어. 근데 예를들어 Act_Move 를 만들었는데 해당 노드의 Detail 창에서 WorldDirection, Scale 를 만드는 게 맞는지 모르겠어. 또 Add Movement Input 의 World Direction, Scale Value 에 Act_Move 의 input 값을 연결하는 게 맞는지 모르겠어. 맞다면 기존에 get forward vector 가 연결되어 있는데 이건 끊는건지 모르겠어.
> 지금 BP_JUN_CharacterBase 의 상태를 보고 리뷰 문서를 작성해

## 1. 진단

**세 질문의 답은 모두 "맞다" 이다.**

| 질문 | 답 |
|------|----|
| Details 에서 `WorldDirection` · `Scale` 을 만드는 것 | **맞다.** Details → **Inputs** 의 `+`. 지금 만든 타입도 맞다 |
| 그 값을 `Add Movement Input` 의 `World Direction` · `Scale Value` 에 잇는 것 | **맞다** |
| 기존 `Get Forward Vector` 선을 끊는 것 | **끊는다. 다만 노드는 지우지 않는다** — `IA_Move` 쪽에 새로 놓을 `Act_Move` **호출 노드**의 `World Direction` 으로 옮겨 잇는다 |

헷갈리는 이유는 `Act_Move` 가 **두 가지 모양의 노드**로 나오기 때문이다. 계획서가 이 구분을 적지 않았다(보강했다).

| 노드 | 생김새 | 하는 일 | 값의 방향 |
|------|--------|---------|-----------|
| **정의** — `Add Custom Event` 로 만든 것 | 빨간색, 그래프에 하나 | "불리면 무엇을 할지" | 값이 **나온다** → `Add Movement Input` 으로 |
| **호출** — 우클릭해서 `Act_Move` 를 검색해 꺼낸 것 | 파란색, 여러 개 가능, `Target` 핀이 있다 | "지금 해라" | 값을 **넣는다** ← `Get Forward Vector` |

### 1.1 근거

`unreal-mcp` 로 에디터에 열려 있는 `BP_JUN_CharacterBase` · `BP_JUN_PlayerController` 를 읽었다(2026-12-19).

| 항목 | 지금 | |
|------|------|---|
| `Act_Move` 입력 | `WorldDirection` Vector · `Scale` Float | ✅ |
| `Act_Move` 의 실행 선 · 값 선 | 아무 데도 이어지지 않았다 | ☐ 할 차례 |
| `IA_Move` `Triggered` | `Add Movement Input` **두 개**를 차례로 직접 부른다 — 앞뒤(`Get Forward Vector`, `Y`) → 좌우(`Get Right Vector`, `X`) | 예전 그대로 |
| `Act_Jump` · `Act_StopJump` · `Act_SetSprint`(`bSprint`) · `Act_Attack` | 이름 · 입력은 맞고 뒤가 비었다 | ☐ |
| `GetMirrors` · `MirrorPawns` | 1회차에서 고칠 것 3개가 전부 반영됐다 | ✅ |

### 1.2 확인하지 못한 것

- PIE 를 돌리지 않았다. 아래 순서는 지금 그래프를 기준으로 쓴 설계이고, 에디터에서 만들어 보지는 않았다.

## 2. 피드백

### 2.1 맞게 한 것

- 커스텀 이벤트 5개의 이름 · 입력 타입.
- `GetMirrors` — `Cast` 성공 · 실패 양쪽의 `Return Node`, `Mirrors` 배열 타입.

### 2.2 다음에 할 것 — `Act_Move`

**지금**

```
IA_Move [Triggered] ─► Add Movement Input ① ─► Add Movement Input ②
                        ▲ Forward · Y            ▲ Right · X
Act_Move (비어 있음)
```

**바꾼 뒤**

```
[정의]  Act_Move ─► Add Movement Input            ← 하나만 남는다
          WorldDirection ─► World Direction
          Scale          ─► Scale Value

[호출]  IA_Move [Triggered] ─► Act_Move (Target = self) ─► Act_Move (Target = self)
                                ① Forward, 입력 Y          ② Right, 입력 X
```

> **2026-12-19 정정** — 처음에는 `Forward · Y` · `Right · X` 라고 적었다. "Forward 의 Y 성분" 으로 읽히는 표기였다.
> 뜻은 `World Direction` ← 벡터 **전체**(노란색 핀), `Scale` ← `IA_Move` 의 `Y` · `X` 다. [B000180-review](B000180_warping_compare_p1-3_r3.md) 참고.

| 순서 | 할 일 |
|------|-------|
| 1 | `IA_Move` 의 `Triggered` 실행 선을 끊는다(핀을 Alt + 클릭) |
| 2 | `Add Movement Input` ① 에 이어진 선을 모두 끊고 `Act_Move`(빨간색) 옆으로 옮긴다. 실행 선, `WorldDirection` → `World Direction`, `Scale` → `Scale Value` 를 잇는다. `Target` 은 비워 둔다(self) |
| 3 | `Add Movement Input` ② 는 **지운다.** 방향은 부르는 쪽이 정하므로 정의 안에는 하나면 된다 |
| 4 | 빈 곳 우클릭 → `Act_Move` 검색 → **호출 노드를 두 개** 꺼낸다 |
| 5 | `Triggered` → 호출 ① → 호출 ② 로 실행 선을 잇는다 |
| 6 | 호출 ① — `World Direction` ← `Get Forward Vector`, `Scale` ← `IA_Move` 의 **`Y`** |
| 7 | 호출 ② — `World Direction` ← `Get Right Vector`, `Scale` ← `IA_Move` 의 **`X`** |
| 8 | 컴파일 → PIE 에서 WASD 가 **예전과 똑같이** 움직이는지 본다 |

- `Get Control Rotation` → `Break` → `Make Rotator` → `Get Forward / Right Vector` 묶음은 **손대지 않는다.** 나가는 선의 도착지만 바뀐다.
- **왜 이렇게 나누나** — `Get Forward Vector` 를 `Act_Move` 정의 안에 두면, 거울이 불렸을 때 **거울 자신의 컨트롤 회전**으로 방향을 계산한다. 플레이어가 계산한 방향을 값으로 받아야 둘이 같은 쪽으로 간다.

### 2.3 나머지 네 이벤트 — 옮기기만 한다

| 정의 | 옮길 노드 | 입력 이벤트에 새로 놓을 호출 |
|------|-----------|------------------------------|
| `Act_Jump` | `Jump` | `IA_Jump` `Started` → `Act_Jump` |
| `Act_StopJump` | `Stop Jumping` | `IA_Jump` `Completed` → `Act_StopJump` |
| `Act_SetSprint` | `Set Max Walk Speed` **하나**(지금은 두 개) ← `Select Float`: `A` = `RunSpeed`, `B` = `WalkSpeed`, `Pick A` ← `bSprint` | `IA_Sprint` `Started` → `Act_SetSprint`(✅), `Completed` → `Act_SetSprint`(✗) |
| `Act_Attack` | `Is Valid` 부터 `Play Montage` 까지 통째로 | `IA_Attack_Combo` `Started` → `Act_Attack` |

## 3. 다음 작업 순서

1. 2.2 — `Act_Move` 만 먼저 끝내고 PIE 로 확인한다. **정의만 잇고 호출을 안 놓으면 캐릭터가 움직이지 않는다** — 고장이 아니라 6 · 7 이 빠진 것이다.
2. 2.3 — 하나씩 옮기고 그때마다 확인한다. 여기까지는 **플레이 느낌이 예전과 같아야** 정상이다(거울은 아직 안 움직인다).
3. 계획서 (c) 의 `For Each Loop(GetMirrors)`, 그 다음 2) 의 `MirrorPawns` 채우기.

## 4. 반영 결과

| 항목 | 상태 | 확인 회차 |
|------|------|-----------|
| 2.2 — `Act_Move` 정의 (`Add Movement Input` 하나) | ✅ | 3회차 (B000180) |
| 2.2 — `IA_Move` 에서 `Act_Move` 호출 두 개 | ✅ | 4회차 (B000190) |
| 2.3 — `Act_Jump` · `Act_StopJump` · `Act_SetSprint` | ✅ | 4회차 (B000190) |
| 2.3 — `Act_Attack` | ✅ | 4회차 (B000190) |
