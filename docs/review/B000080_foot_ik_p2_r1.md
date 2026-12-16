---
id: B000080-review
title: A000020-plan P2 피드백 1회차 — LL_SkeletalControls 레이어 자리 · FootIKAlpha 계산
type: review
status: 완료
created: 2026-12-16
updated: 2026-12-16
target: A000020-plan
phase: [P2]
round: 1
tags: [unreal, foot-ik, anim-blueprint, anim-layer, thread-safe, review, mcp]
---

# B000080 — A000020-plan P2 피드백 1회차 (LL_SkeletalControls 레이어 자리 · FootIKAlpha 계산)

> **상태** 완료 (고칠 것 2개 반영 확인 — 2026-12-16 재확인. 실행 중의 값은 아직 PIE 로 보지 않았다)
> **대상** [A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) P2 의 1 ~ 4번째 줄 · "P2 풀이" 1) ~ 3) · **작업** 사용자, 에디터 · **피드백** 2026-12-16
> **이전 회차** 없음 (A000020-plan 의 첫 피드백)

---

## 0. 요청

> A000020_foot_ik_control_rig_plan 작업을 이제 진행하고 있어. 계획서의 P2 의 2) 인 "Blueprint Thread Safe Update Animation 함수에 노드 추가" 까지 작업을 했어. 작업 진행에 관련된 리뷰 문서를 작성해

## 1. 진단

**어떤 상황인가** — 요청한 2) 는 **계획과 같은 모양으로 맞게 만들어졌다.** 그보다 앞 단계(ALI 레이어 · 템플릿의 구현 · AnimGraph 끝단)와
뒤 단계인 3) (레이어 노드 핀에 `FootIKAlpha` 연결)까지 이미 되어 있어서, P2 표의 **첫 네 줄이 사실상 끝난 상태**다.
어긋난 것은 하나다 — 스위치 `bUseFootIK` 의 기본값이 계획(true)과 달리 **false** 라서, 지금 그대로면 `FootIKAlpha` 가 항상 0 이다.

**근거** — 열려 있는 에디터에 `unreal-mcp` 로 연결해 읽은 것:
- `ABP_Template_Humanoid` 의 변수 목록 · 범주 · 클래스 기본값(`bUseFootIK` · `FootIKBlendSpeed` · `FootIKAlpha`)
- `BlueprintThreadSafeUpdateAnimation` 함수 그래프 (DSL), AnimGraph 노드 6개의 핀 연결
- 템플릿의 `LL_SkeletalControls` 그래프, `ALI_Humanoid_Layers` 의 `LL_SkeletalControls` 그래프 (입력 핀 목록)
- 두 에셋의 미저장 여부, `ALI_Humanoid_Layers` 를 참조하는 에셋, 이름에 `Layers` 가 든 에셋 검색
- 에디터 로그의 컴파일 · 저장 기록 (16:24 ~ 16:41)
- 컴파일 — 읽는 도중 `compile_blueprint` 를 **한 번 실행했다**(16:41:30). 오류 · 경고 로그 없음. 그래프 · 값은 고치지 않았고 저장도 하지 않았다.

**확인하지 못한 것**
- **실행 중의 값.** PIE 를 돌리지 않았다. "점프하면 0 으로, 착지하면 1 로" 는 그래프 모양으로 판단한 것이다.
- 세 변수의 **Instance Editable** 여부 (읽는 도구가 없다).
- `ABP_Template_Humanoid` 가 **지금 미저장(dirty)** 으로 읽히는데, 마지막 저장(16:34:21) 뒤 사용자의 컴파일 때문인지 내가 실행한 컴파일 때문인지 가르지 못했다.
- `ABP_Vivian` (자식)이 `bUseFootIK` 를 따로 덮어썼는지는 읽지 않았다. 덮어쓰지 않았으면 부모 기본값을 그대로 따른다.

## 2. 피드백

### 2.1 맞게 한 것

**요청한 부분 — "P2 풀이" 2) 함수 노드**

읽은 그래프(실행 순서대로):

```
Set Velocity ← Property Access
Set GroundSpeed ← VectorLengthXY(Velocity)
Set bShouldMove ← (GroundSpeed > 3) AND (VectorLengthSquared(Property Access) > 0)
Set bIsFalling ← Property Access
Set FootIKAlpha ← FInterp To Constant(
                      Current      = Get FootIKAlpha,
                      Target       = Select Float(A = 1.0, B = 0.0, Pick A = (NOT bIsFalling) AND bUseFootIK),
                      Delta Time   = Get DeltaTime,
                      Interp Speed = Get FootIKBlendSpeed)
```

| 계획 (풀이 2) | 읽은 것 | |
|---------------|---------|---|
| ① `NOT bIsFalling` | `Set bIsFalling` 노드의 **출력 핀**에서 바로 `NOT` | ✅ `Get bIsFalling` 을 따로 두지 않아도 같은 값이다. 방금 쓴 값을 읽으므로 한 프레임 늦지도 않는다 |
| ② `AND bUseFootIK` | ✅ | ✅ |
| ③ `Select Float` — `A` 1.0 · `B` 0.0 · `Pick A` ← ② | A = 1.0, B = 0.0 | ✅ A · B 가 뒤바뀌지 않았다 |
| ④ `FInterp To Constant` — Current · Target · Delta Time · Interp Speed | 네 핀 모두 계획대로 | ✅ `FInterp To` 가 아니라 `Constant` 판이다 |
| ⑤ `Set FootIKAlpha`, 실행 핀은 `Set bIsFalling` **뒤** | 함수의 마지막 노드 | ✅ |
| 컴파일 | 오류 · 경고 로그 없음 (16:41:30) | ✅ Thread Safe 경고 없음 |

- **`Delta Time` 에서 한 번 막혔다가 스스로 풀었다.** 로그에 16:30:21 컴파일 오류가 남아 있다 —
  *"'Context' in action 'GetDeltaTime' must have an input wired into it"*. 검색으로 나오는 **`Get Delta Time`(Context 핀이 있는 노드)** 을 썼던 흔적이다.
  지금은 함수 입력 `DeltaTime` 을 읽는 노드로 바뀌어 있어 맞다. 계획서 설명이 "보라색 시작 노드의 출력 핀" 이라고만 적혀 있어 헷갈릴 만했다 —
  **계획의 빈틈**이라 계획서 풀이 2) 에 그 오류 문구와 구분법을 더했다.

**1) 변수**

| 계획 | 읽은 값 | |
|------|---------|---|
| `bUseFootIK` — Bool · `Features` · 기본값 **true** | Bool · `Features` · 기본값 **false** | 범주 ✅ · 기본값은 고칠 것 1 |
| `FootIKBlendSpeed` — Float · `Features` · 8 | `Features` · 8 | ✅ |
| `FootIKAlpha` — Float · `State` · 0 | `State` · 0 | ✅ |

**요청보다 더 나간 부분 — P2 표 1 ~ 3번째 줄 · 풀이 3)**

| 계획 | 읽은 것 | |
|------|---------|---|
| `ALI_Humanoid_Layers` 에 `LL_SkeletalControls`, 입력 `FootIKAlpha`(Float) · `bUseStrideWarping` · `bUseOrientationWarping`(Bool) · `StrideScale` · `LocomotionAngle`(Float) | 레이어 1개, 포즈 입력 + 그 다섯 개가 이름 · 타입 · 순서 그대로 | ✅ |
| 템플릿이 ALI 를 구현, 기본 구현은 통과 | 템플릿에 `LL_SkeletalControls` 그래프가 있고 `Input Pose → Output Pose` 로 바로 이어짐 | ✅ |
| AnimGraph 끝단 `… → Slot → [LL_SkeletalControls] → Inertialization → Output` | `LocomotionSM → Slot'DefaultSlot' → LL_SkeletalControls → Inertialization → Output Pose` | ✅ 순서가 맞다 |
| 풀이 3) 레이어 노드의 `FootIKAlpha` 핀 ← 변수 `FootIKAlpha` | `Get FootIKAlpha` 가 핀에 연결됨 | ✅ |

- **계획서의 미확인 두 가지가 이것으로 확인됐다** — "ALI 레이어에 입력 핀을 둘 수 있다" · "템플릿 애님 블푸가 ALI 를 구현할 수 있다" 는 5.8.4 에서 **된다.**
  레이어 입력이 Linked Anim Layer 노드에 핀으로 나온다. 대안(레이어 애님 블푸가 소유 캐릭터에서 직접 읽기)은 쓰지 않아도 된다. 계획서의 "확인 수준" 메모를 고쳤다.
- 레이어 노드의 나머지 네 핀(`bUseStrideWarping` 등)은 비어 있다(기본값 false · 0). [A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 에서 채울 자리이므로 지금은 정상이다.
- `ALI_Humanoid_Layers` 를 참조하는 에셋은 `ABP_Template_Humanoid` 하나다. `ABP_Vivian_Layers` 는 아직 없다(P2 다섯째 줄).

### 2.2 고칠 것

1. ✅ **`bUseFootIK` 의 기본값이 false 다 — true 로 바꾼다.**
   - 지금 그래프에서 목표값은 `(NOT bIsFalling) AND bUseFootIK` 이다. 스위치가 꺼져 있으면 땅 위에서도 목표가 0 이라 **`FootIKAlpha` 가 0 에서 움직이지 않는다.**
   - 아직은 이 값을 쓰는 곳이 없어(Control Rig 는 P3 · P4) 겉으로 드러나지 않는다. 그대로 P4 까지 가면 **"Control Rig 를 연결했는데 아무 일도 안 일어난다"** 로 나타나고, 그때는 원인을 Control Rig 쪽에서 찾게 된다.
   - 블루프린트의 Bool 변수는 만들면 false 로 시작한다. 계획서 표의 "기본값 true" 를 따로 넣어야 한다.
   - 고치는 방법: `ABP_Template_Humanoid` → My Blueprint 에서 `bUseFootIK` 선택 → Details 맨 아래 **Default Value** 체크 (칸이 안 보이면 먼저 Compile) → Compile.
   - 계획서 풀이의 확인표 둘째 줄("서 있을 때 1.0")이 이 항목의 확인이다.

2. ✅ **`ABP_Template_Humanoid` 가 미저장 상태다 — 저장한다.** 1번을 고친 뒤 Compile → Save 한 번이면 된다.

### 2.3 개선 제안 (급하지 않음)

- **`Get bIsFalling` 을 따로 두지 않은 것은 그대로 둬도 된다.** `Set` 노드의 출력 핀을 쓰는 지금 모양이 노드가 하나 적다. 나중에 `Set bIsFalling` 의 위치를 옮기더라도 선이 따라가므로 순서가 틀어질 일이 없다.
- **노드 묶기** — 함수가 길어지는 중이다([A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 이 여기에 `DisplacementSinceLastUpdate` 등을 더한다). `FootIKAlpha` 계산 다섯 노드에 코멘트 박스("Foot IK Alpha")를 씌워 두면 찾기 쉽다.
- **Instance Editable** — `bUseFootIK` · `FootIKBlendSpeed` 는 자식 애님 블푸의 Class Defaults 에서 바꿀 수 있으면 충분하다. 꺼져 있어도 막히는 것은 없다.

### 2.4 질문과 답

이번 요청에는 질문이 없었다.

## 3. 다음 작업 순서

1. `bUseFootIK` 기본값 true (고칠 것 1) → Compile → **Save** (고칠 것 2).
2. 풀이의 **확인하는 법** 표 1 ~ 3번째 줄 — PIE 에서 애님 블푸 디버그 대상을 캐릭터로 잡고 `FootIKAlpha` 를 본다. 서 있을 때 1.0, 점프하면 약 0.1초에 0.0, 착지하면 다시 1.0.
   디버그 대상은 `ABP_Vivian` 을 열어서 잡는다(실행되는 것은 자식이다).
3. P2 다섯째 줄 — `ABP_Vivian_Layers` 생성 (`000010_Vivian/Blueprint/`, 스켈레톤 `SKEL_Vivian_v001`, `ALI_Humanoid_Layers` 구현, 레이어는 우선 통과).
4. P2 여섯째 줄 — `BP_JUN_CharacterBase` 에 `AnimLayerClass` 변수 + BeginPlay 의 `Link Anim Class Layers`. 지금 변수는 `WalkSpeed` · `RunSpeed` · `AttackMontage` 셋뿐이다.
5. P2 완료 조건 — 레이어가 빈(통과) 상태로 연결돼도 A000010-plan P6 검증표가 그대로 통과하는지.

P0 · P1 (본 대응표 · `ik_foot_*` 가상 본)은 P3 를 시작하기 전에만 끝나면 된다. P2 는 본 이름에 묶이지 않으므로 지금 순서로 먼저 해도 문제없다.

## 4. 반영 결과

| # | 항목 | 결과 | 확인 회차 |
|---|------|------|-----------|
| 1 | `bUseFootIK` 기본값 true | ✅ 템플릿 기본값 true. 자식 `ABP_Vivian` 도 true 로 읽힌다 | 2026-12-16 재확인 (`unreal-mcp`, 새 회차 없음) |
| 2 | `ABP_Template_Humanoid` 저장 | ✅ 16:46:31 저장, 미저장 아님. 함수 그래프는 1회차와 같다 | 2026-12-16 재확인 |
