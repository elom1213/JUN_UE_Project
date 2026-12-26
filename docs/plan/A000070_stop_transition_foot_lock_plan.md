---
id: A000070-plan
title: 멈춤 동작 작업 계획서 — Stop 전이 + 발 고정 (Foot Lock)
type: plan
status: 계획
created: 2026-12-22
updated: 2026-12-25
engine: UE 5.8.4
tags: [unreal, locomotion, stop-transition, foot-locking, foot-placement, distance-matching, braking, vivian]
---

# A000070 — 멈춤 동작 작업 계획서 (Stop 전이 + 발 고정)

> **상태** 계획 · **생성** 2026-12-22 · **엔진** UE 5.8.4
> **2026-12-25** — P2(Stop 클립) · P3(`Stop` 상태)은 **[A000080-plan](A000080_neutral_start_stop_turn_plan.md) 이 맡는다.** 리타깃한 GASP `Neutral` 클립을 쓰고 칸이 발마다 하나씩이다. 여기에는 P1(감속 — `BP_Vivian` 에 반영됨) · P4 · P5(발 고정)가 남는다.
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행** [A000010-plan](A000010_template_anim_blueprint_plan.md) (템플릿 상태기계) · [A000020-plan](A000020_foot_ik_control_rig_plan.md) (레이어 · 발 IK) · [A000030-plan](A000030_locomotion_warping_compare_plan.md) (스위치 · 쌍둥이 비교)
> **공부 문서** `JUN_Study` 의 `Graphics/005267_stop_transition_foot_locking_plant_and_settle.md` — 용어와 원리. **이것부터 읽는다**

---

## 0. 요청 · 결론 먼저

**요청 (2026-12-22)**

> 지금은 아바타가 이동, 즉 걷기, 뛰기 애니메이션이 재생되면서 이동을 하고 멈추는 순간 바로 idle 애니메이션으로 선형적으로 보간이 되는 느낌이야. (…)
> 이동하던 위치 주변에서 발이 땅을 딛고 홀드 했다가 살짝 발을 띄우고 idle 자세의 위치로 발을 디뎌. (…) 내가 추구하는 건 GameAnimationSample 정도의 움직임이야.
> 내 추측으로는 애님 노티파이, 싱크 마커를 통해 구현 할 수 있을 거 같아. 하지만 어떤 주제로 공부를 하고 어떻게 구현을 해야할지 모르겠어. 해당 주제를 어떤 용어로 부르면 될지도 알고 싶어.

**부르는 말** — 전체 주제는 **Stop 전이 (Stop Transition)**, 발이 땅에 붙어 버티는 것은 **발 고정 (Foot Locking / Foot Planting)**,
마지막에 살짝 떼어 idle 자리로 옮기는 걸음은 이 문서에서 **정리 스텝 (settle step)** 이라고 부른다. 앞의 둘은 널리 쓰는 말이고, 정리 스텝은 정해진 표준어가 없어 이 프로젝트에서 정한 이름이다.

**결론 — 노드 하나로 되는 일이 아니라 세 가지가 함께 있어야 한다.**

| # | 필요한 것 | 맡는 일 | 지금 상태 |
|---|-----------|---------|-----------|
| ① | **멈추는 데 걸리는 거리** (캐릭터 무브먼트의 감속) | Stop 동작이 나올 시간과 거리를 만든다 | ✗ — 뛰다가 **0.11초, 22cm** 만에 선다 |
| ② | **Stop 클립** | "딛고 → 버티고 → 떼어서 → idle 자리에 디딤" 이라는 **발동작 자체** | ✗ — 상태기계가 `Move → Idle` 로 바로 섞는다 |
| ③ | **발 고정** (`Foot Placement` 노드) | 블렌드 · 속도 차이로 딛은 발이 미끄러지는 것을 막는다 | ✗ |

> **가장 중요한 사실** — GameAnimationSample(이하 GASP)의 "버텼다가 살짝 떼어 옮기는" 발은 **Stop 클립 안에 애니메이션으로 들어 있다**(1.2 실측).
> `Foot Placement` 는 딛은 발을 붙들 뿐, **발을 들어 옮기는 걸음을 만들지 않는다.** 노드만 붙이면 발이 버티다가 바닥을 쓸며 idle 로 끌려간다.

**추측에 대한 답 — 노티파이 · 싱크 마커는 주연이 아니라 보조다.**

| 수단 | 이 주제에서 하는 일 |
|------|--------------------|
| 애님 노티파이 | 한 순간에 울리는 신호. 발소리 · 먼지에 쓴다. "딛은 동안 계속 붙들기" 에는 맞지 않는다 |
| 싱크 마커 | **반복되는 클립끼리**(걷기 ↔ 뛰기) 발 위상을 맞춘다. 걷기 · 뛰기에 이미 들어 있다. 멈춤 동작을 만들어 주지는 않는다 |
| **애님 커브** | 매 프레임 값이 있어서 "지금 이 발이 딛고 있나" 를 알려 준다. 발 고정 노드가 읽는 것이 이것이다 (GASP 의 `contact_l` · `contact_r`) |

---

## 1. 근거 — 실측

### 1.1 왜 지금은 선형 보간처럼 보이나

`BP_Vivian` 의 기본값을 읽어 정지 거리를 계산했다 (공부 문서 4장의 식).

| | 마찰 × 배율 | 제동 감속 | 걷기 294 에서 | 뛰기 578 에서 |
|---|---|---|---|---|
| **지금 `BP_Vivian`** | 8 × 2 = 16 | 2048 | **8.8cm · 0.07초** | **22cm · 0.11초** |
| Lyra (`LyraCharacter.cpp`) | 8 × 1 = 8 | 1400 | 15cm · 0.12초 | 40cm · 0.18초 |
| GASP 클래스 기본값 | 0 | 500 | 86cm · 0.59초 | 334cm · 1.16초 |

- 상태기계의 `Move → Idle` 블렌드(계획상 0.2초)가 끝나기도 전에 캡슐이 이미 서 있다. 그동안 두 포즈의 발 위치가 섞이며 **딛은 발도 바닥에서 미끄러진다.**
- 반면 Stop 클립은 멈추는 동작을 150 ~ 400cm 에 걸쳐 담고 있다. 지금 설정으로 붙이면 클립의 **마지막 9 ~ 22cm 구간만** 쓰인다.
- GASP 는 실행 중 `CalculateBrakingDeceleration` 함수로 이 값을 바꾼다. 그 함수가 내는 숫자는 확인하지 못했다. 위 표는 클래스 기본값이다.

### 1.2 GASP 의 달리기 Stop — 말한 동작이 클립에 있다

`M_Neutral_Run_Stop_F_Lfoot` 의 발목 위치. 앞뒤는 루트가 멈추는 자리를 0 으로 본 값이다.

| 시간 | 왼발 앞뒤 | 왼발 높이 | 일어나는 일 |
|------|-----------|-----------|-------------|
| 0.93 ~ 1.20초 | 52 ~ 54cm | 10cm | **딛고 버틴다.** 몸은 1.07초에 이미 멈췄다 |
| 1.33 ~ 1.47초 | 45 → 26cm | 13 ~ 16cm | **살짝 뗀다** (6cm 쯤) |
| 1.73초 ~ | 13cm | 10cm | **idle 자리에 디딘다** |

오른발도 1.0초 앞뒤로 들렸다가 1.2초쯤 −14cm 에 딛는다. 즉 **뒷발이 먼저 정리되고, 그다음 앞발이 정리된다.**

### 1.3 세 프로젝트의 방식

| | Stop 동작 | 발 고정 | 고르는 방법 |
|---|-----------|---------|-------------|
| **GASP** | Stop 클립 (방향 × `Lfoot` / `Rfoot`) | `Foot Placement` → `Leg IK`. 접촉 커브 `contact_l/r` | Motion Matching (`PSD_..._Stops`) |
| **Lyra** | Stop 상태 + **Distance Matching** | `Foot Placement` 노드는 있으나 저장된 `Lock Type` 이 `Unlocked` | 상태기계 + 4방향 클립 |
| **ALS V4** | 딛은 발 고정 + 짧은 **Additive** 정지 동작 (`ALS_N_Stop_L_Down` / `_R_Down`) | `FootLock_L/R` 커브로 직접 구현 | `Feet_Position` 커브로 어느 발인지 판단 |

Lyra 의 발 고정 여부는 `ABP_ItemAnimLayersBase` 의 문자열에서 본 것이라 다른 자리의 설정은 확인하지 못했다.

---

## 2. 결정

| # | 결정 | 이유 |
|---|------|------|
| ① | **Lyra 식 Stop 상태 + Distance Matching** 에 **GASP 식 발 고정**을 더한다. Motion Matching 은 쓰지 않는다 | Motion Matching 은 클립이 많아야 값을 한다. Vivian 은 로코모션 클립이 3개다. GASP 의 멈춤 느낌은 클립 + 발 고정에서 오므로 상태기계로도 낼 수 있다 |
| ② | 감속은 **마찰을 끄고 제동 감속만** 쓴다 (`Braking Friction Factor` 0) | 일정하게 줄어서 느낌을 숫자 하나로 맞춘다. 엔진의 정지 거리 예측도 이때 정확하다 — 지금 값에서는 실제 22cm 를 15cm 로 예측한다 |
| ③ | 클립은 **이미 있는 Lyra Stop 을 리타깃해 먼저 돌려 보고**, 그다음 마야에서 정리 스텝을 살린 전용 클립을 만든다 | `RTG_Mannequin_To_Vivian` 과 `Distance` 커브가 든 클립이 이미 프로젝트에 있다. 구조를 확인한 뒤에 손이 많이 가는 제작을 한다 |
| ④ | 발 고정은 **`Foot Placement` 노드**로, `ABP_Vivian_Layers` 에 둔다 | 본 이름이 필요한 노드라 템플릿에 못 둔다 (A000020 과 같은 이유) |
| ⑤ | 발 고정을 켜면 **`CR_Vivian_FootIK` 는 끈다** | `Foot Placement` 도 바닥 트레이스 · 골반 보정을 한다. 둘을 함께 켜면 두 번 보정한다 |
| ⑥ | [A000030-plan](A000030_locomotion_warping_compare_plan.md) P4 의 **Stop 부분은 이 계획서가 맡는다.** Start 는 A000030 에 남긴다 | 같은 상태를 두 계획서가 만들지 않게 |

> **`Foot Placement` 는 5.8 소스에서 아직 `Experimental` 표시가 있다.** 엔진을 올릴 때 바뀔 수 있어 스위치로 끌 수 있게 만든다. 대안은 1.3 의 ALS 방식이다.

**비용** — Stop 상태는 클립 하나를 더 재생하는 정도다. `Foot Placement` 는 매 프레임 **발마다 바닥 트레이스**를 하므로 캐릭터 수에 비례해 는다.
플레이어 한 명에는 문제가 없지만, 여럿이 나오면 먼 캐릭터는 노드의 `LOD Threshold` 로 끈다. ⑤ 로 Control Rig 트레이스가 빠지니 순증가는 그보다 작다. P5 에서 `stat anim` 으로 잰다.

---

## 3. 단계

**P1 ~ P3 만 끝내도 "바로 섞이는 느낌" 은 사라진다.** P4 는 미끄러짐을 잡고, P5 는 GASP 에 가깝게 다듬는다.

### P0. 준비 · 기준 녹화 ☐

| ☐ | 작업 |
|---|------|
| ☐ | 플러그인 **Animation Locomotion Library** 켜기 → 에디터 재시작. `Distance Match to Target` · `Predict Ground Movement Stop Location` 이 여기 있다 (`Animation Warping` 은 이미 켜져 있다) |
| ☐ | 지금 상태를 녹화 — 직선 주로에서 걷다 멈춤 · 뛰다 멈춤, 옆에서. `slomo 0.2` 로도 한 번 |
| ☐ | GASP `DefaultLevel` 에서 같은 동작을 녹화 — 목표 영상 |

### P1. 멈추는 거리 만들기 ☐

`BP_Vivian` 의 Character Movement 에서 바꾼다. 새 애니메이션이 없어도 바로 느낌이 달라진다.

| 항목 | 시작값 | 메모 |
|------|--------|------|
| `Braking Friction Factor` | 0 | 마찰에 의한 급정거를 끈다. 방향 전환에 쓰는 `Ground Friction` 은 그대로 둔다 |
| `Braking Deceleration Walking` (걷기) | 1000 | 294 → 43cm · 0.29초 |
| `Braking Deceleration Walking` (뛰기) | 2000 | 578 → 84cm · 0.29초 |

| ☐ | 작업 |
|---|------|
| ☐ | `BP_JUN_CharacterBase` 에 변수 `WalkBraking` · `RunBraking` (Float, Instance Editable). `BeginPlay` 와 `Act_SetSprint` 에서 `Max Walk Speed` 를 정하는 자리에 함께 Set |
| ☐ | PIE 에서 정지선 눈금으로 거리를 확인하고, 뛰기 감속을 1500(111cm) · 1000(167cm) 으로도 바꿔 본다 |

- 값을 낮출수록 GASP 처럼 묵직하고, 높일수록 조작에 바로 반응한다. **정답이 없는 조작감 결정**이니 직접 고른다.
- 거리 = 속도² ÷ (2 × 감속). 원하는 거리에서 거꾸로 구할 때는 감속 = 속도² ÷ (2 × 거리).
- 이 단계만 하면 **발이 더 미끄러져 보인다.** 멈추는 동안 재생할 클립이 아직 없어서이고 P3 에서 해결된다.

### P2. Stop 클립 준비 → [A000080-plan](A000080_neutral_start_stop_turn_plan.md) N2

**리타깃할 원본** — `/Game/Characters/Heroes/Mannequin/Animations/Locomotion/Unarmed/`

| 만들 에셋 | 원본 | 고른 이유 |
|-----------|------|-----------|
| `AS_Vivian_Loco_Walk_Stop_Fwd` | `MF_Unarmed_Walk_Fwd_Stop` | 시작 속도 약 280 — Vivian 걷기 294 와 가깝다 |
| `AS_Vivian_Loco_Run_Stop_Fwd` | `MM_Unarmed_Jog_Fwd_Stop` | 시작 속도 약 573 — Vivian 뛰기 578 과 거의 같다. `MF_` 판은 약 650 |

두 클립 모두 **왼발이 앞에 딛고, 오른발이 살짝 들려 뒤쪽 제자리로 온다.** Vivian 의 Idle 도 왼발이 앞(+11cm) · 오른발이 뒤(−16cm)라 끝 자세가 맞는다.

| ☐ | 작업 |
|---|------|
| ☐ | `RTG_Mannequin_To_Vivian` 으로 두 클립 리타깃 → `000010_Vivian/Animation/Locomotion/`. 루트가 앞으로 움직이는지 확인 |
| ☐ | `Enable Root Motion` ✅ · `Force Root Lock` ✅ (걷기 · 뛰기와 같은 짝) |
| ☐ | 원본의 Lyra 노티파이는 지운다 — `LyraContextEffects` 는 Lyra C++ 클래스라 이 프로젝트에 없다 |
| ☐ | Animation Modifier **Distance Curve Modifier** 적용. `Curve Name` 은 `Distance`, `Axis` 는 `XY`. 다리 길이가 달라 이동 거리도 달라지므로 **리타깃 뒤에 다시** 만든다 |
| ☐ | 커브 압축 설정을 **Uniform Indexable** 로. 압축 설정 에셋을 `000000_Common/Animation/` 에 하나 만든다 |
| ☐ | 마지막 프레임과 `AS_Vivian_Loco_Idle` 첫 프레임을 겹쳐 본다. 발이 5cm 넘게 다르면 마야에서 끝 자세를 Idle 에 맞춘다 |

> `Distance` 커브는 **멈출 때까지 남은 거리를 음수로** 적는다 (−219 → 0). 값이 계속 커져야 검색이 된다 — 중간에 줄면 엉뚱한 프레임이 나온다.

### P3. 템플릿에 `Stop` 상태 → [A000080-plan](A000080_neutral_start_stop_turn_plan.md) N3 (아래 2) · 5) 는 그대로 쓴다)

**1) 변수** (`ABP_Template_Humanoid`)

| 범주 | 이름 | 타입 | 메모 |
|------|------|------|------|
| `AnimSet` | `Anim_WalkStop` · `Anim_RunStop` | Anim Sequence Base | 자식이 채운다. 비면 지금처럼 `Move → Idle` |
| `State` | `PredictedStopDistance` | Float | 멈출 때까지 남은 거리 |
| `State` | `bHasStopAnim` | Bool | 두 칸이 모두 채워졌나 |

**2) Thread Safe Update** — `Predict Ground Movement Stop Location` 의 결과를 `Vector Length XY` 로 재서 `PredictedStopDistance` 에 넣는다.
입력 6개는 전부 **Property Access** 로 `MovementComponent` 에서 읽는다: `Velocity` · `bUseSeparateBrakingFriction` · `BrakingFriction` · `GroundFriction` · `BrakingFrictionFactor` · `BrakingDecelerationWalking`.

**3) 상태기계**

```
[Move] ── NOT bShouldMove AND bHasStopAnim ──▶ [Stop] ── 클립이 거의 끝남 ──▶ [Idle]
   ▲                                              │
   └────────────── bShouldMove ───────────────────┘
[Move] ── NOT bShouldMove (우선순위 뒤) ──▶ [Idle]      ← Stop 클립이 없는 아바타용
```

- `bShouldMove` 는 "입력이 있나" 도 보므로 **키를 떼는 순간** 거짓이 된다. 아직 속도가 남은 이때가 Stop 에 들어갈 때다. 새 조건을 만들 필요가 없다.
- 별칭 `Grounded` 에 **`Stop` 도 넣는다.** 빠뜨리면 멈추는 중에 점프가 안 나온다 (`Land` 에서 겪은 일 — [B000120-review](../review/B000120_jump_restart_foot_ik_blend_r1.md)).
- `Move → Stop` 전이는 `Inertialization`, 0.2초로 시작한다.

**4) `Stop` 상태 안** — **Sequence Evaluator** 하나. `Explicit Time` · `Sequence` 는 Details 에서 `Dynamic Value` 를 켠다 (아니면 시간을 못 바꾼다는 경고가 난다).

| 함수 | 할 일 |
|------|------|
| `On Become Relevant` | `GroundSpeed` 가 걷기와 뛰기의 중간(436)보다 크면 `Anim_RunStop`, 아니면 `Anim_WalkStop` 을 `Set Sequence`. 시간은 0 |
| `On Update` — 아직 움직이는 중 | `bDistanceMatching` 이고 `PredictedStopDistance` > 0 이면 **`Distance Match to Target`** (`Distance To Target` ← `PredictedStopDistance`, 커브 `Distance`) |
| `On Update` — 캡슐이 섰다 | **`Advance Time`** 으로 보통 재생. 정리 스텝이 여기서 나온다 |

> 마지막 줄이 핵심이다. 캡슐이 서면 남은 거리는 계속 0 이라, 거리로만 시간을 정하면 **클립이 그 자리에서 얼고 정리 스텝이 안 나온다.**

**5) `Inertialization` 노드 자리를 옮긴다**

```
지금   LocomotionSM → Slot → [LL_SkeletalControls] → Inertialization → Output
바꿈   LocomotionSM → Slot → Inertialization → [LL_SkeletalControls] → Output
```

이 노드는 전이 순간의 포즈 차이를 시간에 걸쳐 더한다. 발 고정 **뒤**에 있으면 붙들어 둔 발에 그 차이가 다시 더해져 발이 밀린다. 옮긴 뒤 점프 · 착지 때 발 IK 가 튀지 않는지 다시 본다.

**완료 조건** — 멈출 때 왼발이 앞에 딛고, 몸이 선 뒤 오른발이 들려 제자리로 온다. 멈추는 중 다시 이동 · 점프가 바로 된다.

### P4. 발 고정 ☐

**1) 먼저 — `ik_foot` 이 발목을 따라가게 한다**

`Foot Placement` 는 발목이 아니라 **`ik_foot_*` 본의 위치**를 읽는다. 그런데 `AS_Vivian_Loco_Idle` 에서는 `ik_foot_l` 이 발목과 약 **13cm** 떨어져 있다(걷기 · 뛰기는 일치).
이대로 켜면 서 있을 때 왼발이 엉뚱한 자리로 간다. 클립마다 다시 굽는 대신, 레이어 맨 앞에서 **Copy Bone** 두 개로 맞춘다.

| 노드 | 설정 |
|------|------|
| `Copy Bone` (왼발) | `Source Bone` : `Left_ankle`<br>`Target Bone` : `ik_foot_l`<br>`Copy Translation` : ✅<br>`Copy Rotation` : ✅<br>`Control Space` : Component Space |
| `Copy Bone` (오른발) | 위와 같고 `Right_ankle` → `ik_foot_r` |

**2) 접촉 커브 굽기** — Animation Modifier **Motion Extractor Modifier** 를 `Idle` · `Walk_Fwd` · `Run_Fwd` · Stop 2개에 발마다 한 번씩.

| 항목 | 값 |
|------|-----|
| 왼발 | `Bone Name` : `Left_toe`<br>`Motion Type` : Translation Speed<br>`Axis` : XYZ<br>`Space` : Component Space<br>`Use Custom Curve Name` : ✅<br>`Custom Curve Name` : `FootSpeed_L` |
| 오른발 | `Bone Name` : `Right_toe`<br>`Custom Curve Name` : `FootSpeed_R`<br>나머지는 같다 |

- 모디파이어가 `Force Root Lock` 을 잠시 풀고 재므로 값은 **땅에 대한 발 속도**다. 딛은 발은 0 에 가깝다.
- **커브가 없는 클립에서는 노드가 "딛지 않음" 으로 본다.** Idle 에 빠뜨리면 서는 순간 고정이 풀린다.
- 잰 값: 딛은 동안 발끝이 걷기 16 ~ 57, 뛰기 32 ~ 84cm/초, 공중에서는 대체로 300 이상. 그래서 문턱값은 100 에서 시작한다.

**3) 노드** — `ABP_Vivian_Layers` → `LL_SkeletalControls`

```
Input Pose → Copy Bone ×2 → Stride Warping → Foot Placement → Leg IK → Control Rig(끔) → Output
```

| 항목 | 값 | GASP |
|------|-----|------|
| `Plant Speed Mode` | Manual (커브를 읽는다) | Manual |
| 본 | `IK Foot Root Bone` : `Armature`<br>`Pelvis Bone` : `Hips` | `ik_foot_root`<br>`pelvis` |
| `Leg Definitions` [왼발] | `FK Foot Bone` : `Left_ankle`<br>`IK Foot Bone` : `ik_foot_l`<br>`Ball Bone` : `Left_toe`<br>`Num Bones In Limb` : 2<br>`Speed Curve Name` : `FootSpeed_L` | `contact_l` |
| `Speed Threshold` | 100 | 1 (커브 뜻이 달라 그대로 옮기지 않는다) |
| `Distance To Ground` | 10 | 10 |
| `Lock Type` | Pivot Around Ball | 같음 |
| `Unplant Radius` | 40 | 멈출 때 40, 평소 20 |
| `Replant Radius Ratio` | 0.75 | 멈출 때 0.75, 평소 0.2 |
| `Unplant Angle` | 60 | 60 |

- `Vivian` 에는 `ik_foot_root` 가 없다. 이 자리는 **바닥면의 위치와 위쪽 방향**을 정하는 데 쓰이고, `Armature` 는 원점 · 회전 0 이라 대신할 수 있다.
- **본 칸이 하나라도 비거나 틀리면 노드가 경고 없이 아무 일도 안 한다.** 안 되면 여기부터 본다.
- `Unplant Radius` 는 "붙든 자리와 애니메이션의 발이 이만큼 벌어지면 놓는다" 는 거리다. 먼저 멈출 때 값 하나로 시작하고, 걷기에서 발이 너무 오래 붙들리면 평소 값과 나눈다.

**4) 스위치**

| ☐ | 작업 |
|---|------|
| ☐ | `F_JUN_AnimFeatures` 에 `bFootLock` (Bool). 템플릿 변수 `bUseFootPlacement` = `bFootLock` AND NOT `bIsFalling` AND NOT 몽타주 재생 중 |
| ☐ | `ALI_Humanoid_Layers` 의 `LL_SkeletalControls` 에 입력 `bUseFootPlacement` 추가 → `Foot Placement` 의 Alpha (`Alpha Bool Blend` 0.15 / 0.15) |
| ☐ | `Leg IK` 의 Alpha 를 `bUseStrideWarping` **OR** `bUseFootPlacement` 로. 지금은 걷고 뛸 때만 켜져서, 멈추면 옮긴 `ik_foot` 을 다리가 따라가지 않는다 |
| ☐ | `bFootLock` 이 켜지면 `FootIKAlpha` 의 목표를 0 으로 (결정 ⑤) |

**확인** — `a.AnimNode.FootPlacement.Debug 1` 로 딛은 발 표시를 보고, `a.AnimNode.FootPlacement.Enable.Lock 0` 으로 고정만 끄고 비교한다. 이 둘은 **모든 캐릭터**에 걸리므로, 쌍둥이 비교는 `bFootLock` 으로 한다.

### P5. GASP 에 가깝게 다듬기 ☐

**1) 전용 Stop 클립 (마야)** — 1.2 의 시간표를 목표로 만든다.

| 구간 | 할 일 |
|------|------|
| 마지막 발 딛기 | Idle 자리보다 **앞에** 딛는다. GASP 달리기는 54cm, 걷기는 32cm |
| 버티기 | 몸이 선 뒤에도 발은 0.2 ~ 0.4초 그대로. 골반은 앞으로 쏠렸다 돌아온다 |
| 뒷발 정리 → 앞발 정리 | 한 발씩. 5 ~ 8cm 만 든다. **두 발이 동시에 움직이지 않게** |
| 끝 | `AS_Vivian_Loco_Idle` 첫 프레임과 같은 자세 |

**2) 왼발 · 오른발 판** — 멈추는 순간 어느 발이 공중에 있느냐에 따라 클립을 고른다. 하나만 있으면 절반은 발이 엇갈려 섞인다.

- 이름: `AS_Vivian_Loco_Run_Stop_Fwd_L` / `_R`. **마지막에 앞으로 딛는 발**로 정한다.
- 고르는 법: `On Become Relevant` 에서 `Get Curve Value` 로 `FootSpeed_L` · `FootSpeed_R` 을 읽어 **빠른 쪽(공중에 있는 발)** 의 클립을 쓴다. 싱크 마커 없이 P4 의 커브를 다시 쓴다.
- 단순히 좌우 반전한 클립은 쓰지 않는다. 끝 자세의 발 앞뒤가 Idle 과 반대가 된다. GASP 도 `Rfoot` 판에서 발을 한 번 더 옮겨 같은 Idle 로 끝낸다.

**3) 검증**

| ☐ | 확인 | 기대 |
|---|------|------|
| ☐ | 걷기 · 뛰기에서 멈춤 (옆 · 위, `slomo 0.2`) | 딛은 발이 1m 눈금에서 안 밀린다. 한 발씩 들려서 옮겨진다 |
| ☐ | 톡 치듯 짧게 이동 | 속도가 오르기 전에 멈춰도 어색하지 않다. 심하면 속도가 낮을 때 `Move → Idle` 로 보낸다 |
| ☐ | 멈추는 중 다시 이동 · 점프 · 공격 | 바로 반응하고 발이 땅에 남지 않는다 |
| ☐ | 멈추며 카메라 방향으로 돌기 | 다리가 꼬이지 않는다. 꼬이면 `Unplant Angle` 을 줄인다 |
| ☐ | 경사 · 계단에서 멈춤 | 발이 바닥에 닿는다. A000020 의 결과보다 나쁘면 결정 ⑤ 를 다시 본다 |
| ☐ | 쌍둥이 ON / OFF 녹화, `stat anim` | 비교 영상과 비용 숫자 |

---

## 4. 위험 · 확인하지 못한 것

| 항목 | 영향 | 대응 |
|------|------|------|
| **이 계획대로 만들어 PIE 로 돌려 보지 않았다** | 시작값은 계산과 GASP 값에서 온 것 | 단계마다 결과를 보고 `review/` 에 피드백 |
| `Foot Placement` 가 Vivian 의 굽 있는 발 · 본 축에서 잘 도는지 | 발목이 꺾일 수 있다 | P4 를 왼발부터 확인. 안 되면 ALS 식 `FootLock` 커브 + Control Rig |
| 감속을 늘리면 조작이 둔해진다 | 조작감 | P1 값을 직접 고른다. 짧은 거리를 원하면 클립의 뒷부분 위주로 쓰게 된다 |
| 리타깃한 클립에 `ik_foot` · 루트 이동이 제대로 담기는지 | 거리 커브 · 발 고정 | 루트는 P2 에서 확인, `ik_foot` 은 P4 의 Copy Bone 이 덮어쓴다 |
| 상태기계 · 전이 시간의 현재 값 | 0.2초는 계획서의 값 | 이번에는 `unreal-mcp` 가 연결되지 않아 못 읽었다. P3 시작 전에 본다 |

**확인한 방법 (2026-12-22)** — 이동 설정 · 클립의 발 위치 · 본 축은 `UnrealEditor-Cmd` 로 에셋을 읽기만 해서 쟀다(저장하지 않음). 노드 동작은 UE 5.8 소스
(`AnimNode_FootPlacement` · `AnimDistanceMatchingLibrary` · `AnimCharacterMovementLibrary` · `CharacterMovementComponent` · `DistanceCurveModifier` · `MotionExtractorModifier`)로, ALS 는 애님 블푸 안의 주석과 문자열로 확인했다.

---

## 5. 공부 순서 · 참고

`JUN_Study` 의 `Graphics/` 문서다.

| 순서 | 문서 | 이 작업에서 필요한 대목 |
|------|------|--------------------------|
| 1 | **`005267_stop_transition_foot_locking_plant_and_settle.md`** (이번에 만듦) | 용어 · 정지 거리 식 · 발 고정의 원리. P1 ~ P5 전체 |
| 2 | `005250_unreal_root_motion_vs_capsule_speed.md` | 캡슐과 루트의 관계 — P1 · P2 |
| 3 | `005206_unreal_inertialization_node_role_with_vs_without.md` | 전이 요청과 노드 자리 — P3 의 5) |
| 4 | `005260_unreal_stride_warping_how_stride_scale_moves_ik_foot.md` | `ik_foot` → Leg IK 흐름이 발 고정과 같다 — P4 |
| 5 | `005100_unreal_advanced_locomotion_system_ALS.md` 3.3 | ALS 의 Foot Lock 식 — P4 의 대안 |
| 6 | `005275_unreal_enable_root_motion_when_to_use.md` · `005225_unreal_game_thread_vs_worker_thread_animation.md` | 루트모션 짝 설정 · Property Access — P2 · P3 |
| 7 | `005200_unreal_playable_character_curriculum.md` | 이 작업은 M2(Distance Matching)에 해당 |

- Epic — [Distance Matching in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/distance-matching-in-unreal-engine)
- Epic — [Distance Match to Target](https://dev.epicgames.com/documentation/en-us/unreal-engine/BlueprintAPI/DistanceMatching/DistanceMatchtoTarget) · [FAnimNode_FootPlacement](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationWarpingRuntime/FAnimNode_FootPlacement)
