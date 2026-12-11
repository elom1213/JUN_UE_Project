---
id: A000020-plan
title: 발 · 지면 정렬 Control Rig (Foot IK) 작업 계획서
type: plan
status: 계획
created: 2026-12-11
updated: 2026-12-11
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
| ☐ | Control Rig 의 **트레이스 노드** 이름 · 좌표계 (`Sphere Trace By Trace Channel` 계열, 입력이 리그 공간인지 월드 공간인지) | 트레이스 좌표계를 잘못 넣으면 바닥을 엉뚱한 곳에서 찾는다 | 5.8 에디터에서 노드를 직접 확인하고 이 칸에 기록 — **이 계획서 작성 시점에는 미확인** |
| ☐ | Control Rig **계층 가져오기에 가상 본(VB)이 포함되는지** | P1 A안이 이것에 걸려 있다 | P1 B안 |

**완료 조건** — 5장 "본 대응표" 의 모든 칸이 채워진다.

### P1. 발 IK 본 `ik_foot_l` · `ik_foot_r` 마련 ☐

애니메이션이 정한 발 위치를 **루트 기준으로** 들고 있는 본. Vivian 스켈레톤에는 아직 없다(`ToeTipIK_*` 는 발끝 보조 본으로, 용도가 다르다).

| 안 | 방법 | 장점 | 단점 |
|----|------|------|------|
| **A. 가상 본 (Virtual Bone)** | 스켈레톤 에디터에서 루트 → `Left_ankle` 로 가상 본 추가, 이름 `VB ik_foot_l` | 재임포트 · 애니메이션 재작업 없음. 애니메이션을 샘플링할 때 자동으로 발목을 따라간다 | Control Rig · Warping 노드가 가상 본을 받는지 P0 에서 확인 필요. 마야 쪽에는 없는 본 |
| **B. 실제 본 (메시 `_v002`)** | 마야에서 `root` 아래 `ik_foot_root` → `ik_foot_l` · `ik_foot_r` 추가, 애니메이션 베이크 때 발목에 붙여 함께 베이크 | 마네킹과 같은 구조라 엔진 기능 · 예제가 그대로 맞는다. 루트 본 추가(A000010 P0)와 **한 번의 재임포트로** 끝난다 | 메시 재임포트 + 이후 모든 애니메이션에 IK 본 키 필요 |

> **추천** — A000010 P0 에서 **루트 본이 없다**고 나오면 어차피 `_v002` 를 만들어야 하므로 **B안**으로 한 번에 처리한다.
> 루트 본이 이미 있으면 **A안**으로 시작하고, P0 의 가상 본 확인이 실패할 때만 B안으로 간다.

### P2. 레이어 구조 — 템플릿에 자리, 아바타에 구현 (반나절) ☐

[A000030-plan](A000030_locomotion_warping_compare_plan.md) 의 Warping 도 같은 레이어를 쓰므로 **여기서 한 번** 만든다.

| ☐ | 작업 |
|---|------|
| ☐ | `ALI_Humanoid_Layers` 에 레이어 **`LL_SkeletalControls`** 추가 — 입력 포즈 하나를 받아 포즈 하나를 돌려주는 "필터" 레이어. 입력 핀: `FootIKAlpha`(Float) · `bUseStrideWarping` · `bUseOrientationWarping`(Bool) · `StrideScale` · `LocomotionAngle`(Float) |
| ☐ | `ABP_Template_Humanoid` 가 이 ALI 를 **구현**(Class Settings → Interfaces) — 기본 구현은 **입력 포즈를 그대로 통과**. 아무 레이어도 연결되지 않은 아바타도 정상 동작 |
| ☐ | 템플릿 AnimGraph 끝단: `… → Slot → [LL_SkeletalControls] → Inertialization → Output` — 몽타주(공격) 위에도 발 IK 가 걸린다 |
| ☐ | 템플릿 Thread Safe Update 에서 입력 핀 값 계산 — `FootIKAlpha` = (`bUseFootIK` AND NOT `bIsFalling`) 을 0 ↔ 1 로 보간 |
| ☐ | `ABP_Vivian_Layers` 생성 — 위치 `000010_Vivian/Blueprint/`, 스켈레톤 `SKEL_Vivian_v001`, `ALI_Humanoid_Layers` 구현, `LL_SkeletalControls` 안에 Control Rig 노드(P3) |
| ☐ | `BP_JUN_CharacterBase` 에 변수 `AnimLayerClass`(Anim Instance 클래스, Instance Editable) + BeginPlay → `Mesh.Link Anim Class Layers(AnimLayerClass)` (값이 있을 때만). `BP_Vivian` 이 `ABP_Vivian_Layers` 를 채운다 |

> **확인 수준** — "ALI 레이어에 입력 핀을 둘 수 있다" · "템플릿 애님 블푸가 ALI 를 구현할 수 있다" 는 UE5 레이어 기능 설명을 근거로 한 것이고 **5.8 에디터에서 직접 확인하지 않았다.**
> 안 되면: 입력 핀 대신 레이어 애님 블푸가 `Get Owning Actor` → `BP_JUN_CharacterBase` 의 플래그를 직접 읽는다(위쪽 Cast — 허용).

**완료 조건** — `ABP_Vivian_Layers` 의 레이어가 비어 있는(통과) 상태로 연결돼도 P6 (A000010) 검증표가 그대로 통과한다.

### P3. `CR_Vivian_FootIK` 만들기 (1~2일) ☐

위치 `000010_Vivian/Rig/`, 계층은 `SK_Vivian_v001` 에서 가져온다.

**변수 (애님 그래프 핀으로 노출)**

| 이름 | 타입 | 시작값 | 설명 |
|------|------|--------|------|
| `Alpha` | Float | 1 | 전체 강도. 0 이면 입력 포즈 그대로 (비교 스위치 OFF) |
| `TraceUp` | Float | 50 | 발 위 몇 cm 에서 트레이스를 시작할지 (계단 한 칸보다 크게) |
| `TraceDown` | Float | 60 | 캡슐 바닥 아래로 몇 cm 까지 찾을지 (`MaxStepHeight` 45 + 여유) |
| `TraceRadius` | Float | 4 | 구 트레이스 반지름 — 계단 모서리에서 선 트레이스보다 덜 떨린다 |
| `FootSoleOffset` | Float | (P0 값) | 발목 ~ 발바닥 높이 |
| `MaxPelvisDrop` | Float | 40 | 골반을 최대 몇 cm 내릴지 |
| `MaxFootAngle` | Float | 30 | 바닥 법선에 맞출 최대 각(도) |
| `FootInterpSpeed` · `PelvisInterpSpeed` | Float | 15 · 8 | 보간 속도. 골반을 더 느리게 — 몸이 출렁이지 않게 |
| `bDebugDraw` | Bool | false | 트레이스 선 · 맞은 점 · 법선 그리기 |

**그래프 (Forwards Solve)** — 발마다 같은 블록을 두 번(L/R) 쓰거나 함수 `SolveFoot` 로 묶는다.

| 순서 | 블록 | 노드 (계열) |
|------|------|-------------|
| 1 | 입력 위치 읽기 | `Get Transform`(`ik_foot_l`, Global) |
| 2 | 트레이스 | 구 트레이스 (Visibility 채널) — 시작 = 발 XY + 캡슐 바닥 Z + `TraceUp`, 끝 = 캡슐 바닥 Z − `TraceDown` |
| 3 | 보정량 | 맞음 → `dZ = Hit.Z + FootSoleOffset − 발 Z`, 안 맞음 → 0. 법선 → `Quat from Two Vectors(Up, Normal)` → 각 `MaxFootAngle` 로 제한 |
| 4 | 골반 | `P = Clamp(min(dZ_L, dZ_R), −MaxPelvisDrop, 0)` |
| 5 | 보간 | 지난 프레임 값(리그 변수)에서 목표로 `Interpolate`/`Spring` — 발 · 골반 따로 |
| 6 | 적용 | `Hips` 를 Z 로 `P` 만큼 이동(Offset Transform) → 발목 목표 = 발 위치 + (0,0,dZ), 회전 = 법선 회전 × 원래 회전 |
| 7 | IK | **Two-Bone IK**(Basic IK): 루트 `Left_leg`, 끝 `Left_ankle`, 폴 벡터 = 무릎 앞쪽(P0 축 정보) |
| 8 | 강도 | 위 결과와 입력 포즈를 `Alpha` 로 블렌드 (또는 각 보정량에 `Alpha` 를 곱한다) |
| 9 | 디버그 | `bDebugDraw` 일 때 선 · 구 · 법선 그리기 |

- 처음에는 **Two-Bone IK 두 번**으로 만든다(예측하기 쉽다). 골반과 두 발을 한꺼번에 푸는 **Full Body IK** 로의 교체는 P5 이후 선택 과제.
- 발끝(`Left_toe`) 보정은 1단계에서 하지 않는다 — 계단 모서리에 발끝이 걸치는 문제는 P5 에서 관찰한 뒤 결정.

**완료 조건** — 컴파일 경고 0, Control Rig 에디터 프리뷰에서 `Alpha` 0 ↔ 1 전환 시 포즈가 바뀐다.

### P4. 레이어에 연결 (반나절) ☐

| ☐ | 작업 |
|---|------|
| ☐ | `ABP_Vivian_Layers` 의 `LL_SkeletalControls`: `Input Pose → (A000030 의 Warping 자리) → Control Rig(CR_Vivian_FootIK) → Output` |
| ☐ | Control Rig 노드 핀 `Alpha` ← 레이어 입력 `FootIKAlpha` |
| ☐ | 계단 · 경사에서 **캡슐 위치가 아니라 메시가** 내려가는지 — Control Rig 는 메시 포즈만 바꾸고 캡슐은 그대로다 |

### P5. 검증 · 튜닝 (반나절) ☐

`LVL_JUN_AnimTest` 에 시험 구역을 만든다 ([A000030-plan](A000030_locomotion_warping_compare_plan.md) P1 과 같은 레벨).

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
| 가상 본을 Control Rig / Warping 이 못 읽음 | P1 A안 불가 | B안 (메시 `_v002` + 실제 IK 본) |
| 계단에서 캡슐이 한 프레임에 올라섬 | 골반 · 발이 튐 | 보간(P3-5). 그래도 남으면 캐릭터 BP 에서 메시 Z 를 따로 보간하는 방법 검토 |
| 트레이스가 캐릭터 자신 · 다른 캐릭터를 맞음 | 발이 남의 몸 위에 올라감 | 트레이스 채널 · 무시 목록 확인. 비교용 쌍둥이 캐릭터(A000030)끼리도 서로 무시 |
| Control Rig 트레이스 노드의 좌표계 · 이름 (5.8) | 바닥을 엉뚱한 곳에서 찾음 | P0 에서 직접 확인 후 이 계획서에 기록 |
| 이 계획서의 UE 동작 서술 중 에디터에서 직접 확인하지 않은 것 | — | `unreal-mcp` 가 연결되면 P0 항목을 MCP 로 점검 |

---

## 5. 본 대응표 (P0 에서 채움)

| 역할 | 마네킹 이름 (참고) | Vivian (후보 → P0 확정) |
|------|--------------------|--------------------------|
| 루트 | `root` | ☐ (`Armature`?) |
| 골반 | `pelvis` | `Hips` ☐ |
| 허벅지 L / R | `thigh_l` / `thigh_r` | `Left_leg` / `Right_leg` ☐ (또는 `Leg2_*`) |
| 무릎 L / R | `calf_l` / `calf_r` | `Left_knee` / `Right_knee` ☐ |
| 발목 L / R (IK 체인 끝) | `foot_l` / `foot_r` | `Left_ankle` / `Right_ankle` ☐ |
| 발끝 L / R | `ball_l` / `ball_r` | `Left_toe` / `Right_toe` ☐ |
| 발 IK 본 L / R | `ik_foot_l` / `ik_foot_r` | 없음 → P1 |

---

## 6. 커리큘럼 연결

`JUN_Study/Graphics/005200` 커리큘럼의 IK 모듈 실습이다. 이 계획의 산출물:
**계단 · 경사 ON / OFF 비교 영상**, 골반 보정 공식(`P = min(dZ_L, dZ_R, 0)`)과 보간이 왜 필요한지의 설명, Control Rig 그래프 스크린샷.
원리는 `JUN_Study/Graphics/005300` (FABRIK · Leg IK · Control Rig IK 노드)에 있다.

## 7. 이후 선택 과제

1. **Full Body IK** 로 골반 · 두 발을 한 번에 풀기 — Two-Bone IK 판과 같은 장면에서 비교.
2. 엔진 내장 **`Foot Placement` 노드**(Animation Warping 플러그인)와 비교 — 직접 만든 Control Rig 와 무엇이 다른가.
3. 발끝(`Left_toe`) 보정 — 계단 모서리 걸침.
