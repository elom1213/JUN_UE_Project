---
id: B000250-review
title: A000080-plan N4 피드백 1회차 — 뛰기 출발이 바로 Move 로 넘어감 (GroundSpeed 로 뛰기를 판단)
type: review
status: 완료
created: 2026-12-27
updated: 2026-12-27
target: A000080-plan
phase: [N4]
round: 1
tags: [unreal, animation-blueprint, state-machine, start-transition, distance-matching, sequence-evaluator, review, vivian]
---

# B000250 — A000080-plan N4 피드백 1회차 (뛰기 출발 클립이 끝까지 나오지 않는다)

> **상태** 완료 (2026-12-27 전부 반영 확인)
> **대상** [A000080-plan](../plan/A000080_neutral_start_stop_turn_plan.md) N4 · **작업** 사용자, 에디터 · **피드백** 2026-12-27
> **이전 회차** 없음 (N3 는 [B000240-review](B000240_neutral_stop_n3_r1.md) — 이번에 모두 반영 확인) · **다음** [B000260-review](B000260_neutral_start_n4_r2.md)

---

## 0. 요청

> "N5. 급회전 — 몽타주 ☐" 전까지 작업을 했어. 리뷰문서 작성해. 그리고 shift 를 누른채로 idle 상태에서 뛰면 뛰기출발 클립이 재생될 줄 알았는데 Start 상태에 아주 잠시동안만 있고 바로 Move로 가버려서 뛰기출발 클립이 재생이 온전하게 안돼. 사실인지 확인하고 사실이면 원인 진단하고 해결법을 리뷰문서로 남겨

## 1. 진단

**사실이다.** 뛰기로 출발하면 `Start` 에 **1 ~ 2프레임(0.03 ~ 0.07초)** 만 머물고 `Move` 로 간다. 그 짧은 동안 고른 클립도 뛰기가 아니라 **걷기 출발**이다.

**원인은 `Start_OnBecomeRelevant` 가 `MaxSpeed` 대신 `GroundSpeed` 를 보는 것이다.** 변수 하나만 바꾸면 된다.

### 1.1 무슨 일이 벌어지나

`Shift` 를 누른 채 출발한 순간의 두 값은 이렇다.

| 값 | 뜻 | 출발하는 순간 |
|----|-----|----------------|
| `GroundSpeed` | **지금** 속도 | 0 에 가깝다 |
| `MaxSpeed` | 낼 수 있는 **최고** 속도 | 505 |

1. `Start` 에 들어온다. 함수가 "뛰기인가" 를 `GroundSpeed` > 350 으로 묻는다 → **아니오**.
2. 그래서 `bStartIsRun` 은 false 가 되고, 걷기 출발 클립이 골라진다.
3. 다음 프레임에 `Start` → `Move` 전이가 `bStartIsRun` ≠ (`MaxSpeed` > 350) 을 본다. false ≠ true → **참**.
4. 전이는 "출발한 뒤에 `Shift` 가 바뀌었다" 고 이해하고 바로 `Move` 로 보낸다.

`GroundSpeed` 는 `Start` 에 들어올 수 있는 조건 자체가 150 미만이다. 그러니 350 을 넘을 수 없고, `bStartIsRun` 은 **언제나 false** 다. 뛰기 출발 클립은 지금 한 번도 나올 수 없다.
전이의 조건은 맞게 만들었다. 잘못된 `bStartIsRun` 을 받아 제 할 일을 한 것이다.

### 1.2 PIE 기록

최고 속도만 바꿔 가며 1.3 ~ 1.7초씩 앞으로 움직였다. 에셋은 고치지 않았다.

| 최고 속도 | `Start` 에 머문 시간 | `bStartIsRun` | 나간 이유 |
|-----------|----------------------|----------------|-----------|
| 505 (뛰기) 1회 | **1프레임** | false | `bStartFinished` 는 false. `≠` 조건 |
| 505 (뛰기) 2회 | **2프레임** | false | 같음 |
| **360** (기준 바로 위) | **2프레임** | false | 같음 |
| **340** (기준 바로 아래) | 1.40초 | false | `bStartFinished` 가 true |
| 202 (걷기) | 1.43초 | false | `bStartFinished` 가 true |

340 과 360 은 거의 같은 속도인데 결과가 완전히 갈린다. 두 값 사이에 있는 것은 전이의 기준값 **350** 뿐이다. 원인이 이 비교라는 뜻이다.

### 1.3 함께 찾은 문제 — 출발 클립이 몸보다 뒤처진다

걷기 출발은 끝까지 나오지만 **발이 미끄러진다.** `Start_OnUpdate` 의 `Advance Time by Distance Matching` 에서 `Distance Curve Name` 이 **`None`** 이기 때문이다.
읽을 커브가 없으면 이 노드는 "클립을 옮기지 않아도 된다" 고 계산하고, `Play Rate Clamp` 의 최솟값인 **0.75배**로만 민다. 거리와 아무 상관 없이 느리게 재생된다.

| 걷기 출발 | `Start` 에 머문 시간 | 나갈 때 몸이 간 거리 | 나갈 때 클립이 간 거리 | 차이 |
|-----------|----------------------|----------------------|--------------------------|------|
| `bDistanceMatching` 켬 (`Vivian_Play`) | 1.43초 | 252cm | 171cm | **81cm** |
| `bDistanceMatching` 끔 | 1.07초 | 183cm | 172cm | 11cm |

지금은 스위치를 **켠 쪽이 끈 쪽보다 나쁘다.** Output Log 에도 매 프레임 경고가 나온다.

```
LogAnimDistanceMatchingLibrary: Warning: Anim sequence (AS_Vivian_Loco_Neutral_Walk_Start_Fwd_R) is missing a distance curve or doesn't cover enough distance …
```

클립에는 `Distance` 커브가 제대로 있다. 이름을 안 적어서 못 찾는 것이다.
**1.1 만 고치면 이 문제가 뛰기에서 더 크게 드러난다** — 계산으로는 몸이 약 480cm 가는 동안 클립은 293cm 만 간다. 그래서 둘을 함께 고친다.

### 1.4 근거와 확인 못 한 것

**근거** — 그래프 · 전이 · 우선순위 · 별칭은 에디터 Python(텍스트 내보내기, 읽기만), 동작은 `LVL_JUN_AnimTest` 의 `Vivian_Play` 로 PIE, 노드의 동작은 UE 5.8 소스(`AnimDistanceMatchingLibrary.cpp`). 에셋은 고치지도 저장하지도 않았다.

**확인 못 한 것**

- **고친 뒤의 동작은 돌려 보지 않았다.** 에셋을 고치지 않으려고 멈췄다. 1.3 의 뛰기 거리와 아래 2.2 의 예상 시간은 실제 커브로 계산한 값이다.
- 입력은 키보드가 아니라 스크립트로 넣었다. 최고 속도를 직접 505 로 둔 뒤 앞으로 움직였다. `Shift` 를 누르고 있는 것과 같은 상태다.
- PIE 는 21 ~ 32fps 로 돌았다. 머문 시간에는 한두 프레임의 오차가 있다.

## 2. 피드백

### 2.1 맞게 한 것

| 단계 | 확인한 것 |
|------|-----------|
| 1) 가속 | `Max Acceleration` 700. 계획의 세 후보 중 가장 묵직한 값 |
| 2) 변수 | 걷기 · 뛰기 출발 클립, 나갈 시각 1.00 · 0.97 |
| 2-1) `bHasStartAnim` | PIE 에서 true |
| 2-2) `MaxSpeed` | 매 프레임 채워진다. PIE 에서 505 · 202 로 바뀐다 |
| 3) 전이 | 일곱 개 모두 있고 방향 · 우선순위가 계획과 같다. `Start` → `Move` 의 조건도 맞다 |
| 4-1) 설정 | `Explicit Time` · `Sequence` 둘 다 `Dynamic Value`, `Should Loop` 끔 |
| 4-2) ① · ② | 두 함수가 노드에 붙어 있고 실행 순서가 맞다. 틀린 것은 아래 ① · ② 두 곳뿐이다 |

`Stop` 도 이제 들어간다. PIE 에서 멈춘 뒤 `bInTransitionAnim` 이 true 가 됐다.

### 2.2 고칠 것 — 뛰기 출발이 나오게 하기

**① `Start_OnBecomeRelevant` — `GroundSpeed` 를 `MaxSpeed` 로**

- **문제** : `Greater`(> 350)의 위 핀에 `Get GroundSpeed` 가 꽂혀 있다.
- **고칠 방법** : `Get GroundSpeed` 를 지우고 `Get MaxSpeed` 를 그 자리에 잇는다. 나머지 선은 그대로 둔다.

```
값 선   :  Get MaxSpeed ─► Greater 의 위 핀               (아래 핀 : 350)
```

> `Stop_OnBecomeRelevant` 의 `GroundSpeed` 는 **고치지 않는다.** 멈출 때는 "지금 얼마나 빨리 움직이고 있나" 가 맞는 질문이다. 출발할 때만 "얼마나 빨라질 것인가" 를 묻는다.

**② `Start_OnUpdate` — `Advance Time by Distance Matching` 의 빈 값 채우기**

| 핀 | 지금 | 고칠 값 |
|----|------|---------|
| `Distance Curve Name` | `None` | **`Distance`** |
| `Play Rate Clamp` | X : 0.75<br>Y : 1.25 | X : 0.75<br>Y : **1.5** |

`Play Rate Clamp` 는 급하지 않다. 가속이 700 이면 1.25 로도 거의 따라간다. 나중에 가속을 1000 으로 올릴 때를 위한 값이다.

**고친 뒤 기대하는 것** (계산값)

| | `Start` 에 머무는 시간 | 나갈 때 몸 · 클립의 거리 |
|---|------------------------|---------------------------|
| 뛰기 출발 | 약 0.93초 | 293cm · 292cm |
| 걷기 출발 | 약 0.97초 | 168cm · 167cm |

> **클립 전체(뛰기 2.6초)가 다 나오지는 않는다. 그것이 맞다.** 약 1초까지가 출발 동작이고, 그 뒤는 `Move` 의 뛰기 루프와 같은 달리기다. 그래서 `RunStartExitTime` 0.97 에서 발을 맞춰 넘긴다.

### 2.3 고칠 것 — 그다음

뛰기 출발과는 상관없지만 N5 전에 고친다.

| | 지금 | 그대로 두면 | 고칠 방법 |
|---|------|-------------|-----------|
| **③** | 별칭 `Grounded` 에 `Start` 가 없다 | 출발하는 약 1초 동안 **점프해도 점프 동작이 안 나온다.** 낭떠러지로 떨어져도 같다 | `Grounded` 를 고르고 Details 에서 `Start` ✅ (계획 N3 의 3-2) |
| **④** | `Start` → `Stop` 이 `bHasStartAnim` 을 본다 | 지금은 두 값이 모두 true 라 티가 안 난다. 멈춤 클립이 없는 아바타에서는 빈 `Stop` 으로 들어간다 | `Get bHasStopAnim` 으로 바꾼다 |
| **⑤** | `Start` → `Idle` 이 `Standard Blend` | 섞이는 0.2초 동안 다시 출발하면, 아직 사라지는 중인 `Start` 의 클립이 바뀌어 튈 수 있다 | `Inertialization` 으로 (계획 N3 의 3-1) |
| **⑥** | `Start` 상태의 `Always Reset on Entry` 가 꺼짐 | ⑤ 와 같은 때에 앞 상태가 남을 수 있다 | 상태 노드를 고르고 ✅ |

### 2.4 참고 — 고치지 않아도 되는 것

- `Stop` → `Start` 의 블렌드가 0.2초다(계획은 0.15초). 눈에 띄지 않으면 그대로 둔다.
- 변수 이름 `MaxSpeed ` 끝에 **공백**이 있다. 동작에는 문제가 없다. 이름으로 찾을 때 헷갈리므로 이름 바꾸기로 지우면 좋다. 쓰는 곳은 함께 바뀐다.

## 3. 다음 작업 순서

1. ① · ② 를 고친다 → Compile · Save
2. PIE 에서 `Shift` 를 누른 채 출발한다. 몸을 숙이며 내딛는 뛰기 출발이 나오고 약 1초 뒤 루프로 이어지면 된다. Output Log 에 `missing a distance curve` 가 없어야 한다
3. ③ ~ ⑥ → 출발하자마자 점프, 톡 치듯 짧게 누르기, 멈추는 중에 다시 출발
4. 걷기로 출발하자마자 `Shift` 를 눌러 본다. **이때는 바로 `Move` 로 가는 것이 맞다**
5. 그다음 N5

## 4. 반영 결과

| 항목 | 상태 | 확인 |
|------|------|------|
| ① `Start_OnBecomeRelevant` 의 `GroundSpeed` → `MaxSpeed` | ✅ | [B000260](B000260_neutral_start_n4_r2.md) 때 확인 (2026-12-27). 뛰기 출발이 약 0.70초 나온다 |
| ② `Distance Curve Name` : `Distance`, `Play Rate Clamp` Y : 1.5 | ✅ | [B000260](B000260_neutral_start_n4_r2.md) 때 확인 (2026-12-27). Y 는 2.0 으로 넣었다. 가속 2000 에 맞는 값이다 |
| ③ 별칭 `Grounded` 에 `Start` | ✅ | [B000260](B000260_neutral_start_n4_r2.md) 때 확인 (2026-12-27). 출발 도중 점프가 된다 |
| ④ `Start` → `Stop` 의 조건을 `bHasStopAnim` 으로 | ✅ | [B000260](B000260_neutral_start_n4_r2.md) 때 확인 (2026-12-27) |
| ⑤ `Start` → `Idle` 을 `Inertialization` 으로 | ✅ | [B000260](B000260_neutral_start_n4_r2.md) 때 확인 (2026-12-27) |
| ⑥ `Start` 의 `Always Reset on Entry` | ✅ | [B000260](B000260_neutral_start_n4_r2.md) 때 확인 (2026-12-27) |
