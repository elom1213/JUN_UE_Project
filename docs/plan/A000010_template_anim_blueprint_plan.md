---
id: A000010-plan
title: 템플릿 애님 블푸 + Vivian 자식 애님 블푸 작업 계획서
type: plan
status: 계획
created: 2026-12-10
updated: 2026-12-16
engine: UE 5.8.4
tags: [unreal, animation-blueprint, template, vivian]
---

# A000010 — 템플릿 애님 블푸 + Vivian 자식 애님 블푸 작업 계획서

> **상태** 계획 · **생성** 2026-12-10 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **근거 문서** `JUN_Study/Graphics/` — 005200(커리큘럼 M1 · M2 · M4) · 005212 · 005215 · 005225 · 005250 · 005275

---

## 0. 목표 · 결론 먼저

**목표** — `SK_Vivian_v001` 이 걷기 · 뛰기 · 점프 · 공격을 하는 **조작 가능한 캐릭터**. 단, 애님 블푸는 Vivian 전용이 아니라
**여러 아바타가 공유하는 템플릿 하나 + 아바타마다 자식 하나** 구조로 만든다.

```
ABP_Template_Humanoid   (000000_Common, 스켈레톤 없음)   ← 상태기계 · 전이 규칙 · 속도 계산 · 몽타주 슬롯. 애니메이션 0개
        ▲ 상속
ABP_Vivian              (000010_Vivian, SKEL_Vivian_v001) ← 그래프 0개. "어느 칸에 어느 애니메이션" 만 채움
ABP_<Next>              (000020_…, 자기 스켈레톤)           ← 같은 방식
```

**결정 세 가지**

| # | 결정 | 이유 |
|---|------|------|
| ① | **UE 의 "Template" 애님 블푸**(스켈레톤 없음)를 부모로 쓴다 | `SKEL_Vivian_v001` 은 마네킹 계열이 아니다(본 이름 `Hips` · `Left_knee` · `Shadow_*` · `dyn_*` — MMD 계열 구조로 보임). 다음 아바타도 스켈레톤이 다를 가능성이 높다. **일반 부모 애님 블푸는 스켈레톤 하나에 묶여** 다른 스켈레톤의 자식을 만들 수 없지만, 템플릿은 묶이지 않는다 |
| ② | **애니메이션 칸은 변수(`AnimSet` 범주)로** 만들고 자식이 기본값을 채운다 | Lyra `ABP_ItemAnimLayersBase` → `ABP_RifleAnimLayers` 와 같은 *"로직은 Base, 데이터는 자식"* (005212 3.2 · 3.3). 칸 목록이 변수 패널에 보이고, UE Python 으로 일괄 세팅 · 검사할 수 있다. UE 의 Asset Override Editor 는 대안(P3-0 에서 확인) |
| ③ | **공격은 상태가 아니라 몽타주**, 템플릿은 `Slot` 자리만 둔다 | 상태기계는 "지속되는 상태" 를, 몽타주는 "일회성 동작" 을 맡는다(005200 M4). 공격 종류가 아바타마다 달라도 템플릿은 바뀌지 않는다 |

> **사용자 제안("상태기계와 상태에 대한 애니메이션 자리만 있는 마스터") 과의 관계** — 그대로 채택한다.
> 다만 "자리만" 에 **속도 · 낙하 같은 공통 판단 로직**까지 넣는다. 그래야 모든 아바타가 같은 조작감을 갖고, 전이 버그를 한 곳에서 고친다(005215 5.2 #2).

---

## 1. 구조

### 1.1 에셋 관계

```
BP_JUN_CharacterBase (Character)                         000000_Common/Blueprint
  ├ 입력: IA_Move · IA_Look · IA_Jump · IA_Sprint · IA_Attack_Combo · IA_Attack_Empower
  ├ 변수: WalkSpeed · RunSpeed · AttackMontage           ← 자식 BP 가 채움
  └ Mesh.AnimClass = (자식 BP 가 지정)
        ▲ 상속
BP_Vivian                                                 000010_Vivian/Blueprint
  ├ Mesh = SK_Vivian_v001, AnimClass = ABP_Vivian
  ├ WalkSpeed / RunSpeed = Vivian 애니의 실제 루트 속도   ← 005250 교훈 5
  └ AttackMontage = AM_Vivian_Atk_Combo

ABP_Template_Humanoid (Template, 부모 AnimInstance)      000000_Common/Animation
        ▲ 상속
ABP_Vivian (Target Skeleton = SKEL_Vivian_v001)           000010_Vivian/Blueprint
```

### 1.2 템플릿의 책임 분담 (005212 4.3 표를 이 프로젝트에 맞춘 것)

| 질문 | 답하는 곳 |
|------|-----------|
| 지금 서 있나 · 움직이나 · 공중인가 | **템플릿** — `LocomotionSM` · 전이 규칙 |
| 그 상태에서 **어떤 애니메이션**을 트나 | **자식** — `AnimSet` 변수 기본값 |
| 속도 · 낙하 여부 계산 | **템플릿** — Thread Safe Update |
| 이동 속도 숫자(MaxWalkSpeed) | **캐릭터 BP 자식** — 애니메이션의 실제 속도에 맞춰서 |
| 공격을 언제 트나 · 무엇을 트나 | **캐릭터 BP** (입력 → Play Montage) |
| 공격이 그래프 어디에 섞이나 | **템플릿** — `Slot` 노드 |

---

## 2. 단계 (Phase)

각 단계는 **완료 조건**을 만족해야 다음으로 넘어간다. ☐ 는 진행표.

### P0. 사전 확인 — 스켈레톤 · 임포트 (반나절)

`SKEL_Vivian_v001` 을 에디터에서 열어 확인한다. 이 결과가 P2 애니메이션 제작 규칙을 정한다.

| ☐ | 확인 | 왜 | 실패 시 |
|---|------|----|---------|
| ☐ | **루트 본이 무엇인가** — 에셋 문자열에 `Armature` · `Vivian` 이 보이고 `Hips` 가 있다. 계층 최상위가 원점 · 회전 0 · 스케일 1 인 단일 본인가 | 루트가 없거나 `Hips` 가 최상위면 루트모션 · Force Root Lock 이 동작할 자리가 없다(005200 M0 면접 질문) | 마야에서 `root` 본 추가 후 메시 재임포트 → `_v002` (스켈레톤 구조 변경이므로 **애니메이션 만들기 전에** 해야 한다) |
| ☐ | **`Armature` 본의 스케일** | Blender 경유 FBX 는 `Armature` 에 0.01/100 스케일이 남는 경우가 흔하다 | 소스에서 스케일 적용 후 재익스포트 |
| ☐ | 임포트 단위 · 키 · 축 — 캡슐(높이 약 180) 옆에 세워 키가 맞는가 | 캡슐 크기 · 이동 속도 숫자가 전부 cm 기준 | 마야 익스포트 단위 확인 |
| ☐ | 애님 커브 `Vivian_ncl_1~44` 의 정체 (모프 타깃 커브로 보임) | 표정 · 블렌드셰이프용이면 로코모션과 무관, 나중에 페이셜 단계에서 사용 | — |
| ☐ | `dyn_*` 본(머리 · 치마 · 리본 · 힐, 약 200개)은 애니메이션에서 **키를 넣지 않을지** 결정 | 2차 모션은 런타임 물리(AnimDynamics · Kawaii · Physics Asset)로 갈 계획이면 키가 있으면 충돌한다(`JUN_Study` 006000 · 006075) | 1단계는 키 없음 권장 |

**완료 조건** — 루트 본 규칙이 확정되어 아래 P2 표의 "루트" 열을 채울 수 있다.

### P1. 폴더 · 공용 에셋 준비 (반나절)

| ☐ | 작업 |
|---|------|
| ✅ | 폴더 생성 (2026-12-11 확인) — `JUN/000000_Common/{Animation, Blueprint, Input/Action, Level}` · `JUN/000010_Vivian/Animation/{Locomotion, Jump, Combat}` · `JUN/000010_Vivian/Blueprint` |
| ☐ | 템플릿의 `IA_Move` · `IA_Look` · `IA_Jump` 를 `000000_Common/Input/Action` 으로 **복제**(이동 아님) + 새로 `IA_Sprint`(Bool) · `IA_Attack_Combo`(Bool) · `IA_Attack_Empower`(Bool) — 에셋 생성은 2026-12-11 확인 |
| ☐ | `IMC_JUN_Default` — WASD · 마우스 · Space · **Left Shift = Sprint** · **마우스 왼쪽 = `IA_Attack_Combo`** · **마우스 오른쪽 = `IA_Attack_Empower`**(제안) |
| ☐ | `LVL_JUN_AnimTest` — 평지 + 경사 + 계단 + 낮은 턱(낙하 테스트). `LevelPrototyping` 메시 사용은 레벨 안에서만 허용 |

**완료 조건** — 경로 규칙 문서의 트리와 콘텐츠 브라우저가 일치.

### P2. 애니메이션 제작 사양 — 사용자 작업 (마야)

템플릿이 요구하는 **최소 세트**. 이것만 있으면 1단계가 돈다. 이름은 Vivian 기준, 다른 아바타는 `Vivian` 만 바꾼다.

| 템플릿 칸 (변수) | 에셋 | 루프 | 루트 (P0 결과로 확정) | 메모 |
|------------------|------|------|------------------------|------|
| `Anim_Idle` | `AS_Vivian_Loco_Idle` | ✅ | 고정 | 첫/끝 포즈 동일 |
| `BS_Locomotion` 샘플 | `AS_Vivian_Loco_Walk_Fwd` | ✅ | **직선 등속 이동** + 언리얼에서 Force Root Lock | 출렁임은 `Hips` 가 루트 기준으로. **한 사이클 이동거리 ÷ 시간 = 걷기 속도**를 기록 |
| `BS_Locomotion` 샘플 | `AS_Vivian_Loco_Run_Fwd` | ✅ | 위와 같음 | 뛰기 속도 기록 |
| `BS_Locomotion` | `BS_Vivian_Loco_WalkRun` (1D) | — | — | 언리얼에서 조립. 가로축 `Speed` 0 ~ 뛰기 속도. 샘플 좌표 = **위에서 기록한 실제 속도** |
| `Anim_JumpStart` | `AS_Vivian_Jump_Start` | ✗ | 고정 (수직 이동은 캡슐이) | 짧게 (0.2~0.4 초) |
| `Anim_FallLoop` | `AS_Vivian_Jump_FallLoop` | ✅ | 고정 | |
| `Anim_Land` | `AS_Vivian_Jump_Land` | ✗ | 고정 | 짧게. 길면 착지 후 조작이 묶인다 |
| (캐릭터 BP) `AttackMontage` | `AS_Vivian_Atk_Combo_01` (~`_03`) → `AM_Vivian_Atk_Combo` | ✗ | **루트모션 허용** (앞으로 내딛는 공격) | 시퀀스 `EnableRootMotion` ✅, 몽타주로 재생. 1단계는 1타만 있어도 된다 |

**공통 규칙**

- **30 fps**, 시작 프레임 0. FBX 파일 이름 = 에셋 이름.
- 사이클(루프)은 **끝 포즈 = 첫 포즈 + 루트 변위** (005250 5.3 규칙 3).
- 루트가 움직이는 로코모션은 언리얼에서 `EnableRootMotion` ✅ + `Force Root Lock` ✅ 짝으로 둔다 (005275 교훈 3). 화면은 제자리, 캡슐은 캐릭터 무브먼트가 움직인다.
- P0 에서 루트 본이 없다고 판명되고 메시를 다시 만들지 않기로 하면 → **인플레이스**로 만들고 사이클 속도 $v = 2L_{step}/T_{cycle}$ 를 표에 적는다 (005250 교훈 7).

**완료 조건** — 위 8개(콤보 1타 기준 6개 시퀀스 + 블렌드스페이스 + 몽타주) 임포트, 각 에셋을 애니메이션 에디터에서 재생해 루프 이음매 · 루트 동작 확인.

> P2 는 P3 와 **병행 가능**하다. 템플릿은 애니메이션 없이 먼저 만들 수 있다.
> Vivian 애니메이션이 나오기 전에 템플릿을 검증하고 싶으면, `Developers/` 에 **임시 자식 `ABP_Test_Mannequin`**(스켈레톤 `SK_Mannequin`,
> 칸에는 템플릿 콘텐츠의 `MM_Idle` · `BS_Idle_Walk_Run` · `MM_Jump` · `MM_Fall_Loop` · `MM_Land`)을 만들어 돌려 본다.
> 이것 자체가 "스켈레톤이 다른 두 자식이 같은 템플릿을 쓴다" 는 3장 테스트의 예행연습이다. 검증 후 삭제.

### P3. 템플릿 애님 블푸 `ABP_Template_Humanoid` 만들기 (1~2일)

#### P3-0. 기능 확인 (먼저, 30분) ☐

템플릿 애님 블푸의 동작을 5.8 에서 직접 확인한다. 이 계획의 ② 결정이 여기에 걸려 있다.

| ☐ | 확인 | 기대 | 안 되면 |
|---|------|------|---------|
| ✅ | 생성 대화창에서 **Template** 선택(스켈레톤 없이) 가능 | 가능 (UE 5.1+ 기능) | — · 2026-12-11 확인: 에셋에 `bIsTemplate` 저장, 부모 `AnimInstance` |
| ✅ | 템플릿 안에서 `AnimSequenceBase` 변수를 `Sequence Player` 의 Sequence 핀에 **바인딩** 가능 | 가능 | 자식에서 **Asset Override Editor** 로 플레이어별 애셋 지정 — ② 를 이 방식으로 바꾼다 · 2026-12-14 확인: Sequence 를 핀으로 노출해 변수 Get 연결 (4개 상태) |
| ✅ | `BlendSpace` 변수를 `Blend Space Player` 에 바인딩 가능 | 가능 | 위와 같음 · 2026-12-14 확인: `Move` 의 Blend Space 핀에 `BS_Locomotion` Get 연결 (1D 에셋이 실제로 들어가는지는 P4 에서) |
| ☐ | 템플릿을 부모로, **스켈레톤을 지정한 자식** 생성 가능 | 가능 | — |
| ☐ | (참고) `Layered Blend per Bone` 처럼 **본 이름이 필요한 노드**를 템플릿에 둘 수 있나 | 스켈레톤이 없으므로 제한될 것으로 예상 | 상하체 분리는 2단계(6장)로 미룬다 — 1단계 공격은 전신 몽타주 |

> **확인 수준** — 위 "기대" 열은 UE 5.1 의 템플릿 애님 블푸 소개 내용을 근거로 한 것이고, **5.8 에디터에서 직접 확인하지 않았다**
> (`unreal-mcp` 연결 실패 상태에서 작성). P3-0 결과를 이 표에 적어 넣고 진행한다.

#### P3-1. 생성 · 클래스 설정 ✅

- 위치 `JUN/000000_Common/Animation/`, 이름 `ABP_Template_Humanoid`, **Template**, 부모 클래스 `AnimInstance`.
- Class Settings — `Use Multi Threaded Animation Update` ✅ (기본값 확인).
- Class Defaults — `Root Motion Mode` = **Root Motion from Montages Only** (기본값 그대로. 로코모션은 캡슐 구동, 공격 몽타주만 루트모션 — 005275 3.1 · 3.3).

> **2026-12-11 (MCP 확인)** — 부모 `AnimInstance`, `RootMotionMode = RootMotionFromMontagesOnly` 확인.
> `Use Multi Threaded Animation Update` 는 MCP 로 읽히지 않는 속성이라 에디터 Class Settings 에서 눈으로 확인할 것(기본값 ✅).

#### P3-2. 변수 ✅

| 범주 | 이름 | 타입 | Instance Editable | 설명 |
|------|------|------|:-:|------|
| `AnimSet` | `Anim_Idle` | Anim Sequence Base | ✅ | |
| `AnimSet` | `BS_Locomotion` | Blend Space | ✅ | 1D (Idle–Walk–Run). 1D 블렌드스페이스도 Blend Space 타입에 들어가는지 P3-0 에서 함께 확인 |
| `AnimSet` | `Anim_JumpStart` | Anim Sequence Base | ✅ | |
| `AnimSet` | `Anim_FallLoop` | Anim Sequence Base | ✅ | |
| `AnimSet` | `Anim_Land` | Anim Sequence Base | ✅ | |
| `State` | `Velocity` | Vector | | |
| `State` | `GroundSpeed` | Float | | XY 속도 크기 |
| `State` | `bShouldMove` | Bool | | `GroundSpeed > 3` **그리고** 가속 입력 있음 (템플릿 `ABP_Unarmed` 와 같은 판단) |
| `State` | `bIsFalling` | Bool | | |
| `Refs` | `Character` | Character (객체 참조) | | **위쪽으로의 Cast** — 항상 함께 있는 소유자이므로 허용 (005215 3.4) |
| `Refs` | `MovementComponent` | Character Movement Component | | |

> `BP_Vivian` 같은 **구체 클래스로 Cast 하지 않는다.** 템플릿이 아바타를 아는 순간 의존 방향이 뒤집힌다.

> **2026-12-11** — 11개 변수를 MCP 로 추가, 범주 지정, `AnimSet` 5개 Instance Editable ✅.

#### P3-3. 업데이트 로직 ✅ (2026-12-14 Property Access 3개 연결)

```
Event Graph
  Event Blueprint Initialize Animation
    → Try Get Pawn Owner → Cast To Character → Character 저장
    → Character.GetCharacterMovement → MovementComponent 저장

Blueprint Thread Safe Update Animation   (워커 스레드 — 005225 교훈 1·2)
    Property Access: MovementComponent.Velocity · IsFalling · CurrentAcceleration
    → Velocity, GroundSpeed = VectorLengthXY(Velocity)
    → bShouldMove = GroundSpeed > 3 AND Acceleration ≠ 0
    → bIsFalling
```

- 계산은 **Thread Safe 함수 안에서만.** Event Graph 의 `Update Animation` 은 쓰지 않는다.
- 컴파일 경고 *"… is not thread safe"* 가 뜨면 그 노드를 Property Access 로 바꾼다(005225 5.1).

> **2026-12-11 (MCP 작업 결과)**
> - ✅ `Event Blueprint Initialize Animation` → `Try Get Pawn Owner` → `Cast To Character` → `Set Character` → `Get Character Movement` → `Set MovementComponent`.
> - ✅ `BlueprintThreadSafeUpdateAnimation` 함수 추가: `GroundSpeed = VectorLengthXY(Velocity)`,
>   `bShouldMove = GroundSpeed > 3 AND VectorLengthSquared(Acceleration) > 0`, `Set Velocity`, `Set bIsFalling`. 컴파일 · 저장 OK.
> - ◐ **Property Access 노드 3개는 에디터에서 직접 연결해야 한다.** MCP 로 노드는 만들 수 있지만 경로(`Path`)를 쓸 수 없다.
>   지금은 해당 입력이 리터럴(`0,0,0` / `false`)이라 값이 항상 0 이다.
>   1. 함수 그래프에서 우클릭 → **Property Access** → `MovementComponent.Velocity` → `Set Velocity` 의 입력에 연결
>   2. **Property Access** → `MovementComponent.CurrentAcceleration` (Get Current Acceleration) → `VectorLengthSquared` 의 입력에 연결
>   3. **Property Access** → `MovementComponent.IsFalling` → `Set bIsFalling` 의 입력에 연결
>   4. 컴파일 → *not thread safe* 경고 0 확인 → 저장
> - 첫 시도에서 `MovementComponent` 를 직접 Get 해 함수를 부르자 컴파일 오류 *"Accessing an object reference is not thread-safe"* 가 났다 — 계획대로 Property Access 가 필수임을 확인.
> - Event Graph 의 기본 `Event Blueprint Update Animation` 노드는 비어 있는 채로 남아 있다(쓰지 않음).

#### P3-4. AnimGraph · 상태기계 ✅ (피드백 3회 — B000010 ~ B000030-review)

```
AnimGraph
  [LocomotionSM] → [Slot: DefaultGroup.DefaultSlot] → [Inertialization] → Output Pose

LocomotionSM
                ┌──────────── bShouldMove ────────────┐
    Entry → [Idle] ◀──────── NOT bShouldMove ──────── [Move]
       │                                                  │
       └──────── (Alias: Grounded = Idle + Move) ─────────┘
                 │ bIsFalling AND Velocity.Z > 0     │ bIsFalling (턱에서 떨어짐)
                 ▼                                    ▼
            [JumpStart] ── 남은 시간 비율 < 0.1 ──▶ [FallLoop]
                                                     │ NOT bIsFalling
                                                     ▼
                                                  [Land] ── bShouldMove 또는 남은 시간 < 0.1 ──▶ Idle / Move
```

| 상태 | 내용 | 바인딩 |
|------|------|--------|
| `Idle` | Sequence Player (Loop) | `Anim_Idle` |
| `Move` | Blend Space Player, X = `GroundSpeed` | `BS_Locomotion` |
| `JumpStart` | Sequence Player (Loop ✗) | `Anim_JumpStart` |
| `FallLoop` | Sequence Player (Loop) | `Anim_FallLoop` |
| `Land` | Sequence Player (Loop ✗) | `Anim_Land` |

- **State Alias `Grounded`** 로 Idle · Move → 점프/낙하 전이 선을 하나로 줄인다(005200 M1, Lyra 는 Alias 5개).
  - **2026-12-18 고침 — 별칭에 `Land` 도 넣는다** (`Grounded` = Idle + Move + **Land**). 위 그림대로 Idle · Move 만 넣으면 `Land` 에서 점프로 나가는 전이가 없어,
    착지 직후(0.78초 안) 다시 점프할 때 `JumpStart` 를 건너뛴다 — [B000120-review](../review/B000120_jump_restart_foot_ik_blend_r1.md).
- 전이 블렌드는 기본 크로스페이드 0.2초로 시작. `Inertialization` 노드를 최종 단에 미리 두어, 나중에 전이를 **Inertialization 블렌드**로 바꿔 비교할 수 있게 한다(005200 M1 실습 3).
- `Slot` 은 **`DefaultGroup.DefaultSlot` 하나**(전신). 몽타주가 이 슬롯을 쓴다.

**완료 조건** — 컴파일 경고 0, 템플릿 Size Map / Reference Viewer 에 `Vivian` · `Mannequin` 등 **구체 에셋 0개**.

> **피드백 기록** (진단 → 피드백 → 반영 결과는 각 문서에)
> - [B000010-review](../review/B000010_abp_template_p3-4_r1.md) — 2026-12-13, 1차본: JumpStart 규칙 · 빈 전이 4개 · 빈 상태 · Property Access 없음
> - [B000020-review](../review/B000020_abp_template_p3-4_r2.md) — 2026-12-14, 2차본: Vivian 에셋 직접 참조 · `Velocity.Y` · 전이 조건 변수화 질문
> - [B000030-review](../review/B000030_abp_template_p3-4_p4_r3.md) — 2026-12-14, P3 마무리 + P4: **P3-4 완료 조건 충족**, 다듬을 것 3개(끊어진 노드 · 블렌드스페이스 축 · JumpStart 길이)
> - [B000120-review](../review/B000120_jump_restart_foot_ik_blend_r1.md) — 2026-12-18, 착지 직후 재점프에서 `JumpStart` 가 안 나옴 = `Land` 가 별칭에 없어 0.78초 갇힘(**계획의 빈틈**, 위 별칭 줄 정정). PIE 재현 → 같은 날 반영 확인(완료, 사용자 확인)

### P4. 자식 애님 블푸 `ABP_Vivian` (반나절, P2 후) ✅ (2026-12-15 `AnimSet` 5칸 값 확인 — B000060-review)

| ☐ | 작업 |
|---|------|
| ✅ | 생성 — 부모 `ABP_Template_Humanoid`, Target Skeleton `SKEL_Vivian_v001`, 위치 `JUN/000010_Vivian/Blueprint/` |
| ✅ | Class Defaults → `AnimSet` 범주 5칸에 P2 의 에셋 지정. **Asset Override Editor 가 아니라 변수 칸에 넣는다** — 템플릿 노드는 변수에서 값을 받는다. (2026-12-14 의 ✅ 는 저장본 참조만 본 것이었고, 2026-12-15 에 변수 값을 읽으니 5칸 모두 `None`) |
| ✅ | 그래프는 **편집하지 않는다** (자식 애님 블푸는 그래프를 상속만 한다 — 고칠 게 생기면 템플릿을 고친다) |
| ☐ | 애님 블푸 에디터 프리뷰에서 `GroundSpeed` 등을 수동으로 바꿔 각 상태 재생 확인 |

### P5. 플레이어블 캐릭터 (1일)

| ☐ | 작업 |
|---|------|
| ☐ | `BP_JUN_CharacterBase` (부모 `Character`, `000000_Common/Blueprint`) — 템플릿 `BP_ThirdPersonCharacter` 의 카메라 · 이동 · 점프 로직을 **참고해 새로 구성**(템플릿 BP 를 부모로 쓰지 않는다) |
| ☐ | 변수 `WalkSpeed` · `RunSpeed`(Float), `AttackMontage`(Anim Montage) — 전부 Instance Editable, 기본값 없음 |
| ☐ | `IA_Sprint` Started/Completed → `MaxWalkSpeed` = `RunSpeed` / `WalkSpeed` |
| ☐ | `IA_Attack_Combo` → `AttackMontage` 가 재생 중이 아닐 때만 `Play Montage` (1단계는 1타. 콤보 섹션은 2단계). `IA_Attack_Empower` 는 강화 공격 몽타주가 생기면 같은 방식 |
| ☐ | `BP_Vivian` — 부모 `BP_JUN_CharacterBase`. Mesh = `SK_Vivian_v001`(캡슐 바닥에 발이 닿게 Z 오프셋 · 정면 −90° 회전), AnimClass = `ABP_Vivian`, 속도 · 몽타주 지정 |
| ☐ | `BP_JUN_GameMode` (Default Pawn = `BP_Vivian`) · `BP_JUN_PlayerController`(IMC 등록) → `LVL_JUN_AnimTest` 의 World Settings 에 지정 |

#### P5 상세 절차 (2026-12-14 추가)

위 표의 각 줄을 **어디를 눌러 무엇을 넣는지**까지 풀어 쓴 것이다. 순서대로 하면 된다.
메뉴 · 노드 이름은 UE 5.x 기준으로 적었고 **5.8 에디터에서 하나씩 눌러 확인한 것은 아니다** — 이름이 다르면 그 줄에 적어 둔다.

> **피드백 기록**
> - [B000040-review](../review/B000040_character_p5-1_p5-2_r1.md) — 2026-12-15, P5-1 · P5-2: IA 타입 · IMC 9줄 중 8줄 · 몽타주 계획대로, `IA_Look` 마우스에 Negate Y 없음(상하 반전)
> - [B000050-review](../review/B000050_character_p5-3_p5-4_r1.md) — 2026-12-15, P5-3 · P5-4: 뼈대는 계획대로 · Vivian 참조 0개, 고칠 것 3개(두 BP 미저장 · Rotation Rate 가 Pitch 칸에 · 공격이 `Triggered`)
> - [B000060-review](../review/B000060_character_p5-5_p5-8_r1.md) — 2026-12-15, 첫 플레이: 입력 없음 + `Accessed None`(컨트롤러 핀에 `Self` 없음) · A 포즈(`ABP_Vivian` 의 `AnimSet` 5칸 `None`) · `AttackMontage` 가 마네킹 몽타주

**지금 상태 (2026-12-14 MCP 로 확인)**

| 에셋 | 상태 | 할 일 |
|------|------|-------|
| `BP_JUN_CharacterBase` · `BP_JUN_GameMode` · `BP_JUN_PlayerController` | 부모 클래스만 맞는 **빈 껍데기**(변수 0 · 그래프 빈 것). 파일 안 경로가 아직 `…/Bluprint/…` | 내용을 채우고 **저장**한다. 저장만으로는 옛 경로 문자열이 지워지지 않았다(2026-12-15, B000050-review 고칠 것 1) — 동작에는 영향 없음 |
| `BP_Vivian` | **부모가 `None`** — 옛 경로 `…/Bluprint/BP_JUN_CharacterBase` 를 찾지 못한다 | 비어 있으므로 **지우고 새로 만든다** (P5-5) |
| `IA_Move` · `IA_Look` | Value Type 이 **`Boolean`** — 방향 · 마우스 값을 못 담는다 | `Axis2D (Vector2D)` 로 (P5-1) |
| `IA_Jump` · `IA_Sprint` · `IA_Attack_Combo` · `IA_Attack_Empower` | `Boolean` | 그대로 |
| `IMC_JUN_Default` | 매핑 0개 | 채운다 (P5-1) |
| `AM_Vivian_Atk_Combo` | 없음 | 만든다 (P5-2) |
| `BS_Vivian_Loco_WalkRun` | 축 0~100, 샘플 0 / 50 / 100 | 실제 속도로 (P5-6) |
| `SK_Vivian_v001` | 키 약 163cm (바운드 Z 0.7~162.8), 루트 본 `Armature` → `Hips` | 캡슐 · 메시 오프셋 계산에 사용 (P5-5) |

##### P5-1. 입력 — `IA_*` 값 타입과 `IMC_JUN_Default` ✅ (`IA_Look` Negate Y 반영 확인 2026-12-15)

1. `000000_Common/Input/Action/IA_Move` 를 열고 **Value Type = Axis2D (Vector2D)**. `IA_Look` 도 같게. 저장.
2. `IMC_JUN_Default` 를 열고 **Mappings** 의 `+` 로 액션을 추가, 액션마다 `+` 로 키를 추가한다.

| 액션 | 키 | Modifiers (키 줄을 펼쳐 `+`) | 결과 값 |
|------|----|------------------------------|---------|
| `IA_Move` | `W` | **Swizzle Input Axis Values** (Order `YXZ`) | Y = +1 (앞) |
| `IA_Move` | `S` | **Swizzle Input Axis Values** (`YXZ`) + **Negate** | Y = −1 (뒤) |
| `IA_Move` | `D` | 없음 | X = +1 (오른쪽) |
| `IA_Move` | `A` | **Negate** | X = −1 (왼쪽) |
| `IA_Look` | `Mouse XY 2D-Axis` | **Negate** — X ✗ · Y ✅ · Z ✗ (위로 밀면 위를 보게) | X = 좌우, Y = 상하 |
| `IA_Jump` | `Space Bar` | — | |
| `IA_Sprint` | `Left Shift` | — | |
| `IA_Attack_Combo` | `Left Mouse Button` | — | |
| `IA_Attack_Empower` | `Right Mouse Button` | — | 1단계는 매핑만, 로직 없음 |

> 키는 값을 X 축에 넣는다. `W` · `S` 는 Swizzle 로 X 를 Y 로 옮겨야 "앞뒤" 가 된다. Third Person 템플릿의 `IMC_Default` 가 같은 구성이니 막히면 열어서 비교한다(참조는 하지 않는다).

##### P5-2. 공격 몽타주 `AM_Vivian_Atk_Combo` ✅

1. `000010_Vivian/Animation/Combat/AS_Vivian_Atk_Combo_01` 우클릭 → **Create → Create AnimMontage**.
2. 이름을 `AM_Vivian_Atk_Combo` 로, 위치는 같은 `Combat/` 폴더.
3. 몽타주를 열어 확인 — 슬롯이 **`DefaultGroup.DefaultSlot`** (기본값. 템플릿의 `Slot` 노드와 같은 이름이어야 재생된다).
4. Asset Details → **Blend In 0.1 · Blend Out 0.2** 정도로 시작.
5. 1단계는 1타만. `_02` · `_03` 을 이어 붙여 섹션을 나누는 것은 2단계(6장 2번).

> 루트모션은 이미 준비돼 있다 — 시퀀스 `EnableRootMotion` ✅, 템플릿 `Root Motion Mode = Root Motion from Montages Only`. 몽타주 재생 중에는 캡슐이 애니메이션의 루트 이동을 따라간다.
> 재생해도 전진하지 않으면 애니메이션의 전진 값이 루트 본 `Armature` 가 아니라 `Hips` 에 들어 있는 것이다(P0 의 루트 본 확인 항목).

##### P5-3. `BP_JUN_CharacterBase` ✅ (B000050-review 고칠 것 반영 확인 2026-12-15. 조작 확인은 P5-8)

**(a) 컴포넌트** — Components 패널 `+ Add`

| 컴포넌트 | 이름 | 붙이는 곳 | 설정 |
|----------|------|-----------|------|
| Spring Arm | `CameraBoom` | `CapsuleComponent` | Target Arm Length `400` · **Use Pawn Control Rotation ✅** · Location Z `60` 정도(어깨 높이) |
| Camera | `FollowCamera` | `CameraBoom` | Use Pawn Control Rotation ✗ |

**(b) Class Defaults** (툴바 `Class Defaults`)

- `Use Controller Rotation Yaw` ✗ (Pitch · Roll 도 ✗) — 카메라를 돌려도 캐릭터 몸은 안 돈다.

**(c) `CharacterMovement` 컴포넌트 선택 → Details**

- **Orient Rotation to Movement ✅**, Rotation Rate Z(Yaw) `500` — 이동 방향으로 몸이 돈다. 칸 순서는 X = Roll · Y = Pitch · **Z = Yaw** 다(Y 칸에 넣지 않는다).
- `Jump Z Velocity` `500`, `Air Control` `0.35` 로 시작(나중에 조정).
- `Max Walk Speed` 는 건드리지 않는다 — 아래 그래프가 `WalkSpeed` 로 덮어쓴다.

**(d) 변수** — My Blueprint `+ Variable`, 셋 다 **Instance Editable ✅**, 기본값은 비워 둔다

| 이름 | 타입 | 범주 |
|------|------|------|
| `WalkSpeed` | Float | `Movement` |
| `RunSpeed` | Float | `Movement` |
| `AttackMontage` | Anim Montage (Object Reference) | `Combat` |

**(e) Event Graph** — 입력 이벤트는 그래프 우클릭 → `IA_Move` 검색 → **Enhanced Action Events** 아래 항목

```
Event BeginPlay
  → Set Max Walk Speed (Target = CharacterMovement) ← WalkSpeed

EnhancedInputAction IA_Move   [Triggered]
  Action Value → (핀 우클릭 Split Struct Pin → X, Y)
  Get Control Rotation → Break Rotator → Make Rotator (Yaw 만 연결, Pitch · Roll = 0) = YawRot
  → Add Movement Input (World Direction = Get Forward Vector(YawRot), Scale Value = Y)
  → Add Movement Input (World Direction = Get Right Vector(YawRot),   Scale Value = X)

EnhancedInputAction IA_Look   [Triggered]
  → Add Controller Yaw Input   (Val = Action Value X)
  → Add Controller Pitch Input (Val = Action Value Y)

EnhancedInputAction IA_Jump
  [Started]   → Jump
  [Completed] → Stop Jumping

EnhancedInputAction IA_Sprint
  [Started]   → Set Max Walk Speed ← RunSpeed
  [Completed] → Set Max Walk Speed ← WalkSpeed

EnhancedInputAction IA_Attack_Combo   [Started]
  → Is Valid (AttackMontage)                     — 비어 있으면 아무것도 안 함
  → Mesh → Get Anim Instance → Montage Is Playing (Montage = AttackMontage)
  → Branch — False 일 때만
  → Play Montage (In Skeletal Mesh Component = Mesh, Montage to Play = AttackMontage)
```

- `IA_Attack_Empower` 는 1단계에서 이벤트를 만들지 않는다(강화 공격 몽타주가 생기면 같은 모양으로).
- 이 BP 에는 **Vivian 에셋을 하나도 넣지 않는다** — Mesh 의 Skeletal Mesh Asset · Anim Class 도 비워 둔다. 채우는 것은 `BP_Vivian`.
- 컴파일 → 저장.

##### P5-4. `BP_JUN_PlayerController` ✅ (`Self` 연결 확인 2026-12-15 — B000060-review)

```
Event BeginPlay
  → Get Enhanced Input Local Player Subsystem   (Player Controller = Self)
  → Add Mapping Context (Mapping Context = IMC_JUN_Default, Priority = 0)
```

- 노드 검색어 `Enhanced Input Local Player Subsystem`. 컴파일 → 저장.
- **Player Controller 핀은 비워 두면 안 된다.** 우클릭 → `self` → **Get a reference to self** 를 만들어 연결한다.
  비어 있으면 서브시스템이 `None` 으로 나와 `Accessed None … AddMappingContext` 오류가 나고 입력이 전혀 들어가지 않는다(2026-12-15, B000060-review).

##### P5-5. `BP_Vivian` 다시 만들기

1. 지금의 `000010_Vivian/Blueprint/BP_Vivian` 을 **에디터에서 삭제**(부모가 `None` 인 빈 BP — 참조하는 에셋 없음).
2. `000010_Vivian/Blueprint/` 에서 우클릭 → **Blueprint Class** → 아래 **All Classes** 에서 `BP_JUN_CharacterBase` 검색 → 선택 → 이름 `BP_Vivian`.
3. Components 의 **Mesh (CharacterMesh0)** 선택 → Details

| 항목 | 값 | 이유 |
|------|----|------|
| Skeletal Mesh Asset | `SK_Vivian_v001` | |
| Animation Mode | Use Animation Blueprint | |
| Anim Class | `ABP_Vivian` | |
| Location Z | `−82` (= −Capsule Half Height) | 발바닥이 캡슐 바닥에 닿게 |
| Rotation Z (Yaw) | `−90` | 메시 정면을 캡슐의 +X(화살표)에 맞춤. 뷰포트에서 **파란 화살표와 얼굴 방향이 같은지** 보고, 반대면 `+90` |

4. **CapsuleComponent** — Capsule Half Height `82`, Capsule Radius `30` (키 163cm 기준. 팔 · 치마가 벽을 뚫으면 반지름을 키운다).
5. **Class Defaults** — `WalkSpeed` · `RunSpeed` = P5-6 에서 구한 숫자, `AttackMontage` = `AM_Vivian_Atk_Combo`.
6. 컴파일 → 저장.

##### P5-6. 속도 맞추기 — `WalkSpeed` · `RunSpeed` · 블렌드스페이스 축

세 숫자가 **같은 값**이어야 발이 안 미끄러진다: 애니메이션의 실제 속도 = 블렌드스페이스 샘플 좌표 = `MaxWalkSpeed`.

1. **속도 구하기** — 속도 = 한 사이클 동안 루트가 전진한 거리(cm) ÷ 길이(초). 길이는 Walk `1.5`초 · Run `1.7667`초.
   전진 거리는 마야에서 루트(`Armature`)의 마지막 프레임 이동값을 읽는 것이 가장 빠르다.
   언리얼에서 보려면 시퀀스를 열어 `Force Root Lock` 을 잠깐 끄고 마지막 프레임에서 캐릭터가 얼마나 나갔는지 본 뒤 **다시 켠다**.
2. **`BS_Vivian_Loco_WalkRun` 수정** — Asset Details → Axis Settings → Horizontal Axis: Maximum Axis Value = 뛰기 속도.
   그래프에서 샘플을 옮긴다 — Idle `0`, Walk = 걷기 속도, Run = 뛰기 속도.
3. `BP_Vivian` 의 `WalkSpeed` · `RunSpeed` 에 같은 숫자.
4. 구한 숫자를 이 문서 P2 표의 Walk · Run 메모 칸에 적는다.

##### P5-7. `BP_JUN_GameMode` 와 레벨

1. `BP_JUN_GameMode` → Class Defaults → **Default Pawn Class = `BP_Vivian`**, **Player Controller Class = `BP_JUN_PlayerController`**. 컴파일 → 저장.
2. `LVL_JUN_AnimTest` 를 열고 Window → **World Settings** → **GameMode Override = `BP_JUN_GameMode`**.
3. 레벨에 **Player Start** 가 있는지 확인(없으면 Place Actors 에서 추가, 바닥 위로). 저장.
4. Play — 이 레벨에서 바로 `BP_Vivian` 으로 시작한다. `DefaultEngine.ini` 의 기본 맵 · 게임모드는 아직 Third Person 템플릿 그대로 둔다.

> **의존 방향 메모** — 이 방법은 `000000_Common` 의 `BP_JUN_GameMode` 가 `BP_Vivian` 을 참조한다(Common → 아바타). 1단계는 그대로 가되,
> 아바타가 둘이 되면 Default Pawn Class 를 비우고 **레벨에 아바타 BP 를 배치 + Auto Possess Player = Player 0** 으로 바꾸면 Common 이 아바타를 모른다.
> P6 "의존 방향" 검증은 템플릿과 `BP_JUN_CharacterBase` 만 본다.

##### P5-8. 바로 해 볼 확인 (자세한 검증은 P6)

| 확인 | 안 되면 |
|------|---------|
| WASD 로 걷고 몸이 진행 방향으로 돈다 | 안 움직임 → **먼저 `BP_Vivian` 의 `WalkSpeed` 가 0 인지**(BeginPlay 가 `MaxWalkSpeed` 를 이 값으로 덮어쓴다), 그다음 `IMC` 매핑 · `BP_JUN_PlayerController` 의 Add Mapping Context · World Settings 의 GameMode. 앞뒤 대신 좌우로 감 → `W` · `S` 의 Swizzle |
| 계속 Idle 포즈로 미끄러진다 | 템플릿의 Property Access 경로 3개(`MovementComponent.Velocity` · `CurrentAcceleration` · `IsFalling`) |
| T 포즈 · A 포즈 / 메시 안 보임 | `BP_Vivian` Mesh 의 Anim Class · `ABP_Vivian` **Class Defaults** 의 `AnimSet` 5칸(Asset Override 가 아니라 변수 칸) |
| Shift 로 뛰고, 걷기 ↔ 뛰기 애니메이션이 바뀐다 | 블렌드스페이스 축(P5-6) · `RunSpeed` 값 |
| Space 로 점프 — JumpStart → FallLoop → Land | [B000030-review](../review/B000030_abp_template_p3-4_p4_r3.md) 다듬을 것 3번(JumpStart 길이) |
| 좌클릭으로 공격, 끝나면 로코모션 복귀 | `AttackMontage` 값 · 몽타주 슬롯 이름 |

**P5 완료 조건** — 위 6개가 동작하고, `BP_JUN_CharacterBase` 의 Reference Viewer 에 `000010_Vivian` 에셋이 없다.

> **2026-12-15 현재** — P5-5 ~ P5-7 의 값은 MCP 로 확인했고(B000060-review), 사용자가 "기대대로 움직인다" 고 알렸다.
> 뒤 절반(Vivian 참조 0개)은 충족. **앞 절반은 위 6줄을 하나씩 본 기록이 아직 없다** — 특히 점프 3단계, 공격 후 복귀, 마우스 상하 방향.
> 6줄을 통과하면 P6 으로 간다. 실행 파일 빌드는 [B000010-plan](B000010_windows_packaging_build_plan.md).

### P6. 검증 (반나절)

| ☐ | 항목 | 방법 | 기대 |
|---|------|------|------|
| ☐ | 상태 전이 | Rewind Debugger 로 녹화 | Idle ↔ Move ↔ JumpStart → FallLoop → Land 전이가 의도대로 |
| ☐ | 턱에서 떨어짐 | 낮은 턱에서 걸어 내려감 | JumpStart 를 건너뛰고 FallLoop |
| ☐ | **발 미끄러짐** | 걷기 · 뛰기 최고속에서 발 관찰 | `WalkSpeed` · `RunSpeed` = 블렌드스페이스 샘플 좌표 = 애니메이션 실제 속도 → 미끄러짐 없음 (005250 교훈 5) |
| ☐ | 공격 | 이동 중 · 정지 중 공격 | 전신 몽타주 재생, 루트모션으로 전진, 끝나면 로코모션 복귀 |
| ☐ | 의존 방향 | 템플릿 · `BP_JUN_CharacterBase` Reference Viewer | 아바타 에셋 0개 |
| ☐ | 스레드 | `showdebug animation`, 컴파일 경고 | Thread Safe 경고 0 |

**완료 조건** — 위 6개 통과 + 짧은 녹화 하나 (커리큘럼 M1 산출물 "상태 다이어그램 + 전이 영상" 의 첫 판).

---

## 3. 다음 아바타 추가 절차 (이 구조의 값어치를 확인하는 테스트)

새 아바타 `000020_X` 를 넣을 때 **템플릿 · Common 은 한 글자도 고치지 않는다.** 고쳐야 한다면 템플릿 설계가 잘못된 것 — 이 계획서에 기록한다.

1. `JUN/000020_X/` 를 `000010_Vivian` 과 같은 하위 구조로 생성, `SK_X_v001` 임포트(자기 스켈레톤).
2. P2 사양대로 `AS_X_*` · `BS_X_Loco_WalkRun` · `AM_X_Atk_*` 제작.
3. `ABP_X` = 템플릿의 자식, 스켈레톤 `SKEL_X_v001`, `AnimSet` 5칸 채움.
4. `BP_X` = `BP_JUN_CharacterBase` 의 자식, 메시 · AnimClass · 속도 · 몽타주 지정.
5. P6 검증표 재실행.

> 같은 스켈레톤을 쓰는 아바타(의상 교체 등)는 1~3 대신 **기존 자식 애님 블푸를 그대로** 쓰거나, 애니메이션만 다르면 자식을 하나 더 만든다.

---

## 4. 위험 · 미확인 사항

| 위험 | 영향 | 대응 |
|------|------|------|
| 템플릿에서 변수 바인딩이 안 됨 (P3-0) | 결정 ② 변경 | Asset Override Editor 경로. 나머지 계획은 그대로 |
| **본 이름이 필요한 노드는 템플릿에 못 둔다** (상하체 분리 · 풋 IK · 시선) | 1단계 공격이 전신 몽타주로 제한 — 달리며 공격하면 다리가 멈춘다 | 2단계에서 **ALI + Linked Anim Layer** 로 "본 의존 부분" 을 아바타 쪽 레이어로 뺀다 (6장) |
| 루트 본 부재 (P0) | 루트모션 공격 · Force Root Lock 불가 | 마야에서 루트 추가 → `SK_Vivian_v002`. **애니메이션 제작 전에** 결정 |
| 애니메이션 속도와 `MaxWalkSpeed` 불일치 | 발 미끄러짐 | P2 에서 속도 기록 → P5 에서 그 숫자를 그대로 입력 |
| `dyn_*` 본에 키가 들어감 | 2차 모션 런타임 물리와 충돌 | P0 에서 규칙 확정 |
| 이 계획서의 UE 동작 서술 중 에디터 직접 확인이 안 된 것 | — | `unreal-mcp`(127.0.0.1:8000) 가 연결되면 P0 · P3-0 을 MCP 로 점검 가능 |

---

## 5. 커리큘럼(005200)과의 연결

| 이 계획 | 커리큘럼 모듈 | 산출물로 쓰이는 것 |
|---------|---------------|--------------------|
| P3 상태기계 · Thread Safe Update | **M1** | 상태 다이어그램, 크로스페이드 vs Inertialization 비교 |
| P2 · P6 속도 맞춤 | **M2** (일부) | 발 미끄러짐 전/후 |
| P2 루트 규칙 · 공격 루트모션 | **M3** | 인플레이스 vs 루트모션 |
| P5 공격 몽타주 | **M4** (일부) | 공격 영상 |
| 템플릿 + 자식 구조, 아바타 2명 | M1 *"무기 · 캐릭터 타입별 교체 구조"* 면접 질문 | **"아바타를 추가해도 템플릿은 무수정"** 의 증거 |

---

## 6. 2단계 확장 (이 계획서 범위 밖 — 별도 계획서)

1. **상하체 분리 · 풋 IK** — 풋 IK 는 [A000020-plan](A000020_foot_ik_control_rig_plan.md) (Control Rig + `LL_SkeletalControls` 레이어). `ALI_Humanoid_Layers` 를 만들고, 템플릿에 `Linked Anim Layer` 노드(`UpperBodyBlend` · `SkeletalControls` 등, 입력 포즈를 받는 "필터" 레이어 — 005212 3.1)를 둔다. 본 이름이 필요한 노드는 **아바타별 레이어 애님 블푸**에서 구현.
   → 템플릿은 여전히 스켈레톤을 모르고, 본 의존 부분만 아바타 쪽으로 간다.
2. **콤보** — [A000050-plan](A000050_attack_combo_montage_plan.md) (`AM_*_Atk_Combo` 섹션 3개 + 입력 창 `Montage Notify Window` + 선입력. `ANS_JUN_AttackWindow` 는 만들지 않기로 했다).
3. **Distance Matching · Stride / Orientation Warping** — [A000030-plan](A000030_locomotion_warping_compare_plan.md) (ON / OFF 비교 장치 포함, M2).
4. **C++ `UJUNAnimInstance`** — 템플릿의 부모를 `AnimInstance` 에서 바꾸고 속도 계산을 `NativeThreadSafeUpdateAnimation` 으로 (커리큘럼 5.3 과제 2).
5. **계약 검증** — 자식 애님 블푸의 `AnimSet` 칸이 전부 찼는지 · 스켈레톤이 맞는지 · 루프 · 루트 규칙을 UE Python 으로 검사 (커리큘럼 M5). P2 표가 그 "계약 정의" 의 첫 판이다.
