---
id: B000150-review
title: A000020-plan P3 피드백 6회차 — 풀이 E (발 회전) 연결 확인 · 쿼터니언 변수와 이펙터 트랜스폼 변수로 선 정리
type: review
status: 진행
created: 2026-12-18
updated: 2026-12-18
target: A000020-plan
phase: [P3]
round: 6
tags: [unreal, foot-ik, control-rig, quaternion, graph-layout, variable, review]
---

# B000150 — A000020-plan P3 피드백 6회차 (풀이 E — 발 회전 · 쿼터니언 변수)

> **상태** 진행 (고칠 것 없음 — 계단 모서리에서의 발 기울기 확인이 남음)
> **대상** [A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) P3 풀이 E (`CR_Vivian_FootIK`) · **작업** 사용자, 에디터 · **피드백** 2026-12-18
> **이전 회차** [B000140-review](B000140_foot_ik_p3_r5.md) (P3 5회차, 완료)

---

## 0. 요청

> A000020_foot_ik_control_rig_plan 의 P3 의 "E. 발바닥을 경사에 맞춘다" 까지했고 에디터에서 기대대로 발목이 회전하는 것을 확인했어. 리뷰문서 작성해.
> 그리고 지금 vivian 컨트롤릭에서 발 회전 쿼터니엄을 출력하는 Multiply 노드의 출력값이 멀리 있는 Basic IK 의 Effector => Rotation 에 연결되어있어.
> 막약 변수를 하나만들어서 Set 한 후 해당 변수를 Rotation 에 연결하면 노드 연결이 정리되어 보일 거 같아. 근데 쿼터님엄 타입의 변수는 없는 거 같더라고.
> 위처럼 쿼터니엄을 변수로 만들 수 있을지 확인하고 좋은 정리법이 있으면 알려줘

## 1. 진단

**풀이 E 는 좌우 모두 계획대로 이어져 있다. 고칠 것이 없다.** 지난 회차의 고칠 것(왼발 `Draw Line` 의 `B.X`)과 선택 항목(보간 결과를 `FootOffset_L` · `_R` 에 담기)도 반영됐다.

**쿼터니언 변수는 만들 수 있다.** 변수 타입 목록의 맨 위(자주 쓰는 타입)에 없을 뿐이고, 타입 칸에서 **`Quat` 을 검색**하면 `Structure` 아래에 나온다(2.3 의 1).

**더 좋은 정리법은 회전만이 아니라 이펙터 전체를 Transform 변수 하나에 담는 것이다.** `Basic IK` 로 가는 선 세 개(위치 · 회전 · 스케일)가 하나로 줄고, 그래프가 "목표를 만든다 → 푼다" 두 단계로 나뉜다(2.3 의 2).

### 1.1 근거

`CR_Vivian_FootIK.uasset` 2026-12-18 15:54 저장본 — 연결 116개 · 핀 값 · 변수 노드 39개의 이름을 파일에서 읽었다.

풀이 E (왼발. 오른발은 `_1` · `Right_*` · `AnkleAnim_R` 로 같은 모양)

| 계획 순서 | 지금 연결 · 값 | |
|-----------|----------------|---|
| ⑫ `From Two Vectors` | `A` = (0, 0, 1) · `B` ← 트레이스 `Hit Normal` | ✅ |
| ⑬ `To Axis And Angle` → `Clamp` → `From Axis And Angle` | `Clamp`: `Value` ← `Angle`, `Minimum` = 0, `Maximum` ← `MaxFootAngle` → **`Radians`** · `Axis` ← `Axis` | ✅ 라디안 변환을 거친다 |
| ⑭ `If` (Quaternion) | `Condition` ← 트레이스 `Hit` · `True` ← ⑬ · `False` = 회전 없음 | ✅ |
| ⑮ `Accumulate Lerp` (Quaternion) | `Target Value` ← ⑭ · `Blend` ← `FootInterpSpeed` · `Integrate Delta Time` 켬 · `Initial Value` = 회전 없음 | ✅ |
| ⑯ `Multiply` (Quaternion) | `A` ← ⑮ · `B` ← `AnkleAnim_L.Rotation` → (경유 노드) → `Basic IK` 의 `Effector.Rotation` | ✅ |

지난 회차 항목

| 항목 | 지금 | |
|------|------|---|
| 왼발 `Draw Line` 의 `B.X` | ← `AnkleAnim_L.Translation.X` | ✅ |
| 보간 결과를 변수에 | `Set FootOffset_L` · `_R` ← 보간 결과. `Add.B.Z` · `Add_1.B.Z` · `Minimum` 은 각자의 `Get` 을 받는다 | ✅ |
| `Set` 의 자리 | `Set AnkleAnim_R` 뒤 · `Set Translation(Hips)` 앞 | ✅ |

실행 순서

```
Forwards Solve → Set AnkleAnim_L → Set AnkleAnim_R → Set FootOffset_L → Set FootOffset_R
               → Draw Line(L) → Draw Line(R) → Set Translation(Hips) → Basic IK(L) → Basic IK(R)
```

엔진 소스 (5.8.4)

| 확인한 것 | 근거 |
|-----------|------|
| 변수 타입으로 `Quat` 을 고를 수 있다 | Control Rig 의 변수 타입 칸은 블루프린트와 같은 타입 목록을 쓴다(`RigVMVariableDetailCustomization.cpp`), `FQuat` 은 블루프린트에서 쓸 수 있는 구조체로 선언돼 있다(`NoExportTypes.h`). Control Rig 에디터에는 `Quat` 핀 · 디테일 전용 위젯도 있다 |
| 트레이스의 `Hit Normal` 이 무엇인가 | `RigUnit_WorldCollision.cpp` — 맞은 **물체 표면의 법선**(`ImpactNormal`)을 리그 공간으로 바꿔 준다 |

### 1.2 확인하지 못한 것

- **이번에도 PIE 를 돌리지 않았다.** 발목이 도는 것은 사용자가 에디터에서 확인했고, 나는 저장된 파일의 연결과 핀 값만 읽었다.
- **`Quat` 변수를 에디터에서 직접 만들어 보지는 않았다.** 위는 소스를 읽은 것이다. 검색해도 안 나오면 2.3 의 2(Transform 변수)는 그대로 쓸 수 있다.
- 변수 `Set` 노드의 `Value` 핀을 펼쳐 하위 핀(Translation · Rotation · Scale)에 따로 선을 이을 수 있는지. 안 되면 `Make Transform` 을 거친다(2.3 의 2).
- 계단 모서리에서 발이 어떻게 기우는지(2.3 의 3).

## 2. 피드백

### 2.1 맞게 한 것

| 항목 | 확인 | |
|------|------|---|
| 풀이 E ⑫ ~ ⑯ 좌우 | 파일 연결 · 핀 값 | ✅ |
| `MaxFootAngle` 을 `Radians` 로 바꿔 `Clamp` 에 | 파일 연결 | ✅ 빠뜨리기 쉬운 곳이다 |
| 곱하는 순서 (`A` = 경사 회전, `B` = 애니메이션 회전) | 파일 연결 + 사용자의 에디터 확인(기대대로 회전) | ✅ 계획서가 "직접 보지 않았다" 고 한 부분이 이것으로 풀렸다 |
| B000140 고칠 것 · 선택 항목 | 파일 연결 | ✅ |

### 2.2 고칠 것

없다.

### 2.3 개선 제안

**1) 쿼터니언 변수 — 질문에 대한 답**

만들 수 있다. 변수를 만들고 Details 의 **Variable Type** 칸을 눌러 검색창에 **`quat`** 을 치면 `Structure` 아래에 **Quat** 이 나온다.
맨 위에 보이는 목록(Boolean · Integer · Float · Vector · Rotator · Transform …)에는 없어서 없는 것처럼 보인다.

- `Rotator` 로 대신하지 않는다. 쿼터니언 → 로테이터 → 쿼터니언으로 두 번 바꾸게 되고, 노드도 늘어난다.
- 만들었다면 이름은 `FootRotation_L` · `_R`, 눈 아이콘은 끈다.

**2) 더 좋은 방법 — 이펙터를 Transform 변수 하나로**

지금 `Basic IK` 의 `Effector` 로 선 세 개가 따로 들어간다 — 위치(`Add`) · 회전(`Multiply`) · 스케일(`AnkleAnim` 의 `Scale`). 회전만 변수로 바꿔도 두 개는 남는다.
**세 개를 모아 Transform 변수에 담으면 `Basic IK` 로 가는 선이 하나가 된다.**

| 순서 | 작업 |
|------|------|
| ① | 변수 2개 — `FootTarget_L` · `FootTarget_R`, 타입 **Transform**, 눈 아이콘 끔 |
| ② | `Set FootTarget_L` 의 `Value` 핀을 펼쳐(▸) `Translation` ← `Add.Result`, `Rotation` ← `Multiply.Result`(⑯), `Scale` ← `AnkleAnim_L.Scale` |
| ③ | 실행 선 — `Set FootOffset_R` **뒤**, `Basic IK(L)` **앞**. `Set Translation(Hips)` 앞에 두면 "목표 계산" 이 한곳에 모인다 |
| ④ | `Basic IK` 의 `Effector` ← `Get FootTarget_L` (핀을 펼치지 않고 통째로 잇는다) |
| ⑤ | 오른발도 같게. 예전 선과 경유 노드를 지운다 |

```
Forwards Solve → Set AnkleAnim_L → Set AnkleAnim_R                      ← 읽기
               → Set FootOffset_L → Set FootOffset_R                    ← 높이 보정
               → Set FootTarget_L → Set FootTarget_R                    ← 발목 목표 (위치 + 회전)
               → Set Translation(Hips) → Basic IK(L) → Basic IK(R)      ← 풀기
               → Draw Line(L) → Draw Line(R)                            ← 디버그
```

- ② 에서 `Set` 노드의 하위 핀에 선이 안 이어지면 **`Make Transform`** 노드에 세 값을 모아 그 결과를 `Value` 에 잇는다.
- 골반을 내리기 **전에** `Set FootTarget_*` 를 두어도 된다. 목표는 변수에 담아 둔 `AnkleAnim_*` 로 계산하므로 골반과 무관하다.
- 지킬 것은 지난 회차와 같다 — **`Set` 이 `Get` 보다 실행 선에서 앞.** `FootTarget_*` 는 `FootOffset_*` 를 읽으므로 그 `Set` 보다 뒤여야 한다.
- 이렇게 하면 코멘트 상자도 위 그림의 다섯 줄 그대로 나뉜다. `Draw Line` 은 지금 자리(골반 앞)에 두어도 결과가 같다.

**3) 계단에서 볼 것 — 모서리에서 발이 기우는지**

경사로에서는 바닥 법선이 일정해서 발이 깔끔하게 눕는다. 계단은 다르다.
구 트레이스가 **단의 모서리**에 맞으면 법선이 위(0, 0, 1)가 아니라 비스듬한 방향으로 나올 수 있고, 그러면 평평한 단 위에서도 발이 최대 `MaxFootAngle`(30°)까지 기운다.
걷는 중에는 발 밑이 모서리를 지날 때마다 발목이 까딱거려 보일 수 있다.

| 보이는 것 | 해 볼 것 |
|-----------|----------|
| 계단 모서리 근처에서 발이 앞뒤로 기운다 | `MaxFootAngle` 을 30 → 15 ~ 20 으로 낮춘다 (경사 26.6° 에서는 발이 덜 눕게 되므로 둘 사이에서 고른다) |
| 그래도 까딱거린다 | `TraceRadius` 를 4 → 1 ~ 2 로 줄인다(모서리에 걸리는 폭이 줄어든다). 높이 보정이 떨리면 원래 값으로 |
| 회전이 높이보다 늦거나 빠르게 느껴진다 | 회전 보간에 `FootInterpSpeed` 대신 따로 변수를 둔다 |

- 이것은 **예상**이고 화면으로 확인하지 못했다. 문제가 안 보이면 아무것도 바꾸지 않는다.
- 발끝 쪽에서 한 번 더 트레이스해 두 점의 높이 차로 기울기를 정하는 방법(계획서 8.3 용도 1)이 근본 해결이지만, P5 에서 관찰한 뒤 정한다는 계획 그대로 둔다.

### 2.4 질문과 답

**1. 회전을 변수에 담으면 보간(`Accumulate Lerp`)은 어떻게 되나**

그대로다. 보간 노드 → `Multiply` → `Set` 순서로 값이 흘러가고, 변수는 마지막 결과를 옮길 뿐이다. 보간 노드를 지우지 않는다.

**2. `FootTarget_*` 에 담으면 `Alpha` 는 어디서 걸리나**

지금과 같다 — `Basic IK` 의 `Weight` 에 `Alpha` 가 이어져 있고, 이펙터의 회전도 그 `Weight` 를 따른다. 변수 쪽에는 `Alpha` 를 곱하지 않는다.

## 3. 다음 작업 순서

1. (선택) `FootTarget_L` · `_R` 로 이펙터 정리 → Compile → 프리뷰에서 가짜 값 −15 로 지난번과 같은 모습인지 확인.
2. (선택) 코멘트 상자 다섯 묶음.
3. Save → PIE — 경사로(26.6°)에 서기 · 걷기, 계단(15 · 20 · 30cm) 오르내리기. 2.3 의 3 표를 보면서 `MaxFootAngle` · `TraceRadius` 를 정한다.
4. 경사에서 발목 둘레 스킨이 어긋나 보이는지 본다 — `AnkleAux_*` 가 무릎의 자식이라 발목 회전을 따라가지 않는다(계획서 4장).
5. P5 검증표.

## 4. 반영 결과

| # | 항목 | 결과 | 확인 회차 |
|---|------|------|-----------|
| 1 | (고칠 것 없음) 계단 모서리에서 발 기울기 확인 · 필요하면 `MaxFootAngle` / `TraceRadius` 조정 | ☐ | |
| — | (선택) 이펙터를 `FootTarget_L` · `_R` 에 담기 | ☐ | |
