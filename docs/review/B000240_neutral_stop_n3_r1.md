---
id: B000240-review
title: A000080-plan N3 피드백 1회차 — Stop 상태에 들어가지 않음 (Move 에서 나가는 두 전이의 우선순위가 같음)
type: review
status: 완료
created: 2026-12-26
updated: 2026-12-27
target: A000080-plan
phase: [N3]
round: 1
tags: [unreal, animation-blueprint, state-machine, transition-priority, stop-transition, distance-matching, review, mcp, vivian]
---

# B000240 — A000080-plan N3 피드백 1회차 (`Stop` 상태에 들어가지 않는다)

> **상태** 완료 (2026-12-27 전부 반영 확인)
> **대상** [A000080-plan](../plan/A000080_neutral_start_stop_turn_plan.md) N3 · **작업** 사용자, 에디터 · **피드백** 2026-12-26
> **이전 회차** 없음 · **다음** [B000250-review](B000250_neutral_start_n4_r1.md) (N4)

---

## 0. 요청

> A000080_neutral_start_stop_turn_plan 에서 "N4. 출발" 전까지 작업을 진행하고  vivian 을 이동시켰어. 근데 stop 상태로 진입을 안하고 있는거 같아. mcp 써도되니 진단하고 리뷰문서 작성해

## 1. 진단

**관찰이 맞다. `Stop` 에 한 번도 들어가지 않는다.**
원인은 `Move` 에서 나가는 두 전이의 **우선순위(`Priority Order`)가 둘 다 1** 인 것이다. `Move` → `Idle` 을 **2** 로 바꾸면 된다. 숫자 하나다.

### 1.1 무슨 일이 벌어지나

키를 떼는 순간 **두 전이의 조건이 동시에 참**이 된다. `Idle` 로 가는 조건이 `Stop` 으로 가는 조건 안에 그대로 들어 있기 때문이다.

| 전이 | 조건 | 키를 뗀 순간 | 우선순위 (지금) | 우선순위 (계획) |
|------|------|--------------|------------------|------------------|
| `Move` → `Stop` | NOT `bShouldMove` AND `bHasStopAnim` AND `GroundSpeed` > 50 | 참 | 1 | 1 |
| `Move` → `Idle` | NOT `bShouldMove` | 참 | **1** | **2** |

상태기계는 전이를 순서대로 보다가 **처음 참인 것 하나**를 탄다. 순서는 `Priority Order` 가 작은 것부터다.
둘이 같으면 어느 쪽이 먼저일지 **정해져 있지 않다**(엔진의 정렬이 같은 값의 순서를 지켜 주지 않는다). 지금은 `Idle` 이 먼저 잡힌다.
새 전이의 기본값이 1 이라, 전이를 추가하고 숫자를 건드리지 않으면 이렇게 된다.

### 1.2 PIE 기록

걷기(202)와 뛰기(505)를 1.5초씩 입력하고 뗐다. 뛰다가 뗀 때의 기록이다. 걷기도 두 번 모두 같았다.

| 시각 | `GroundSpeed` | `bShouldMove` | `bHasStopAnim` | `bInTransitionAnim` | 걷기 · 뛰기 루프의 비중 | `Distance` 커브 |
|------|---------------|---------------|-----------------|----------------------|--------------------------|------------------|
| 8.00초 | 505 | true | true | false | 1.00 | 0 |
| 8.03초 | **438** | **false** | **true** | **false** | 0.93 | **0** |
| 8.10초 | 305 | false | true | false | 0.50 | 0 |
| 8.20초 | 105 | false | true | false | 0.00 | 0 |

- 8.03초에 `Stop` 의 조건 셋이 **모두 참**이다. 조건이나 클립 문제가 아니다.
- 그런데 `Stop` 의 함수가 켜는 `bInTransitionAnim` 이 끝까지 false 다. 멈춤 클립에만 있는 `Distance` 커브도 끝까지 0 이다. **`Stop` 이 한 번도 돌지 않았다.**
- 루프의 비중은 0.2초에 걸쳐 사라진다. `Move` → `Idle` 의 0.2초 블렌드와 같다.

### 1.3 근거와 확인 못 한 것

**근거** — 그래프와 핀은 `unreal-mcp`, 전이의 연결 · 우선순위 · 별칭 목록은 에디터 Python(텍스트 내보내기), 우선순위 처리는 UE 5.8 소스(`AnimStateNodeBase.cpp` 의 `GetTransitionList`, `AnimNode_StateMachine.cpp` 의 `FindValidTransition`), 동작은 PIE. 에셋은 고치지도 저장하지도 않았다.

**확인 못 한 것**

- 상태 이름은 직접 읽지 못했다. `bInTransitionAnim` 과 커브 값으로 판단했다.
- 우선순위를 2 로 바꾼 뒤의 동작은 돌려 보지 않았다. 에셋을 고치지 않으려고 멈췄다.
- PIE 는 약 21fps 로 돌았다. 판단에는 영향이 없다.

> **진단 중 사고** — 첫 PIE 때 **언리얼이 크래시했다. 내 진단 스크립트가 원인이다.** 상태 이름을 읽는 엔진 함수(`GetCurrentStateName`)에 상태기계가 아닌 노드의 번호까지 넣었고, 이 함수는 그것을 검사하지 않는다. 템플릿을 다시 읽어 크래시 전과 비교했고 다른 곳은 없었다. 그 뒤로는 변수와 커브 값만 읽었다.

## 2. 피드백

### 2.1 맞게 한 것

| 단계 | 확인한 것 |
|------|-----------|
| 2) `PredictedStopDistance` | 뛰기 63.8 · 걷기 20.4. 계획의 64 · 20 과 같다 |
| 2-1) 스위치 | `Vivian_Play` 에서 `bUseDistanceMatching` 이 true |
| 2-2) `bHasStopAnim` | true. 네 칸에 `Stop` 클립이 제대로 들어 있다 |
| 3) 전이 | `Move` → `Stop` · `Stop` → `Idle` · `Stop` → `Move` 의 방향과 조건 연결 |
| 3-2) 별칭 | `Grounded` = `Idle` · `Move` · `Land` · `Stop` |
| 4-1) 설정 | `Explicit Time` · `Sequence` 둘 다 `Dynamic Value`, `Should Loop` 끔, `Always Reset on Entry` 켬 |
| 4-2) ① · ② 함수 | 클립 고르기 · 시작 시각 · `Branch` 모두 계획대로. Sequence Evaluator 에 붙어 있다 |

### 2.2 고칠 것 — `Stop` 에 들어가게 하기

**① `Move` → `Idle` 의 우선순위를 2 로**

- **문제** : `Move` → `Idle` 과 `Move` → `Stop` 이 둘 다 `Priority Order` : 1.
- **고칠 방법** : `ABP_Template_Humanoid` → `LocomotionSM` → **`Move` 에서 `Idle` 로 가는** 화살표 위의 동그란 전이 아이콘을 고른다 → Details 의 `Priority Order` : **2** → Compile · Save. `Move` → `Stop` 은 1 그대로 둔다.
- **주의** : 숫자가 **작을수록** 먼저다. `Idle` → `Move` 화살표와 헷갈리지 않는다.

### 2.3 고칠 것 — 들어간 뒤에 걸릴 것

①만 고쳐도 `Stop` 에는 들어간다. 아래는 계획에 있지만 아직 안 된 것으로, `Stop` 이 돌기 시작하면 드러난다.

| | 지금 | 그대로 두면 | 고칠 방법 |
|---|------|-------------|-----------|
| **②** | `Move` 의 Blend Space Player 와 `Idle` 의 Sequence Player 에 `On Become Relevant` 가 비어 있다. `Loco_OnBecomeRelevant` 함수는 만들어 두었다 | `bInTransitionAnim` 이 한 번 true 가 되면 **돌아오지 않는다** | 두 노드의 Details → `Functions` → `On Become Relevant` 에서 `Loco_OnBecomeRelevant` 를 고른다 (계획 4-2 의 ③) |
| **③** | `Set bUseStrideWarping` 의 AND 에 NOT `bInTransitionAnim` 이 없다 | 멈추는 중 다시 움직이려 할 때 등 전이 동작에 보폭 보정이 섞일 수 있다 | AND 에 핀을 더하고 `Get bInTransitionAnim` → `NOT Boolean` 을 잇는다 (계획 5). **②를 먼저** 한다. 순서가 바뀌면 한 번 멈춘 뒤 보폭 보정이 계속 꺼진다 |
| **④** | 새 전이 셋의 블렌드가 모두 보통 블렌드(`Standard Blend`) 0.2초 | 멈추는 중 바로 다시 걷고 멈추면, 이전에 고른 발의 클립이 나올 수 있다 | `Move` → `Stop` · `Stop` → `Idle` · `Stop` → `Move` 를 `Inertialization` 으로 (계획 3-1) |
| **⑤** | AnimGraph 에서 `Inertialization` 노드가 `LL_SkeletalControls` **뒤**에 있다 | 발 IK 결과까지 함께 섞여, 멈출 때 발이 바닥에서 뜰 수 있다 | `Slot` → `Inertialization` → `LL_SkeletalControls` → `Output Pose` 순서로 바꾼다 (계획 6) |

### 2.4 참고 — 고치지 않아도 되는 것

- **`Stop` → `Idle` 의 조건이 초가 아니라 비율이다.** 쓴 노드는 `Time Remaining (ratio)` 계열(`GetRelevantAnimTimeRemainingFraction`)이라, `< 0.2` 는 "0.2초 남음" 이 아니라 **"20% 남음"** 이다. 뛰기는 약 3.25초, 걷기는 `_L` 2.37초 · `_R` 2.61초에서 나간다. 세 경우 모두 두 발이 자리 잡은 뒤(2.23 · 1.97 · 2.57초)라 동작에는 문제가 없다. 계획대로 끝까지 보려면 비율이 아닌 `Time Remaining` 으로 바꾼다.
- `Stop` 의 `On Become Relevant` 가 가리키는 이름은 바꾸기 전 것(`OnBecomeRelevant`)으로 저장되어 있다. 고유 번호가 `Stop_OnBecomeRelevant` 와 같고 컴파일 오류도 없어서 그대로 둬도 된다.

## 3. 다음 작업 순서

1. ① `Move` → `Idle` 의 `Priority Order` : 2 → Compile · Save
2. PIE 에서 뛰다가 키를 뗀다. 발을 딛고 서는 동작이 나오면 `Stop` 에 들어간 것이다. 디버그 대상으로 `Vivian_Play` 를 고르면 `Stop` 이 켜지는 것도 보인다
3. ② → ③ 순서로 `bInTransitionAnim` 마무리
4. ④ · ⑤ `Inertialization`
5. PIE 확인 — 걷기 · 뛰기에서 멈춤, 멈추는 중 다시 이동, 멈추는 중 점프. 그다음 N4

## 4. 반영 결과

| 항목 | 상태 | 확인 |
|------|------|------|
| ① `Move` → `Idle` 의 `Priority Order` : 2 | ✅ | [B000250](B000250_neutral_start_n4_r1.md) 때 확인 (2026-12-27). PIE 에서 `Stop` 에 들어간다 |
| ② `Move` · `Idle` 에 `Loco_OnBecomeRelevant` 붙이기 | ✅ | [B000250](B000250_neutral_start_n4_r1.md) 때 확인 (2026-12-27) |
| ③ `bUseStrideWarping` 에 NOT `bInTransitionAnim` | ✅ | [B000250](B000250_neutral_start_n4_r1.md) 때 확인 (2026-12-27) |
| ④ 새 전이 셋을 `Inertialization` 으로 | ✅ | [B000250](B000250_neutral_start_n4_r1.md) 때 확인 (2026-12-27) |
| ⑤ `Inertialization` 노드를 `LL_SkeletalControls` 앞으로 | ✅ | [B000250](B000250_neutral_start_n4_r1.md) 때 확인 (2026-12-27). 2.4 의 비율 노드도 초(`Time Remaining`)로 바뀌었다 |
