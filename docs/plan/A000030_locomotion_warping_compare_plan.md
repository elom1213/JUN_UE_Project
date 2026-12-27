---
id: A000030-plan
title: Distance Matching · Orientation / Stride Warping ON/OFF 비교 장치 작업 계획서
type: plan
status: 진행
created: 2026-12-11
updated: 2026-12-26
engine: UE 5.8.4
tags: [unreal, distance-matching, stride-warping, orientation-warping, comparison, vivian]
---

# A000030 — Distance Matching · Orientation / Stride Warping ON/OFF 비교 장치 작업 계획서

> **상태** 잠시 멈춤 (P3 Stride Warping 구현까지 · 2026-12-22 부터 [A000070-plan](A000070_stop_transition_foot_lock_plan.md) 먼저) · **생성** 2026-12-11 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행 계획서** [A000010-plan](A000010_template_anim_blueprint_plan.md) (템플릿 · 캐릭터) · [A000020-plan](A000020_foot_ik_control_rig_plan.md) (P1 발 IK 본 · P2 레이어 구조)

---

## 0. 목표 · 결론 먼저

**요청 (2026-12-11)**

> Distance Matching, Orientation/Stride Warping 을 쓴 상태와 안 쓴 상태를 눈으로 비교할 수 있도록 하도록 에셋을 만들고 싶어.
> 쓴것, 안쓴것 두가지의 에셋을 만들어도 좋고 에셋 하나에서 두가지 상태를 비교할 수 있도록 설계해도 돼.

**결론 — 에셋은 하나, 스위치로 켜고 끄며, 레벨에 쌍둥이 둘을 나란히 세운다.**

| 안 | 내용 | 판단 |
|----|------|------|
| ON 용 · OFF 용 애님 블푸를 **따로** | `ABP_Vivian_On` / `ABP_Vivian_Off` | ✗ — 상태기계 · 전이를 두 벌 고쳐야 하고, 조금만 어긋나도 "기능 차이" 가 아니라 "그래프 차이" 를 보게 된다 |
| **하나의 애님 블푸 + 기능별 스위치** | 같은 그래프 안에서 `bUse…` 플래그로 분기 | ✅ — 비교 대상이 **딱 그 기능 하나**로 좁혀진다. 템플릿 하나라는 A000010 구조와도 맞는다 |
| + **쌍둥이 비교** | 같은 입력을 받는 캐릭터 둘(OFF · ON)을 나란히 | ✅ — 한 화면에서 동시에 본다. 녹화 한 번으로 비교 영상이 나온다 |

```
                  같은 입력 (WASD · Sprint · Jump)
        ┌──────────────────┴──────────────────┐
   BP_Vivian  [OFF]                      BP_Vivian  [ON]
   AnimFeatures = 전부 끔                AnimFeatures = 전부 켬 (또는 하나만)
   (머리 위 라벨: OFF)                   (머리 위 라벨: DM · SW · OW · IK)
        └──── 같은 ABP_Vivian · 같은 애니메이션 · 같은 캡슐 ────┘
```

**네 가지 기능과 "안 쓰면 보이는 것"**

| 기능                           | 하는 일                                                            | OFF 일 때 눈에 보이는 문제                                | 필요한 애니메이션                                       |
| ---------------------------- | --------------------------------------------------------------- | ------------------------------------------------ | ----------------------------------------------- |
| **Distance Matching** (DM)   | 스타트 · 스톱 애니메이션을 **시간이 아니라 남은 / 지나온 거리**로 재생                     | 멈출 때 발이 미끄러지며 정지 지점을 지나치거나 못 미침, 출발 때 발이 헛돎      | 걷기 · 뛰기 **Start · Stop** (루트모션 + 거리 커브)         |
| **Stride Warping** (SW)      | 실제 이동 속도에 맞게 **보폭**을 늘이고 줄임                                     | 애니메이션 속도와 이동 속도가 다르면 발이 미끄러짐 (빠르면 스케이트, 느리면 문워크) | 지금 있는 Walk · Run Fwd 로 충분                       |
| **Orientation Warping** (OW) | 몸통은 앞을 보고 **하체를 이동 방향으로** 비틂                                    | 대각선 이동을 블렌드스페이스로 섞으면 다리가 엉키거나 미끄러짐               | 방향별 사이클 Fwd · Bwd · Left · Right + **스트레이프 모드** |
| (Foot IK)                    | 발을 바닥에 붙임 — [A000020-plan](A000020_foot_ik_control_rig_plan.md) | 계단 · 경사에서 발이 뜨거나 묻힘                              | —                                               |

> **진행 순서는 "새 애니메이션이 적게 드는 순"** — SW(추가 애니메이션 없음) → DM(스타트 · 스톱 4개) → OW(방향 사이클 + 모드 변경).

---

## 1. 비교 장치 설계

### 1.1 스위치 — `F_JUN_AnimFeatures`

| 필드 | 타입 | 효과 (false 일 때) |
|------|------|--------------------|
| `bDistanceMatching` | Bool | 스타트 · 스톱을 **보통 재생**(시간 기준) |
| `bStrideWarping` | Bool | Stride Warping 노드 Alpha 0 |
| `bOrientationWarping` | Bool | Orientation Warping 노드 Alpha 0 (OFF 비교용 방향 블렌드스페이스로 대체 — P4) |
| `bFootIK` | Bool | `FootIKAlpha` 0 ([A000020-plan](A000020_foot_ik_control_rig_plan.md)) |

- 위치 `000000_Common/Blueprint/F_JUN_AnimFeatures` (Blueprint Struct).
- `BP_JUN_CharacterBase` 의 변수 `AnimFeatures`(Instance Editable) — 레벨에 놓은 캐릭터마다 다르게 줄 수 있다.
- 템플릿은 Thread Safe Update 에서 Property Access 로 읽는다 (`Character` → `AnimFeatures`). 위쪽 Cast 라 의존 방향은 그대로다.

### 1.2 런타임 토글 — `IMC_JUN_Debug`

> **2026-12-26 — 숫자 키 `1` ~ `4` 는 카메라 교체([A000100-plan](A000100_multi_camera_switch_plan.md))가 쓴다.** 그 계획을 함께 쓰면 아래 `1` ~ `6` 은 **Num Pad `1` ~ `6`** 으로 매핑한다.

| 키 | Input Action | 동작 |
|----|--------------|------|
| `1` | `IA_Debug_ToggleDistanceMatching` | 조작 중인 캐릭터의 DM 토글 |
| `2` | `IA_Debug_ToggleStrideWarping` | SW 토글 |
| `3` | `IA_Debug_ToggleOrientationWarping` | OW 토글 |
| `4` | `IA_Debug_ToggleFootIK` | Foot IK 토글 |
| `5` | `IA_Debug_ToggleStrafe` | 이동 방향 회전 ↔ 스트레이프(카메라 방향) 모드 |
| `[` · `]` | `IA_Debug_SpeedScale` | `MaxWalkSpeed` 배율 0.6 ~ 1.4 (SW 시험용) |
| `6` | `IA_Debug_ToggleVectors` | 벡터 디버그 화살표 켜고 끄기 — 조작 캐릭터와 거울 모두 (1.4 풀이) |

- `IMC_JUN_Debug` 는 `BP_JUN_PlayerController` 가 **개발 빌드에서만** 추가한다 (우선순위를 기본 IMC 보다 높게).
- 위치 `000000_Common/Input/` · `Input/Action/`.

### 1.3 쌍둥이 — 같은 입력을 두 캐릭터에

| ☐ | 작업 |
|---|------|
| ☐ | `BP_JUN_CharacterBase` 에 `MirrorPawns`(캐릭터 배열, 레벨에서 지정). 이동 · 점프 · 스프린트 입력을 조작 중인 캐릭터와 **배열의 캐릭터에도 똑같이** 전달 |
| ☐ | 거울 캐릭터는 AI Controller 로 빙의(Auto Possess AI = Placed in World) — 컨트롤러가 있어야 이동 입력이 캐릭터 무브먼트에 들어간다. 스트레이프 모드에서는 컨트롤 회전도 플레이어와 같게 맞춘다 |
| ☐ | 머리 위 라벨(Text Render) — `AnimFeatures` 를 문자열로 (`OFF` / `DM SW OW IK`) |
| ☐ | 두 캐릭터는 옆으로 200cm 떨어뜨리고, 서로 Pawn 충돌 · 발 IK 트레이스를 무시 |

> **확인 수준** — "거울 캐릭터에 같은 입력을 넣으면 같은 궤적이 나온다" 는 같은 캐릭터 무브먼트 설정 · 같은 프레임 입력을 전제로 한 설계다. 실제로 조금씩 어긋나면 **녹화 재생**(Rewind Debugger)으로 하나씩 번갈아 보는 방법으로 보완한다.

#### 1.3 풀이 — 무엇을 어디에 만드나 (2026-12-18)

위 표 네 줄을 풀어 쓴 것이다. **지금 프로젝트의 모양에 맞춰 첫 줄을 고친다** — 표는 "컨트롤러가 입력을 전달" 이라고 썼지만,
이 프로젝트의 입력 이벤트(`IA_Move` · `IA_Jump` · `IA_Sprint` · `IA_Attack_Combo`)는 **`BP_JUN_CharacterBase` 안에** 있다([A000010-plan](A000010_template_anim_blueprint_plan.md) P5-3).
입력 이벤트를 컨트롤러로 옮기지 않고, **캐릭터가 자기 행동을 한 뒤 같은 행동을 거울 캐릭터에게도 시킨다.**

**한 문장으로** — 입력 이벤트가 하던 일을 **"행동 이벤트"** 로 떼어 내고, 조작 중인 캐릭터가 그 행동 이벤트를 **자기 자신과 `MirrorPawns` 의 캐릭터 모두에게** 부른다.

```
[플레이어가 조작하는 BP_Vivian]                                  [거울 BP_Vivian — AI Controller 가 빙의]
 IA_Move  → 방향 계산 → Act_Move(self)  ──┐
 IA_Jump  →             Act_Jump(self)    ├─ For Each (내 MirrorPawns) ─► Act_Move / Act_Jump / …
 IA_Sprint →            Act_SetSprint(self)┘                                              (같은 값으로 호출)
```

**고칠 에셋은 둘** — `BP_JUN_CharacterBase` · 레벨 `LVL_JUN_AnimTest`(놓은 캐릭터의 값). `BP_JUN_PlayerController` 는 쓰지 않는다(2026-12-19 변경, 2)).

##### 1) `BP_JUN_CharacterBase` — 입력과 행동을 나눈다

**(a) 행동 이벤트 만들기** — Event Graph 우클릭 → `Add Custom Event`. 지금 입력 이벤트 뒤에 붙어 있는 노드를 그대로 옮긴다.

| Custom Event | 입력 핀 | 안에 넣을 것 (지금 입력 이벤트 뒤에 있던 노드) |
|--------------|---------|-----------------------------------------------|
| `Act_Move` | `WorldDirection` (Vector) · `Scale` (Float) | `Add Movement Input` (World Direction ← `WorldDirection`, Scale Value ← `Scale`) |
| `Act_Jump` | — | `Jump` |
| `Act_StopJump` | — | `Stop Jumping` |
| `Act_SetSprint` | `bSprint` (Bool) | `Set Max Walk Speed` ← `Select Float`(`bSprint` 이면 `RunSpeed`, 아니면 `WalkSpeed`) |
| `Act_Attack` | — | `Is Valid(AttackMontage)` → `Montage Is Playing` → `Branch` → `Play Montage` (지금 그대로) |

**노드가 두 종류다** (2026-12-19 보강) — `Act_Move` 를 예로.

```
[정의 · 빨간색 · 하나]  Act_Move ─► Add Movement Input   (World Direction ← WorldDirection, Scale Value ← Scale)
[호출 · 파란색 · 여러 개]  IA_Move [Triggered] ─► Act_Move(WorldDirection = Forward, Scale = 입력 Y) ─► Act_Move(WorldDirection = Right, Scale = 입력 X)
```

- 입력 핀은 정의 노드의 Details → **Inputs** 에서 만든다. 호출 노드는 빈 곳 우클릭 → `Act_Move` 검색으로 꺼낸다.
- 지금 `Add Movement Input` 은 **두 개**(앞뒤 · 좌우)다. 하나만 정의 안으로 옮기고 하나는 지운다.
- `Get Forward Vector` · `Get Right Vector` 는 `Add Movement Input` 에서 끊어 **호출 노드의 `World Direction`** 으로 옮겨 잇는다. 지우지 않는다.
- **방향은 벡터를 통째로 잇는다**(노란색 핀 → 노란색 핀). X · Y · Z 로 쪼개서 한 성분만 이으면 카메라 방향에 따라 느려진다 — 쪼갰으면 핀 우클릭 → `Recombine Struct Pin`.
- 이 단계에서 (c) 의 "자신에게 부르기" 까지 같이 해야 캐릭터가 움직인다. 정의만 만들면 입력이 끊긴 상태다.

**(b) 전달 함수 하나** — 함수 `GetMirrors` (Pure, 출력 `Mirrors` : `BP_JUN_CharacterBase` 배열)

> **지금 블루프린트에는 이 함수가 없다** (2026-12-19) — 변수 하나를 돌려줄 뿐이라 지우고, (c) 의 `For Each Loop` 에 `Get MirrorPawns` 를 바로 이었다. 아래와 (c) 의 `GetMirrors` 는 `Get MirrorPawns` 로 읽는다.

```
GetMirrors ─► Return Node (Mirrors ← 내 변수 MirrorPawns)
```

- **거울 캐릭터는 자기 `MirrorPawns` 를 비워 둔다.** 그래서 거울이 다시 거울에게 전달하는 일(무한 반복)이 생기지 않는다.

**만드는 순서** (2026-12-19 변경 — 목록이 컨트롤러에서 캐릭터로 옮겨 와 `Cast` 가 없어졌다)

| 순서 | 어디 | 할 일 |
|------|------|-------|
| ① | `BP_JUN_CharacterBase` | 변수 `MirrorPawns` — 타입 `BP_JUN_CharacterBase` Object Reference **Array**, **Instance Editable ✅**, 범주 `Debug`. 기본값은 비움. 컴파일 |
| ② | `GetMirrors` 그래프 | `Get Controller` · `Cast To BP_JUN_PlayerController` · 실패 쪽 `Return Node` 를 지운다 |
| ③ | 〃 | 함수 입구 → `Return Node`, `Mirrors` ← `Get MirrorPawns` |
| ④ | 함수 Details | **Pure ✅** 는 그대로 |

- **예전 `Get MirrorPawns` 노드는 지우고 새로 꺼낸다.** 이름이 같아도 컨트롤러의 변수를 가리키는 노드다 — `Target` 핀이 보이면 남의 변수, 없으면 내 변수다.
- 이 함수는 **목록만 돌려준다.** 전달은 (c) 의 `For Each Loop` 가 한다. `GetMirrors` 를 부르는 (c) 의 노드는 고치지 않는다.
- 3) 에서 레벨의 조작 캐릭터에 거울을 지정하기 전에는 빈 배열이다 — 거울이 안 움직여도 정상이다.

**캐릭터에 `MirrorPawns` 가 생기기 전과 후** (2026-12-19 보강) — 바뀐 것은 **목록을 누가 갖고 있느냐** 하나고, 나머지는 거기서 따라온다.

```
전:  나 → Get Controller → Cast (내 컨트롤러 타입인가?) → 컨트롤러의 MirrorPawns
후:  나 → 내 MirrorPawns
```

| | 전 — 컨트롤러가 목록을 가짐 | 후 — 캐릭터가 목록을 가짐 |
|---|------------------------------|----------------------------|
| 변수의 자리 | `BP_JUN_PlayerController` | `BP_JUN_CharacterBase` (Instance Editable) |
| 목록을 채우는 법 | 실행 중 `Get All Actors Of Class` 로 검색 | 레벨의 Details 에서 직접 지정 |
| 거울이 되는 대상 | 조작 캐릭터가 아닌 **전부** | 지정한 캐릭터만 |
| `GetMirrors` 안 | `Get Controller` → `Cast` → `Get MirrorPawns`, 실패하면 빈 배열 | `Get MirrorPawns` → `Return Node` |
| `Get MirrorPawns` 의 `Target` 핀 | 있다 — 컨트롤러를 이어야 한다 | 없다 — 내 변수다 |
| 거울 → 거울 무한 반복을 막는 것 | 거울은 AI Controller 라 `Cast` 가 **실패**한다 | 거울의 `MirrorPawns` 를 **비워 둔다** |
| 빙의 시점의 영향 | 있다 — 빙의 전이면 조작 캐릭터도 목록에 섞인다 | 없다 |
| 충돌을 끄는 곳 | 컨트롤러의 `BeginPlay` | 캐릭터의 `BeginPlay` |
| `GetMirrors` 를 부르는 (c) 의 노드 | — | **그대로.** 함수 안쪽만 바뀐다 |

- **그래서 `Get Controller` · `Cast` · 실패 쪽 `Return Node` 를 지운다.** 전부 "컨트롤러에 있는 목록을 가지러 가는 길" 이었다.
- 지우지 않으면 컴파일은 되지만 **거울이 안 움직인다** — 채우는 노드가 없어진 컨트롤러의 빈 배열을 읽는다. 레벨에서 지정한 값은 쓰이지 않는다.
- 대신 **거울의 목록을 비워 두는 것은 사람이 지켜야 한다.** 두 캐릭터가 서로를 지정하면 무한 반복이 된다.

> **피드백 기록**
> - [B000160-review](../review/B000160_warping_compare_p1-3_r1.md) — 2026-12-19, `GetMirrors`: 자리는 맞음. 출력이 Boolean · 실행 선이 `Cast` 를 건너뜀 · 컨트롤러에 `MirrorPawns` 없음 → 같은 날 반영 확인(완료)
> - [B000170-review](../review/B000170_warping_compare_p1-3_r2.md) — 2026-12-19, `Act_Move`: 입력 핀 · 연결 방향 맞음. 정의 노드와 호출 노드의 구분, `Get Forward Vector` 는 호출 쪽으로 옮겨 잇기 → 반영 확인(완료)
> - [B000180-review](../review/B000180_warping_compare_p1-3_r3.md) — 2026-12-19, 카메라 방향에 따라 이동이 느림 = `Act_Move` 호출의 `World Direction` 에 Forward 의 Y · Right 의 X 만 이어짐 → `Recombine Struct Pin` 뒤 벡터 전체를 잇기 → 반영 확인(완료)
> - [B000190-review](../review/B000190_warping_compare_p1-3_r4.md) — 2026-12-19, `BeginPlay` 컴파일 오류 = 캐릭터에 `MirrorPawns` 가 없어 컨트롤러의 변수를 꺼냄. 두 번째 `Ignore Actor when Moving` 의 `Actor` 도 비어 있음 → 반영 확인, 컨트롤러 변수 정리만 남음
> - [B000200-review](../review/B000200_warping_compare_p1-3_r5.md) — 2026-12-19, 캐릭터 블루프린트 완료 확인. `GetMirrors` 는 지우고 변수를 직접 읽음. 다음은 3) 레벨 배치
> - [B000210-review](../review/B000210_warping_compare_p1-3_r6.md) — 2026-12-19, 새 캐릭터가 하나 더 생기고 둘은 안 움직임 = `Vivian_Play` 의 `Auto Possess Player` 가 `Disabled` → 반영 확인, **둘이 같이 움직임(PIE, 사용자)**

**(c) 입력 이벤트를 고친다** — 계산은 한 번만 하고, 같은 값을 자신과 거울에게 준다.

```
EnhancedInputAction IA_Move [Triggered]
  YawRot 계산 (지금 그대로 — Get Control Rotation 의 Yaw)
  → Act_Move(self, Forward(YawRot), Y) → Act_Move(self, Right(YawRot), X)
  → For Each Loop (GetMirrors)
        → Act_Move(Target = Array Element, Forward(YawRot), Y) → Act_Move(Target = Array Element, Right(YawRot), X)

IA_Jump   [Started]   → Act_Jump(self)          → For Each (GetMirrors) → Act_Jump
          [Completed] → Act_StopJump(self)      → For Each (GetMirrors) → Act_StopJump
IA_Sprint [Started]   → Act_SetSprint(self, true)  → For Each (GetMirrors) → Act_SetSprint(true)
          [Completed] → Act_SetSprint(self, false) → For Each (GetMirrors) → Act_SetSprint(false)
IA_Attack_Combo [Started] → Act_Attack(self)    → For Each (GetMirrors) → Act_Attack
```

- **방향은 "월드 방향 벡터" 로 넘긴다.** 거울 쪽에서 `Get Control Rotation` 을 다시 부르지 않는다 — 거울의 컨트롤 회전은 플레이어의 카메라와 다르다. 플레이어 쪽에서 계산한 벡터를 그대로 주면 둘이 같은 방향으로 간다.
- `IA_Look` 은 전달하지 않는다 (카메라는 조작 중인 캐릭터 것만 쓴다).
- 같은 묶음이 다섯 번 반복되니, 그래프가 지저분하면 `For Each` 부분을 매크로나 함수로 묶는다(선택).

**(d) 변수와 라벨**

| 종류 | 이름 | 설정 |
|------|------|------|
| 변수 | `AnimFeatures` | 타입 `F_JUN_AnimFeatures`, **Instance Editable ✅**, 범주 `Debug` — 레벨에 놓은 캐릭터마다 다르게 준다 (1.1) |
| 컴포넌트 | `FeatureLabel` (Text Render) | `CapsuleComponent` 아래, Location Z `110`(머리 위), Horizontal Alignment `Center`, World Size `24`, **Hidden in Game ✗** |
| 함수 | `UpdateFeatureLabel` | 아래 |

```
UpdateFeatureLabel:
  Break F_JUN_AnimFeatures (AnimFeatures)
  문자열 = Select String(bDistanceMatching, "DM ", "") + Select String(bStrideWarping, "SW ", "")
         + Select String(bOrientationWarping, "OW ", "") + Select String(bFootIK, "IK", "")      (Append 노드)
  문자열이 비어 있으면 "OFF"
  → FeatureLabel.Set Text (To Text(String))

Event BeginPlay (지금 있는 것 뒤에) → UpdateFeatureLabel
Event Tick → FeatureLabel.Set World Rotation ← Find Look at Rotation(Start = FeatureLabel 위치, Target = Get Player Camera Manager(0).Get Camera Location)
```

- 라벨은 **한쪽 면만 보인다.** `Tick` 의 한 줄이 글자를 늘 카메라 쪽으로 돌린다. 글자가 거울처럼 뒤집혀 보이면 결과 회전의 Yaw 에 180 을 더한다.
- 토글 키(1.2)를 만들 때는 `AnimFeatures` 를 바꾼 **뒤에** `UpdateFeatureLabel` 을 다시 부른다.

##### 2) 거울 목록은 레벨에서 지정하고, 충돌은 캐릭터가 끈다

**목록** — 실행 중에 찾지 않는다. 3) 에서 조작 캐릭터의 `MirrorPawns` 에 거울을 **직접 지정**한다(직접 참조).

**충돌** — `BP_JUN_CharacterBase` 의 Event Graph:

```
Event BeginPlay (지금 있는 것 뒤에)
  → For Each Loop (Array ← MirrorPawns)
        Is Valid (Array Element)
          Is Valid → 내 CapsuleComponent . Ignore Actor when Moving(Actor = Array Element, Should Ignore = ✅)
                   → Array Element 의 CapsuleComponent . Ignore Actor when Moving(Actor = Self, Should Ignore = ✅)
```

- `Ignore Actor when Moving` 은 **양쪽 다** 불러야 한다 — 한쪽만 부르면 다른 쪽 캡슐은 여전히 막힌다.
- `Actor = Self` 는 우클릭 → **`Get a reference to self`** 노드를 이어야 한다. `Target` 이 아닌 입력 핀은 비워 두면 self 가 아니라 **없음**이라, 오류 없이 아무 일도 하지 않는다.
- 거울은 목록이 비어 있어 이 묶음이 아무 일도 하지 않는다. 빙의와 무관하므로 `BeginPlay` 순서 문제도 없다.

**`BP_JUN_PlayerController` 에서 걷어낼 것** — `Get All Actors Of Class` 와 그 뒤 노드, 변수 `MirrorPawns`. `Add Mapping Context` 는 남긴다.
순서는 1)-(b) 의 ① ~ ③ 을 먼저 하고, 그 다음에 변수를 지운다(먼저 지우면 `GetMirrors` 가 컴파일 오류).

**왜 `Get All Actors Of Class` 를 뺐나** (2026-12-19)

| 방법 | 비용 | 언제 쓰나 |
|------|------|-----------|
| **직접 참조** — 레벨에서 지정 ✅ | 검색 0 | 대상이 **레벨에 미리 놓여** 있고 정해져 있다 — 지금 |
| **등록** — 대상이 `BeginPlay` 에서 관리자의 배열에 자기를 넣고(`Add Unique`) `EndPlay` 에서 뺀다 | 태어날 때 한 번 | **실행 중에 생기고 사라지는** 대상 (적 · 아이템). 관리자는 `Game State` 의 컴포넌트, C++ 이면 `World Subsystem` |
| **오버랩 이벤트** · `Sphere Overlap Actors` | 범위 안만 | "근처에 있는 것" |
| `Get All Actors Of Class` | 그 클래스의 개수에 비례 + 매번 배열 생성 | 에디터 도구, 시작할 때 한 번 쓰는 시제품 |

- 5.8 소스에서 이 노드는 게임 빌드 기준 **레벨의 전체 액터가 아니라 그 클래스의 객체만** 모은다(`EngineUtils.h` `FActorIteratorState` → `GetObjectsOfClass`).
  `BeginPlay` 에서 캐릭터 2명을 한 번 찾는 비용은 무시할 수준이다. 무거워지는 것은 `Tick` 처럼 **자주** 부르거나 개수가 많을 때다.
- 그래도 바꾼 이유는 성능보다 구조다 — 나중에 생긴 캐릭터는 못 찾고, 비교와 무관한 캐릭터까지 거울이 되며, 빙의 시점에 따라 조작 캐릭터가 섞인다.

##### 3) 레벨 — 캐릭터 둘을 패드에 놓는다

P1 에서 만든 패드 위치([P1 배치 결과](#p1-배치-결과-2026-12-18-unreal-mcp-로-배치))에 `BP_Vivian` 을 **두 개** 끌어다 놓는다.

| | 위치 (x, y) · Yaw | Auto Possess Player | Auto Possess AI | `AnimFeatures` |
|---|-------------------|---------------------|-----------------|----------------|
| **조작** (`ON`) | (−1140, 1425) · 0 | **Player 0** | (상관없음) | 켜 볼 기능만 ✅ |
| **거울** (`OFF`) | (−1140, 1225) · 0 | Disabled | **Placed in World** (기본값) | 전부 ✗ |

- **거울 지정** — 조작 캐릭터를 선택 → Details → `Debug` → `MirrorPawns` → `+` → 스포이트로 거울 캐릭터를 찍는다. **거울의 `MirrorPawns` 는 비워 둔다.**
- Z 는 바닥에 닿게 (`End` 키로 바닥에 붙인다). Yaw 0 = 주로 방향(+X).
- **조작 쪽을 `ON` 으로 둔 이유** — 토글 키(1.2)는 조작 중인 캐릭터의 기능을 바꾼다. 거울은 "아무것도 안 켠 기준" 으로 고정해 두는 편이 비교가 쉽다.
- 레벨에 놓은 캐릭터가 `Player 0` 을 자동 빙의하면 게임 모드는 `PlayerStart` 에 새 캐릭터를 만들지 않는다 — 5.8 소스로 확인했다(`GameModeBase.cpp` `RestartPlayerAtPlayerStart`). PIE 로 직접 보지는 않았다.
  **PIE 에서 캐릭터가 셋이면 조작 캐릭터의 `Auto Possess Player` 가 `Disabled` 인 것이다** — 레벨에 놓은 캐릭터에서 `Player 0` 으로 바꾼다. `Default Pawn Class` 를 `None` 으로 바꾸면 조작할 캐릭터까지 없어진다.
- `BP_Vivian` 쪽에서 할 일은 없다(부모에서 물려받는다). 다만 `AnimLayerClass` 가 두 캐릭터 모두에 들어 있는지 본다.

##### 4) 엔진 동작 — 왜 이렇게 하면 되는가 (5.8 소스로 확인)

| 사실 | 근거 | 이 작업에서의 뜻 |
|------|------|------------------|
| 컨트롤러가 없는 캐릭터는 이동 계산을 하지 않는다 | `CharacterMovementComponent.cpp` — `!CharacterOwner->GetController() && !bRunPhysicsWithNoController` 이면 건너뛴다 | 거울에도 **컨트롤러가 있어야** `Add Movement Input` 이 먹는다. AI Controller 빙의가 그 방법이다 |
| 레벨에 놓은 폰은 기본으로 AI Controller 가 빙의한다 | `Pawn.cpp` — `AutoPossessAI = EAutoPossessAI::PlacedInWorld` | 거울은 **놓기만 하면** 된다. 따로 설정할 것이 없다 |
| `Add Movement Input` 은 컨트롤러 종류를 가리지 않는다 | `Pawn.cpp` — 무브먼트 컴포넌트의 입력 벡터에 더할 뿐 | AI 가 빙의한 캐릭터에도 블루프린트에서 직접 부를 수 있다 |
| AI Controller 는 매 프레임 컨트롤 회전을 **캐릭터가 보는 방향**으로 덮어쓴다 | `AIController.cpp` `UpdateControlRotation` — `bSetControlRotationFromPawnOrientation` | 지금(이동 방향으로 몸이 도는 모드)은 영향이 없다. **스트레이프 모드(P5)에서는 문제** — 아래 |
| 캡슐(`Pawn` 프로파일)과 메시(`CharacterMesh` 프로파일)는 `Visibility` 채널을 무시한다 | `BaseEngine.ini` 의 프로파일 정의 | 발 IK 트레이스(Visibility)가 **옆 캐릭터에 맞지 않는다.** 표 넷째 줄의 "발 IK 트레이스를 무시" 는 따로 할 일이 없다 |

##### 5) 나중으로 미루는 것

- **스트레이프 모드에서 컨트롤 회전 맞추기** (표 둘째 줄 뒷부분) — P5(Orientation Warping)에서 한다. 그때 필요한 것:
  `AIController` 를 부모로 한 `BP_JUN_MirrorAIController` (`Set Control Rotation from Pawn Orientation` ✗) + 거울의 `AI Controller Class` 지정 + 조작 캐릭터가 매 프레임 `Set Control Rotation` 으로 자기 회전을 넘김.
- **`[` · `]` 속도 배율** 을 거울에도 주기 — 1.2 를 만들 때 `Act_SetSpeedScale` 을 같은 모양으로 더한다.

##### 6) 확인하는 법

| ☐ | 확인 | 기대 |
|---|------|------|
| ☐ | 컴파일 (`BP_JUN_CharacterBase` · `BP_JUN_PlayerController`) | 오류 · 경고 0 |
| ☐ | PIE 시작 | 캐릭터가 **둘**(셋이 아니다). 머리 위에 `OFF` 와 켠 기능 이름 |
| ☐ | `MirrorPawns` 개수 (레벨의 Details) | 조작 **1** · 거울 **0** |
| ☐ | W 로 주로를 끝까지 달리기 | 둘이 **나란히** 간다. 20m 에서 앞뒤 차이가 눈금 한 칸(1m) 안 |
| ☐ | 점프 · 스프린트 · 공격 | 둘이 같은 프레임에 같은 동작 |
| ☐ | 두 캐릭터를 서로 겹치게 걷기 (A · D) | 밀리지 않고 통과한다 |
| ☐ | 거울이 가만히 서 있다면 | 조작 캐릭터의 `MirrorPawns` 가 비었거나, 거울에 컨트롤러가 없는 것(`Auto Possess AI` 가 `Disabled`) |

> **확인 수준** — 4) 의 표는 엔진 소스와 설정 파일에서 읽었다. 1) ~ 3) 의 블루프린트는 **에디터에서 만들어 보지 않은 설계**다.
> 두 캐릭터가 조금씩 어긋나는 것은 정상 범위다(같은 프레임에 같은 입력을 받지만 틱 순서가 다르다) — 어긋남이 커서 비교가 어려우면 위 "확인 수준" 의 녹화 재생으로 보완한다.

### 1.4 디버그 그리기

| 기능 | 보여 줄 것 |
|------|-----------|
| DM | 예측 정지 지점에 구 하나, 남은 거리 숫자 (Print / Text Render) |
| SW · OW | 엔진의 노드 디버그 콘솔 변수(`a.AnimNode.StrideWarping.Debug` · `a.AnimNode.OrientationWarping.Debug` 계열 — **이름은 P0 에서 5.8 로 확인**) |
| Foot IK | Control Rig 변수 `bDebugDraw` + 콘솔 변수 두 개 — 아래 "Foot IK 디버그 선 켜기". 지금 리그에서는 트레이스 선만 나온다 (맞은 점 · 법선은 아직 노드가 없다) |
| 공통 | 바닥에 1m 눈금 · 정지 목표선 — 미끄러짐이 눈금 대비로 보이게 |
| 공통 · 벡터 | 속도 · 가속도 · 캐릭터 앞 · 카메라 앞을 화살표 + 이름 + 길이로. 엔진 기본은 `p.VisualizeMovement 1`, 직접 만드는 것은 아래 **"1.4 풀이 — 벡터 디버그 세팅"** |

**Foot IK 디버그 선 켜기** — `bDebugDraw` 는 **콘솔 명령이 아니다.** `CR_Vivian_FootIK` 안의 변수라 콘솔에 쳐도 아무 일도 없다.

1. `CR_Vivian_FootIK` → Variables → `bDebugDraw` 의 기본값 ✅ → Compile → Save.
2. PIE 에서 콘솔(`` ` ``)에 두 줄을 각각 입력한다. 끌 때는 `0`.

```
ControlRig.EnableDrawInterfaceInGame 1
a.AnimNode.ControlRig.Debug 1
```

셋 중 하나라도 꺼져 있으면 안 보이고, `4` 키로 Foot IK 를 꺼서 리그 노드가 실행되지 않을 때도 안 보인다.
각 설정이 하는 일과 근거는 [A000020-plan](A000020_foot_ik_control_rig_plan.md) 의 "P3 풀이" B "PIE 에서 디버그 선 보기" (엔진 소스로 확인, PIE 실행은 아직).

#### 1.4 풀이 — 벡터 디버그 세팅 (2026-12-21)

`Velocity` 같은 벡터가 플레이 중에 어떤 값인지 **화살표로** 보는 일반 세팅이다. 세 층으로 나눈다 — 위에서부터 쓰고, 모자라면 다음 층으로 간다.

| 층 | 무엇 | 만들 것 | 언제 |
|----|------|---------|------|
| 1 | 엔진 기본 도구 | 없음 | 캐릭터 이동 벡터를 바로 볼 때 · 지난 프레임을 되감아 볼 때 |
| 2 | 함수 `BPFL_JUN_Debug` → `DrawDebugVector` | Blueprint Function Library 1개 | 어떤 벡터든 노드 하나로 그릴 때 |
| 3 | 컴포넌트 `BPC_JUN_DebugVectors` | Actor Component 1개 + IA 1개 | 자주 보는 벡터를 키 하나로 두 아바타에 함께 |

**층 1 — 만들지 않고 쓰는 것**

| 도구 | 보여 주는 것 | 쓰는 법 |
|------|--------------|---------|
| `p.VisualizeMovement 1` (콘솔) | 캡슐 위에 **초록 화살표 = `Velocity`**(길이 = 속도 cm/초), 노란 화살표 = 가속도(입력 방향, 최대 가속도 대비 비율), 글자로 위치 · `Velocity` · `Speed` · `MaxSpeed` · `MovementMode` · 점프 상태. 캐릭터 무브먼트마다 그려서 **두 아바타 모두** 나온다 | PIE 에서 `` ` `` → 입력. 끌 때 `0`. Shipping · Test 빌드에는 없다 |
| Visual Logger | 기록해 둔 화살표 · 점 · 글자를 **프레임 단위로 되감아** 본다 ("착지 순간 속도가 어땠나") | 블루프린트 `VisLog Arrow` · `VisLog Location` 노드로 남기고, Tools → Debug → **Visual Logger** 에서 녹화 → 타임라인을 움직인다 |
| Rewind Debugger | **애님 블푸 변수**(`Velocity` · `GroundSpeed` · `StrideScale`)를 프레임별로 | Tools → Debug → **Rewind Debugger** 에서 녹화 |

- 템플릿의 `Velocity` 변수는 무브먼트 컴포넌트의 `Velocity` 를 Property Access 로 복사한 값이다. 그래서 `p.VisualizeMovement` 의 초록 화살표가 곧 그 값이고, `GroundSpeed` 는 그 수평(XY) 길이다.
- 화살표가 속도 그대로라 길다 — 걷기(294) 약 3m, 뛰기(578) 약 6m. 길이를 줄이고 싶으면 층 2 · 3 으로 간다.

**층 2 — 함수 `BPFL_JUN_Debug` → `DrawDebugVector`**

위치 `000000_Common/Blueprint/`. 콘텐츠 브라우저 우클릭 → Blueprint → **Blueprint Function Library** → 이름 `BPFL_JUN_Debug` → 함수 `DrawDebugVector` 를 만든다.

| 입력 | 타입 · 기본값 | 뜻 |
|------|---------------|----|
| `Origin` | Vector | 화살표 시작점 |
| `Vector` | Vector | 그릴 벡터 |
| `Scale` | Float : **0.3** | 길이 배율. 속도처럼 큰 값은 줄이고, 방향 벡터(길이 1)는 100 쯤으로 키운다 |
| `Color` | Linear Color : 초록 | 색 |
| `Label` | String | 화면에 쓸 이름 |

| 순서 | 노드 | 연결 |
|------|------|------|
| ① | `Multiply (Vector * Float)` → `Add (Vector + Vector)` | `Vector` × `Scale` + `Origin` = 화살표 끝 |
| ② | **Draw Debug Arrow** | `Line Start` : `Origin`<br>`Line End` : ①<br>`Arrow Size` : 20<br>`Line Color` : `Color`<br>`Duration` : 0<br>`Thickness` : 2 |
| ③ | `Vector Length` → `To Text (Float)` (`Maximum Fractional Digits` : 1) → `To String` | 벡터의 길이(배율 적용 전) |
| ④ | `Append` | `Label` + ` ` + ③ |
| ⑤ | **Draw Debug String** | `Text Location` : ①<br>`Text` : ④<br>`Text Color` : `Color`<br>`Duration` : 0 |

- `Duration` 0 = 한 프레임만 그린다. 매 프레임 부르면 따라다니는 화살표가 된다.
- Function Library 의 함수는 World Context 를 알아서 채운다 — 어느 블루프린트에서든 노드 하나로 부를 수 있다.
- Draw Debug 노드는 Shipping 빌드에서 빠진다. 호출을 남겨 둬도 출시 빌드 비용은 없다.

**층 3 — 컴포넌트 `BPC_JUN_DebugVectors`**

위치 `000000_Common/Blueprint/`. Blueprint Class → **Actor Component** → `BPC_JUN_DebugVectors` → `BP_JUN_CharacterBase` 의 Components 에 추가한다(자식 `BP_Vivian` 은 물려받는다).

| 어디 | 설정 · 노드 |
|------|-------------|
| Class Defaults → Component Tick | `Start with Tick Enabled` : ☐ (**꺼 둔다** — 꺼져 있으면 비용 0)<br>`Tick Group` : **Post Update Work** (그 프레임의 이동 · 애님 계산이 끝난 뒤에 그린다) |
| 변수 | `AnimInstance` : `ABP_Template_Humanoid` Object Reference (범주 `Debug`) |
| 함수 `Toggle` | `Set Component Tick Enabled` ← `NOT (Is Component Tick Enabled)`. 켤 때 한 번 `Get Owner` → `Cast To Character` → `Get Mesh` → `Get Anim Instance` → `Cast To ABP_Template_Humanoid` → `Set AnimInstance` |
| `Event Tick` | 아래 표의 벡터마다 `DrawDebugVector` 한 번. `Origin` = `Get Owner` → `Get Actor Location` + (0, 0, 100) |

| 벡터 | 가져오는 노드 | `Scale` | 색 · `Label` |
|------|----------------|---------|--------------|
| 속도 | `Get Owner` → `Get Velocity` | 0.3 | 초록 · `Vel` |
| 가속도 (입력 방향) | 캐릭터 → `Get Character Movement` → `Get Current Acceleration` | 0.1 | 노랑 · `Acc` |
| 캐릭터 앞 | `Get Actor Forward Vector` | 100 | 파랑 · `Fwd` |
| 카메라 앞 | 캐릭터 → `Get Control Rotation` → `Get Forward Vector` | 100 | 흰색 · `Cam` |
| (필요할 때) 애님 블푸 변수 | `AnimInstance` → `Velocity` 등 | 0.3 | 보라 · `ABP Vel` |

**키 `6` — 두 아바타에 함께**

| 순서 | 할 일 |
|------|-------|
| 1 | `000000_Common/Input/Action/` 에 `IA_Debug_ToggleVectors` (Value Type : Digital (bool)) |
| 2 | 1.2 의 `IMC_JUN_Debug` 에 키 `6` → `IA_Debug_ToggleVectors`. `IMC_JUN_Debug` 가 아직 없으면 그것부터 만든다(1.2) |
| 3 | `BP_JUN_CharacterBase` 에 `IA_Debug_ToggleVectors` [Started] → `BPC_JUN_DebugVectors` → `Toggle`, 이어서 `For Each Loop` (`MirrorPawns`) → 각 캐릭터의 `BPC_JUN_DebugVectors` → `Toggle` (1.3 의 행동 전달과 같은 모양) |

**왜 이렇게 하나**

- **스레드 세이프 함수 안에서는 그리지 않는다.** `Draw Debug Arrow` · `Draw Debug String` 은 게임 스레드에서만 부를 수 있다. 그 함수는 값을 변수에 Set 하는 데까지만 하고, 그리기는 게임 스레드의 컴포넌트가 그 변수를 읽어서 한다. 템플릿의 `Velocity` · `GroundSpeed` 가 이미 그 구조다.
  - 예외 — `VisLog Arrow` 같은 Visual Logger 노드는 엔진에 `BlueprintThreadSafe` 로 표시돼 있어 그 함수 안에서도 부를 수 있다(5.8 `VisualLoggerKismetLibrary.h`). 시작점 위치를 그 함수 안에서 얻는 방법은 확인하지 않았다 — 기록이 필요하면 먼저 컴포넌트의 Tick 에서 남긴다.
- **매 프레임 Tick 을 쓰는 이유** — 화살표가 캐릭터를 따라오려면 매 프레임 그려야 한다(`Duration` 0). 대신 **켰을 때만** 돈다(`Start with Tick Enabled` ✗ + `Toggle`). 출시 게임에서도 디버그 그리기는 이렇게 켤 때만 돌게 둔다.
- **`Tick Group` = Post Update Work** — 기본(Pre Physics)이면 이동 계산 전에 읽어 한 프레임 늦은 값을 그린다. 애님 블푸 변수도 애님 계산이 끝난 뒤에 읽게 된다.
- **애님 블푸는 템플릿으로 Cast** — 아바타별 `ABP_Vivian` 을 몰라도 되고, 의존 방향(Common → Common)도 그대로다. Cast 는 켤 때 한 번만 한다.

**확인**

| ☐ | 확인 | 기대 |
|---|------|------|
| ☐ | PIE → 콘솔 `p.VisualizeMovement 1` → W 로 걷기 | 초록 화살표가 이동 방향으로 약 3m, 글자 `Speed` 가 약 294 |
| ☐ | 키 `6` | 두 아바타에 화살표 4개. 다시 누르면 사라진다 |
| ☐ | 서 있기 | `Vel` · `Acc` 화살표가 없어지고(길이 0) `Fwd` · `Cam` 만 남는다 |
| ☐ | 점프 | `Vel` 이 위 → 아래로 방향이 바뀐다 |

> **확인 수준** — 노드 이름과 성질은 UE 5.8 엔진 소스에서 확인했다: `p.VisualizeMovement` 의 그리기 내용(`CharacterMovementComponent.cpp` `VisualizeMovement()`), `VisLog Arrow` 의 `BlueprintThreadSafe` · `DevelopmentOnly`(`VisualLoggerKismetLibrary.h`), `Draw Debug Arrow` · `Draw Debug String`(`KismetSystemLibrary.h`), `Set Component Tick Enabled`(`ActorComponent.h`), `Get Current Acceleration`(`CharacterMovementComponent.h`).
> **에디터에서 만들어 보지 않은 안내다.** PIE 실행도 아직이다.

---

## 2. 단계 (Phase)

### P0. 사전 확인 · 플러그인 (반나절) ☐

| ☐ | 확인 | 왜 | 실패 시 |
|---|------|----|---------|
| ☐ | 플러그인 **Animation Locomotion Library** 켜기 (`.uproject`) + 에디터 재시작 | DM 함수(`Advance Time by Distance Matching` · `Distance Match to Target`)가 여기 있다 | — |
| ☐ | 플러그인 **Animation Warping** 켜기 + 재시작 | Stride · Orientation Warping 노드 | — |
| ☐ | 2026-12-11 에디터 로그 기준 위 두 플러그인은 **아직 로드 목록에 없다** | — | — |
| ☐ | **루트 본 · 루트모션** — [A000010-plan](A000010_template_anim_blueprint_plan.md) P0 | DM 의 거리 커브는 애니메이션의 **루트 이동**에서 만든다. 루트가 없으면 DM 불가 | A000010 P0 의 `_v002` |
| ☐ | **발 IK 본** — [A000020-plan](A000020_foot_ik_control_rig_plan.md) P1 | Stride · Orientation Warping 은 발 IK 본을 옮긴다 | A000020 P1 B안 |
| ☐ | Warping 노드가 요구하는 본 입력(골반 · 허벅지 · IK 발 · FK 발)과 **가상 본을 받는지** | 노드 설정 칸이 본 이름을 받는다 — 템플릿이 아니라 아바타 레이어에 둬야 하는 이유 | A000020 P1 B안 |
| ☐ | 거리 커브 생성 방법 (Animation Modifier — 거리 커브 모디파이어 계열) · 이름 (`Distance`) | DM 노드가 이 커브 이름을 읽는다 | 5.8 에디터에서 모디파이어 목록 확인 |
| ☐ | DM 대상 시퀀스의 **압축 설정** — 공식 문서는 거리 커브를 런타임에 읽으려면 **Uniform Indexable** 압축 설정을 요구한다 | 기본 압축이면 커브 조회가 안 된다 | 압축 설정 에셋을 하나 만들어 DM 시퀀스에 지정 |
| ☐ | 정지 위치 예측 함수 (`Predict Ground Movement Stop Location` 계열, Animation Locomotion Library) 이름 · 위치 | DM 스톱의 목표 거리 | 직접 계산: 속도² ÷ (2 × 제동 감속) |

> **확인 수준** — DM 노드 이름 · 플러그인 · 압축 요구는 Epic 공식 *Distance Matching* · *Pose Warping* 문서로 확인했다.
> 정지 위치 예측 함수 이름, 디버그 콘솔 변수 이름, 가상 본 지원 여부는 **5.8 에디터에서 직접 확인하지 않았다.**

### P1. 시험 구역 (반나절) ☐

`LVL_JUN_AnimTest` 에 구역을 나눈다 (새 레벨을 만들지 않는다 — 발 IK 시험 구역과 한 레벨).

| 구역 | 구성 | 보는 기능 |
|------|------|-----------|
| 직선 주로 | 길이 20m, 바닥 1m 눈금, 정지선 | DM (출발 · 정지), SW (속도 배율) |
| 원형 · 8방향 마당 | 지름 10m, 바닥에 8방향 선 | OW (스트레이프 대각선 · 뒷걸음) |
| 계단 · 경사 · 턱 | 높이 15 · 20 · 30cm, 경사 10 · 20 · 30° | Foot IK ([A000020-plan](A000020_foot_ik_control_rig_plan.md) P5) |
| 출발 지점 | 쌍둥이 자리 둘(OFF · ON), 200cm 간격 | 전부 |

#### P1 배치 결과 (2026-12-18, `unreal-mcp` 로 배치)

방 안쪽은 40m × 40m 이고 가운데에 원판 · 경사로 · 계단이 있어서, 빈 바닥을 높이 스캔(100cm 간격)으로 찾아 아래처럼 나눴다. 좌표는 월드 cm.

| 구역 | 아웃라이너 폴더 | 위치 | 구성 |
|------|-----------------|------|------|
| 직선 주로 | `Playground/Warp_Lane` (35) | x −1050(0m) → 950(20m), y 1160 ~ 1490 (폭 330). **+X 방향으로 달린다** | 1m 마다 흰 눈금, 5m 마다 굵은 눈금 + 숫자, **출발선(노랑) 0m**, **정지선(빨강) 10m · 20m**. 20m 뒤로 여유 약 2m |
| 출발 지점 | 위와 같은 폴더 | `OFF` (−1140, 1225) · `ON` (−1140, 1425) — 200cm 간격 | 파란 패드 80cm + 글자. 출발선 90cm 뒤 |
| 8방향 마당 | `Playground/Warp_Yard` (61) | 중심 (−950, −700), 반지름 500 (지름 10m) | 원 테두리, 중심 점(빨강), 8방향 선(45° 간격, +X 선은 노랑), 글자 `F` `FR` `R` `BR` `B` `BL` `L` `FL` — **+X 가 앞(F), +Y 가 오른쪽(R)** |
| 경사 | `Playground/FootIK_Slopes` (12) | x −1400 ~ −800, y 300 부터 +Y 방향. 줄 폭 180 | **10°**(높이 50 · 경사 길이 284) · **20°**(75 · 206) · **30°**(100 · 173). 각 줄 = 오르막 → 참(150) → 내리막 |
| 턱 | `Playground/FootIK_Curbs` (6) | x −770 ~ −570, y 300 · 550 · 800 (각 200 × 200) | 높이 **15 · 20 · 30cm** 블록 |
| 계단 | `Playground/Stairs` · `Stairs_Large` | [A000020-plan](A000020_foot_ik_control_rig_plan.md) P5 의 표 | 15 · 20 · 30cm, 22.5 · 30 · 45cm (이미 있던 것) |

- **바닥 선과 패드는 `SM_Plane` 을 바닥 위 0.2 ~ 0.4cm 에 놓은 것이다.** 두께가 없어 걸리지 않지만 **충돌은 켜져 있다** (MCP 로 충돌을 끌 수 없었다) — 발 IK 트레이스가 선 위에서 최대 0.4cm 높게 잡힌다. 거슬리면 폴더를 통째로 선택해 Collision Presets 를 `NoCollision` 으로 바꾼다.
- 선 색은 새 머티리얼 인스턴스 넷 — `000000_Common/Material/MI_JUN_Mark_White` · `_Yellow` · `_Red` · `_Blue` (부모 `LevelPrototyping/Materials/M_FlatCol`).
- 글자는 `TextRenderActor` 를 바닥에 눕힌 것이다 (+X 를 보고 섰을 때 바로 읽히도록 돌렸다 — **화면으로는 확인하지 않았다**).
- `PlayerStart` 는 옮기지 않았다 (원판 위 (0, 0)). 주로에서 바로 시작하려면 `OFF` 패드 쪽으로 옮기고 Yaw 0 으로 둔다 — 쌍둥이(P2)를 만들 때 함께 정한다.
- **확인한 것** — 경사 세 줄의 높이(중간 · 꼭대기 · 앞뒤 바닥)와 턱 높이를 트레이스로 쟀다. **확인하지 못한 것** — 캐릭터로 걸어 본 것, 선 · 글자가 화면에서 잘 보이는지.

### P2. 비교 장치 (1일) ☐

1장 설계대로: `F_JUN_AnimFeatures` · `AnimFeatures` 변수 · `IMC_JUN_Debug` + 토글 IA · 쌍둥이 · 라벨 · 디버그 그리기.

**완료 조건** — 기능이 아직 하나도 없는 상태에서도 쌍둥이가 같은 입력으로 나란히 움직이고, 키 `1~5` 로 라벨이 바뀐다.

### P3. Stride Warping (반나절, 새 애니메이션 없음) ◐

> **진행** (2026-12-21) — 구현 완료, 피드백 [B000220-review](../review/B000220_warping_compare_p3_r1.md) 반영까지 확인(`unreal-mcp`). 남은 것은 풀이 F 확인 표의 ☐ 줄(사용자 PIE).

| ☐ | 작업 |
|---|------|
| ✅ | `ABP_Vivian_Layers` 의 `LL_SkeletalControls` 에 **Stride Warping** 노드 — Foot IK(Control Rig) **앞** |
| ✅ | 모드 **Manual**, `Stride Scale` ← 레이어 입력 `StrideScale`, 본 · `Stride Direction` 지정, 뒤에 **Leg IK** — 풀이 E |
| ✅ | 템플릿 `ABP_Template_Humanoid` 에 변수 `StrideScale` 을 **새로 만들고** 매 프레임 Set 한다 — `Clamp(GroundSpeed ÷ MoveAnimSpeed, 0.5, 1.5)`. `MoveAnimSpeed` 는 지금 재생 중인 애니메이션 속도로, 자식이 채우는 변수 `WalkAnimSpeed` · `RunAnimSpeed` (범주 `AnimSet`) 로 구한다 — 풀이 A ~ D |
| ✅ | Alpha ← `bUseStrideWarping` (걷고 뛸 때만 켠다) — 풀이 C · E |
| ◐ | 비교: **걷기 0.6 배 · 뛰기 1.4 배** — OFF 는 발이 미끄러지고 ON 은 보폭이 바뀌어야 한다 — 풀이 F. 숫자를 직접 바꿔 육안 비교는 함(사용자, 2026-12-21). `[` · `]` 키는 1.2 에서 |

> 위 표만으로는 만들 수 없다 — 아래 **"P3 풀이"** 를 A 부터 차례로 따라간다 (2026-12-20 추가).

> **피드백 기록**
> - [B000220-review](../review/B000220_warping_compare_p3_r1.md) — 2026-12-21, A ~ F 구현 점검: 켜는 조건 4개까지 계획대로 완성. `bFootIK` 스위치 미연결(A000020 ②), Leg IK blend 0, 남은 `Get GroundSpeed` 노드 (같은 날 정정 — 처음에는 AND 조건 2개가 빠졌다고 잘못 적음) → 같은 날 전부 반영 확인(완료)

#### P3 풀이 — `StrideScale` 을 계산해서 노드까지 보내기 (2026-12-20)

표의 *"템플릿에서 `StrideScale = …`"* 은 **"`ABP_Template_Humanoid` 에 변수 `StrideScale` 을 새로 만들고, 매 프레임 이 식의 결과를 Set 하라"** 는 뜻이다.
지금 템플릿에 그 변수는 **없다**(보이는 `StrideScale` 은 레이어 `LL_SkeletalControls` 의 **입력 핀 이름**이다). 만드는 것부터 빠져 있었다.

| 헷갈리는 말 | 뜻 |
|------|------|
| `StrideScale` | **보폭 배율.** 1 = 원래 보폭, 0.5 = 절반, 1.4 = 1.4배. 이름이 같은 것이 셋 있다 — 템플릿 **변수**(새로 만든다) → 레이어의 **입력 핀** → Stride Warping 노드의 **핀**. 값이 이 순서로 흐른다 |
| `GroundSpeed` | 캐릭터가 **실제로 움직이는** 속도 (템플릿에 이미 있다) |
| 애니메이션 원래 속도 | 그 클립이 **발이 안 미끄러지게 나아가는** 속도(cm/초) = 루트 이동 거리(cm) ÷ **재생 시간(초)**. 프레임으로 세면 거리 ÷ 프레임 수 × 30(fps) 로 같은 값이다 — 걷기 441.6 ÷ 45 × 30 = 294. `GroundSpeed` 가 cm/초라서 단위를 맞춘다. 사람이 재서 적어 넣는 숫자다 |
| `AnimSet` | 변수 이름이 아니라 **범주(Category) 이름**이다. 그 범주에 변수 두 개를 만든다는 말이다 |
| `Clamp(…, 0.5, 1.5)` | 결과를 0.5 ~ 1.5 안에 가둔다. 더 늘이거나 줄이면 다리 모양이 망가진다 |

```
캐릭터 속도 176, 걷기 클립의 원래 속도 294 → 176 ÷ 294 = 0.6 → 보폭을 0.6 배로 줄이면 발이 안 미끄러진다
```

**값이 흐르는 길**

```
ABP_Template_Humanoid                                                  ABP_Vivian_Layers
 Thread Safe Update                          AnimGraph                  LL_SkeletalControls
  GroundSpeed ─► MoveAnimSpeed ───────────► Move 상태의 블렌드스페이스 X
       └──────────► ÷ ─► StrideScale ─────► 레이어 노드 StrideScale 핀 ─► Stride Warping ─► Leg IK ─► Control Rig
  AnimFeatures.bStrideWarping ─► bUseStrideWarping ─► 레이어 노드 핀 ──► 두 노드의 Alpha
```

**식을 하나 고친다 — 나누는 값은 "지금 재생 중인 속도" 다.**
걷기 · 뛰기 속도가 둘인데 원래 식은 어느 것으로 나누는지 적지 않았다. 게다가 `Move` 상태의 블렌드스페이스는 이미 `GroundSpeed` 로 걷기와 뛰기를 섞어 속도를 맞추므로,
412 로 달릴 때 `412 ÷ 294` 를 하면 **이미 맞은 보폭을 한 번 더 늘인다.**

```
MoveAnimSpeed = Clamp(GroundSpeed, WalkAnimSpeed, RunAnimSpeed)      ← 블렌드스페이스에도 이 값을 넣는다
StrideScale   = Clamp(GroundSpeed ÷ MoveAnimSpeed, 0.5, 1.5)
```

| `GroundSpeed` | `MoveAnimSpeed` | `StrideScale` | 뜻 |
|------|------|------|------|
| 100 | 294 | 0.5 (0.34 를 가둠) | 너무 느려 조금 미끄러진다 |
| 176 (걷기 × 0.6) | 294 | **0.60** | 걷기 클립 + 보폭 0.6배 |
| 294 (걷기) | 294 | 1.00 | 그대로 |
| 412 (걷기 × 1.4) | 412 | 1.00 | 걷기와 뛰기가 섞여 맞춘다 — SW 가 할 일이 없다 |
| 578 (뛰기) | 578 | 1.00 | 그대로 |
| 809 (뛰기 × 1.4) | 578 | **1.40** | 뛰기 클립 + 보폭 1.4배 |

**A. 먼저 — 속도 숫자 맞추기**

| 클립 | 잰 값 (2026-12-20, 루트 이동 ÷ 재생 시간) | 지금 세팅 | 할 일 |
|------|------|------|------|
| `AS_Vivian_Loco_Walk_Fwd` | 441.6cm ÷ 1.5초 = **294** | 샘플 294 · `WalkSpeed` 294 | 없음 |
| `AS_Vivian_Loco_Run_Fwd` | 1040.7cm ÷ 1.8초 = **578** | 샘플 · 축 최댓값 · `RunSpeed` 모두 544 | 셋 다 **578** 로 |

- 뛰기 클립이 세팅보다 약 6% 빠르다. `BS_Vivian_Loco_WalkRun` 의 Maximum Axis Value 를 먼저 578 로 올린 뒤 Run 샘플을 578 로 옮기고, `BP_Vivian` 의 `RunSpeed` 를 578 로 한다.
- 달리는 속도를 544 로 두고 싶으면 `RunSpeed` 만 544 로 남긴다. 샘플과 `RunAnimSpeed` 는 클립의 성질이라 578 이어야 한다.

**B. 템플릿 — 변수 5개** (`ABP_Template_Humanoid` → My Blueprint → Variables `+`)

| 범주 | 이름 | 타입 | 기본값 | 설명 |
|------|------|------|------|------|
| `AnimSet` | `WalkAnimSpeed` | Float, **Instance Editable ✅** | 0 | 걷기 클립의 원래 속도. 자식이 채운다 |
| `AnimSet` | `RunAnimSpeed` | Float, **Instance Editable ✅** | 0 | 뛰기 클립의 원래 속도. 자식이 채운다 |
| `State` | `MoveAnimSpeed` | Float | 0 | 지금 재생하는 애니메이션 속도 (계산 결과) |
| `State` | `StrideScale` | Float | **1** | 보폭 배율 (계산 결과) |
| `Features` | `bUseStrideWarping` | Bool | false | 켜졌는가 (계산 결과) |

컴파일한 뒤 **자식 `ABP_Vivian`** → Class Defaults → `AnimSet` → `WalkAnimSpeed` = **294**, `RunAnimSpeed` = **578**.
템플릿에 숫자를 적지 않는 이유는 아바타마다 클립이 다르기 때문이다.

**C. 템플릿 — `Blueprint Thread Safe Update Animation` 함수에서 계산**

**C-0. 먼저 — 변수 `Character` 의 타입을 바꾼다.** 이것을 건너뛰면 아래 ⑥ 에서 **`AnimFeatures` 와 `bStrideWarping` 이 목록에 나오지 않는다** (2026-12-20 실제로 겪음).
템플릿의 `Character` 는 엔진 기본 타입(`Character`)이고, `AnimFeatures` 는 우리가 만든 `BP_JUN_CharacterBase` 에만 있기 때문이다.

| 순서 | 어디 | 할 일 |
|------|------|-------|
| 1 | My Blueprint → Variables → `Character` | Details → Variable Type → **`BP JUN Character Base`** → **Object Reference**. 경고 창이 나오면 진행한다 |
| 2 | **Event Graph** | `Cast To Character` 를 지우고 **`Cast To BP_JUN_CharacterBase`** 를 놓는다. `Object` ← `Try Get Pawn Owner` |
| 3 | 〃 | 실행 선: `Event Blueprint Initialize Animation` → `Cast` → `Set Character` → `Set MovementComponent` |
| 4 | 〃 | `As BP JUN Character Base` → `Set Character` 의 입력, 그리고 → `Get Character Movement` 의 `Target` → `Set MovementComponent` 의 입력 |
| 5 | 툴바 | **Compile** → PIE 로 걷기 · 점프가 예전과 같은지 본다 |

Property Access 목록은 **컴파일한 뒤에** 새 타입으로 바뀐다. ⑥ 노드를 이미 만들어 두었으면 경로를 다시 고른다.

**C-1. 계산**


함수의 **맨 끝**(`Set FootIKAlpha` 뒤)에 실행 선을 이어 붙인다. 앞에 두면 `bShouldMove` · `bIsFalling` 이 한 프레임 전 값이다.

| 순서 | 노드 | 연결 |
|------|------|------|
| ① | **Clamp (Float)** | `Value` ← `Get GroundSpeed`, `Min` ← `Get WalkAnimSpeed`, `Max` ← `Get RunAnimSpeed` |
| ② | **Set MoveAnimSpeed** ← ① | 실행: `Set FootIKAlpha` → 이 노드 |
| ③ | **Safe Divide** | `A` ← `Get GroundSpeed`, `B` ← ① 의 결과 (0 으로 나눠도 오류가 나지 않는 나누기) |
| ④ | **Clamp (Float)** | `Value` ← ③, `Min` = **0.5**, `Max` = **1.5** |
| ⑤ | **Set StrideScale** ← ④ | 실행: ② → 이 노드 |
| ⑥ | **Property Access** | 경로 `Character` → `AnimFeatures` → `bStrideWarping`. `AnimFeatures` 가 안 보이면 C-0 이 빠졌거나 컴파일하지 않은 것이다 |
| ⑦ | **Is Slot Active** → **NOT Boolean** | `Slot Node Name` = `DefaultSlot` |
| ⑧ | **AND Boolean** (핀 4개) | ⑥ · `Get bShouldMove` · (`Get bIsFalling` → NOT) · ⑦ |
| ⑨ | **Set bUseStrideWarping** ← ⑧ | 실행: ⑤ → 이 노드 |

- **⑧ 이 스위치 하나로 끝나지 않는 이유** — SW 는 `ik_foot_l` · `ik_foot_r` 가 발목에 붙어 있다고 믿는다. 재 보니 **걷기 · 뛰기 클립만** 붙어 있다.

  | 클립 | 발목과 `ik_foot` 의 최대 거리 |
  |------|------|
  | Walk · Run | 0.4cm · 1.1cm ✅ |
  | Idle | 16cm ❌ |
  | Jump Start · FallLoop · Land | 61 · 30 · 18cm ❌ |
  | Atk Combo 01 · 02 · 03 | 64 · 65 · 174cm ❌ |

  그래서 걷고 뛸 때만 켠다. 나머지 클립도 마야에서 `ik_foot` 을 발목에 붙여 다시 베이크하면 이 조건을 줄일 수 있다.
- `Is Slot Active` 는 엔진에 `BlueprintThreadSafe` 로 표시돼 있다(5.8 소스 확인). 비슷한 `Is Any Montage Playing` 은 그 표시가 없으니 쓰지 않는다.

**D. 템플릿 — AnimGraph 에 값 꽂기** (두 곳)

| 어디 | 할 일 |
|------|-------|
| `LocomotionSM` → `Move` 상태 → 블렌드스페이스 노드 | X(`Speed`) 입력을 `GroundSpeed` → **`MoveAnimSpeed`** 로 바꾼다 |
| `AnimGraph` → `LL_SkeletalControls` 노드 | 노드 선택 → Details 에서 `bUseStrideWarping` · `StrideScale` 의 핀 표시를 켠다(지금은 `FootIKAlpha` 핀만 나와 있다) → 같은 이름의 변수를 각각 Get 해서 잇는다 |

- **둘째 줄을 빠뜨리면** 레이어는 템플릿의 변수가 아니라 핀의 기본값 `false` · `0.0` 을 받는다. 이름이 같다고 저절로 이어지지 않는다.
- 첫 줄은 ON / OFF **양쪽에 똑같이** 적용된다. 그래야 차이가 SW 하나만 남는다. 대신 걷기보다 느릴 때(스틱을 살짝 민 경우) 대기 포즈와 섞이지 않고 걷기 클립이 그대로 나오므로, SW 가 꺼진 쪽은 전보다 더 미끄러진다.

**E. `ABP_Vivian_Layers` → `LL_SkeletalControls` — 노드 설정**

이미 놓은 배치(`Input Pose → Local To Component → Stride Warping → Component To Local → Control Rig`)와 `StrideScale` 연결은 맞다. 아래를 채운다.

| Stride Warping 노드 (Details) | 값 | 지금 |
|------|------|------|
| `Mode` | Manual | ✅ |
| **`Stride Direction`** | **(0, 1, 0)** | ❌ (1, 0, 0) |
| `Pelvis Bone` | `Hips` | ❌ None |
| `IK Foot Root Bone` | `Armature` | ❌ None |
| `Foot Definitions` [0] | `IK Foot Bone` : `ik_foot_l`<br>`FK Foot Bone` : `Left_ankle`<br>`Thigh Bone` : `Left_leg` | ❌ 빈 배열 |
| `Foot Definitions` [1] | `IK Foot Bone` : `ik_foot_r`<br>`FK Foot Bone` : `Right_ankle`<br>`Thigh Bone` : `Right_leg` | ❌ 빈 배열 |
| `Alpha Input Type` | **Bool Value** → 새로 나온 Bool 핀 ← `Input Pose` 의 `bUseStrideWarping` | ❌ Float, 1 고정 |
| `Alpha Bool Blend` | `Blend In Time` : **0.15**<br>`Blend Out Time` : **0.15** | ❌ 0 |

- **`Stride Direction` 이 X 가 아니라 Y 인 이유** — 이 값은 캐릭터가 아니라 **메시 기준** 방향이다. Vivian 은 메시를 Yaw −90° 돌려 붙여서 메시의 앞이 +Y 다(걷기 클립의 루트도 +Y 로 나아간다). (1, 0, 0) 이면 보폭이 아니라 **다리 사이 폭**이 바뀐다.
  - **액터의 앞은 +X 다.** `Get Actor Forward Vector`, 캡슐의 파란 화살표(`Arrow`), `Orient Rotation to Movement` 가 모두 액터의 +X 를 앞으로 본다.
  - **스켈레탈 메시 에셋은 보통 +Y 를 본다.** 마야(Y 가 위)에서 +Z 를 보고 만든 캐릭터를 FBX 로 언리얼(Z 가 위)에 가져오면 축이 바뀌어 +Y 를 보게 된다. 엔진 마네킹(Manny · Quinn)도 에셋은 +Y 를 보고, 그래서 템플릿 `BP_ThirdPersonCharacter` 의 `Mesh` 컴포넌트에도 회전 `(0, 0, -90)` 이 들어 있다.
  - **그래서 `Mesh` 컴포넌트를 Yaw −90° 돌린다** — +Y 를 −90° 돌리면 +X 가 되어 메시가 캡슐의 앞을 본다. 돌리지 않으면 +X 로 이동할 때 몸이 옆을 본 채 게걸음으로 미끄러진다.
  - 에셋을 마야에서 +X 로 다시 내보내지 않고 컴포넌트에서 돌리는 것이 일반적인 방법이다. 에셋을 돌리면 +Y 기준인 마네킹 애니메이션 · 리타겟 · 템플릿 에셋과 기준이 어긋난다.
  - **결과 — 애님 블푸 안의 방향은 메시 기준이다.** 액터의 앞(+X)과 메시의 앞(+Y)이 다르고, Stride Warping 처럼 컴포넌트 공간에서 계산하는 노드는 메시의 앞인 **(0, 1, 0)** 을 받아야 한다.
- 본이 비어 있으면 노드는 **경고 없이 건너뛴다.** 지금 아무 변화가 없는 것은 이 때문이다.

그다음 Stride Warping 과 `Component To Local` **사이에 `Leg IK` 노드**를 넣는다.

| Leg IK 노드 (Details) | 값 |
|------|------|
| `Legs Definition` [0] | `IK Foot Bone` : `ik_foot_l`<br>`FK Foot Bone` : `Left_ankle`<br>`Num Bones In Limb` : **2**<br>`Foot Bone Forward Axis` : **X** |
| `Legs Definition` [1] | `IK Foot Bone` : `ik_foot_r`<br>`FK Foot Bone` : `Right_ankle`<br>`Num Bones In Limb` : **2**<br>`Foot Bone Forward Axis` : **X** |
| `Alpha Input Type` · `Alpha Bool Blend` | Stride Warping 과 같게 (같은 `bUseStrideWarping`, 0.15) |

- **왜 필요한가** — Stride Warping 은 목표 본 `ik_foot_*` 을 옮기고 허벅지를 그쪽으로 돌릴 뿐, **무릎은 굽히지 않는다.** 보폭을 줄이면 다리가 남아 발이 바닥을 파고든다. Leg IK 가 무릎을 굽혀 발목을 목표에 맞춘다.
- `Foot Bone Forward Axis` 의 기본값은 Y 다. Vivian 의 발목은 X 축이 발끝을 향한다(잰 값).
- **`CR_Vivian_FootIK` 는 고치지 않는다.** Leg IK 를 지나면 `Left_ankle` 이 이미 옮긴 자리에 있으므로, 리그는 지금처럼 `Left_ankle` 을 읽으면 된다. `ik_foot_l` 로 바꾸면 대기 · 점프에서 발이 16 ~ 61cm 엉뚱한 곳으로 간다.

**F. 확인** — 쌍둥이의 `Vivian_Play` 만 `AnimFeatures` → `bStrideWarping` ✅, 둘 다 `bFootIK` 는 꺼서 SW 만 본다.

`bFootIK` 로 끄려면 [A000020-plan](A000020_foot_ik_control_rig_plan.md) "스위치 연결" 의 **②**(`Set bUseFootIK` ← Property Access `Character` → `AnimFeatures` → `bFootIK`)까지 되어 있어야 한다. 그 전에는 레벨에서 `bFootIK` 를 꺼도 템플릿의 `bUseFootIK` 기본값(true)이 쓰여 발 IK 가 켜져 있다. C-0 을 했으면 바로 할 수 있다.
→ **2026-12-21 연결 완료**([B000220-review](../review/B000220_warping_compare_p3_r1.md) 2.2 ①). 그 전의 육안 비교는 두 아바타 모두 발 IK 가 켜진 상태였다(둘이 같아 SW 비교는 유효). 이제 레벨의 `bFootIK` 가 그대로 적용된다.

| ☐ | 확인 | 기대 |
|---|------|------|
| ☐ | 컴파일 | 템플릿 · `ABP_Vivian` · `ABP_Vivian_Layers` 모두 경고 0 |
| ✅ | 보통 속도로 걷기 · 뛰기 | 둘이 **거의 같다** — `StrideScale` 이 1 이다. 고장이 아니다 |
| ✅ | `BP_Vivian` 의 `WalkSpeed` 를 **176** 으로 바꾸고 걷기 | OFF 는 발이 미끄러지고, ON 은 보폭이 짧아져 발이 붙는다 (사용자 육안 비교, 2026-12-21. `WalkSpeed` 는 294 로 되돌려 둠) |
| ☐ | `RunSpeed` 를 **809** 로 바꾸고 뛰기 | OFF 는 스케이트처럼 미끄러지고, ON 은 보폭이 길어진다 |
| ☐ | 콘솔 `a.AnimNode.StrideWarping.Debug 1` | 빨간 화살표가 **캐릭터 앞쪽**을 향하고 `Stride Scale` 숫자가 위 표와 같다. 옆을 향하면 `Stride Direction` 이 틀린 것 |
| ☐ | 서기 · 점프 · 공격 | ON 도 OFF 와 같은 포즈 |

- `[` · `]` 키는 **아직 동작하지 않는다** — `IA_Debug_SpeedScale` 에셋만 있고 캐릭터 · 컨트롤러 블루프린트에 연결이 없다. 만들기 전에는 위처럼 숫자를 직접 바꾸고, 끝나면 294 · 578 로 되돌린다.
- `[` · `]` 를 만든 뒤에도 **걷기 × 0.6** 과 **뛰기 × 1.4** 에서만 차이가 보인다. 걷기 × 1.4 · 뛰기 × 0.6 은 블렌드스페이스가 맞춰 준다.

> **확인 수준** — 변수 · 노드 · 핀 · 속도 세팅은 `unreal-mcp` 로, 클립 속도 · 본 거리 · 발목 축은 애니메이션을 직접 샘플링해 쟀다. 노드의 동작은 5.8 소스(`AnimNode_StrideWarping` · `AnimNode_LegIK`)로 확인했다.
> **이 풀이대로 만들어 PIE 로 돌려 보지는 않았다.** `Move` 상태의 X 연결 방식과 핀 표시 칸의 정확한 자리도 화면으로 보지 못했다.
> → 2026-12-21 사용자가 이 풀이대로 만들어 PIE 에서 ON / OFF 를 육안 비교했다. 만든 결과는 [B000220-review](../review/B000220_warping_compare_p3_r1.md) 가 `unreal-mcp` 로 점검했다.

> **Graph 모드**는 루트모션 시퀀스에서 속도를 스스로 계산한다(공식 문서). 루트 본이 확정되면(A000010 P0) Graph 모드와 Manual 모드도 비교해 본다.
> 실무에서는 재생 속도(Play Rate)를 어느 범위까지 맞추고 나머지를 SW 로 맡기는 조합을 많이 쓴다 — P6 선택 과제.

### P4. Distance Matching (1일 + 애니메이션 제작) ☐

> **2026-12-25 — `Start` · `Stop` 모두 [A000080-plan](A000080_neutral_start_stop_turn_plan.md) 이 맡는다.** 새로 만들지 않고 리타깃한 `Neutral` 클립을 쓴다. 이 P4 에는 ON / OFF 비교만 남는다.
> **2026-12-22 — `Stop` 은 [A000070-plan](A000070_stop_transition_foot_lock_plan.md) 이 맡는다.** 아래에서 `Stop` 상태 · `Anim_WalkStop` · `Anim_RunStop` · Stop 클립은 그 계획서대로 만들고, 여기에는 `Start` 만 남는다.
> 캡슐이 선 뒤에는 거리가 아니라 시간으로 재생해야 한다는 점(A000070 P3 의 4)이 아래 `Stop` 줄에 빠져 있다.

**애니메이션 (사용자 작업 · 마야)** — 루트모션 있음, 30fps, 이름은 이름 규칙 2장

| 에셋 | 내용 | 루트 |
|------|------|------|
| `AS_Vivian_Loco_Walk_Start_Fwd` | 정지 → 걷기 속도까지 가속 | 이동 (루트모션) |
| `AS_Vivian_Loco_Walk_Stop_Fwd` | 걷기 → 정지 | 이동 |
| `AS_Vivian_Loco_Run_Start_Fwd` · `AS_Vivian_Loco_Run_Stop_Fwd` | 뛰기 판 | 이동 |

- 임포트 후: 거리 커브 모디파이어 적용(커브 `Distance`) → Uniform Indexable 압축 지정.

**템플릿 변경**

| ☐ | 작업 |
|---|------|
| ☐ | `AnimSet` 변수 추가: `Anim_WalkStart` · `Anim_WalkStop` · `Anim_RunStart` · `Anim_RunStop` (자식이 채움) |
| ☐ | `LocomotionSM` 에 상태 `Start` · `Stop` — Idle → **Start** → Move → **Stop** → Idle |
| ☐ | `Start` = Sequence Evaluator. **On Become Relevant**: 시퀀스 지정 · 시간 0. **On Update**: `bDistanceMatching` 이면 `Advance Time by Distance Matching`(이번 프레임 이동 거리), 아니면 시간만큼 보통 진행 |
| ☐ | `Stop` = Sequence Evaluator. **On Update**: `bDistanceMatching` 이면 `Distance Match to Target`(예측 정지 지점까지 남은 거리), 아니면 보통 진행 |
| ☐ | Thread Safe Update 에 `DisplacementSinceLastUpdate` · 예측 정지 거리 계산 |

> DM 은 **본 이름을 쓰지 않는다** — 그래서 템플릿에 둘 수 있다. 스위치가 같은 상태 안의 분기라서 ON / OFF 의 차이는 **재생 시간을 정하는 방식 하나**뿐이다.

**비교** — 직선 주로에서 출발 · 정지. OFF 는 정지선을 지나치거나 못 미치며 발이 미끄러지고, ON 은 정지 지점에서 발이 멈춰야 한다.

### P5. Orientation Warping (1일 + 애니메이션 제작) ☐

OW 는 **몸이 보는 방향과 이동 방향이 다를 때**만 의미가 있다. 지금 캐릭터는 이동 방향으로 몸을 돌리는 방식이라, 먼저 **스트레이프 모드**를 만든다.

**애니메이션 (사용자 작업)** — `AS_Vivian_Loco_Walk_{Fwd, Bwd, Left, Right}` · `AS_Vivian_Loco_Run_{Fwd, Bwd, Left, Right}` (Fwd 는 이미 있음)

| ☐ | 작업 |
|---|------|
| ☐ | `BP_JUN_CharacterBase` 스트레이프 모드: `Orient Rotation to Movement` 끄고 `Use Controller Desired Rotation` 켬 (키 `5` 로 전환) |
| ☐ | 템플릿: `LocomotionAngle` = 이동 방향 − 몸 방향 (−180 ~ 180) |
| ☐ | **OFF 판** — 8방향 **2D 블렌드스페이스** `BS_Vivian_Loco_Walk_Dir` (가로 = 방향, 세로 = 속도). 흔한 기본 방식 |
| ☐ | **ON 판** — 가장 가까운 **카디널 사이클 하나**(Fwd / Bwd / Left / Right)를 고르고, 남은 각도(`LocomotionAngle − 카디널 각`)만큼 **Orientation Warping** 으로 하체를 비틂 |
| ☐ | OW 노드는 `ABP_Vivian_Layers` 의 `LL_SkeletalControls` — **Stride Warping 앞** (순서: OW → SW → Foot IK) |
| ☐ | 템플릿 `Move` 상태: `bOrientationWarping` 에 따라 블렌드스페이스(OFF) / 카디널 + 레이어 입력 `LocomotionAngle`(ON) 선택 |

**비교** — 8방향 마당에서 대각선 · 뒷걸음 대각선. OFF 는 두 방향 애니메이션이 섞이며 다리가 꼬이거나 미끄러지고, ON 은 한 방향 사이클의 발 디딤이 유지된 채 하체만 돌아야 한다.

### P6. 정리 · 녹화 (반나절) ☐

| ☐ | 항목 |
|---|------|
| ☐ | 기능마다 OFF / ON 쌍둥이 녹화 (DM · SW · OW · Foot IK, 각 10~20초) |
| ☐ | 전부 켠 상태의 성능 — `stat anim` · Unreal Insights 의 애님 스레드 시간 |
| ☐ | 결과를 `docs/review/` 에 검토 문서로 (무엇이 보였나 · 값 튜닝 기록) |
| ☐ | (선택) 재생 속도 맞춤 + SW 조합, Graph 모드 SW, 피벗(Pivot) DM |

---

## 3. 레이어 안의 노드 순서 (A000020 과 합친 최종형)

```
LL_SkeletalControls (ABP_Vivian_Layers)
  Input Pose
    → Orientation Warping   (Alpha ← bUseOrientationWarping, Angle ← LocomotionAngle 나머지)
    → Stride Warping        (Alpha ← bUseStrideWarping,     Scale ← StrideScale)
    → Leg IK                (Alpha ← Warping 과 같은 스위치 — 발목을 옮긴 ik_foot 에 맞춘다)
    → Control Rig  CR_Vivian_FootIK   (Alpha ← FootIKAlpha)
  Output Pose
```

- Warping 둘은 **발 IK 본을 옮기고**, **Leg IK** 가 발목을 그 본에 맞추고, Control Rig 는 **그 발목 위치 + 바닥 높이**로 다리를 푼다 (2026-12-20 — Leg IK 추가, 이유는 "P3 풀이" E · [A000020-plan](A000020_foot_ik_control_rig_plan.md) 결정 ④).
- Distance Matching 은 레이어가 아니라 **템플릿 상태기계 안**(재생 시간을 정하는 일)이다.

---

## 4. 만들 에셋 목록

| 에셋 | 위치 | 계획 |
|------|------|------|
| `F_JUN_AnimFeatures` | `000000_Common/Blueprint/` | P2 |
| `IMC_JUN_Debug` · `IA_Debug_*` (6개) | `000000_Common/Input/` · `Input/Action/` | P2 |
| `ABP_Vivian_Layers` | `000010_Vivian/Blueprint/` | A000020 P2 |
| `CR_Vivian_FootIK` | `000010_Vivian/Rig/` | A000020 P3 |
| `AS_Vivian_Loco_{Walk,Run}_{Start,Stop}_Fwd` | `000010_Vivian/Animation/Locomotion/` | P4 |
| `AS_Vivian_Loco_{Walk,Run}_{Bwd,Left,Right}` | `000010_Vivian/Animation/Locomotion/` | P5 |
| `BS_Vivian_Loco_Walk_Dir` (· `_Run_Dir`) | `000010_Vivian/Animation/Locomotion/` | P5 (OFF 판) |
| 압축 설정 에셋 (Uniform Indexable) | `000000_Common/Animation/` | P4 |

---

## 5. 위험 · 미확인 사항

| 위험 | 영향 | 대응 |
|------|------|------|
| 루트 본 없음 | DM 거리 커브 불가 · SW Graph 모드 불가 | A000010 P0 → `_v002`. SW 는 Manual 모드로 먼저 진행 가능 |
| 발 IK 본 없음 · 가상 본 미지원 | SW · OW 불가 | A000020 P1 B안 |
| 쌍둥이 궤적이 어긋남 | 나란히 비교가 흐려짐 | Rewind Debugger 녹화로 번갈아 보기 |
| 템플릿 상태기계가 커짐 (Start · Stop · 방향) | A000010 의 단순 구조가 복잡해짐 | 상태 Alias · 상태 안의 분기로 선을 줄이고, 바뀐 상태기계를 A000010 P3-4 그림에 반영 |
| 디버그 입력이 출시 빌드에 남음 | — | `IMC_JUN_Debug` 는 개발 빌드에서만 추가 |
| 이 계획서의 UE 동작 서술 중 에디터에서 직접 확인하지 않은 것 | — | P0 표의 확인 수준 참고. `unreal-mcp` 가 연결되면 MCP 로 점검 |

---

## 6. 참고

- Epic — [Distance Matching](https://dev.epicgames.com/documentation/en-us/unreal-engine/distance-matching-in-unreal-engine) (노드 · 플러그인 · 거리 커브 · Uniform Indexable 압축)
- Epic — [Pose Warping](https://dev.epicgames.com/documentation/en-us/unreal-engine/pose-warping-in-unreal-engine) (Stride · Orientation Warping, Graph / Manual 모드)
- Epic — [UAnimDistanceMatchingLibrary (API)](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationLocomotionLibraryRuntim-/UAnimDistanceMatchingLibrary)
- `JUN_Study/Graphics/005200` 커리큘럼 M2 (Distance Matching · Warping) · `005250` 캡슐 속도와 루트 속도
