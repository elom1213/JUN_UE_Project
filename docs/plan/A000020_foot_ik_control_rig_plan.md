---
id: A000020-plan
title: 발 · 지면 정렬 Control Rig (Foot IK) 작업 계획서
type: plan
status: 계획
created: 2026-12-11
updated: 2026-12-20
engine: UE 5.8.4
tags: [unreal, control-rig, foot-ik, ik, vivian, anim-layer]
---

# A000020 — 발 · 지면 정렬 Control Rig (Foot IK) 작업 계획서

> **상태** 계획 · **생성** 2026-12-11 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행 계획서** [A000010-plan](A000010_template_anim_blueprint_plan.md) (P0 루트 본 확인 · P3 템플릿 · P5 캐릭터) · **함께 쓰는 계획서** [A000030-plan](A000030_locomotion_warping_compare_plan.md) (같은 레이어 · 같은 비교 스위치)

---

## 0. 목표 · 결론 먼저

**요청 (2026-12-11)**

> ik end bone 을 통해 아바타의 발과 바닥이 정렬되고 발이 땅에 붙어서 떠있지 않도록 하고싶어
> (계단을 오르내릴 때의 발이 계단 높이에 맞춰서 위치가 실시간으로 수정되도록 하는 등).

**목표** — 계단 · 경사 · 턱에서 **발바닥이 실제 바닥 높이 · 기울기에 붙고**, 낮은 쪽 발이 닿도록 **골반이 내려가는** Control Rig 를 만든다.
켜고 끌 수 있어서 [A000030-plan](A000030_locomotion_warping_compare_plan.md) 의 비교 장치에서 ON / OFF 를 나란히 볼 수 있어야 한다.

**결정 네 가지**

| # | 결정 | 이유 |
|---|------|------|
| ① | 발 IK 는 **Control Rig `CR_Vivian_FootIK`** 로 만든다 | 트레이스 · 골반 보정 · 발목 회전 · 보간을 한 그래프에서 다룬다. 같은 그래프를 나중에 FBIK 로 바꾸기도 쉽다. 엔진 내장 `Foot Placement` 노드(Animation Warping)는 **비교 대상으로만** 남긴다(7장) |
| ② | Control Rig 는 **템플릿이 아니라 아바타 쪽 레이어**에서 실행한다 | Control Rig 는 특정 본 이름 · 계층에 묶인다. 템플릿은 스켈레톤이 없으므로 본 의존 노드를 둘 수 없다 — [A000010-plan](A000010_template_anim_blueprint_plan.md) 4장 위험 · 6장 1번 그대로 |
| ③ | 연결은 **`ALI_Humanoid_Layers` + Linked Anim Layer** | 템플릿은 그래프 끝에 레이어 자리 `LL_SkeletalControls` 만 두고, Vivian 의 레이어 애님 블푸 `ABP_Vivian_Layers` 가 그 안에 Control Rig 노드를 둔다. 템플릿은 여전히 Vivian 을 모른다 |
| ④ | IK 의 **목표 본(end bone)** 은 "발 IK 본" `ik_foot_l` · `ik_foot_r` 로 둔다 | 애니메이션이 정한 발 위치를 담는 본이다. [A000030-plan](A000030_locomotion_warping_compare_plan.md) 의 Stride · Orientation Warping 이 **이 본을 옮기고**, Control Rig 가 그 위치 + 바닥 높이로 다리를 푼다 — 두 기능이 한 본을 통해 이어진다 |

> **"ik end bone" 이라는 말** — IK 체인(허벅지 → 무릎 → 발목)의 **끝(end) 본 = 발목**이 도달해야 할 목표를 가리킨다.
> 이 계획에서는 그 목표를 **별도의 IK 본**(`ik_foot_*`)이 들고 있고, Control Rig 의 Two-Bone IK 는 체인 끝인 `Left_ankle` 을 그 목표로 보낸다.

---

## 1. 동작 원리 — 한 프레임에 일어나는 일

```
입력 포즈 (상태기계 · 몽타주 · Warping 이 끝난 포즈)
   │
   ▼  CR_Vivian_FootIK  (Forwards Solve)
   ① 발마다: ik_foot 위치에서 위 → 아래로 구 트레이스          → 바닥 높이 h, 바닥 법선 n
   ② 발 높이 보정량  dZ = h − (캡슐 바닥 높이)                  (계단 위 발 = +, 아래 발 = −)
   ③ 골반 보정량    P = min(dZ_L, dZ_R, 0)  (최대 MaxPelvisDrop)  ← 낮은 쪽 발이 닿도록 몸 전체를 내린다
   ④ dZ · P 를 시간 보간 (Spring / Interp)                       ← 계단에서 튀지 않게
   ⑤ Hips 를 P 만큼 내림
   ⑥ 발목 목표 = ik_foot 위치 + (0, 0, dZ),  발목 회전 = 법선 n 에 맞춤 (최대 MaxFootAngle)
   ⑦ Two-Bone IK : Left_leg → Left_knee → Left_ankle  (무릎 방향 = 폴 벡터)
   ▼
출력 포즈
```

| 값 | 왜 필요한가 |
|----|-------------|
| `dZ` (발 높이 보정) | 캡슐은 계단 모서리 위에 떠 있거나 경사에 걸쳐 있어도 **바닥 평면 하나**로 움직인다. 발마다 실제 바닥과의 차이를 따로 잰다 |
| `P` (골반 보정) | 낮은 쪽 발은 다리를 펴도 닿지 않는다 — **몸을 내려야** 닿는다. 높은 쪽 발은 무릎을 굽혀 해결한다. 그래서 골반은 **내리기만** 한다 |
| 보간 | 캐릭터 무브먼트는 계단을 **한 프레임에** 올라선다(캡슐 Z 점프). 보정량을 보간하지 않으면 발 · 골반이 같이 튄다 |
| 법선 회전 | 경사에서 발바닥이 바닥과 평행해야 "붙어 있다" 로 보인다. 너무 큰 각은 발목이 꺾이므로 상한을 둔다 |

---

## 2. 단계 (Phase)

### P0. 사전 확인 (반나절) ☐

| ☐ | 확인 | 왜 | 실패 시 |
|---|------|----|---------|
| ☐ | **실제로 메시를 움직이는(가중치가 있는) 다리 체인** — `Left_leg` · `Left_knee` · `Left_ankle` · `Left_toe` 인가, `Leg2_L` · `AnkleAux_L` · `Shadow_AnkleD_L` 쪽인가 | 스켈레톤 문자열에 MMD 계열 보조 본(`Leg2_*` · `AnkleAux_*` · `Shadow_*` · `ToeTipIK_*`)이 함께 있다. IK 를 엉뚱한 체인에 걸면 메시가 안 움직인다 | 스켈레톤 트리 **Show Only Bones with Weights**(또는 본 선택 → 웨이트 표시)로 확인해 체인 이름을 5장 표에 고정 |
| ☐ | 다리 본의 **축 방향** — 무릎이 굽는 축 · 본이 향하는 축 | Two-Bone IK 의 Primary / Secondary Axis 와 폴 벡터 방향이 여기서 정해진다 | — (값만 기록) |
| ☐ | **루트 본** ([A000010-plan](A000010_template_anim_blueprint_plan.md) P0 와 같은 항목) | `ik_foot_*` 의 부모가 루트여야 한다 | 아래 P1 의 B안(메시 `_v002`)과 묶어서 처리 |
| ☐ | **발바닥 높이** — 기준 포즈에서 `Left_ankle` 이 바닥에서 몇 cm 위인가 | 트레이스 결과(바닥)와 발목 목표 사이의 오프셋 `FootSoleOffset` | — (값만 기록) |
| ☐ | 플러그인 — `ControlRig` · `FullBodyIK` · `IKRig` | 2026-12-11 에디터 로그에서 **세 개 모두 로드됨** 확인 | — |
| ☐ | Control Rig 의 **트레이스 노드** 이름 · 좌표계 (`Sphere Trace By Trace Channel` 계열, 입력이 리그 공간인지 월드 공간인지) | 트레이스 좌표계를 잘못 넣으면 바닥을 엉뚱한 곳에서 찾는다 | **2026-12-17 엔진 소스로 확인** — 노드 `Sphere Trace By Trace Channel`, 입력 · 출력 모두 **리그 공간**(노드가 월드로 바꿔 쏜다), 자기 액터 자동 무시. 자세히는 "P3 풀이" |
| ☐ | Control Rig **계층 가져오기에 가상 본(VB)이 포함되는지** | P1 A안이 이것에 걸려 있다 | P1 B안 |

**완료 조건** — 5장 "본 대응표" 의 모든 칸이 채워진다.

> **2026-12-16 — 마야 원본으로 먼저 확인된 것** (`0010_vivian_rig_04.mb` 를 `mayapy` 로 읽기 전용으로 열어 조사. 에디터 확인을 대신하지는 않는다)
> - **가중치가 있는 체인** = `Left_leg`(정점 491) → `Left_knee`(735) → `Left_ankle`(774) → `Left_toe`(240). 오른쪽도 같다. IK 는 이 체인에 건다.
> - **가중치가 있는 보조 본** — `Leg2_L`(125, 부모 `Left_leg`) · `AnkleAux_L`(457, 부모 **`Left_knee`**, 위치는 발목과 같음). `Shadow_AnkleD_L` 은 가중치 없음.
>   `AnkleAux_L` 은 무릎의 자식이라 **발목을 돌려도 따라 돌지 않는다** — 경사에 맞춰 발목을 돌릴 때 발목 둘레 스킨이 어떻게 보이는지 P5 에서 본다(4장).
> - **루트 본** = `Armature` (원점, 조인트 중 유일한 최상위). 자식은 `Hips` · `ToeTipIK_L` · `ToeTipIK_R` · `HandTipIK_L` · `HandTipIK_R`. → P1 은 **A안**으로 시작한다.
> - **발 높이** (기준 포즈, 바닥 = 0) — `Left_ankle` 약 **17.0cm**, `Left_toe` 약 **4.9cm**. `Left_toe` 는 발목보다 앞으로 5.2cm · 아래로 12.0cm (굽 있는 신발이라 발이 서 있다). ~~`FootSoleOffset` 의 시작값은 17.~~ → 시작값 0 (2026-12-17 정정 — P3 변수 표).
> - `ToeTipIK_*` 가 무엇인지는 **8장**.

### P1. 발 IK 본 `ik_foot_l` · `ik_foot_r` 마련 ☐

애니메이션이 정한 발 위치를 **루트 기준으로** 들고 있는 본. Vivian 스켈레톤에는 아직 없다. 이름이 비슷한 `ToeTipIK_*` 는 **발목이 아니라 발끝 관절 위치**에 있고 지금은 애니메이션을 따라 움직이지도 않아서 이 자리를 대신하지 못한다 — 무엇이고 어디에 쓸 수 있는지는 8장.

| 안 | 방법 | 장점 | 단점 |
|----|------|------|------|
| **A. 가상 본 (Virtual Bone)** | 스켈레톤 에디터에서 루트 → `Left_ankle` 로 가상 본 추가, 이름 `VB ik_foot_l` | 재임포트 · 애니메이션 재작업 없음. 애니메이션을 샘플링할 때 자동으로 발목을 따라간다 | Control Rig · Warping 노드가 가상 본을 받는지 P0 에서 확인 필요. 마야 쪽에는 없는 본 |
| **B. 실제 본 (메시 `_v002`)** | 마야에서 `root` 아래 `ik_foot_root` → `ik_foot_l` · `ik_foot_r` 추가, 애니메이션 베이크 때 발목에 붙여 함께 베이크 | 마네킹과 같은 구조라 엔진 기능 · 예제가 그대로 맞는다. 루트 본 추가(A000010 P0)와 **한 번의 재임포트로** 끝난다 | 메시 재임포트 + 이후 모든 애니메이션에 IK 본 키 필요 |

> **추천** — A000010 P0 에서 **루트 본이 없다**고 나오면 어차피 `_v002` 를 만들어야 하므로 **B안**으로 한 번에 처리한다.
> 루트 본이 이미 있으면 **A안**으로 시작하고, P0 의 가상 본 확인이 실패할 때만 B안으로 간다.
> **2026-12-16** — 마야 원본에서 루트 본 `Armature` 가 확인됐다 → **A안으로 시작.**

### P2. 레이어 구조 — 템플릿에 자리, 아바타에 구현 (반나절) ☐

[A000030-plan](A000030_locomotion_warping_compare_plan.md) 의 Warping 도 같은 레이어를 쓰므로 **여기서 한 번** 만든다.

| ☐ | 작업 |
|---|------|
| ✅ | `ALI_Humanoid_Layers` 에 레이어 **`LL_SkeletalControls`** 추가 — 입력 포즈 하나를 받아 포즈 하나를 돌려주는 "필터" 레이어. 입력 핀: `FootIKAlpha`(Float) · `bUseStrideWarping` · `bUseOrientationWarping`(Bool) · `StrideScale` · `LocomotionAngle`(Float) |
| ✅ | `ABP_Template_Humanoid` 가 이 ALI 를 **구현**(Class Settings → Interfaces) — 기본 구현은 **입력 포즈를 그대로 통과**. 아무 레이어도 연결되지 않은 아바타도 정상 동작 |
| ✅ | 템플릿 AnimGraph 끝단: `… → Slot → [LL_SkeletalControls] → Inertialization → Output` — 몽타주(공격) 위에도 발 IK 가 걸린다 |
| ✅ | 템플릿 Thread Safe Update 에서 입력 핀 값 계산 — `FootIKAlpha` = (`bUseFootIK` AND NOT `bIsFalling`) 을 0 ↔ 1 로 보간 — **만드는 법은 아래 "P2 풀이"** |
| ✅ | `ABP_Vivian_Layers` 생성 — 위치 `000010_Vivian/Blueprint/`, **템플릿의 자식이 아닌 독립 애님 블푸**(부모 `AnimInstance`), 스켈레톤 `SKEL_Vivian_v001`, `ALI_Humanoid_Layers` 구현, `LL_SkeletalControls` 안에 Control Rig 노드(P3) — 만드는 법은 "P4 풀이" 1) ~ 3) |
| ✅ | `BP_JUN_CharacterBase` 에 변수 `AnimLayerClass`(Anim Instance **Class Reference**, Instance Editable) + BeginPlay → `Mesh.Link Anim Class Layers(AnimLayerClass)` (값이 있을 때만 — `Is Valid Class`). `BP_Vivian` 이 `ABP_Vivian_Layers` 를 채운다 — "P4 풀이" 4) |

> **확인 수준** — "ALI 레이어에 입력 핀을 둘 수 있다" · "템플릿 애님 블푸가 ALI 를 구현할 수 있다" 는 **2026-12-16 에 5.8.4 에디터에서 확인됐다** (B000080-review).
> 레이어 입력 다섯 개가 템플릿의 Linked Anim Layer 노드에 핀으로 나오고, `FootIKAlpha` 가 연결돼 있다. 아래 대안은 쓰지 않는다.
> ~~안 되면: 입력 핀 대신 레이어 애님 블푸가 `Get Owning Actor` → `BP_JUN_CharacterBase` 의 플래그를 직접 읽는다(위쪽 Cast — 허용).~~

> **피드백 기록**
> - [B000080-review](../review/B000080_foot_ik_p2_r1.md) — 2026-12-16, 1 ~ 4번째 줄 · 풀이 1) ~ 3): 그래프 · 레이어 · 핀 연결 맞음, `bUseFootIK` 기본값 false · 미저장 → 같은 날 반영 확인(완료). PIE 값 확인은 남음
> - [B000090-review](../review/B000090_foot_ik_p2_p3_p4_r1.md) — 2026-12-17, 5 · 6번째 줄: `ABP_Vivian_Layers` 가 템플릿의 자식(레이어 그래프 없음) · `AnimLayerClass` 가 Object Reference · `BP_Vivian` 값 비어 있음 → 같은 날 반영 확인(완료)
> - [B000120-review](../review/B000120_jump_restart_foot_ik_blend_r1.md) — 2026-12-18, 풀이 2): 점프할 때 발 IK 가 늦게 풀림 = 꺼질 때도 속도 8(0.125초) → 꺼지는 속도를 따로(30) (**계획의 빈틈**, "튜닝" 첫 줄 정정). PIE 측정 → 같은 날 반영 확인(완료)

**완료 조건** — `ABP_Vivian_Layers` 의 레이어가 비어 있는(통과) 상태로 연결돼도 P6 (A000010) 검증표가 그대로 통과한다.

#### P2 풀이 — `FootIKAlpha` 를 Thread Safe Update 에서 계산하기 (2026-12-16)

위 표 네 번째 줄 *"`FootIKAlpha` = (`bUseFootIK` AND NOT `bIsFalling`) 을 0 ↔ 1 로 보간"* 을 풀어 쓴 것이다.

**한 문장으로** — "지금 발 IK 를 켜야 하는가" 라는 **참 / 거짓**을 **0.0 ~ 1.0 사이의 숫자**로 바꾸되,
참 ↔ 거짓이 바뀌는 순간 숫자가 한 프레임에 0 → 1 로 뛰지 않고 **0.1 ~ 0.2초에 걸쳐 미끄러지듯** 바뀌게 한다.
그 숫자가 레이어 입력 핀을 거쳐 Control Rig 의 `Alpha`(P3) 로 들어간다.

**문장을 세 조각으로 나누면**

| 조각 | 뜻 | 왜 필요한가 |
|------|----|-------------|
| `bUseFootIK` | 발 IK 를 쓰겠다는 **스위치** (사람이 켜고 끈다) | ON / OFF 비교([A000030-plan](A000030_locomotion_warping_compare_plan.md))를 하려면 끌 수 있어야 한다 |
| `NOT bIsFalling` | **공중이 아닐 때만** | 점프 · 낙하 중에는 발이 붙을 바닥이 없다. 켜 두면 발 아래 `TraceDown` 안에 바닥이 잡히는 순간 다리가 바닥 쪽으로 끌려 내려가 늘어난다 |
| 0 ↔ 1 로 보간 | 목표값(0 또는 1)으로 **매 프레임 조금씩** 다가간다 | 착지하는 프레임에 0 → 1 로 뛰면 골반 · 발이 한 프레임에 보정량만큼 순간 이동한다(팝). 점프하는 프레임도 같다 |

**값이 흐르는 길**

```
bUseFootIK ─┐
            AND ──► 목표값 (참 → 1.0 / 거짓 → 0.0) ──► FInterp To Constant ──► FootIKAlpha (템플릿 변수)
bIsFalling ─NOT                                          ▲ Current = 지난 프레임의 FootIKAlpha
                                                         ▲ Delta Time = 함수 입력 핀
                                                         ▲ Interp Speed = FootIKBlendSpeed
                                                                                │
                템플릿 AnimGraph 의 [LL_SkeletalControls] 노드 입력 핀 FootIKAlpha ◄┘
                                                                                │
                ABP_Vivian_Layers 의 Control Rig 노드 핀 Alpha  (P4)            ◄┘
```

**1) 템플릿 `ABP_Template_Humanoid` 에 변수 3개 추가**

| 범주 | 이름 | 타입 | 기본값 | 설명 |
|------|------|------|--------|------|
| `Features` | `bUseFootIK` | Bool | **true** | 스위치. 지금은 값을 직접 넣어 두는 변수 (아래 "스위치 값은 어디서 오나") |
| `Features` | `FootIKBlendSpeed` | Float | 8 | 1초에 Alpha 가 얼마나 변하는가. **0 → 1 에 걸리는 시간 = 1 ÷ 값** (8 이면 0.125초) |
| `State` | `FootIKAlpha` | Float | 0 | 계산 결과. 다음 프레임에는 이 값이 "지난 프레임 값" 이 된다 — 그래서 지역 변수가 아니라 **멤버 변수**여야 한다 |

**2) `Blueprint Thread Safe Update Animation` 함수에 노드 추가** — 기존 `Set bIsFalling` **뒤에** 실행 핀을 이어 붙인다
(앞에 두면 한 프레임 전의 `bIsFalling` 을 읽는다).

| 순서 | 노드 | 연결 |
|------|------|------|
| ① | `Get bIsFalling` → **NOT Boolean** | |
| ② | `Get bUseFootIK` · ① → **AND Boolean** | 결과 = "지금 발 IK 를 켜야 하는가" |
| ③ | **Select Float** | `Pick A` ← ②, `A` = **1.0**, `B` = **0.0** → 결과 = 목표값 |
| ④ | **FInterp To Constant** | `Current` ← `Get FootIKAlpha`, `Target` ← ③, `Delta Time` ← 함수 입력 핀 `Delta Time`, `Interp Speed` ← `Get FootIKBlendSpeed` |
| ⑤ | **Set FootIKAlpha** ← ④ | 실행 핀: `Set bIsFalling` → `Set FootIKAlpha` |

- 세 노드(`Select Float` · `FInterp To Constant` · 불리언 연산) 모두 `KismetMathLibrary` 의 함수이고, 이 클래스는 **통째로 `BlueprintThreadSafe`** 로 표시돼 있다
  (5.8 엔진 소스 `Kismet/KismetMathLibrary.h` 의 `UCLASS(meta=(BlueprintThreadSafe …))` 로 확인). Thread Safe 함수 안에서 경고 없이 쓸 수 있다.
- 읽는 값이 전부 **애님 블푸 자신의 변수**라서 Property Access 가 필요 없다. (Property Access 는 `MovementComponent` 처럼 **다른 객체**의 값을 읽을 때만 필요했다 — [A000010-plan](A000010_template_anim_blueprint_plan.md) P3-3.)
- `Delta Time` 은 함수 노드(보라색 시작 노드)에 이미 나와 있는 출력 핀이다. 선을 길게 끌기 싫으면 우클릭 검색에서 **`Get DeltaTime`**(붙여 쓴 이름, 핀이 출력 하나뿐인 노드 — 함수 입력을 읽는다)을 쓴다.
  이름이 비슷한 **`Get Delta Time`**(띄어 쓴 이름, `Context` 입력 핀이 있는 노드)은 다른 것이다 — 쓰면 컴파일 오류 *"'Context' in action 'GetDeltaTime' must have an input wired into it"* 가 난다 (2026-12-16 실제로 겪음, B000080-review).
  `Get World Delta Seconds` 도 쓰지 않는다(Thread Safe 가 아니다).
- `bUseFootIK` 의 **기본값 true 는 직접 넣어야 한다** — Bool 변수는 만들면 false 다. 변수 선택 → Details → Default Value (칸이 안 보이면 먼저 Compile).

**3) 템플릿 AnimGraph 에서 핀에 물리기** — `LL_SkeletalControls` 노드(Linked Anim Layer)를 선택하면 P2 첫 줄에서 만든 입력 `FootIKAlpha` 가 **핀으로** 보인다.
그 핀에 변수 `FootIKAlpha` 를 `Get` 해서 연결한다(또는 디테일 패널에서 핀 바인딩). 이것으로 템플릿 쪽 작업은 끝이고, 받는 쪽은 P4 둘째 줄이다.

**숫자로 따라가 보기** — `FootIKBlendSpeed` = 8, 60fps (`Delta Time` ≈ 0.0167초). 한 프레임에 움직일 수 있는 양 = 8 × 0.0167 ≈ **0.133**.

| 프레임 | 상황 | 목표값 | `FootIKAlpha` |
|--------|------|--------|---------------|
| 0 | 서 있음 | 1 | 1.00 |
| 1 | **점프** (`bIsFalling` = true) | 0 | 0.87 |
| 2 ~ 7 | 공중 | 0 | 0.73 → 0.60 → 0.47 → 0.33 → 0.20 → 0.07 |
| 8 | 공중 | 0 | **0.00** (목표에 닿으면 멈춘다) |
| … | **착지** (`bIsFalling` = false) | 1 | 0.13 → 0.27 → … → 1.00 (8프레임) |

`FInterp To Constant` 는 **일정한 속도**로 다가가고 목표를 넘지 않는다 — `Current + Clamp(Target − Current, −Speed×Δt, +Speed×Δt)`.
프레임 속도가 달라져도 `Delta Time` 을 곱하므로 **걸리는 시간은 같다**(30fps 면 4프레임에 0.125초).

**왜 `FInterp To` 가 아니라 `FInterp To Constant` 인가**

| 노드 | 움직임 | 이 자리에서 |
|------|--------|-------------|
| **`FInterp To Constant`** (추천) | 일정한 속도 — 직선 | 켜지고 꺼지는 시간이 `1 ÷ Speed` 로 **딱 정해진다.** 튜닝할 때 "0.125초" 처럼 말할 수 있다 |
| `FInterp To` | 남은 거리에 비례 — 처음 빠르고 끝이 느림 | 끝이 길게 늘어져서 "언제 다 켜졌나" 가 흐릿하다. 스위치 같은 on / off 값보다는 **계속 변하는 목표**(P3 의 `dZ` · 골반 보정)에 어울린다 |

**스위치 값(`bUseFootIK`)은 어디서 오나** — 두 단계로 나눈다.

| 단계 | 방법 |
|------|------|
| **지금 (이 계획서)** | 템플릿의 변수 `bUseFootIK` 기본값 **true** 그대로 둔다. 끄고 싶으면 `ABP_Vivian` 의 Class Defaults 에서 끄거나, PIE 중 애님 블푸 디버거에서 값을 본다. 이것만으로 P5 까지 갈 수 있다 |
| **[A000030-plan](A000030_locomotion_warping_compare_plan.md) 1.1 을 만들 때** | 같은 함수 맨 앞에 `Set bUseFootIK` ← **Property Access** `Character.AnimFeatures.bFootIK` 를 더한다. 그 뒤의 노드 ① ~ ⑤ 는 고치지 않는다 |

> **이름이 두 가지다** — 이 계획서는 `bUseFootIK`, A000030-plan 의 구조체 필드는 `bFootIK` 이다. **같은 스위치**이고, 애님 블푸 변수는 `bUseFootIK`, 구조체 필드는 `bFootIK` 로 둔다(A000030 의 다른 필드 `bStrideWarping` 등과 맞춤).
> A000030 단계에서 `Property Access` 가 `AnimFeatures` 까지 닿으려면 템플릿의 `Character` 변수 타입이 엔진 `Character` 가 아니라 `BP_JUN_CharacterBase` 여야 한다 — 바로 아래 "스위치 연결" 에서 바꾼다.

##### 스위치 연결 — `AnimFeatures.bFootIK` → `bUseFootIK` (2026-12-19)

> **진행** (2026-12-21, `unreal-mcp` 로 확인) — ① ✅ (A000030 P3 풀이 C-0 으로 함) · ② ✅ ([B000220-review](../review/B000220_warping_compare_p3_r1.md) 2.2 ①) · ③ ☐ · 확인 표 ☐
> ② 의 `Set bUseFootIK` 는 "함수 입구 바로 뒤" 가 아니라 `Set bIsFalling` 과 `Set FootIKAlpha` 사이에 있다. `Set FootIKAlpha` 보다 앞이라 같은 프레임 값을 쓰는 것은 같다.
> 지금 레벨은 A000030 P3 비교용이라 두 아바타 모두 `bFootIK` ✗ 다 — ③ 을 할 때 위치 · 값을 바꾼다.

[A000030-plan](A000030_locomotion_warping_compare_plan.md) 의 쌍둥이가 같이 움직인 뒤에 한다. **고칠 블루프린트는 `ABP_Template_Humanoid` 하나**이고, Control Rig 와 `ABP_Vivian_Layers` 는 건드리지 않는다.

```
레벨의 캐릭터 AnimFeatures.bFootIK ─► (Property Access) ─► 템플릿 bUseFootIK ─► [지금 있는 계산] ─► FootIKAlpha ─► Control Rig
```

**① Event Graph — `Character` 를 우리 캐릭터 타입으로.** 엔진의 `Character` 에는 `AnimFeatures` 가 없어서, 타입을 바꿔야 꺼낼 수 있다.

| 순서 | 할 일 |
|------|-------|
| 1 | My Blueprint 에서 변수 `Character` → Details → Variable Type → **`BP JUN Character Base`** → Object Reference. 선이 끊긴다는 경고가 나오면 진행한다 |
| 2 | Event Graph 의 `Cast To Character` 를 지우고 **`Cast To BP_JUN_CharacterBase`** 를 놓는다 |
| 3 | `Event Blueprint Initialize Animation` → `Cast` → `Set Character` → `Set MovementComponent` 로 실행 선을 잇는다. `Object` ← `Try Get Pawn Owner` |
| 4 | `As BP JUN Character Base` → `Set Character` 의 입력, 그리고 `Get Character Movement` 의 `Target` → `Set MovementComponent` |
| 5 | 컴파일 → PIE. **여기서는 달라지는 것이 없어야 한다** (걷기 · 점프가 예전과 같다) |

**② `Blueprint Thread Safe Update Animation` — 맨 앞에 노드 두 개.**

| 순서 | 할 일 |
|------|-------|
| 1 | 빈 곳 우클릭 → **Property Access** → 경로 `Character` → `AnimFeatures` → `bFootIK` |
| 2 | `bUseFootIK` 를 끌어 **Set bUseFootIK** → 입력 ← 1 의 `Value` |
| 3 | 함수 입구 → **`Set bUseFootIK`** → `Set Velocity`. 그 뒤는 그대로 둔다 |
| 4 | 컴파일 — 경고 0 |

**③ 레벨 `LVL_JUN_AnimTest` — 한쪽만 켠다.**

| | `AnimFeatures` → `bFootIK` | 라벨 | 위치 (큰 계단 22.5cm 앞, 계단은 +X) |
|---|------|------|------|
| `Vivian_Play` | ✅ | `IK` | (535, −450, 83) · Yaw 0 |
| `Vivian_Mirror` | ✗ | `OFF` | (535, −350, 83) · Yaw 0 |

- 이 계단은 폭 300(y −550 ~ −250)이라 둘이 **같은 단을 나란히** 오른다. 바닥 높이 0 을 트레이스로 확인했다.
- 블루프린트의 기본값이 아니라 **레벨에 놓은 캐릭터**에서 바꾼다.

**확인하는 법**

| ☐ | 확인 | 기대 |
|---|------|------|
| ☐ | 평지에 서기 | 둘이 거의 같다 — 평지에서는 보정할 것이 없다. 고장이 아니다 |
| ☐ | W 로 계단을 오르다가 **중간에 멈추기** (양발이 다른 단에 걸리게) | `IK` 는 두 발이 각자의 단에 닿고 골반이 내려간다. `OFF` 는 한 발이 뜨거나 묻힌다 |
| ☐ | 점프 | `IK` 도 공중에서는 원래 포즈. 착지하면 다시 붙는다 |

- **②까지만 하면 둘 다 발 IK 가 꺼진다.** `AnimFeatures` 의 기본값이 전부 ✗ 라서다 → ③.
- 이제 `bUseFootIK` 는 **매 프레임 덮어써진다.** 템플릿 · `ABP_Vivian` 의 기본값 true 는 더 이상 쓰이지 않는다.
- 애님 블푸 편집 창의 미리보기에는 우리 캐릭터가 없어 `Cast` 가 실패하고 값이 false 다 — 미리보기에서 발 IK 가 안 보이는 것은 정상이다. Control Rig 자체는 `CR_Vivian_FootIK` 편집 창에서 본다.
- `Set bUseFootIK` 를 Event Graph 에 두지 않는다. 같은 함수의 앞에 두어야 **같은 프레임**의 계산에 쓰이고, 작업 스레드에서 돈다.
- 의존 방향은 그대로다 — 템플릿과 `BP_JUN_CharacterBase` 는 둘 다 `000000_Common` 에 있다. `BP_Vivian` 으로 Cast 하지 않는다.

> **확인 수준** — 현재 노드 · 변수 · 계단 좌표는 `unreal-mcp` 로 읽었다(2026-12-19). 위 연결은 에디터에서 만들어 보지 않은 안내다.

**확인하는 법**

| ☐ | 확인 | 기대 |
|---|------|------|
| ☐ | 컴파일 | 경고 0 (*"… is not thread safe"* 없음) |
| ☐ | PIE 에서 애님 블푸 디버그 대상을 캐릭터로 잡고 `FootIKAlpha` 값 보기 (또는 `Set FootIKAlpha` 에 Watch) | 서 있을 때 1.0, 점프하면 약 0.1초에 0.0, 착지하면 다시 1.0 |
| ☐ | `bUseFootIK` 를 끄기 | 땅 위에서도 0.0 에 머문다 |
| ☐ | (P4 뒤) 계단 위에서 점프 · 착지 | 발 · 골반이 **튀지 않고** 붙는다. 튀면 `FootIKBlendSpeed` 를 낮춘다(5 = 0.2초) |

**튜닝 · 바꿔 볼 것**

- **켜질 때와 꺼질 때의 속도를 다르게 (2026-12-18 — 선택이 아니라 해야 하는 것으로 바꿈).** 꺼질 때도 8 을 쓰면 점프 후 0.125초 동안 발이 바닥 쪽으로 7 ~ 15cm 끌려 있다.
  변수 `FootIKBlendOutSpeed`(`Features`, Float, **30**)를 더하고 `Interp Speed` 앞에 `Select Float` 를 둔다 — `A` ← `FootIKBlendOutSpeed`, `B` ← `FootIKBlendSpeed`, `Pick A` ← `bIsFalling`.
  **기본값 30 을 꼭 넣는다** — 0 으로 두면 `FInterp To Constant` 가 움직이지 않아 공중에서도 `FootIKAlpha` 가 1 로 남고, 착지 직전에 발만 먼저 바닥으로 내려온다(2026-12-18 실제로 겪음, B000120-review 5장).
  만드는 법과 측정값은 [B000120-review](../review/B000120_jump_restart_foot_ik_blend_r1.md) 2.2 의 2번. 위 "숫자로 따라가 보기" 표의 점프 쪽(프레임 1 ~ 8)은 고치기 전의 값이다.
- `FootIKAlpha` 기본값을 0 으로 두면 스폰 직후 0.125초 동안 IK 가 서서히 켜진다. 첫 프레임부터 켜져 있어야 하면 기본값을 1 로.
- **확인하지 못한 것** — "ALI 레이어 입력이 Linked Anim Layer 노드에 핀으로 나온다"(3번)는 위 "확인 수준" 과 같은 미확인 항목이다. 핀이 안 나오면 그 대안(레이어 애님 블푸가 소유 캐릭터에서 직접 읽기)으로 가고, 이때 ① ~ ⑤ 는 **`ABP_Vivian_Layers` 의 Thread Safe Update 로 그대로 옮긴다.**

### P3. `CR_Vivian_FootIK` 만들기 (1~2일) ☐

위치 `000010_Vivian/Rig/`, 계층은 `SK_Vivian_v001` 에서 가져온다.

**변수 (애님 그래프 핀으로 노출)**

| 이름 | 타입 | 시작값 | 설명 |
|------|------|--------|------|
| `Alpha` | Float | 1 | 전체 강도. 0 이면 입력 포즈 그대로 (비교 스위치 OFF) |
| `TraceUp` | Float | 50 | 발 위 몇 cm 에서 트레이스를 시작할지 (계단 한 칸보다 크게) |
| `TraceDown` | Float | 60 | 캡슐 바닥 아래로 몇 cm 까지 찾을지 (`MaxStepHeight` 45 + 여유) |
| `TraceRadius` | Float | 4 | 구 트레이스 반지름 — 계단 모서리에서 선 트레이스보다 덜 떨린다 |
| `FootSoleOffset` | Float | **0** | 보정량 `dZ` 에 더하는 미세 조정값 (발이 묻히면 +, 뜨면 −). 발목 ~ 발바닥 높이(17cm)는 애니메이션의 발목 위치에 이미 들어 있어 따로 더하지 않는다 — 2026-12-17 정정, "P3 풀이" |
| `MaxPelvisDrop` | Float | 40 | 골반을 최대 몇 cm 내릴지 |
| `MaxFootAngle` | Float | 30 | 바닥 법선에 맞출 최대 각(도) |
| `FootInterpSpeed` · `PelvisInterpSpeed` | Float | 15 · 8 | 보간 속도 — **클수록 빠르다**(풀이 D 의 표). 골반을 더 느리게 — 몸이 출렁이지 않게 |
| `bDebugDraw` | Bool | false | 트레이스 선 · 맞은 점 · 법선 그리기. **콘솔 명령이 아니라 리그 변수다** — PIE 에서 보려면 콘솔 변수 두 개가 더 필요하다 ("P3 풀이" B 의 "PIE 에서 디버그 선 보기") |

**그래프 (Forwards Solve)** — 발마다 같은 블록을 두 번(L/R) 쓰거나 함수 `SolveFoot` 로 묶는다.

| 순서 | 블록 | 노드 (계열) |
|------|------|-------------|
| 1 | 입력 위치 읽기 | `Get Transform`(발목 `Left_ankle`, Global) — Warping 을 붙일 때도 그대로 둔다 (2026-12-20 — **바꾸지 않는다.** Warping 뒤에 Leg IK 를 두어 발목이 이미 옮겨져 있다. [A000030-plan](A000030_locomotion_warping_compare_plan.md) "P3 풀이" E) |
| 2 | 트레이스 | `Sphere Trace By Trace Channel` (Visibility) — 리그 공간에서 시작 = (발 X, 발 Y, `TraceUp`), 끝 = (발 X, 발 Y, −`TraceDown`). 리그 공간 Z = 0 이 캡슐 바닥이다 |
| 3 | 보정량 | 맞음 → `dZ = Hit.Z` (+ `FootSoleOffset`), 안 맞음 → 0. 법선 → `From Two Vectors(Up, Normal)` → 각 `MaxFootAngle` 로 제한 |
| 4 | 골반 | `P = Clamp(min(dZ_L, dZ_R), −MaxPelvisDrop, 0)` |
| 5 | 보간 | `Accumulate Lerp` (지난 프레임 값을 노드가 기억한다) — 발 · 골반 따로 |
| 6 | 적용 | `Hips` 를 Z 로 `P` 만큼 이동(`Set Translation`, Global) → 발목 목표 = 발 위치 + (0,0,dZ), 회전 = 법선 회전 × 원래 회전 |
| 7 | IK | **Two-Bone IK**(`Basic IK`): `Left_leg` → `Left_knee` → `Left_ankle`, Primary Axis +X · Secondary Axis +Z · 폴 벡터 = **무릎 본 앞의 점**(`Location`, "P3 풀이" ⑦) |
| 8 | 강도 | 위 결과와 입력 포즈를 `Alpha` 로 블렌드 (또는 각 보정량에 `Alpha` 를 곱한다) |
| 9 | 디버그 | `bDebugDraw` 일 때 선 · 구 · 법선 그리기 |

- 처음에는 **Two-Bone IK 두 번**으로 만든다(예측하기 쉽다). 골반과 두 발을 한꺼번에 푸는 **Full Body IK** 로의 교체는 P5 이후 선택 과제.
- 발끝(`Left_toe`) 보정은 1단계에서 하지 않는다 — 계단 모서리에 발끝이 걸치는 문제는 P5 에서 관찰한 뒤 결정. 하게 되면 `ToeTipIK_*` 를 발끝 쪽 목표로 쓴다(8.3 용도 1).

**완료 조건** — 컴파일 경고 0, Control Rig 에디터 프리뷰에서 `Alpha` 0 ↔ 1 전환 시 포즈가 바뀐다.

> 위 표는 "무엇을 하는가" 까지만 적혀 있다. **어떤 노드를 어떤 핀에 잇는지는 아래 "P3 풀이"** 를 따른다.

> **피드백 기록**
> - [B000090-review](../review/B000090_foot_ik_p2_p3_p4_r1.md) — 2026-12-17, 풀이 A ~ C: 변수 12개 · 노드 종류는 있음(에셋 문자열 수준 확인, 선 연결 · 핀 값은 못 읽음). `Negate` · 리그 변수 `Alpha` 기본값 확인 요청. 가짜 값 확인은 Control Rig 에디터 프리뷰에서 한다
> - [B000100-review](../review/B000100_foot_ik_p3_r2.md) — 2026-12-17, 풀이 B · C: 발이 앞에 있을 때 무릎이 꺾임 = 폴 벡터가 방향이 아니라 원점 근처의 점으로 쓰임(**계획서 오류**, ⑦ 정정) · `Start.Z` 연결 오류 → 2026-12-18 반영 확인(완료)
> - [B000110-review](../review/B000110_foot_ik_p3_r3.md) — 2026-12-18, 풀이 C: 턱을 밟아도 왼발이 안 변해 보임 = 리그는 정상, 캡슐이 발보다 먼저 턱에 올라가 `dZ` 가 0 또는 음수 → 풀이 D(골반) 뒤에 보인다. 고칠 것 없음 → 같은 날 풀이 D 뒤 확인(완료)
> - [B000130-review](../review/B000130_foot_ik_p3_r4.md) — 2026-12-18, 풀이 D: 오른발 · 골반 · 실행 순서 맞음, 원판 · 경사로에서 골반이 내려가 양발이 닿음(PIE). 보간 결과가 발목 목표가 아니라 `Minimum` 으로만 감(발에 보간 없음 · 골반에 두 번) · `Clamp` 의 `Maximum` 에 `MaxPelvisDrop` → 같은 날 반영 확인(완료)
> - [B000140-review](../review/B000140_foot_ik_p3_r5.md) — 2026-12-18, 풀이 D: B000130 반영 확인. 왼발 `Draw Line` 의 `B.X` 에 `Translation.Y`(디버그 선만 비뚤어짐) → 반영 대기. 보간 결과를 변수(`FootOffset_L` · `_R`)에 담아 선을 정리하는 방법 — `Set` 이 `Get` 보다 실행 선에서 앞 → 같은 날 반영 확인(완료)
> - [B000150-review](../review/B000150_foot_ik_p3_r6.md) — 2026-12-18, 풀이 E: 좌우 ⑫ ~ ⑯ 연결 · `Radians` · 곱하는 순서 맞음(사용자가 에디터에서 회전 확인). 고칠 것 없음. 쿼터니언 변수는 타입 칸에서 `Quat` 검색 · 이펙터를 Transform 변수(`FootTarget_L` · `_R`)로 모으는 정리법. 계단 모서리에서 발 기울기 확인이 남음

#### P3 풀이 — `CR_Vivian_FootIK` 노드를 하나씩 만드는 순서 (2026-12-17)

위 표 9줄을 **노드 이름 · 핀 · 값**까지 풀어 쓴 것이다. 한 번에 다 만들지 않고 **5단계로 나눠, 단계마다 눈으로 확인**한다
(다 이어 놓고 안 움직이면 어디가 틀렸는지 찾기 어렵다).

**무엇으로 확인했나**

| 확인한 것 | 근거 |
|-----------|------|
| 노드 이름 · 핀 이름 · 기본값 | 5.8 엔진 소스 — `ControlRig/…/Units/Collision/RigUnit_WorldCollision.h` · `…/Highlevel/Hierarchy/RigUnit_TwoBoneIKSimple.h` · `…/Hierarchy/RigUnit_SetTransform.h`, `RigVM/…/RigVMFunctions/Simulation/RigVMFunction_Accumulate.h` · `…/Math/*` · `…/Debug/RigVMFunction_DebugLine.h` |
| 트레이스의 좌표계 | 같은 소스의 `.cpp` — 입력 `Start` · `End` 는 **리그 공간**, 노드가 월드로 바꿔 쏘고 결과(`HitLocation` · `HitNormal`)를 다시 리그 공간으로 돌려준다. **P0 의 미확인 항목이 이것으로 풀렸다** |
| 다리 본의 축 | 마야 원본 `0010_vivian_rig_05.mb` 를 `mayapy` 로 읽기 전용으로 열어 조인트 행렬을 읽음 (아래 "본 축") |
| **확인하지 못한 것** | 지금 `CR_Vivian_FootIK` 안에 무엇이 만들어져 있는지. 5.8 에서 새로 만든 Control Rig 는 에셋 클래스가 `ControlRigRuntimeAsset` 이고, `unreal-mcp` 의 Control Rig 툴은 예전 클래스(`ControlRigBlueprint`)만 받아서 **그래프를 읽지 못했다.** 에셋 태그로 본 것은 프리뷰 메시 `SK_Vivian_v001` · 계층 출처 `SKEL_Vivian_v001` · 이벤트 `Forwards Solve` 까지다 |

**먼저 알아 둘 것 세 가지**

1. **리그 공간 = 메시 컴포넌트 공간.** 이 그래프의 모든 위치는 "메시 컴포넌트 원점에서 본" 값이다. 캐릭터의 메시 컴포넌트는 발바닥이 캡슐 바닥에 오도록 내려 놓으므로
   (Z = −캡슐 반높이), **리그 공간의 Z = 0 이 곧 "애니메이션이 바닥이라고 믿는 높이 = 캡슐 바닥"** 이다.
   그래서 트레이스가 돌려준 `HitLocation.Z` 가 **그대로** 1장의 `dZ`(바닥이 캡슐 바닥보다 얼마나 높은가)다. 월드 좌표를 꺼내 빼고 더할 필요가 없다.
2. **보정은 "더하기" 다.** 발목 목표 = 애니메이션의 발목 위치 **+ (0, 0, dZ)**. 발을 바닥에 "갖다 붙이는" 것이 아니다 —
   걷는 중에 발을 들어 올린 높이는 애니메이션에 들어 있고, 그 위에 바닥 높이 차이만 얹는다. 평지에서는 dZ = 0 이라 애니메이션이 그대로 나온다.
3. **이 노드들은 실행 선(흰 선)이 있는 것과 없는 것으로 나뉜다.** `Set …` · `Basic IK` · `Draw Line` 은 실행 선으로 이어야 실행되고,
   `Get Transform` · 수학 노드 · 트레이스 · `Accumulate Lerp` 는 값 선만 이으면 된다(쓰는 노드가 있을 때 계산된다).

**본 축** — `Basic IK` 에 넣을 값. 마야 원본에서 읽었고 좌우가 **같다**(미러가 아니다).

| 본 | 자식 쪽을 향하는 로컬 축 | 캐릭터 앞쪽을 향하는 로컬 축 | 길이 |
|----|--------------------------|------------------------------|------|
| `Left_leg` · `Right_leg` | **+X** (내적 1.000) | **+Z** (0.988) | 37.1cm |
| `Left_knee` · `Right_knee` | **+X** (1.000) | **+Z** (0.985) | 38.5cm |
| `Left_ankle` · `Right_ankle` | +X (발끝 쪽) | +Z (0.908) | 13.1cm (발목 → 발끝) |

- 기준 포즈에서 무릎은 골반 – 발목 직선보다 **앞으로 2.6cm** 나와 있다(살짝 굽은 상태) — IK 가 무릎 방향을 잃지 않는다.
- 마야의 앞(+Z)은 FBX 임포트 뒤 언리얼 메시 공간에서 **+Y** 가 된다(캐릭터 메시가 −90° 돌려져 캡슐에 붙는 이유).
  2026-12-17 애니메이션 본 위치로 확인 — 걷기의 루트가 +Y 로 나아간다.

##### A. 준비 — 계층 · 변수

| ☐ | 작업 |
|---|------|
| ☐ | **Rig Hierarchy** 패널에 `Hips` · `Left_leg` · `Left_knee` · `Left_ankle` (오른쪽 포함)이 보이는가. 비어 있으면 패널 우클릭 → **Import Hierarchy** → `SK_Vivian_v001` |
| ☐ | 위 "변수" 표의 변수를 만든다 — **My Blueprint → Variables → +**. 이름 옆 **눈 아이콘을 켜야** 애님 그래프의 Control Rig 노드에 핀으로 나온다(P4) |
| ☐ | **내부용 변수 2개**(눈 아이콘 끔) — `AnkleAnim_L` · `AnkleAnim_R`, 타입 **Transform**. 골반을 내리기 **전의** 발목 트랜스폼을 담아 둔다 |

- `ik_foot_l` · `ik_foot_r` (P1 의 가상 본)이 계층에 **없어도 P3 는 끝까지 갈 수 있다.** 아래는 발목 본 `Left_ankle` 을 직접 읽는다 —
  Warping 이 없는 지금은 `ik_foot_l` 의 위치가 발목과 같기 때문이다. 가상 본이 Control Rig 계층에 들어오는지는 P0 의 미확인 항목 그대로이고,
  [A000030-plan](A000030_locomotion_warping_compare_plan.md) 의 Warping 을 붙일 때도 B 단계 ①의 `Item` 은 `Left_ankle` 그대로 둔다 (2026-12-20 에 바꿈 — Warping 뒤의 Leg IK 가 발목을 옮겨 놓는다. 그 문서 "P3 풀이" E).

##### B. 한 발의 바닥 찾기 (왼발) — 트레이스 + 디버그 선

`Forwards Solve` 노드에서 실행 선을 뽑아 순서대로 잇는다. 그래프 빈 곳 우클릭 → 이름으로 검색.

| 순서 | 노드 | 핀 |
|------|------|----|
| ① | **Get Transform** | `Item` = Bone `Left_ankle` · `Space` = **Global Space** · `Initial` = 끔 |
| ② | **Set AnkleAnim_L** (변수를 그래프로 끌어 Set) | 값 ← ①. 실행 선: `Forwards Solve` → 이 노드. **맨 앞에 둔다** |
| ③ | **Sphere Trace By Trace Channel** | `Start` · `End` 핀을 펼쳐(▸) X · Y · Z 를 따로 잇는다 — 아래 표 · `Trace Channel` = **Visibility** · `Radius` ← `TraceRadius` |
| ④ | **Draw Line** | `A` ← ③ 의 `Start` 에 넣은 값, `B` ← ③ 의 `End` 에 넣은 값 · `Enabled` ← `bDebugDraw` · 실행 선: ② → 이 노드 |

③ 의 `Start` · `End` — `Get AnkleAnim_L` 의 `Translation` 을 펼쳐서 쓴다.

| 핀 | X | Y | Z |
|----|---|---|---|
| `Start` | `AnkleAnim_L.Translation.X` | `AnkleAnim_L.Translation.Y` | `TraceUp` (= 캡슐 바닥 위 50cm) |
| `End` | 〃 | 〃 | `TraceDown` → **Negate** (= 캡슐 바닥 아래 60cm) |

- 트레이스는 **자기 캐릭터를 자동으로 무시**하고(소유 액터를 무시 목록에 넣는다) **Complex 콜리전**으로 쏜다 — 따로 설정할 핀이 없다.
- 결과 핀 — `Hit`(Bool) · `Hit Location`(Vector, 리그 공간) · `Hit Normal`(Vector, 리그 공간). `Hit Location` 은 구의 중심이 아니라 **닿은 점**이라 반지름을 뺄 필요가 없다.
- **확인** — `bDebugDraw` 를 켜고 컴파일 → 프리뷰에서 왼발을 지나는 세로선이 보인다. 선이 발에서 벗어나 있으면 ① 의 `Space` 가 Local 이다.
- **PIE 에서 디버그 선 보기** — 엔진은 PIE 중에 Control Rig 의 디버그 선을 기본으로 숨긴다. 아래 **셋이 모두** 켜져야 보인다.
  1. `CR_Vivian_FootIK` → My Blueprint → Variables → `bDebugDraw` 의 기본값 ✅ → Compile → Save.
  2. PIE 에서 콘솔(`` ` ``)을 열고 두 줄을 각각 입력한다. 끌 때는 `0`.

     ```
     ControlRig.EnableDrawInterfaceInGame 1
     a.AnimNode.ControlRig.Debug 1
     ```

  | 설정 | 하는 일 |
  |------|---------|
  | `bDebugDraw` | 리그의 `Draw Line` 노드를 켠다 |
  | `ControlRig.EnableDrawInterfaceInGame` | PIE 중에도 리그가 선을 만들게 한다 (기본 0) |
  | `a.AnimNode.ControlRig.Debug` | 만든 선을 게임 월드에 그린다 (기본 0) |

  - 프리뷰(Control Rig 에디터)에서는 콘솔 변수 없이 `bDebugDraw` 만으로 보인다. 프리뷰에서도 안 보이면 `bDebugDraw` 값이나 `Draw Line` 의 실행 선을 본다.
  - Foot IK 가 꺼져 리그 노드가 실행되지 않으면 선도 안 나온다.
  - 지금 리그에는 `Draw Line` 두 개(왼발 · 오른발)만 있어 **트레이스 선만** 나온다. 맞은 점 · 법선은 `Hit Location` · `Hit Normal` 에 그리기 노드를 더해야 보인다.
  - 근거: 5.8 엔진 소스 `ControlRig.cpp`(`CVarControlRigEnableDrawInterfaceInGame`) · `AnimNode_ControlRigBase.cpp`(`CVarAnimNodeControlRigDebug`). **PIE 로 직접 돌려 보지는 않았다.**
- Control Rig 에디터의 프리뷰 장면에서 트레이스가 바닥을 맞히는지는 **확인하지 못했다.** 안 맞으면 보정량이 0 이라 포즈가 안 변한다 — 그래서 C 단계는 **가짜 값**으로 먼저 확인한다.

##### C. 다리를 푼다 — `Basic IK` (왼발, 보간 없이)

| 순서 | 노드 | 핀 |
|------|------|----|
| ⑤ | **If** (Float) | `Condition` ← ③ `Hit` · `True` ← ③ `Hit Location.Z` · `False` = 0 → 결과 = **dZ 목표값** |
| ⑥ | **Add** (Vector) | `A` ← `AnkleAnim_L.Translation` · `B` = (0, 0, **⑤**) → 결과 = 발목 목표 위치 |
| ⑦ | **Basic IK** | 아래 표. 실행 선: ④ → 이 노드 |

⑦ `Basic IK` 의 핀

| 핀 | 값 | 설명 |
|----|----|------|
| `Item A` | Bone `Left_leg` | 체인의 첫 본 (허벅지) |
| `Item B` | Bone `Left_knee` | 둘째 본 (정강이) |
| `Effector Item` | Bone `Left_ankle` | 체인 끝. 이 본이 `Effector` 트랜스폼으로 간다 |
| `Effector` | `Translation` ← ⑥ · `Rotation` ← `AnkleAnim_L.Rotation` · `Scale` ← `AnkleAnim_L.Scale` | 핀을 펼쳐 따로 잇는다. 회전은 E 단계에서 바꾼다 |
| `Primary Axis` | **(1, 0, 0)** | 본이 자식을 향하는 축 — "본 축" 표 |
| `Secondary Axis` | **(0, 0, 1)** | 폴 벡터 쪽을 보는 축 = 앞쪽 |
| `Secondary Axis Weight` | 1 | |
| `Pole Vector` | **(0, 0, 50)** | 무릎 본의 앞쪽 축(+Z)으로 50cm — 무릎이 향할 **점** |
| `Pole Vector Kind` | **Location** | `Direction` 은 쓰지 않는다 (아래 정정) |
| `Pole Vector Space` | Bone **`Left_knee`** | 폴이 무릎을 따라다닌다 → 발이 앞에 있든 뒤에 있든 늘 무릎 앞 |
| `Enable Stretch` | 끔 | 켜면 닿지 않는 발까지 다리가 늘어난다 |
| `Weight` | ← `Alpha` | 0 이면 입력 포즈 그대로 |
| `Propagate to Children` | 켬 | `Leg2_L` · `AnkleAux_L` · `Left_toe` 가 따라온다 |

> **2026-12-17 정정 — 폴 벡터.** 처음에는 `(0, 1, 0)` · `Direction` · Space None ("비워 두면 리그 공간의 앞 방향") 이라고 적었다. **틀린 설명이었다.**
> 엔진은 Space 가 None 이면 `Kind` 를 보지 않고 값을 **리그 공간의 점**으로 쓴다 — 원점에서 1cm 앞, 두 발 사이 바닥이다. 그래서 발이 몸 앞으로 나가면 무릎이 뒤로 꺾였다.
> 기준 포즈에서는 발목이 그 점보다 뒤에 있어 **프리뷰로는 드러나지 않는다.** 근거와 계산은 [B000100-review](../review/B000100_foot_ik_p3_r2.md).

**확인 (가짜 값으로)** — ⑥ 의 `B.Z` 에 ⑤ 대신 숫자 **10** 을 직접 넣고 컴파일.
**Control Rig 에디터의 프리뷰 뷰포트에서 본다 — P4(레이어 연결)를 하지 않아도 된다.** 리그 변수 `Alpha` 의 기본값이 1 이어야 한다(Float 는 0 으로 만들어진다).

| 보이는 것 | 뜻 |
|-----------|----|
| 왼발이 10cm 올라가고 무릎이 **앞으로** 굽는다 | 정상. ⑤ 를 다시 잇는다 |
| 무릎이 **뒤로** 꺾인다 | `Pole Vector Kind` 가 `Location` 인지, `Pole Vector Space` 가 `Left_knee` 인지 본다 |
| 무릎은 맞는데 허벅지 · 정강이가 **비틀려** 보인다 | `Secondary Axis` 를 (0, 0, **−1**) 로 (안 되면 `Secondary Axis Weight` 를 0 으로 두고 비교) |
| 다리가 엉뚱한 방향으로 뻗는다 | `Primary Axis` 가 틀림 — (−1, 0, 0) 을 시험 |
| 아무 변화 없음 | 실행 선이 `Basic IK` 까지 안 이어졌거나 `Alpha` 가 0 |

##### D. 오른발 · 골반 · 보간

**오른발** — ① ~ ⑦ 을 통째로 복사해 본 이름만 `Right_*`, 변수만 `AnkleAnim_R` 로 바꾼다. 축 값은 **왼쪽과 같다**(위 "본 축" — 미러가 아니다).
`Pole Vector Space` 도 본 이름이므로 **`Right_knee`** 로 바꾼다. `Pole Vector` (0, 0, 50) 은 그대로.
처음에는 함수로 묶지 말고 복사한다. 보간 노드가 **노드마다 지난 프레임 값을 기억**하므로, 좌우가 각자 자기 노드를 갖는 편이 헷갈리지 않는다.

**실행 순서를 이렇게 다시 잇는다** — 발목을 **둘 다 읽어 둔 뒤** 골반을 내리고, 그 다음에 IK 를 푼다.

```
Forwards Solve → Set AnkleAnim_L → Set AnkleAnim_R → Set Translation(Hips) → Basic IK (L) → Basic IK (R) → Draw Line …
```

> **왜 변수에 담아 두나** — 골반(`Hips`)을 내리면 자식인 다리 · 발목이 같이 내려간다. 그 뒤에 `Get Transform(Left_ankle)` 을 읽으면 **이미 내려간 위치**가 나와
> 발목 목표가 골반만큼 따라 내려가 버린다. 값 선으로만 이어진 노드가 정확히 언제 계산되는지에 기대지 않으려고, 골반을 건드리기 전에 `Set` 으로 못 박아 둔다.

**보간 노드** — **Accumulate Lerp (Float)** 세 개. 지난 프레임 값을 노드가 스스로 들고 있어서 리그 변수를 따로 만들 필요가 없다.

| 노드 | `Target Value` | `Blend` | `Integrate Delta Time` | `Initial Value` |
|------|----------------|---------|------------------------|-----------------|
| 왼발 | ⑤ (왼발 dZ 목표값) | `FootInterpSpeed` | **켬** | 0 |
| 오른발 | ⑤′ (오른발 dZ 목표값) | `FootInterpSpeed` | **켬** | 0 |
| 골반 | 아래 ⑧ | `PelvisInterpSpeed` | **켬** | 0 |

- 계산식은 `결과 = Lerp(지난 값, 목표, Clamp(Δt × Blend, 0, 1))` 이다 (엔진 소스). 블루프린트의 `FInterp To` 와 같은 모양 — 남은 거리에 비례해 다가간다.
  **`Blend` 는 시간이 아니라 초당 비율이라 클수록 빠르다.** 60fps 에서 한 프레임에 남은 거리의 `Blend ÷ 60` 만큼 간다.

  | `Blend` (60fps, 0 → 10) | 한 프레임의 비율 | 1프레임 | 2프레임 | 3프레임 | 6프레임 (0.1초) | 90% 까지 |
  |---|---|---|---|---|---|---|
  | 2 | 3.3% | 0.33 | 0.66 | 0.97 | 1.84 | 1.13초 |
  | 8 (골반 시작값) | 13.3% | 1.33 | 2.49 | 3.49 | 5.76 | 0.28초 |
  | 15 (발 시작값) | 25% | 2.50 | 4.38 | 5.78 | 8.22 | 0.15초 |
  | 60 이상 | 100% | 10 | 10 | 10 | 10 | 즉시 |

  **화면에서는 반대로 보일 수 있다.** 이 노드가 늦추는 것은 발이 아니라 보정량이다. `Blend` 가 작으면 턱에서 보정이 늦어 발이 캡슐을 따라 툭 올라간 뒤 천천히 내려온다.
  표는 식으로 계산한 값이다. 풀이는 `JUN_Study` 의 `Graphics/005243_accumulate_lerp_blend_vs_speed_frame_by_frame.md`.
  `Integrate Delta Time` 을 **끄면** `Blend` 가 그대로 비율이 되어, 15 를 넣으면 보간 없이 한 프레임에 목표로 간다.
- ⑥ 의 `B.Z` 는 이제 ⑤ 가 아니라 **왼발 보간 노드의 `Result`** 를 받는다.

**골반**

| 순서 | 노드 | 핀 |
|------|------|----|
| ⑧ | **Minimum** (Float) → **Clamp** (Float) | `Minimum`: A ← ⑤, B ← ⑤′ · `Clamp`: Value ← 그 결과, Minimum ← `MaxPelvisDrop` → **Negate**, Maximum = **0** → 결과 = 골반 목표값 `P` |
| ⑨ | 골반 보간 노드의 `Result` → **Multiply** (Float) × `Alpha` | 비교 스위치가 꺼지면 골반도 원래 자리 |
| ⑩ | **Get Transform** (`Hips`, Global Space) → `Translation` → **Add** (Vector) `B` = (0, 0, ⑨) | |
| ⑪ | **Set Translation** | `Item` = Bone `Hips` · `Space` = **Global Space** · `Value` ← ⑩ · `Propagate to Children` = 켬 · 실행 선: `Set AnkleAnim_R` → 이 노드 → `Basic IK (L)` |

- `Clamp` 의 `Maximum` 이 0 이라 **골반은 내려가기만 한다**(1장 — 높은 쪽 발은 무릎을 굽혀 푼다).
- 골반 이동에 **`Offset Transform` 을 쓰지 않는다.** 그 노드는 본의 **로컬 축**으로 민다. `Hips` 의 로컬 축은 월드와 어긋나 있어서(로컬 Y 가 위 · 앞으로 기울어 있다)
  Z 로 내리라고 해도 비스듬히 움직인다. `Set Translation` + Global Space 는 축과 무관하다.

**확인** — 프리뷰에서는 양발 dZ 가 0 이라 변화가 없다. 가짜 값으로 본다: 왼발 `Target Value` 에 **−15** 를 직접 넣으면(왼발 아래 바닥이 15cm 낮다)
골반이 15cm 내려가고, 왼다리는 거의 펴진 채 발이 15cm 아래에, 오른다리는 무릎이 굽은 채 발이 제자리에 있어야 한다. 값을 넣는 순간 **툭 튀지 않고 미끄러지듯** 움직이면 보간이 맞다.

##### E. 발바닥을 경사에 맞춘다 — 회전 (한 발 기준, 좌우 각각)

| 순서 | 노드 | 핀 |
|------|------|----|
| ⑫ | **From Two Vectors** (Quaternion) | `A` = **(0, 0, 1)** · `B` ← ③ `Hit Normal` → "위를 보던 것을 바닥 법선 쪽으로 돌리는 회전" |
| ⑬ | **To Axis And Angle** → **Clamp** (Float) → **From Axis And Angle** | `Clamp`: Value ← `Angle`, Minimum = 0, Maximum ← `MaxFootAngle` → **Radians** · `From Axis And Angle`: `Axis` ← ⑬ 의 `Axis`, `Angle` ← Clamp 결과 |
| ⑭ | **If** (Quaternion) | `Condition` ← ③ `Hit` · `True` ← ⑬ · `False` = 기본값(회전 없음) |
| ⑮ | **Accumulate Lerp (Quaternion)** | `Target Value` ← ⑭ · `Blend` ← `FootInterpSpeed` · `Integrate Delta Time` = 켬 |
| ⑯ | **Multiply** (Quaternion) | `A` ← ⑮ `Result` · `B` ← `AnkleAnim_L.Rotation` → ⑦ `Effector.Rotation` 에 잇는다(C 단계에서 이었던 선을 바꾼다) |

- 각도 핀은 **라디안**이다. `MaxFootAngle`(도)을 그대로 넣으면 30 라디안이 되어 제한이 없는 것과 같다 — 반드시 `Radians` 를 거친다.
- ⑯ 은 "애니메이션 회전을 먼저, 그 위에 경사 회전" 순서다. 경사에서 발이 **반대로** 기울면 `A` 와 `B` 를 바꾼다(곱하는 순서는 에디터에서 직접 보지 않았다 → 2026-12-18 사용자가 이 순서로 만들어 기대대로 도는 것을 확인, B000150-review).
- 평지에서는 법선이 (0, 0, 1) 이라 ⑫ 가 "회전 없음" 이 되고 발은 애니메이션 그대로다.
- **확인** — 프리뷰에서는 볼 수 없다(트레이스가 필요). P5 의 경사 장면에서 본다. 이 단계는 **C · D 가 PIE 에서 동작하는 것을 본 뒤에** 붙여도 된다.

##### 한눈에 — 완성된 그래프의 뼈대

```
[실행 선]
Forwards Solve ─► Set AnkleAnim_L ─► Set AnkleAnim_R ─► Set Translation(Hips) ─► Basic IK(L) ─► Basic IK(R) ─► Draw Line(L) ─► Draw Line(R)

[값 선 — 왼발. 오른발은 같은 모양]
AnkleAnim_L.Translation ─(X, Y)─► Sphere Trace ──Hit / Hit Location.Z──► If ──► Accumulate Lerp ──► Add(0, 0, dZ) ──► Basic IK.Effector.Translation
                                        └─Hit Normal──► From Two Vectors ─► 각 제한 ─► If ─► Accumulate Lerp(Quat) ─► Multiply × AnkleAnim_L.Rotation ──► Basic IK.Effector.Rotation

[값 선 — 골반]
If(L) ─┐
       Minimum ─► Clamp(−MaxPelvisDrop, 0) ─► Accumulate Lerp ─► × Alpha ─► Add 에 (0, 0, P) ─► Set Translation(Hips).Value
If(R) ─┘                                                     Get Transform(Hips).Translation ─┘
```

##### 자주 막히는 곳

| 증상 | 원인 | 고칠 곳 |
|------|------|---------|
| PIE 에서 평지인데 발이 묻히거나 뜬다 | 리그 공간의 Z = 0 이 캡슐 바닥이 아니다 | `BP_Vivian` 메시 컴포넌트의 Z 가 **−캡슐 반높이**인지 본다. 미세한 차이는 `FootSoleOffset` 을 ⑤ 의 `True` 값에 **더해서** 맞춘다 |
| 걸을 때 **발이 앞으로 나가면** 무릎이 뒤로 꺾인다 | 폴 벡터가 원점 근처의 점이다 (`Kind` = Direction 이거나 Space = None) | ⑦ — `Location` + `Left_knee` + (0, 0, 50) |
| 계단에서 발을 못 찾는다(보정이 0) | `Start.Z` 에 `TraceUp` 이 아니라 `Negate(TraceDown)` 이 들어가 시작점 = 끝점이거나, 트레이스 범위 밖 | ③ 의 `Start.Z` 연결부터 본다(디버그 선은 따로 이은 값이라 멀쩡해 보일 수 있다). 맞으면 `TraceDown` 을 키운다 |
| **C 단계까지만 만든 상태**에서 턱 · 계단 · 경사를 밟아도 발이 안 변해 보인다 | 정상이다. 캡슐(반지름 30)이 발보다 먼저 턱에 올라가서 위쪽 발의 `dZ` 는 약 0, 아래쪽 발은 음수다. 음수는 골반이 내려가야 풀린다 | 풀이 D 를 마친 뒤에 본다. 그 전에 리그만 확인하려면 PIE 중 `Capsule Radius` 를 5 로 줄이고 턱 가장자리 앞에 선다 ([B000110-review](../review/B000110_foot_ik_p3_r3.md)) |
| 낮은 천장 · 계단 아래에서 발이 튄다 | 트레이스 시작점(`TraceUp`)이 다른 지형 안에서 출발 | `TraceUp` 을 줄인다 |
| 골반을 내렸는데 발도 같이 내려간다 | 발목을 골반 **뒤에** 읽고 있다 | 실행 순서 — `Set AnkleAnim_*` 가 `Set Translation(Hips)` 앞에 있는가 |
| 다리가 완전히 펴져 "쭉" 뻗는다 | 골반이 덜 내려갔다 | `MaxPelvisDrop` 을 키우거나 골반 보간 속도를 올린다 |
| 보간이 없는 것처럼 툭 튄다 | `Integrate Delta Time` 이 꺼져 있다 | 세 보간 노드 모두 켠다 |
| 턱에서 발이 캡슐을 따라 툭 올라갔다가 천천히 바닥으로 내려온다 | `FootInterpSpeed` 가 작아 보정이 늦다 | 값을 **키운다** (시작값 15). 줄이면 더 심해진다 |
| 서 있을 때는 맞는데 걸어서 턱을 넘을 때 **발만** 툭 튄다 | 발 보간 노드의 `Result` 가 `Minimum` 으로만 가고, ⑥ 의 `B.Z` 는 보간 전 값(⑤)을 받고 있다 | ⑥ 의 `B.Z` ← 보간 노드의 `Result`, `Minimum` ← ⑤ · ⑤′ ([B000130-review](../review/B000130_foot_ik_p3_r4.md)) |
| 양발이 다 높은 곳에 있으면 몸이 떠오른다 | ⑧ `Clamp` 의 `Maximum` 이 0 이 아니다 | `Maximum` = 0 (선을 잇지 않는다) |
| `Alpha` 를 0 으로 해도 포즈가 바뀐다 | 골반 쪽에 `Alpha` 를 안 곱했다 | ⑨ |

##### `Alpha` 는 두 곳에 있다

| 어디 | 무엇 | 이 계획에서 |
|------|------|-------------|
| 리그 변수 `Alpha` (위 변수 표) | `Basic IK` 의 `Weight` 와 골반 보정량에 곱한다 | **기본값 1 로 두고 핀으로 꺼내지 않는다.** Control Rig 에디터 프리뷰에서 0 ↔ 1 을 바꿔 보는 용도(P3 완료 조건) |
| 애님 그래프 Control Rig 노드의 `Alpha` 핀 (엔진 `FAnimNode_ControlRig`) | 노드 전체 결과를 입력 포즈와 섞는다 | **`FootIKAlpha` 를 여기에 잇는다.** 노드에 처음부터 나와 있는 핀이다 |

> **2026-12-17 정정** — 처음에는 "리그 변수 쪽을 핀으로 꺼내 잇는다" 고 적었다. 엔진 소스를 다시 보니 노드 자체의 `Alpha` 가 **기본으로 핀이 보이는** 속성이라,
> 리그 변수까지 꺼내면 같은 이름의 핀이 둘이 된다. 노드의 핀 하나만 쓴다. 둘 다에 `FootIKAlpha` 를 이으면 **두 번 곱해진다.**
> 리그 변수 `Alpha` 는 Float 라 **0 으로 만들어진다 — 기본값 1 을 직접 넣는다.**

### P4. 레이어에 연결 (반나절) ☐

| ☐ | 작업 |
|---|------|
| ✅ | `ABP_Vivian_Layers` 의 `LL_SkeletalControls`: `Input Pose → (A000030 의 Warping 자리) → Control Rig(CR_Vivian_FootIK) → Output` |
| ✅ | Control Rig 노드 핀 `Alpha` ← 레이어 입력 `FootIKAlpha` — **노드에 처음부터 나와 있는 `Alpha` 핀**이다 (아래 "P4 풀이" 3)) |
| ✅ | 계단 · 경사에서 **캡슐 위치가 아니라 메시가** 내려가는지 — Control Rig 는 메시 포즈만 바꾸고 캡슐은 그대로다 (2026-12-18 원판 · 경사로에서 확인, 계단은 P5) |

> **피드백 기록**
> - [B000090-review](../review/B000090_foot_ik_p2_p3_p4_r1.md) — 2026-12-17, 첫째 줄에서 막힘: `ABP_Vivian_Layers` 가 템플릿의 자식이라 레이어 그래프가 없음 → 아래 "P4 풀이" 추가. 같은 날 재확인 — 독립 애님 블푸로 다시 만들어 첫째 · 둘째 줄 연결됨(완료). 셋째 줄(계단 · 경사)은 P3 풀이 D 뒤
> - [B000130-review](../review/B000130_foot_ik_p3_r4.md) — 2026-12-18, 셋째 줄: 원판 가장자리 · 경사로에서 캡슐 높이는 그대로이고 골반 · 다리만 내려감(PIE)

#### P4 풀이 — 레이어 그래프에 Control Rig 노드를 놓는 순서 (2026-12-17)

위 표 첫째 줄 *"`Input Pose → (A000030 의 Warping 자리) → Control Rig(CR_Vivian_FootIK) → Output`"* 을 풀어 쓴 것이다.

**한 문장으로** — Vivian 전용 레이어 애님 블푸 `ABP_Vivian_Layers` 의 `LL_SkeletalControls` 그래프에 **Control Rig 노드 하나**를 놓고,
들어온 포즈를 그 노드에 통과시켜 내보낸다. 괄호 안의 *"A000030 의 Warping 자리"* 는 **지금은 아무것도 놓지 않는 자리**다
([A000030-plan](A000030_locomotion_warping_compare_plan.md) 에서 Stride · Orientation Warping 노드가 Control Rig **앞에** 들어온다는 표시).

**포즈가 흐르는 길**

```
ABP_Vivian (템플릿의 자식, 메인)                          ABP_Vivian_Layers (독립 애님 블푸, 레이어 구현)
… → Slot → [LL_SkeletalControls] → Inertialization → Out
                   │        ▲
        포즈 + FootIKAlpha   │ 포즈
                   ▼        │
                 ┌──────────────────────────────────────────────────────┐
                 │ LL_SkeletalControls 그래프                            │
                 │  Input Pose ──► Control Rig (CR_Vivian_FootIK) ──► Output Pose │
                 │  FootIKAlpha ─► Alpha                                │
                 └──────────────────────────────────────────────────────┘
연결하는 것: BP_Vivian 의 BeginPlay — Mesh.Link Anim Class Layers(ABP_Vivian_Layers)
```

**1) `ABP_Vivian_Layers` 를 독립 애님 블푸로 만든다**

> **템플릿의 자식으로 만들면 안 된다.** 자식 애님 블푸는 부모의 그래프를 그대로 쓰는 것이라 AnimGraph · 레이어 그래프를 **열 수 없다** — Control Rig 노드를 놓을 곳이 없다
> (2026-12-17 실제로 겪음, B000090-review). `ABP_Vivian` 은 "애니메이션만 바꿔 끼우는" 자식이고, `ABP_Vivian_Layers` 는 "그래프를 직접 그리는" 독립 애님 블푸다.

| 순서 | 작업 |
|------|------|
| ① | (템플릿의 자식으로 만든 것이 있으면) 콘텐츠 브라우저에서 `ABP_Vivian_Layers` 를 지운다 |
| ② | `000010_Vivian/Blueprint/` 에서 우클릭 → **Animation → Animation Blueprint** |
| ③ | 뜨는 창에서 **Specific Skeleton** → `SKEL_Vivian_v001` 선택. **Parent Class 는 `AnimInstance` 그대로** 둔다 (`ABP_Template_Humanoid` 를 고르지 않는다. **Template** 탭도 아니다) → Create |
| ④ | 이름 `ABP_Vivian_Layers` |

- 구분법 — 에셋을 열었을 때 왼쪽 **My Blueprint** 에 `AnimGraph` 가 보이면 독립 애님 블푸다. `AnimGraph` 가 없고 **Asset Override** 탭이 있으면 자식이다.

**2) `ALI_Humanoid_Layers` 를 구현한다**

| 순서 | 작업 |
|------|------|
| ① | 툴바 **Class Settings** → Details 의 **Interfaces → Implemented Interfaces → Add** → `ALI_Humanoid_Layers` |
| ② | **Compile** |
| ③ | My Blueprint 의 **Animation Layers** 범주에 `LL_SkeletalControls` 가 생긴다 → **더블클릭**해서 연다 |

열린 그래프에는 노드가 두 개 있다.

| 노드 | 핀 |
|------|----|
| **Input Pose** (왼쪽) | 포즈 출력 1개 + ALI 에서 정한 입력 5개 — `FootIKAlpha` · `bUseStrideWarping` · `bUseOrientationWarping` · `StrideScale` · `LocomotionAngle` |
| **Output Pose** (오른쪽) | 포즈 입력 1개 |

메인 `AnimGraph`(Output Pose 하나만 있는 그래프)는 **건드리지 않는다.** 이 애님 블푸는 메시의 메인 애님 블푸로 쓰이지 않고 레이어 구현만 빌려준다.

**3) Control Rig 노드를 놓고 잇는다** — `LL_SkeletalControls` 그래프 안에서

| 순서 | 작업 |
|------|------|
| ① | 빈 곳 우클릭 → 검색 **`Control Rig`** → **Control Rig** 노드 추가 |
| ② | 노드를 선택 → Details 의 **Control Rig** 범주에서 리그 에셋으로 `CR_Vivian_FootIK` 를 고른다 |
| ③ | `Input Pose` 의 포즈 핀 → Control Rig 노드의 **`Source`** |
| ④ | Control Rig 노드의 포즈 출력 → `Output Pose` 의 **`Result`** |
| ⑤ | `Input Pose` 의 **`FootIKAlpha`** → Control Rig 노드의 **`Alpha`** |
| ⑥ | **Compile → Save** |

- `Alpha` 핀은 노드에 **처음부터 나와 있다**(엔진 `FAnimNode_ControlRig` 의 `Alpha` 가 기본으로 핀이 보이는 속성 — 5.8 소스 확인). 리그 변수 `Alpha` 를 따로 핀으로 꺼내지 않는다.
- 리그 변수(`TraceUp` · `FootInterpSpeed` 등)를 애님 블푸에서 바꾸고 싶으면 Details 의 **Input** 목록에서 해당 변수의 **Use Pin** 을 켠다. 지금은 Control Rig 안의 기본값을 쓰므로 켜지 않는다.
- ② 의 칸 이름은 소스의 속성 `ControlRigAssetReference` 로 확인했고, 에디터에 표시되는 글자는 직접 보지 못했다(범주는 `Control Rig`). 5.8 에서 새로 만든 Control Rig 는 블루프린트 클래스가 아니라 **에셋**으로 고른다
  (2026-12-17 만든 노드에서 확인 — 클래스 칸은 None, 에셋 칸에 `CR_Vivian_FootIK`).
- 나머지 입력 4개(`bUseStrideWarping` 등)는 비워 둔다 — A000030-plan 의 자리다.

**4) 캐릭터가 레이어 클래스를 연결하게 한다** — P2 여섯째 줄

| 순서 | 어디 | 작업 |
|------|------|------|
| ① | `BP_JUN_CharacterBase` 변수 `AnimLayerClass` | Variable Type = `Anim Instance` 의 **Class Reference**(보라색) · **Instance Editable** 켬 · 기본값 None |
| ② | `BP_JUN_CharacterBase` BeginPlay | `… → Branch`(`Condition` ← `Get AnimLayerClass` → **Is Valid Class**) → `True` → **Link Anim Class Layers**(`Target` ← `Mesh`, `In Class` ← `Get AnimLayerClass`) |
| ③ | `BP_Vivian` Class Defaults | `AnimLayerClass` = `ABP_Vivian_Layers` |

- 타입이 **Object Reference**(파란색)이면 클래스 기본값에서 애님 블푸를 고를 수 없다. `Get Class` 를 끼워 타입만 맞추면 컴파일은 되지만 늘 None 이라 **아무것도 연결되지 않는다**(2026-12-17 실제로 겪음, B000090-review).
- 베이스의 기본값은 None 으로 둔다 — `BP_JUN_CharacterBase` 는 Vivian 을 모른다. 레이어 클래스가 없는 아바타는 템플릿의 통과 구현을 그대로 쓴다.

**5) 확인하는 법**

| ☐ | 확인 | 기대 |
|---|------|------|
| ☐ | `ABP_Vivian_Layers` · `BP_JUN_CharacterBase` 컴파일 | 오류 · 경고 0 |
| ☐ | **연결됐는가** — `CR_Vivian_FootIK` 에 가짜 값(풀이 C, 왼발 +10)을 넣은 채로 PIE | 서 있을 때 · 걷는 중에 왼발이 10cm 떠 있고 무릎이 굽어 있다. 점프하면 약 0.1초에 원래 포즈로 돌아갔다가(`FootIKAlpha` → 0) 착지하면 다시 뜬다 |
| ☐ | `BP_Vivian` 의 `AnimLayerClass` 를 None 으로 되돌리고 PIE | 가짜 값이 있어도 포즈가 **안 변한다**(템플릿의 통과 구현). 확인 뒤 다시 지정 |
| ☐ | PIE 중 `ABP_Vivian_Layers` 를 열고 툴바의 디버그 대상을 캐릭터로 | `LL_SkeletalControls` 그래프의 선에 포즈가 흐르고 `Alpha` 값이 보인다 |
| ☐ | 가짜 값을 빼고 `If` 를 다시 이은 뒤 평지에서 PIE | 연결 전과 포즈가 같다 (dZ = 0) |

**안 될 때**

| 증상 | 볼 곳 |
|------|-------|
| My Blueprint 에 `AnimGraph` · `Animation Layers` 가 없다 | 템플릿의 자식으로 만들어졌다 — 1) |
| `LL_SkeletalControls` 가 목록에 없다 | 2) ① 의 인터페이스 추가 뒤 Compile 을 안 했다 |
| PIE 에서 아무 변화가 없다 | `BP_Vivian` 의 `AnimLayerClass` 가 None · `AnimLayerClass` 타입이 Object Reference · 리그 변수 `Alpha` 기본값이 0 · `bUseFootIK` 가 꺼짐 — 이 순서로 본다 |
| 컴파일 오류 — 스켈레톤이 맞지 않는다 | 1) ③ 에서 다른 스켈레톤을 골랐다 |

### P5. 검증 · 튜닝 (반나절) ☐

`LVL_JUN_AnimTest` 에 시험 구역을 만든다 ([A000030-plan](A000030_locomotion_warping_compare_plan.md) P1 과 같은 레벨).

> **2026-12-18 — 시험 계단을 놓았다.** 아웃라이너 폴더 `Playground/Stairs`, 액터 33개(`SM_Cube`, 이름 `Stairs_<단 높이>_Up_01` …).
> 단 높이 **15 · 20 · 30cm** 세 줄이 나란히 있고, 줄마다 +X 로 올라가 꼭대기 참(120cm 높이 · 길이 150cm)을 지나 반대편으로 내려간다. 디딤판 깊이 30cm · 폭 200cm.
>
> | 단 높이 | 단 수 | X 범위 | Y 범위 |
> |---------|-------|--------|--------|
> | 15cm | 8 | 740 ~ 1310 | 350 ~ 550 |
> | 20cm | 6 | 800 ~ 1250 | 600 ~ 800 |
> | 30cm | 4 | 860 ~ 1190 | 850 ~ 1050 |
>
> **같은 날 — 1.5배 큰 계단을 더 놓았다.** 폴더 `Playground/Stairs_Large`, 액터 33개(이름 `StairsL_<단 높이>_Up_01` …). 모든 치수가 위의 1.5배다 —
> 디딤판 깊이 45cm · 폭 300cm · 꼭대기 참 180cm 높이 · 길이 225cm.
>
> | 단 높이 | 단 수 | X 범위 | Y 범위 |
> |---------|-------|--------|--------|
> | 22.5cm | 8 | 572.5 ~ 1427.5 | −550 ~ −250 |
> | 30cm | 6 | 662.5 ~ 1337.5 | −870 ~ −570 |
> | 45cm | 4 | 752.5 ~ 1247.5 | −1190 ~ −890 |
>
> 45cm 줄은 `MaxStepHeight`(45)와 같은 높이라 **캐릭터가 못 올라설 수 있다** — 걸어서 확인하지 않았다. 못 오르면 "오를 수 없는 턱" 시험용으로 두거나 `MaxStepHeight` 를 올려서 본다.

| ☐ | 장면 | 기대 (ON) | OFF 일 때 보이는 것 |
|---|------|-----------|---------------------|
| ☐ | 계단 위에 **서 있기** (높이 15 · 20 · 30cm) | 한 발은 위 칸, 한 발은 아래 칸에 닿고 골반이 내려간다 | 한 발이 공중에 뜨거나 계단에 묻힌다 |
| ☐ | 계단 **오르기 · 내리기** (걷기 · 뛰기) | 발이 칸마다 닿고, 캡슐 점프에도 골반이 튀지 않는다 | 발이 칸을 관통 · 몸 전체가 칸마다 툭툭 |
| ☐ | 경사 10 · 20 · 30° 에 서 있기 | 발바닥이 경사와 평행, 30° 이상은 각 제한 | 발끝 또는 뒤꿈치가 떠 있음 |
| ☐ | 턱 가장자리에 한 발만 걸치기 | 걸친 발은 턱 위, 다른 발은 아래로 | 한 발이 허공 |
| ☐ | 점프 · 낙하 중 | IK 꺼짐(`FootIKAlpha` → 0), 착지 순간 부드럽게 다시 켜짐 | — |
| ☐ | 공격 몽타주 중 | 몽타주 위에도 발이 바닥에 붙음 | — |
| ☐ | 성능 | `stat anim` 으로 레이어 · Control Rig 비용 확인 | — |

**튜닝 순서** — `FootSoleOffset`(발이 묻히거나 뜸) → `TraceUp/Down`(계단에서 발을 못 찾음) → `MaxPelvisDrop`(무릎이 펴져 다리가 쭉 뻗음) → 보간 속도(튐 / 늦음).

**완료 조건** — 위 표 ON 열 통과 + ON / OFF 를 나란히 찍은 짧은 녹화 (A000030 의 비교 장치 사용).

---

## 3. 다음 아바타

새 아바타 `X` 는 템플릿 · ALI · `BP_JUN_CharacterBase` 를 고치지 않는다.

1. P0 · P1 을 그 아바타 스켈레톤으로 다시 한다 (체인 이름 · 축 · 발바닥 높이 · `ik_foot_*`).
2. `CR_Vivian_FootIK` 를 복제해 `CR_X_FootIK` — **본 이름 변수만** 바꾼다 (그래서 그래프에서 본 이름을 리그 변수로 빼 둔다).
3. `ABP_X_Layers` 를 만들고 `BP_X` 의 `AnimLayerClass` 에 지정.

> 같은 체인 이름 규칙의 스켈레톤이 여럿이면 Control Rig 하나를 공유할 수도 있지만, 지금은 아바타마다 스켈레톤이 다를 가능성이 높다는 [A000010-plan](A000010_template_anim_blueprint_plan.md) 결정 ① 을 따른다.

---

## 4. 위험 · 미확인 사항

| 위험 | 영향 | 대응 |
|------|------|------|
| 가중치가 있는 체인이 `Left_*` 가 아님 (MMD 보조 본 구조) | IK 를 걸어도 메시가 안 움직임 | P0 첫 항목. 체인 이름을 변수로 빼 두었으므로 바꾸기만 하면 된다 |
| `AnkleAux_*` 가 무릎의 자식 (발목 회전을 안 따라감) | 경사에서 발목을 돌리면 발목 둘레 스킨이 어긋나 보일 수 있다 | P5 경사 장면에서 확인. 어긋나면 Control Rig 에서 `AnkleAux_*` 에 발목 회전의 일부를 나눠 준다 |
| `ToeTipIK_*` 를 `ik_foot_*` 대신 IK 목표로 지정 | 지금은 기준 포즈 위치에 멈춰 있는 본이라 발이 그 자리로 끌려간다 | 8.2 — 쓰려면 먼저 발끝을 따라가게 만든다 |
| 가상 본을 Control Rig / Warping 이 못 읽음 | P1 A안 불가 | B안 (메시 `_v002` + 실제 IK 본) |
| 계단에서 캡슐이 한 프레임에 올라섬 | 골반 · 발이 튐 | 보간(P3-5). 그래도 남으면 캐릭터 BP 에서 메시 Z 를 따로 보간하는 방법 검토 |
| 트레이스가 캐릭터 자신 · 다른 캐릭터를 맞음 | 발이 남의 몸 위에 올라감 | 트레이스 채널 · 무시 목록 확인. 비교용 쌍둥이 캐릭터(A000030)끼리도 서로 무시 |
| Control Rig 트레이스 노드의 좌표계 · 이름 (5.8) | 바닥을 엉뚱한 곳에서 찾음 | 2026-12-17 엔진 소스로 확인 — 리그 공간 입력 · 출력 ("P3 풀이"). PIE 에서의 실제 동작은 P5 |
| 5.8 의 새 Control Rig 에셋(`ControlRigRuntimeAsset`)을 `unreal-mcp` Control Rig 툴이 읽지 못함 | `CR_Vivian_FootIK` 그래프를 MCP 로 점검 · 피드백할 수 없다 | **저장한** `.uasset` 에서 핀 값과 연결 목록을 읽을 수 있다(2026-12-17, B000100-review). 그래프 스크린샷도 도움이 된다 |
| 이 계획서의 UE 동작 서술 중 에디터에서 직접 확인하지 않은 것 | — | `unreal-mcp` 가 연결되면 P0 항목을 MCP 로 점검 |

---

## 5. 본 대응표 (P0 에서 채움)

| 역할 | 마네킹 이름 (참고) | Vivian (후보 → P0 확정) |
|------|--------------------|--------------------------|
| 루트 | `root` | `Armature` (마야 원본 확인 2026-12-16, 에디터 ☐) |
| 골반 | `pelvis` | `Hips` ☐ |
| 허벅지 L / R | `thigh_l` / `thigh_r` | `Left_leg` / `Right_leg` (가중치 확인 2026-12-16. `Leg2_*` 는 보조 본) |
| 무릎 L / R | `calf_l` / `calf_r` | `Left_knee` / `Right_knee` ☐ |
| 발목 L / R (IK 체인 끝) | `foot_l` / `foot_r` | `Left_ankle` / `Right_ankle` ☐ |
| 발끝 L / R | `ball_l` / `ball_r` | `Left_toe` / `Right_toe` ☐ |
| 발 IK 본 L / R | `ik_foot_l` / `ik_foot_r` | 없음 → P1 (A안: 가상 본) |
| 발끝 목표 L / R | (마네킹에는 없음) | `ToeTipIK_L` / `ToeTipIK_R` — 1단계에서는 쓰지 않음 (8장) |

---

## 6. 커리큘럼 연결

`JUN_Study/Graphics/005200` 커리큘럼의 IK 모듈 실습이다. 이 계획의 산출물:
**계단 · 경사 ON / OFF 비교 영상**, 골반 보정 공식(`P = min(dZ_L, dZ_R, 0)`)과 보간이 왜 필요한지의 설명, Control Rig 그래프 스크린샷.
원리는 `JUN_Study/Graphics/005300` (FABRIK · Leg IK · Control Rig IK 노드)에 있다.

## 7. 이후 선택 과제

1. **Full Body IK** 로 골반 · 두 발을 한 번에 풀기 — Two-Bone IK 판과 같은 장면에서 비교.
2. 엔진 내장 **`Foot Placement` 노드**(Animation Warping 플러그인)와 비교 — 직접 만든 Control Rig 와 무엇이 다른가.
3. 발끝(`Left_toe`) 보정 — 계단 모서리 걸침. `ToeTipIK_*` 를 발끝 쪽 목표로 쓰는 방법은 8.3 용도 1.

---

## 8. `ToeTipIK_L` · `ToeTipIK_R` — 무엇이고, 어디에 쓸 수 있나 (2026-12-16)

**질문**

> 지금 vivian 아바타에는 발 끝에 위치한 ToeTipIK_L, ToeTipIK_R 본이 있어. … ik 를 위해 이 ik_foot_l · ik_foot_r 두 본만 필요하다면 ToeTipIK_L, ToeTipIK_R 은 어떤 용도로 쓸 수 있는지 정리해줘.

**답 먼저** — 1단계 Foot IK 에는 쓰지 않는다. 지금 상태로는 **아무 정보도 담고 있지 않은 본**이기 때문이다(8.2).
발끝을 따라가게 만들면 **"발의 두 번째 접지점"** 으로 쓸 수 있고, 가장 값어치가 있는 곳은 7장 3번의 발끝 보정이다(8.3).

### 8.1 조사 결과

`C:\JUN\A000010_PortFolio\A000020_Vivian\A000020_RIG\0010_vivian_rig_04.mb` 를 `mayapy` 로 읽기 전용으로 열어 읽었고, 언리얼 쪽은 `SK_Vivian_v001` 을 `unreal-mcp` 로 읽었다.

| 항목 | `ToeTipIK_L` (오른쪽도 대칭) | 비교: `Left_toe` | 비교: `ik_foot_l` (만들 것) |
|------|------------------------------|-------------------|------------------------------|
| 부모 | **`Armature` (루트)** — 마야 · 언리얼 모두 | `Left_ankle` | 루트 |
| 자식 | 없음 | 없음 | 없음 |
| 기준 포즈 위치 | **`Left_toe` 와 정확히 같은 자리** — 바닥에서 4.9cm, 발목보다 앞 5.2cm · 아래 12.0cm | (같음) | `Left_ankle` 자리 (바닥에서 17.0cm) |
| 스킨 가중치 | **없음** (스킨 클러스터의 인플루언스가 아님) | 정점 240개 | 없음 |
| 들어오는 연결 (컨스트레인 · IK) | **없음** | 컨트롤 리그가 구동 | 발목을 따라가게 만든다 |
| 이 본을 쓰는 것 | **없음** — 씬에 IK 핸들이 없고 다른 노드로 나가는 연결도 없다 | — | Warping · Control Rig |

- 컨트롤 리그 파일(`1010_vivian_ctl_08.mb`)에서도 `ToeTipIK_*` 에는 컨스트레인이 없다. `Left_toe` · `Left_ankle` 은 `parentConstraint` 로 구동된다.
  즉 **애니메이션을 만들 때 이 본에는 키가 들어가지 않는다.**
- 같은 처지의 본이 손에도 있다 — `HandTipIK_L` · `HandTipIK_R` (루트의 자식, 가중치 · 연결 없음).
- 이름과 구조로 보아 MMD 계열 원본의 **"발끝 IK" 목표 본**이 남은 것으로 보인다(추정). 원래는 다리 IK 가 발목을 놓은 뒤,
  발목 → 발끝 체인을 이 목표로 한 번 더 풀어 **발의 방향을 정하는** 용도다. 그 IK 설정은 이 파일에 남아 있지 않고 목표 본만 있다.

### 8.2 지금 상태로는 왜 못 쓰나

- **멈춰 있다.** 루트의 자식이고 키가 없으므로, 다리가 어떻게 움직이든 루트 기준 **기준 포즈 자리(발끝이 서 있던 곳)** 에 그대로 있다.
  이 본을 IK 목표로 지정하면 발이 매 프레임 그 자리로 끌려간다.
- **자리가 발목이 아니다.** 엔진의 Stride Warping · Leg IK 는 "IK 발 본 = 발목(FK 발 본)의 목표" 로 가정한다.
  `ToeTipIK_*` 는 발끝 관절 자리라서, 발끝을 따라가게 만들어도 `ik_foot_*` 를 **대신하지는 못한다** (발목과의 오프셋이 발 각도에 따라 변한다).
- 그래서 `ik_foot_*` 는 계획대로 따로 만든다 (P1 A안 — 가상 본).

### 8.3 발끝을 따라가게 만든 뒤의 용도

| # | 용도 | 무엇을 얻나 | 값어치 |
|---|------|-------------|--------|
| 1 | **발끝 쪽 접지 목표 (두 번째 트레이스 점)** — 7장 3번 | 지금 설계는 발마다 발목 한 점에서 트레이스하고 발 기울기를 **바닥 법선**으로 정한다. 발끝에서 한 번 더 트레이스하면 기울기를 **두 점의 높이 차**로 정할 수 있다. 계단 모서리에 뒤꿈치만 올라가고 발끝이 허공에 뜨는 경우, 법선은 "평평하다" 고 답하지만 두 점은 "발끝이 내려가야 한다" 고 답한다. Vivian 은 굽이 높아 발목과 발끝의 높이 차가 12cm 라서 이 차이가 눈에 띈다 | **높음** — 이 본의 원래 용도(발 방향 목표)와 같다 |
| 2 | **발 접지 판정 · 미끄러짐 측정** | 루트 기준 발끝 위치가 본 하나로 나온다. 프레임 사이 이동량이 0 에 가까우면 "딛고 있다" 이다. [A000030-plan](A000030_locomotion_warping_compare_plan.md) 의 ON / OFF 비교에서 발끝의 월드 위치를 그려 **미끄러진 거리**를 숫자로 볼 수 있다 | 중간 — `Left_toe` 의 컴포넌트 공간 위치로도 같은 값을 구할 수 있다. 본으로 있으면 디버그 표시 · 커브 베이크가 쉽다 |
| 3 | **발 고정 (Foot Lock)** | 딛는 순간의 발끝 월드 위치를 저장해 두고 떼기 전까지 그 자리에 붙인다(회전 · 정지 때 발이 도는 것 방지). 목표를 담을 본이 이미 있다 | 중간 — Foot IK 가 끝난 뒤의 과제 |
| 4 | **Stride Warping 이 발끝도 같이 옮기게** | 보폭을 줄이거나 늘릴 때 발목 목표와 발끝 목표를 같은 비율로 옮기면 용도 1 의 두 점이 Warping 뒤에도 맞는다 | 낮음 — 용도 1 을 하게 될 때만 |
| 5 | 발소리 · 먼지 이펙트의 기준점 | 발끝 위치에서 트레이스 · 스폰 | 낮음 — `Left_toe` 에 소켓을 달면 된다 |

**따라가게 만드는 세 가지 방법** (용도 1 ~ 4 의 전제)

| 방법 | 어떻게 | 장점 | 단점 |
|------|--------|------|------|
| **a. Control Rig 안에서** | `CR_Vivian_FootIK` 의 Forwards Solve 맨 앞에서 `ToeTipIK_L` 의 글로벌 트랜스폼 ← `Left_toe` 의 글로벌 트랜스폼 | 에셋 · 애니메이션을 고치지 않는다. 바로 해 볼 수 있다 | 그 Control Rig 안에서만 맞는다. 앞단(Warping)은 여전히 멈춘 본을 본다 |
| b. 언리얼 Animation Modifier | 엔진의 **Copy Bones** 모디파이어(`AnimationModifierLibrary` 플러그인 — 5.8 소스에 `CopyBonesModifier` 있음)로 시퀀스마다 `Left_toe` → `ToeTipIK_L` 을 복사해 키로 굽는다 | 마야 재작업 없음. 모든 노드가 맞는 값을 본다 | 시퀀스를 새로 임포트할 때마다 다시 적용. 5.8 에서 직접 돌려 보지는 않았다 |
| c. 마야에서 굽기 | 컨트롤 리그에서 `ToeTipIK_L` 을 `Left_toe` 에 `parentConstraint` → 익스포트 때 함께 베이크 | 원본부터 맞다. `ik_foot_*` 를 실제 본으로 만들 때(P1 B안)와 같은 흐름 | 이미 만든 애니메이션을 전부 다시 익스포트. `1010_vivian_ctl_08.mb` 는 아직 `0010_vivian_rig_03.mb` 를 참조한다(거기서는 `ToeTipIK_*` 의 부모 · 위치가 다르다) — 참조를 먼저 맞춰야 한다 |

### 8.4 결정

| 시점 | `ToeTipIK_*` |
|------|--------------|
| **1단계 (P0 ~ P5)** | **쓰지 않고 그대로 둔다.** IK 목표는 `ik_foot_*` 하나(발목). 발 기울기는 바닥 법선 |
| P5 에서 "계단 모서리에 발끝이 뜬다 · 묻힌다" 가 보이면 | 용도 1 — 방법 **a** 로 시작 (Control Rig 안에서 `Left_toe` 를 복사 → 발끝 위치에서 트레이스 → 두 점의 높이 차로 발목 피치). 효과가 확인되면 b 또는 c 로 옮길지 정한다 |
| A000030 비교 장치를 만들 때 | 용도 2 — 미끄러짐 측정에 쓸지 그때 정한다 |

- **지우지 않는다.** 가중치가 없어 스킨에는 영향이 없고, 지우려면 스켈레톤 구조가 바뀌어 메시 재임포트가 필요하다. 본 2개의 비용은 무시할 수 있다.
- `HandTipIK_*` 는 이 계획의 범위 밖이다. 같은 방식으로 **손 IK 목표**(벽 짚기 · 무기 양손 잡기)에 쓸 수 있다는 것만 적어 둔다.
- **확인하지 못한 것** — 언리얼에 들어온 애니메이션 시퀀스 안에서 `ToeTipIK_*` 트랙이 실제로 멈춰 있는지는 직접 읽지 못했다(마야 쪽에 컨스트레인이 없다는 것에서 추론).
  스켈레톤 트리에서 `ToeTipIK_L` 을 선택하고 걷기 애니메이션을 재생해 본이 발을 안 따라가는지 한 번 본다.
