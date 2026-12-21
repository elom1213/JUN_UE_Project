---
id: B000220-review
title: A000030-plan P3 피드백 1회차 — Stride Warping 구현 점검 (계획대로 완성 · 발 IK 스위치 미연결)
type: review
status: 완료
created: 2026-12-21
updated: 2026-12-21
target: A000030-plan
phase: [P3]
round: 1
tags: [unreal, stride-warping, leg-ik, anim-blueprint, thread-safe, review]
---

# B000220 — A000030-plan P3 피드백 1회차 (Stride Warping 구현 점검)

> **상태** 완료 (2026-12-21, 2.2 · 2.3 모두 반영 확인 — 4장)
> **대상** [A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) P3 · "P3 풀이" A ~ F · **작업** 사용자, 에디터 · **피드백** 2026-12-21
> **이전 회차** 없음 (P3 첫 회차. 1.3 은 [B000210-review](B000210_warping_compare_p1-3_r6.md) 까지)

> [!warning] 정정 (2026-12-21, 같은 날)
> 처음 쓴 판에는 **"C-1 ⑧ 의 AND 에 NOT `bIsFalling` · NOT `Is Slot Active` 가 빠졌다"** 는 고칠 것이 있었다. **틀린 진단이었다.**
> AND 노드에는 핀 4개가 모두 연결돼 있다. `read_graph_dsl` 이 핀을 더한 AND 노드를 **A · B 두 핀만 보여 주는데**, 그 출력을 노드 정보로 다시 확인하지 않고 믿었다.
> 사용자가 지적해 `get_node_infos` 로 핀 연결을 하나씩 따라가 바로잡았다. 이 문서의 다른 항목은 모두 노드 정보 · 속성값으로 다시 확인했다.

---

## 0. 요청

> A000030_locomotion_warping_compare_plan 의 "P3 풀이" 의 "F. 확인" 까지 작업을 했어. 중간중간에 문서에 적혀있지만 하지 않은 작업도 있긴 해. 하지만 Stride Warping 기능을 구현하고 두 아바타를 통해 기능을 ON OFF 한 상태에서 육안으로 비교하는 작업까지 마쳤어. 문서와 내 작업을 비교해서 지금까지 작업중 빠진작업이 있는지, 개선할 점이 있는지 리뷰 문서를 작성해

정정 요청:

> AND 에 조건 2개가 빠졌다고 네가 방금 리뷰를 했어. 근데 ABP_Template_Humanoid 의 ThreadSafe 함수에는 4개의 조건이 모두 꽂혀있는 거 같아. 다시 진단해

## 1. 진단

**Stride Warping 은 계획서 A ~ F 대로 만들어졌다.** 템플릿 계산 → 레이어 핀 → Stride Warping → Leg IK 로 값이 흐르고, 켜는 조건 4개, 노드 설정, 레벨의 ON / OFF 지정이 모두 맞다.
빠진 것은 P3 밖의 선행 작업 하나 — **`bFootIK` 스위치 연결**(A000020 "스위치 연결" ②)이다. 그래서 F 에서 의도한 "발 IK 를 끄고 SW 만 본다" 와 달리 **발 IK 는 두 아바타 모두 켜져 있었다.** 둘이 같으므로 이번 SW 비교 결과는 유효하다.

**근거** — `unreal-mcp` 로 에셋을 읽었다 (2026-12-21).

- `ABP_Template_Humanoid`: 변수 목록과 기본값, `Blueprint Thread Safe Update Animation` 의 Set 노드 실행 순서와 AND 노드의 핀 4개 연결(`get_node_infos`), `EventGraph`, AnimGraph 의 레이어 노드 핀 연결, `Move` 상태의 블렌드스페이스 노드
- `ABP_Vivian_Layers` → `LL_SkeletalControls`: Stride Warping · Leg IK 노드의 설정값과 핀 연결
- `ABP_Vivian` · `BP_Vivian` 의 Class Defaults, `BS_Vivian_Loco_WalkRun` 의 축 · 샘플
- `LVL_JUN_AnimTest` 의 `BP_Vivian_C_1`(조작) · `BP_Vivian_C_2`(거울) 값

**확인하지 못한 것**

- PIE 를 돌리지 않았다.
- Property Access 노드의 경로 문자열은 MCP 로 읽히지 않는다. ON / OFF 가 눈으로 다르게 보였으므로 `Character` → `AnimFeatures` → `bStrideWarping` 으로 이어졌다고 본다.
- 콘솔 `a.AnimNode.StrideWarping.Debug 1` 확인(F 표 다섯째 줄)과 "서기 · 점프 · 공격" 확인(F 표 마지막 줄)을 했는지는 모른다.

## 2. 피드백

### 2.1 맞게 한 것

| 계획서 | 지금 상태 | |
|------|------|---|
| A. 속도 숫자 | 블렌드스페이스 축 최댓값 : **578**<br>Run 샘플 : **578**<br>`BP_Vivian` `RunSpeed` : **578**<br>`WalkSpeed` : **294** (176 시험 뒤 되돌림) | ✅ |
| B. 템플릿 변수 5개 | `WalkAnimSpeed` · `RunAnimSpeed` (기본값 0) · `MoveAnimSpeed` · `StrideScale` (기본값 **1**) · `bUseStrideWarping` 모두 있음 | ✅ |
| B. 자식 값 | `ABP_Vivian` 의 `WalkAnimSpeed` : **294**<br>`RunAnimSpeed` : **578** | ✅ |
| C-0. `Character` 타입 | `Event Blueprint Initialize Animation` → `Cast To BP_JUN_CharacterBase` → `Set Character` · `Set MovementComponent` | ✅ |
| C-1. ① ~ ⑤ | `Clamp(GroundSpeed, WalkAnimSpeed, RunAnimSpeed)` → `Set MoveAnimSpeed`, `Safe Divide` → `Clamp(0.5, 1.5)` → `Set StrideScale`. `Set FootIKAlpha` 뒤에 이어짐 | ✅ |
| C-1. ⑥ ~ ⑨ | AND (핀 4개)<br>A : Property Access (`bStrideWarping`)<br>B : `bShouldMove`<br>C : NOT `bIsFalling`<br>D : NOT `Is Slot Active` (`Slot Node Name` : `DefaultSlot`)<br>→ `Set bUseStrideWarping` (실행 선의 맨 끝) | ✅ |
| D. AnimGraph | `Move` 블렌드스페이스 X ← `MoveAnimSpeed`. 레이어 노드의 `bUseStrideWarping` · `StrideScale` 핀 ← 같은 이름 변수 | ✅ |
| E. Stride Warping | `Mode` : Manual<br>`Stride Direction` : **(0, 1, 0)** (핀으로 꺼내 값 지정)<br>`Pelvis Bone` : `Hips`<br>`IK Foot Root Bone` : `Armature`<br>`Foot Definitions` : 양발 3개 본 모두 지정<br>`Alpha Input Type` : Bool ← `bUseStrideWarping`<br>`Alpha Bool Blend` : 0.15 / 0.15 | ✅ |
| E. Leg IK | 위치 : Stride Warping 과 `Component To Local` 사이<br>`Legs Definition` : 양발, `Num Bones In Limb` : 2, `Foot Bone Forward Axis` : X<br>Alpha ← `bUseStrideWarping` | ✅ (blend 는 2.3 ①) |
| F. 레벨 | 조작 `BP_Vivian_C_1` : `bStrideWarping` ✅ · `bFootIK` ✗<br>거울 `BP_Vivian_C_2` : 전부 ✗ · `MirrorPawns` 비움 | ✅ |

- `Foot Definitions` · `Legs Definition` 이 오른발 → 왼발 순서인 것은 계획서(왼발 → 오른발)와 다르지만 **순서는 결과에 영향이 없다.**
- `Stride Direction` 을 핀으로 꺼내 둔 것도 괜찮다. Details 의 원래 칸에는 (1, 0, 0) 이 남아 있지만 **핀 값이 이긴다.** 헷갈리면 핀을 다시 숨기고 Details 칸에 (0, 1, 0) 을 넣어도 같다.

### 2.2 고칠 것

**① `bFootIK` 스위치가 아직 연결되지 않았다 — 레벨에서 꺼도 발 IK 는 두 아바타 모두 켜져 있다**

- **문제** — `Set FootIKAlpha` 의 조건이 템플릿 변수 `bUseFootIK` 를 읽는데, 그 변수를 `AnimFeatures.bFootIK` 로 Set 하는 노드가 없다. `Blueprint Thread Safe Update Animation` 의 실행 선은 `Set Velocity` → `Set GroundSpeed` → `Set bShouldMove` → `Set bIsFalling` → `Set FootIKAlpha` → `Set MoveAnimSpeed` → `Set StrideScale` → `Set bUseStrideWarping` 이고, `EventGraph` 에도 없다. `ABP_Vivian` 의 `bUseFootIK` 기본값이 **true** 라 발 IK 가 켜져 있다.
- **이유** — 계획서 F 첫 문단이 이 상황을 미리 적어 두었다([A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) "스위치 연결" ② 가 먼저 필요).
- **이번 비교에 끼친 영향은 작다** — 두 아바타 모두 똑같이 켜져 있어서 차이는 여전히 Stride Warping 하나다. 다만 "SW 만 본다" 는 F 의 전제와 다르고, Foot IK 를 ON / OFF 로 비교할 때(P6 녹화) 반드시 필요하다.
- **고칠 방법** — 실행 선에서 `Set bIsFalling` 과 `Set FootIKAlpha` 사이에 `Set bUseFootIK` 를 넣고, 입력 ← Property Access `Character` → `AnimFeatures` → `bFootIK`. C-0 을 해 두었으므로 목록에 바로 나온다. `Set FootIKAlpha` 보다 **앞**이어야 같은 프레임의 값을 쓴다.

### 2.3 개선 제안

**① Leg IK 의 `Alpha Bool Blend` 도 0.15 로** (계획서 E 의 Leg IK 표 셋째 줄)

- 지금 Leg IK 는 0 / 0 이고 Stride Warping 은 0.15 / 0.15 다. 걷기 → 멈춤처럼 스위치가 꺼질 때 Leg IK 는 **바로 꺼지고** Stride Warping 은 0.15초 동안 남는다.
- 그 사이 Stride Warping 은 허벅지를 돌려 놓았는데(`bCompensateIKUsingFKThighRotation` 이 켜져 있음) 무릎을 굽혀 줄 Leg IK 가 없다 → 멈추는 순간 발이 잠깐 바닥에 묻히거나 뜰 수 있다.
- 둘이 같은 스위치를 쓰므로 blend 시간도 같게 둔다.

**② `Move` 상태의 남은 `Get GroundSpeed` 노드를 지운다**

- D 에서 X 입력을 `MoveAnimSpeed` 로 바꾸고, 예전 `Get GroundSpeed` 노드가 연결 없이 남아 있다. 동작에는 영향이 없다. 나중에 그래프를 읽을 때 헷갈리지 않게 지운다.

**③ (선택) 속도가 갑자기 바뀔 때 `StrideScale` 을 부드럽게**

- 스틱을 놓거나 스프린트를 켜고 끌 때 `StrideScale` 이 한 프레임에 바뀐다. 보폭이 튀어 보이면 Stride Warping 노드의 `Stride Scale Modifier` 를 쓴다.
  - `Interp Result` : ✅
  - `Interp Speed Increasing` : 10 (기본값)
  - `Interp Speed Decreasing` : 10 (기본값)
- 지금 눈에 띄지 않으면 하지 않아도 된다. 출시 게임에서도 흔히 쓰는 설정이고, 노드 안에서 처리하므로 비용은 무시할 수준이다.

**④ 계획서 P3 표의 체크 표시**

- P3 표(작업 5줄)는 아직 모두 ☐ 다. 첫 줄 ~ 넷째 줄은 ✅, 다섯째 줄(비교)은 `[` · `]` 키 없이 숫자를 바꿔 본 것이므로 ◐ 로 표시하면 상태가 정확하다.

### 2.4 질문과 답

- **문서에 적혀 있지만 안 한 작업 중 꼭 해야 하는 것은?** — P3 안에서는 없다. 2.2 ① 은 A000020 의 선행 작업이고, Foot IK 비교 전에만 하면 된다.
- **안 해도 되는 것은?** — `Foot Definitions` 순서, `Stride Direction` 을 핀으로 둔 것은 그대로 둬도 된다(2.1 아래). `[` · `]` 속도 배율 키는 1.2 에서 만든다(계획서 F 아래).

## 3. 다음 작업 순서

1. 2.3 ① · ② — Leg IK blend 0.15, 남은 노드 정리.
2. F 표 마지막 줄 — **W 를 누른 채** 점프 · 공격해서 ON 도 OFF 와 같은 포즈인지 본다 (켜는 조건 C · D 가 제 역할을 하는지 확인).
3. 2.2 ① — `bFootIK` 스위치 연결 (Foot IK 비교 전에).
4. (선택) 콘솔 `a.AnimNode.StrideWarping.Debug 1` 로 F 표 다섯째 줄 확인, 2.3 ③.
5. 계획서 P3 표 체크 → P4(Distance Matching).

## 4. 반영 결과

| 항목 | 상태 | 확인 회차 |
|------|------|-----------|
| 2.2 ① — `Set bUseFootIK` ← `AnimFeatures.bFootIK` | ✅ 실행 선 `Set bIsFalling` → **`Set bUseFootIK`** → `Set FootIKAlpha`, 입력 ← Property Access | 2026-12-21 (`unreal-mcp`) |
| 2.3 ① — Leg IK `Alpha Bool Blend` 0.15 | ✅ `Blend In Time` : 0.15<br>`Blend Out Time` : 0.15 | 2026-12-21 (`unreal-mcp`) |
| 2.3 ② — `Move` 상태의 남은 `Get GroundSpeed` 삭제 | ✅ `Move` 상태의 노드 = 결과 · 블렌드스페이스 · `Get BS_Locomotion` · `Get MoveAnimSpeed` | 2026-12-21 (`unreal-mcp`) |
| 2.3 ③ (선택) — `Stride Scale Modifier` → `Interp Result` | ✅ `Interp Result` : 켬<br>`Interp Speed Increasing` : 10<br>`Interp Speed Decreasing` : 10 | 2026-12-21 (`unreal-mcp`) |

- Property Access 의 경로 문자열은 MCP 로 읽히지 않는다(1장 "확인하지 못한 것"). `bFootIK` 를 가리키는지는 A000020-plan "스위치 연결" 의 확인 표(계단에서 `IK` / `OFF` 비교)로 본다.
- `Set bUseFootIK` 의 자리는 A000020-plan ② 의 "함수 입구 바로 뒤" 가 아니라 `Set FootIKAlpha` 바로 앞이다. 둘 다 `Set FootIKAlpha` 보다 앞이라 **같은 프레임 값을 쓰는 것은 같다.**
