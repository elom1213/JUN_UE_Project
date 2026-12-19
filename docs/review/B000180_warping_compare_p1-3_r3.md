---
id: B000180-review
title: A000030-plan 1.3 피드백 3회차 — 카메라 방향에 따라 이동이 느려짐 = 방향 벡터의 한 축만 이어짐
type: review
status: 완료
created: 2026-12-19
updated: 2026-12-19
target: A000030-plan
phase: ["1.3"]
round: 3
tags: [unreal, blueprint, vector, split-struct-pin, add-movement-input, control-rotation, review]
---

# B000180 — A000030-plan 1.3 피드백 3회차 (방향에 따라 느려지는 이동)

> **상태** 완료 (4회차에서 반영 확인)
> **대상** [A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 1)-(a) · **작업** 사용자, 에디터 · **피드백** 2026-12-19
> **이전 회차** [B000170-review](B000170_warping_compare_p1-3_r2.md) (2회차) · **다음 회차** [B000190-review](B000190_warping_compare_p1-3_r4.md) (4회차)

---

## 0. 요청

> BP_JUN_CharacterBase 를 다시검사해. B000170_warping_compare_p1-3_r2 의 "2.2 다음에 할 것 — Act_Move" 부분이 잘 됐는지 진단해. 그리고 다음과 같은 증상이 있어.
> vivian  으로 플레이를 하면 카메라가 월드기준 앞인 y, -y 방향을 보면 캐릭터가 아주 느리게 이동해. 하지만 월드기준 x, -x 방향을 보면 기대대로 움직여. 원인 파악하고 해결법 정리해

## 1. 진단

**구조는 맞게 옮겼고, 값 선 두 개가 틀렸다.** 방향 벡터(X, Y, Z)를 통째로 잇지 않고 핀을 쪼개서 **한 성분만** 이었다. 버려진 성분만큼 입력이 약해져 카메라 방향에 따라 느려진다.

| `Act_Move` 호출 | 이어진 것 | 버려진 것 |
|-----------------|-----------|-----------|
| ① 앞뒤 | `Get Forward Vector` 의 **Y** → `World Direction Y` | Forward 의 **X** |
| ② 좌우 | `Get Right Vector` 의 **X** → `World Direction X` | Right 의 **Y** |

**리뷰 문서의 표기가 원인이었을 수 있다.** B000170 의 그림에 `Forward · Y` 라고 적었는데, 뜻은 "방향 = Forward 벡터 전체, 크기 = `IA_Move` 의 Y" 였다. "Forward 의 Y" 로 읽히는 표기라 고쳤다.

### 1.1 왜 방향에 따라 느려지나

카메라의 Yaw 를 θ 라 하면 Forward = (cos θ, sin θ), Right = (−sin θ, cos θ) 다.

| | 맞는 값 | 지금 들어가는 값 | 크기 |
|---|---------|------------------|------|
| W · S | (cos θ, sin θ) | (0, sin θ) | \|sin θ\| |
| A · D | (−sin θ, cos θ) | (−sin θ, 0) | \|sin θ\| |

캐릭터 무브먼트는 **입력 크기에 비례해 최대 속도를 낮춘다**(`ComputeAnalogInputModifier` — 가속 크기 ÷ 최대 가속). 게임패드를 살짝 민 것과 같은 상태가 된다.

| 카메라 Yaw | 보는 방향 | 속도 |
|------------|-----------|------|
| 0° · 180° | ±X | **0%** |
| 5° | 거의 +X | **9%** — "아주 느림" |
| 45° | 대각선 | 71%, 게다가 W 를 눌러도 화면 앞이 아니라 **Y 축으로** 간다 |
| 90° · 270° | ±Y | 100% 정상 |

### 1.2 증상의 축 이름이 반대다

그래프대로면 **±X 를 볼 때 느리고 ±Y 를 볼 때 정상**이어야 한다. 요청에는 반대로 적혀 있다.
언리얼의 앞은 Y 가 아니라 **X(빨간 축)** 라서 축 이름이 바뀌어 적혔을 가능성이 크다. 뷰포트 왼쪽 아래 축 표시(X 빨강 · Y 초록)로 확인한다.
어느 쪽이든 아래 수정은 같다. **고친 뒤에도 특정 방향에서 느리면** 원인이 하나 더 있는 것이니 다시 본다.

### 1.3 근거와 확인하지 못한 것

- `unreal-mcp` 로 에디터에 열려 있는 블루프린트의 핀 연결을 읽었다(2026-12-19). 속도 규칙은 5.8 엔진 소스 `CharacterMovementComponent.cpp`.
- PIE 를 돌리지 않았다. 1.1 의 속도는 식으로 계산한 값이다.

## 2. 피드백

### 2.1 B000170 2.2 를 순서별로 본 결과

| 순서 | 결과 | |
|------|------|---|
| 1 · 2 | `Act_Move` → `Add Movement Input`, `WorldDirection` · `Scale` 연결 | ✅ |
| 3 | 이동 입력용 `Add Movement Input` 이 정의 안에 하나, `IA_Move` 가 직접 부르는 것은 없다 | ✅ |
| 4 · 5 | 호출 두 개, `Triggered` → ① → ② | ✅ |
| 6 | `Scale` ← `Y` ✅ · `World Direction` ← Forward 의 Y 만 | ❌ |
| 7 | `Scale` ← `X` ✅ · `World Direction` ← Right 의 X 만 | ❌ |

### 2.2 고칠 것

네 노드의 쪼개진 핀을 합치고 벡터를 통째로 잇는다.

| 순서 | 할 일 |
|------|-------|
| 1 | `Get Forward Vector` 의 `Return Value X / Y / Z` 중 하나 우클릭 → **Recombine Struct Pin** |
| 2 | 호출 ① `Act_Move` 의 `World Direction X / Y / Z` 중 하나 우클릭 → **Recombine Struct Pin** |
| 3 | 노란색 핀끼리 — `Get Forward Vector` 의 `Return Value` → 호출 ① 의 `World Direction` |
| 4 | `Get Right Vector` 와 호출 ② 에도 1 ~ 3 을 똑같이 |
| 5 | `Scale` 은 그대로 둔다 (① ← `IA_Move` 의 `Y`, ② ← `X`) |

```
IA_Move [Triggered] ─► Act_Move ①                          ─► Act_Move ②
                        World Direction ← Forward (벡터 전체)     World Direction ← Right (벡터 전체)
                        Scale           ← IA_Move 의 Y            Scale           ← IA_Move 의 X
```

**구별법** — 벡터 핀은 **노란색**, 쪼개진 성분은 **연두색(Float)** 이다. 이 두 선은 노란색이어야 한다.
`IA_Move` 의 `X` · `Y` 는 쪼갠 것이 맞다(키 입력 두 개를 따로 쓴다).

### 2.3 확인하는 법

| ☐ | 확인 | 기대 |
|---|------|------|
| ☐ | 카메라를 한 바퀴 돌리며 W | 어느 방향이든 속도가 같다 |
| ☐ | 카메라를 **대각선**으로 두고 W | 화면 앞으로 곧게 간다 (지금은 비스듬히 간다) |
| ☐ | 같은 자리에서 D | 화면 오른쪽으로 곧게 간다 |

## 3. 다음 작업 순서

1. 2.2 → 2.3.
2. [B000170-review](B000170_warping_compare_p1-3_r2.md) 2.3 — `Act_Jump` · `Act_StopJump` · `Act_SetSprint` · `Act_Attack` 은 아직 비어 있다.
3. 계획서 (c) 의 `For Each Loop(GetMirrors)`.

## 4. 반영 결과

| 항목 | 상태 | 확인 회차 |
|------|------|-----------|
| 2.2 — 방향 벡터를 통째로 잇기 (앞뒤 · 좌우) | ✅ 연결 확인 (PIE 는 안 봄) | 4회차 (B000190) |
