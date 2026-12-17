---
id: B000090-review
title: A000020-plan P2 · P3 · P4 피드백 1회차 — ABP_Vivian_Layers 가 템플릿의 자식 · AnimLayerClass 타입
type: review
status: 완료
created: 2026-12-17
updated: 2026-12-17
target: A000020-plan
phase: [P2, P3, P4]
round: 1
tags: [unreal, foot-ik, control-rig, anim-blueprint, anim-layer, review, mcp]
---

# B000090 — A000020-plan P2 · P3 · P4 피드백 1회차 (`ABP_Vivian_Layers` 가 템플릿의 자식 · `AnimLayerClass` 타입)

> **상태** 완료 (고칠 것 4개 반영 확인 — 2026-12-17 재확인, 맨 아래 "재확인". PIE 화면은 직접 보지 못했다)
> **대상** [A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) P2 의 5 · 6번째 줄 · "P3 풀이" A ~ C · P4 첫째 줄 · **작업** 사용자, 에디터 · **피드백** 2026-12-17
> **이전 회차** [B000080-review](B000080_foot_ik_p2_r1.md) (P2 의 1 ~ 4번째 줄, 완료) · **다음 회차** [B000100-review](B000100_foot_ik_p3_r2.md) (P3 — 무릎 꺾임 · `Start.Z`)

---

## 0. 요청

> A000020_foot_ik_control_rig_plan 계획서대로 작업을 진행중이야. "P3 풀이" 의 "확인 (가짜 값으로)" 단계 전까지 하고 이제 "확인 (가짜 값으로)" 작업을 통해 일단 디버깅을 하고싶었어. "P2. 레이어 구조" 의 표에 체크 안 된 마지막 두 항목 또한 하려고 했어.
> 이 상태에서 "P4. 레이어에 연결 (반나절)" 안내를 통해 연결을 해서 디버깅 결과를 보고싶었어. 근데
> "ABP_Vivian_Layers 의 LL_SkeletalControls: Input Pose → (A000030 의 Warping 자리) → Control Rig(CR_Vivian_FootIK) → Output"
> 이 단계를 어떻게 해야하는지 잘 모르겠어.
> 내가 작업한 내용중에 틀린 내용이 있는지 알려주고 리뷰문서를 작성해. 그리고 위 단계를 어떻게 해야하는지 자세히 알려줘

## 1. 진단

**어떤 상황인가** — P4 에서 막힌 이유는 사용법을 몰라서가 아니라 **`ABP_Vivian_Layers` 가 `ABP_Template_Humanoid` 의 자식 애님 블푸로 만들어져 있어서**다.
자식 애님 블푸는 AnimGraph 를 고칠 수 없으므로(부모 것을 그대로 쓴다) `LL_SkeletalControls` 레이어 그래프를 **열 곳이 없다.**
레이어 애님 블푸는 템플릿의 자식이 아니라 **스켈레톤을 직접 고른 독립 애님 블푸**여야 한다.
그 밖에 연결 쪽에 고칠 것이 둘 더 있다 — `AnimLayerClass` 변수의 타입, 그리고 `BP_Vivian` 에 값이 비어 있는 것.
Control Rig 쪽은 저장된 에셋에서 읽힌 범위 안에서는 풀이 A ~ C 와 같은 노드들이 있다.

**그리고 한 가지** — "가짜 값으로 확인" 은 **P4 를 연결하지 않아도 할 수 있다.** Control Rig 에디터에서 컴파일하면 그 창의 프리뷰 뷰포트에 바로 보인다(2.4 답 1).

**근거**

- `unreal-mcp` 로 열려 있는 에디터에서 읽은 것
  - `ABP_Vivian_Layers` 의 부모 클래스 = `ABP_Template_Humanoid_C`, 그래프 목록 = `EventGraph` 하나, 이벤트 그래프는 빈 `Event Blueprint Update Animation` 뿐
  - `BP_JUN_CharacterBase` 의 변수 목록(`AnimLayerClass` 추가됨), `BeginPlay` 그래프의 노드 · 핀 타입
  - `BP_JUN_CharacterBase` · `BP_Vivian` 클래스 기본값의 `AnimLayerClass` = 둘 다 `None`
  - 미저장 여부 — `ABP_Vivian_Layers` · `BP_JUN_CharacterBase` 미저장, `CR_Vivian_FootIK` 저장됨
- 디스크 — `ABP_Vivian_Layers.uasset` 파일이 **아직 없다**(한 번도 저장되지 않았다). `CR_Vivian_FootIK.uasset` 은 16:42 저장
- `CR_Vivian_FootIK.uasset` 안의 **문자열**(노드 종류 · 변수 이름 · 본 이름)을 뽑아 본 것 — 그래프를 읽는 도구가 없어서 쓴 차선책이다(아래)
- 5.8 엔진 소스 `AnimNode_ControlRig.h` — Control Rig 애님 노드의 `Alpha` 는 **기본으로 핀이 보이는** 속성이다

**확인하지 못한 것**

- **`CR_Vivian_FootIK` 의 선 연결과 핀 값.** 5.8 의 새 에셋 클래스(`ControlRigRuntimeAsset`)는 `unreal-mcp` Control Rig 툴이 받지 않는다. 파일 문자열로는 "어떤 노드 · 변수가 있다" 까지만 알 수 있고,
  **무엇이 무엇에 이어졌는지 · `Primary Axis` 같은 값이 얼마인지는 알 수 없다.** 2.1 의 Control Rig 항목은 전부 이 수준의 확인이다.
- 실행 결과. PIE 를 돌리지 않았다.
- `ABP_Vivian_Layers` 를 만들 때 고른 것이 무엇이었는지(템플릿의 자식 만들기였는지, 부모 클래스를 템플릿으로 골랐는지)는 결과에서 거꾸로 짐작한 것이다.

## 2. 피드백

### 2.1 맞게 한 것

**P2 여섯째 줄 — `BP_JUN_CharacterBase`**

| 계획 | 읽은 것 | |
|------|---------|---|
| 변수 `AnimLayerClass` 추가 | 있다 | ✅ 이름 (타입은 고칠 것 2) |
| BeginPlay → `Mesh.Link Anim Class Layers(AnimLayerClass)` | `BeginPlay → Set Max Walk Speed → Link Anim Class Layers`, `Target` ← `Mesh` | ✅ 노드 · 대상 · 실행 순서가 맞다 |

- 기존 `Set Max Walk Speed` **뒤에** 실행 선을 이어 붙였다 — 기존 동작을 건드리지 않았다.

**P3 풀이 A ~ C — `CR_Vivian_FootIK`** (파일 문자열 수준의 확인)

| 풀이 | 파일에서 보인 것 | |
|------|------------------|---|
| A. 변수 | `Alpha` · `TraceUp` · `TraceDown` · `TraceRadius` · `FootSoleOffset` · `MaxPelvisDrop` · `MaxFootAngle` · `FootInterpSpeed` · `PelvisInterpSpeed` · `bDebugDraw` + 내부용 `AnkleAnim_L` · `AnkleAnim_R` | ✅ 12개 이름이 전부 있다 |
| A. 계층 | `Hips` · `Left_leg` · `Left_knee` · `Left_ankle` · 오른쪽, `AnkleAux_*` 등 | ✅ 계층이 들어와 있다 (출처 `SKEL_Vivian_v001`) |
| B. ① ~ ④ | `Get Transform` · 변수 Set 노드 · `Sphere Trace By Trace Channel` · `Draw Line` | ✅ 노드가 있다 |
| C. ⑤ ~ ⑦ | `If` (Float) · `Add` (Vector) · `Basic IK` | ✅ 노드가 있다 |
| 이벤트 | `Forwards Solve` | ✅ |

- **보이지 않는 것 하나** — `TraceDown` 의 부호를 뒤집는 **`Negate`** 노드의 흔적이 파일에 없다. 2.3 첫 항목에서 확인을 부탁한다.

### 2.2 고칠 것

급한 순서다. 1번이 P4 에서 막힌 직접 원인이다.

1. ☐ **`ABP_Vivian_Layers` 가 템플릿의 자식이다 — 지우고 독립 애님 블푸로 다시 만든다.**
   - **문제** — 부모 클래스가 `ABP_Template_Humanoid` 다. 자식 애님 블푸에는 AnimGraph · 레이어 그래프가 없다(그래프 목록에 `EventGraph` 하나뿐). 그래서 Control Rig 노드를 놓을 곳이 없다.
   - **이유** — 자식 애님 블푸는 부모의 그래프를 **그대로 쓰고 애니메이션 에셋만 바꿔 끼우는** 것이다(`ABP_Vivian` 이 그 용도다).
     레이어 애님 블푸는 반대로 **그래프를 직접 그리는** 것이라 부모가 템플릿이면 안 된다. 게다가 템플릿의 자식은 템플릿의 상태기계 · 변수 · Thread Safe Update 를 통째로 물려받아,
     레이어 하나를 구현하려고 캐릭터 애님 블푸 한 벌을 더 돌리는 셈이 된다.
   - **계획의 빈틈** — 계획서 P2 다섯째 줄은 *"스켈레톤 `SKEL_Vivian_v001`, `ALI_Humanoid_Layers` 구현"* 이라고만 적었다. "템플릿의 자식이 아니다" · "부모 클래스는 `AnimInstance`" 가 빠져 있었다.
     `ABP_Vivian` 을 템플릿의 자식으로 만든 직후라 같은 방식으로 만드는 것이 자연스러웠다. 계획서에 **"P4 풀이"** 를 더하고 그 줄을 고쳤다.
   - **고칠 방법** — 아직 저장된 적이 없으므로 콘텐츠 브라우저에서 지우면 끝이다(참조하는 에셋도 없다). 새로 만드는 순서는 계획서 "P4 풀이" 1) ~ 2).

2. ☐ **`AnimLayerClass` 의 타입이 Object Reference 다 — Class Reference 로 바꾼다.**
   - **문제** — 변수 타입이 `Anim Instance` **Object Reference** 이고, `Link Anim Class Layers` 의 `In Class`(클래스를 받는다)에 맞추려고 사이에 `Get Class` 를 끼워 놓았다.
   - **이유** — Object Reference 는 "이미 만들어진 인스턴스 하나" 를 가리킨다. 클래스 기본값에서 **애님 블푸 에셋을 고를 수 없어서** `BP_Vivian` 이 `ABP_Vivian_Layers` 를 지정할 방법이 없다.
     지금 그래프는 늘 `None` → `Get Class(None)` → 빈 클래스가 되어 **아무것도 연결하지 않는다**(오류도 나지 않는다).
   - **고칠 방법** — `BP_JUN_CharacterBase` → 변수 `AnimLayerClass` 선택 → Details 의 **Variable Type** → `Anim Instance` 에 마우스를 올리고 **Class Reference**(보라색) 선택.
     그래프에서 `Get Class` 노드를 지우고 `Get AnimLayerClass` 를 `In Class` 에 **직접** 잇는다. **Instance Editable** 을 켠다(계획).

3. ☐ **"값이 있을 때만" 이 빠져 있다 — `Is Valid Class` 로 가른다.**
   - 계획은 *"`Link Anim Class Layers(AnimLayerClass)` (값이 있을 때만)"* 이다. 레이어 클래스를 지정하지 않은 아바타는 템플릿의 통과 구현을 그대로 써야 한다.
   - **고칠 방법** — `Get AnimLayerClass` → **Is Valid Class** → **Branch** → `True` 에 `Link Anim Class Layers`. (`Set Max Walk Speed` → `Branch` → `Link …`)

4. ☐ **`BP_Vivian` 의 `AnimLayerClass` 가 비어 있다 — `ABP_Vivian_Layers` 를 지정한다.** 1 · 2번을 고친 뒤에야 고를 수 있다.
   `BP_Vivian` → Class Defaults → `AnimLayerClass` = `ABP_Vivian_Layers`. `BP_JUN_CharacterBase` 쪽 기본값은 **None 으로 둔다**(베이스는 Vivian 을 모른다).

- **저장** — `BP_JUN_CharacterBase` 가 미저장이다. 2 ~ 3번을 고친 뒤 Compile → Save.

### 2.3 개선 제안

- **`Negate` 확인** — `Sphere Trace` 의 `End.Z` 에 `TraceDown`(60)이 **부호 그대로** 들어가 있으면 트레이스가 Z = 50 에서 Z = 60 으로, 즉 **위로** 10cm 만 쏜다. 바닥을 절대 못 맞혀 보정량이 늘 0 이다.
  `TraceDown` → **Negate** → `End.Z` 인지 본다. (`Draw Line` 의 `B.Z` 도 같은 값을 받아야 선이 발 아래로 그려진다.) 가짜 값 확인에는 영향이 없고, PIE 에서 실제 바닥을 찾을 때 드러난다.
- **리그 변수 `Alpha` 의 기본값을 1 로** — Float 변수는 0 으로 시작한다. 0 이면 `Basic IK` 의 `Weight` 가 0 이라 가짜 값을 넣어도 프리뷰가 안 변한다(풀이 C 확인표의 "아무 변화 없음").
- **`Basic IK` 가 지금 왼쪽 하나다** — 정상이다(오른발은 D 단계). 다만 P4 까지 연결해 PIE 로 보면 **왼다리만** 바뀐다는 것을 알고 본다.
- **Control Rig 피드백을 받을 때는 그래프 스크린샷을 함께** — 선 연결과 핀 값은 지금 도구로 읽을 수 없다.

### 2.4 질문과 답

**1. 가짜 값 확인을 하려면 P4 까지 연결해야 하나**

아니다. **Control Rig 에디터 안에서 끝난다.**

1. `CR_Vivian_FootIK` 를 연다. 가운데 뷰포트에 `SK_Vivian_v001` 이 기준 포즈로 서 있다.
2. 풀이 C 의 ⑥ `Add` 노드에서 `B.Z` 에 이어진 선을 **Alt + 클릭**으로 끊고 칸에 **10** 을 넣는다.
3. 변수 `Alpha` 의 기본값이 1 인지 확인하고 **Compile**.
4. 뷰포트에서 왼발이 10cm 올라가고 무릎이 앞으로 굽는지 본다. 안 맞으면 풀이 C 의 확인표대로 축 · 폴 벡터를 고친다.
5. 확인이 끝나면 10 을 지우고 ⑤ `If` 의 결과를 다시 잇는다.

이 순서가 P4 보다 **먼저**인 이유 — PIE 까지 가면 레이어 연결 · `FootIKAlpha` · 트레이스가 한꺼번에 끼어들어, 안 움직일 때 원인이 다섯 군데로 늘어난다.
에디터 프리뷰에서는 `Basic IK` 의 축 값 하나만 본다.

**2. "Input Pose → (A000030 의 Warping 자리) → Control Rig(CR_Vivian_FootIK) → Output" 은 어떻게 하나**

괄호 안은 **지금은 아무것도 놓지 않는 자리**다([A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 에서 Stride · Orientation Warping 노드가 들어올 곳이라는 표시).
지금 할 일은 레이어 그래프에 **노드 하나**를 놓고 선 세 개를 잇는 것이다 — `Input Pose → Control Rig → Output Pose`, 그리고 `FootIKAlpha → Alpha`.
그 전에 고칠 것 1번(레이어 애님 블푸를 다시 만들기)이 먼저다. 클릭 순서는 계획서 **"P4 풀이"** 에 적었다.

**3. (계획서 정정) `FootIKAlpha` 는 어느 `Alpha` 에 잇나**

오늘 오전에 쓴 "P3 풀이" 끝의 표는 *"리그 변수 `Alpha` 를 핀으로 꺼내 잇는다"* 고 했다. **이것을 뒤집는다** — Control Rig 애님 노드에는 **자체 `Alpha` 핀이 기본으로 나와 있다**(엔진 소스 확인).
거기에 리그 변수 `Alpha` 까지 핀으로 꺼내면 같은 이름의 핀이 둘이 된다. `FootIKAlpha` 는 **노드 자체의 `Alpha` 핀**에 잇고, 리그 변수 `Alpha` 는 핀으로 꺼내지 않고 1 로 둔다
(Control Rig 에디터 프리뷰에서 켜고 끄는 용도로만 쓴다). 계획서의 그 표와 P4 둘째 줄을 고쳤다.

## 3. 다음 작업 순서

1. **Control Rig 에디터에서 가짜 값 확인** (2.4 답 1) — P4 와 무관하게 지금 바로 할 수 있다. `Alpha` 기본값 1, `Negate` 확인(2.3)도 이때.
2. `ABP_Vivian_Layers` 삭제 → 독립 애님 블푸로 다시 만들기 (고칠 것 1, "P4 풀이" 1) ~ 2)).
3. `LL_SkeletalControls` 에 Control Rig 노드 연결 ("P4 풀이" 3)) → Compile → Save.
4. `BP_JUN_CharacterBase` — `AnimLayerClass` 타입 · `Get Class` 제거 · `Is Valid Class` (고칠 것 2 · 3) → Compile → Save.
5. `BP_Vivian` — `AnimLayerClass` = `ABP_Vivian_Layers` (고칠 것 4) → Save.
6. PIE — "P4 풀이" 5) 의 확인표. 가짜 값 10 을 넣은 채로 돌리면 걷는 중에도 왼발이 10cm 떠 있어야 한다(연결이 됐다는 증거). 확인 뒤 가짜 값을 뺀다.
7. 풀이 D (오른발 · 골반 · 보간) 로 넘어간다.

## 4. 반영 결과

| # | 항목 | 결과 | 확인 회차 |
|---|------|------|-----------|
| 1 | `ABP_Vivian_Layers` 를 독립 애님 블푸(부모 `AnimInstance`, 스켈레톤 `SKEL_Vivian_v001`, `ALI_Humanoid_Layers` 구현)로 다시 만들기 | ✅ 부모 = `AnimInstance`. 그래프 목록에 `AnimGraph` · `EventGraph` · **`LL_SkeletalControls`** 가 있다. 17:37 저장 | 2026-12-17 재확인 (`unreal-mcp`, 새 회차 없음) |
| 2 | `AnimLayerClass` 타입 Class Reference · `Get Class` 제거 · Instance Editable | ✅ `Get Class` 가 없어지고 `Get AnimLayerClass` 가 `In Class` 에 직접 이어져 있다. `BP_Vivian` 에서 클래스를 고를 수 있었으므로 타입도 맞다. Instance Editable 은 읽는 도구가 없어 미확인(막히는 것은 없다) | 2026-12-17 재확인 |
| 3 | `Is Valid Class` → `Branch` | ✅ `Set Max Walk Speed → Branch(Is Valid Class) → True: Link Anim Class Layers` | 2026-12-17 재확인 |
| 4 | `BP_Vivian` 의 `AnimLayerClass` = `ABP_Vivian_Layers` | ✅ `BP_Vivian` = `ABP_Vivian_Layers_C`, 베이스 `BP_JUN_CharacterBase` = None (계획대로) | 2026-12-17 재확인 |
| — | (제안) `TraceDown` → `Negate` | ✅ 저장된 에셋에 `Negate` (Float) 노드가 생겼다. 무엇에 이어졌는지는 읽지 못함 | 2026-12-17 재확인 (에셋 문자열) |
| — | (제안) 리그 변수 `Alpha` 기본값 1 | 미확인 — 변수 기본값을 읽는 방법이 없다. PIE 에서 왼발이 올라갔다면 1 이다 | |

### 재확인 (2026-12-17, 같은 날) — P4 연결까지

요청: *"… '가짜 값 10 을 넣은 채로 돌리면 걷는 중에도 왼발이 10cm 떠 있어야 한다' 까지 진행을 했어. Negate 로 TraceDown 값 또한 - 로 만들었어. 상태를 확인하고 문서를 업데이트 해"*

**고칠 것 4개가 전부 반영됐고, P4 의 연결도 계획과 같다.** 새 회차를 만들 만한 문제가 없어 이 문서를 `완료` 로 닫는다.

`ABP_Vivian_Layers` 의 `LL_SkeletalControls` 그래프 (`unreal-mcp` 로 읽음)

| "P4 풀이" 3) | 읽은 것 | |
|--------------|---------|---|
| Control Rig 노드, 리그 = `CR_Vivian_FootIK` | 노드 1개, 리그 에셋 = `CR_Vivian_FootIK` (5.8 의 새 방식 — 클래스가 아니라 **에셋** 칸에 들어 있다) | ✅ |
| `Input Pose` → `Source` | 연결됨 | ✅ |
| Control Rig → `Output Pose.Result` | 연결됨 | ✅ |
| `Input Pose.FootIKAlpha` → `Alpha` | 연결됨. `Alpha Input Type` = Float, Scale 1 · Bias 0 (값이 그대로 들어간다) | ✅ |
| 나머지 입력 4개 | 비어 있음 | ✅ (A000030 의 자리) |

- 노드의 `Input Mapping` · `Output Mapping` 이 비어 있다 — 리그 변수를 핀으로 꺼내지 않았다는 뜻이고, 계획(리그 변수 `Alpha` 는 꺼내지 않는다)과 같다.
- `FootIKAlpha`(Double) → `Alpha`(Float) 는 타입이 달라도 자동 변환되어 이어진다. 고칠 것이 아니다.
- 저장 — `ABP_Vivian_Layers` · `BP_JUN_CharacterBase` · `BP_Vivian` · `CR_Vivian_FootIK` · `ABP_Template_Humanoid` 모두 미저장 아님.
- 에디터 로그 — 17:30 · 17:37 에 PIE 가 두 번 돌았고, 그 앞뒤 `ABP_Vivian_Layers` 컴파일에 오류 · 경고 기록이 없다.

**확인하지 못한 것**

- **PIE 화면.** 왼발이 실제로 10cm 떠 있었는지는 내가 본 것이 아니다 — 그래프 연결과 로그로는 "그렇게 보여야 하는 상태" 까지만 말할 수 있다.
- `CR_Vivian_FootIK` 안의 선 연결 · 핀 값(1회차와 같은 한계). `Negate` 가 `End.Z` 와 `Draw Line` 의 `B.Z` 양쪽에 이어졌는지, 가짜 값 10 이 아직 들어 있는지.
  에셋의 마지막 저장(17:39)이 마지막 PIE(17:37)보다 뒤라서, 그 사이에 고친 것은 **아직 PIE 로 돌려 보지 않은 상태**일 수 있다.

**다음** — 3장 6번의 뒷부분부터.

1. 가짜 값 10 을 빼고 ⑤ `If` 의 결과를 ⑥ `Add` 의 `B.Z` 에 다시 잇는다 → 평지 PIE 에서 포즈가 연결 전과 같은지(dZ = 0).
2. `bDebugDraw` 를 켜고 PIE — 발 아래로 선이 그려지는지. `Negate` 가 제대로 이어졌는지 여기서 드러난다. (Control Rig 의 디버그 선이 PIE 에서 보이는지는 확인하지 못했다. 안 보이면 Control Rig 에디터 프리뷰에서 본다.)
3. 턱이나 계단에 왼발만 올려 본다 — 왼발이 턱 높이만큼 올라가면 트레이스 → `If` → `Basic IK` 가 이어진 것이다. 오른발 · 골반은 아직 안 움직이는 것이 정상.
4. "P3 풀이" D (오른발 · 골반 · 보간).
