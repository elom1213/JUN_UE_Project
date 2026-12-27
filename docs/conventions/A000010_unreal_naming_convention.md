---
id: A000010-convention
title: 언리얼 에셋 이름 규칙 — Project_JUN
type: convention
created: 2026-12-10
updated: 2026-12-27
tags: [unreal, naming, convention]
---

# A000010 — 언리얼 에셋 이름 규칙 — Project_JUN

> **생성** 2026-12-10 · **최종 갱신** 2026-12-27 (2.7 `BP_JUN_CharacterBase` 의 카테고리 · 2.2 걷기 180도 회전) · 이전 2026-12-25 (2.1 스타일 토큰 `Neutral` · 발 접미사 `_L` / `_R` · 이전: 2.6 피직스 에셋 · 변수 이름 — `KPS_` · `KLD_`, `DA_` 접두사 · `ABP_<Avatar>_PostProcess` · `PHY_<Avatar>_RigidBody` · 이전: `BPFL_` · `BPC_` 접두사, 2.5 시험용 애니메이션 이름, 문서 ID · frontmatter, `AS_` · `TX_` · `LVL_` 접두사, 폴더 번호 6자리 · 공격 IA)
> 경로 규칙은 [A000020-convention](A000020_unreal_folder_structure.md). 이 문서는 **파일 이름**만 다룬다.

---

## 0. 기본 틀

```
<Prefix>_<Owner>_<Descriptor>[_<Variant>][_<Index>][_v###]
```

| 토큰 | 뜻 | 예 |
|------|----|----|
| `Prefix` | 에셋 종류 (아래 1장 표) | `ABP` · `A` · `BS` |
| `Owner` | **누구 것인가** — 아바타 이름(`Vivian`), 또는 공용이면 범주 이름(`Template` · `JUN`) | `Vivian` |
| `Descriptor` | 무엇인가. 애니메이션은 `<Group>_<Action>` (2장) | `Loco_Walk` |
| `Variant` | 방향 · 단계 · 변형 | `Fwd` · `Start` · `Loop` |
| `Index` | 같은 것의 번호, **두 자리** | `01` |
| `_v###` | 버전. **DCC 에서 오는 메시 계열만** (3장) | `_v001` |

**공통 규칙**

- **ASCII 영문 · 숫자 · `_` 만.** 공백 · 한글 · `-` 금지 (쿠킹 · 패키징 · 스크립트에서 깨진다).
- 토큰 안은 **PascalCase** (`FallLoop`, `WalkRun`). 토큰 사이만 `_`.
- 같은 아바타의 에셋은 `Owner` 가 같으므로 콘텐츠 브라우저 검색 `Vivian` 한 번에 모인다.
- **마야에서 내보내는 FBX 파일 이름 = 언리얼 에셋 이름** 으로 맞춘다. 임포트 후 이름을 고치지 않아도 되게.

---

## 1. 접두사 (Prefix)

| 종류 | 접두사 | 예 | 비고 |
|------|--------|----|------|
| Skeletal Mesh | `SK_` | `SK_Vivian_v001` | 기존 |
| Skeleton | `SKEL_` | `SKEL_Vivian_v001` | 기존 |
| Physics Asset | `PHY_` | `PHY_Vivian_v001` | 기존. `Rigid Body` 노드 전용은 2.6 |
| **Data Asset** | `DA_` | `DA_Vivian_KawaiiLimits_Hair` | 접두사만으로는 어떤 클래스인지 모르므로 `Descriptor` 를 **클래스 종류**로 시작한다 (2.6) |
| Animation Sequence | `AS_` | `AS_Vivian_Loco_Walk_Fwd` | 외부 스타일 가이드(Allar 등)는 `A_` 지만, 다른 애니메이션 접두사(`BS_`·`AM_`·`AO_`)와 맞춰 `AS_` 로 쓴다. 템플릿 내용물의 `MM_`/`MF_` 는 Epic 마네킹 전용 표기 — 따라 하지 않는다 |
| Blend Space (1D/2D) | `BS_` | `BS_Vivian_Loco_WalkRun` | |
| Aim Offset | `AO_` | `AO_Vivian_Look` | |
| Animation Montage | `AM_` | `AM_Vivian_Atk_Combo` | |
| Animation Composite | `AC_` | | |
| Pose Asset | `PA_` | | |
| **Animation Blueprint** | `ABP_` | `ABP_Vivian` | 자식 애님 블푸 = `ABP_<Avatar>` |
| **템플릿 애님 블푸** | `ABP_Template_` | `ABP_Template_Humanoid` | 2.3 참고 |
| **포스트 프로세스 애님 블푸** (포프 애님 블푸) | `ABP_<Avatar>_PostProcess` | `ABP_Vivian_PostProcess` | 스켈레탈 메시 에셋에 붙는 것. 아바타마다 하나 |
| Anim Layer Interface | `ALI_` | `ALI_Humanoid_Layers` | 2단계 확장용 |
| Control Rig | `CR_` | `CR_Vivian_FootIK` · `CR_Vivian_Attach` | 끝 토큰은 **하는 일**. `Attach` = 부착 본을 몸에 붙이는 컨스트레인트 |
| IK Rig / Retargeter | `IKR_` / `RTG_` | `IKR_Vivian` · `RTG_Mannequin_To_Vivian` | |
| Blueprint (Actor) | `BP_` | `BP_Vivian` · `BP_JUN_CharacterBase` | |
| Blueprint Interface | `BPI_` | `BPI_JUN_Combat` | |
| Blueprint Function Library | `BPFL_` | `BPFL_JUN_Debug` | 외부 스타일 가이드(Allar)와 같다 |
| Blueprint Component (Actor Component) | `BPC_` | `BPC_JUN_DebugVectors` | `AC_` 는 위의 Animation Composite 가 쓰므로 쓰지 않는다 |
| Enum / Struct | `E_` / `F_` | `E_JUN_Gait` · `F_JUN_AnimSet` | |
| Input Action / Mapping Context | `IA_` / `IMC_` | `IA_Attack_Combo` · `IA_Attack_Empower` · `IMC_JUN_Default` | Input Action 은 Owner 생략 (게임 전체 공용). **IA 하나 = 버튼(입력 의도) 하나** — 콤보의 각 타는 IA 가 아니라 몽타주 섹션으로 나눈다 |
| Material / Instance / Function | `M_` / `MI_` / `MF_` | `M_Vivian_Toon` · `MI_Vivian_Body` | ⚠ `MF_` 는 마테리얼 함수 — 애니메이션에 쓰지 않는다 |
| Texture | `TX_` | `TX_Vivian_Body_D` | 접미사 `_D` 컬러 · `_N` 노멀 · `_ORM` · `_M` 마스크. 업계 표준(Epic 템플릿 · Allar)은 `T_` 지만, `T_` 는 검색 때 `Left_` · `Start_` 처럼 t 로 끝나는 단어와 겹치고 마야 원본도 `TX_` 라서 `TX_` 로 쓴다 (`AS_` 와 같은 이유) |
| Level | `LVL_` | `LVL_JUN_AnimTest` | 접두사는 모두 대문자. 템플릿 레벨 `Lvl_ThirdPerson` 은 고치지 않는 예외 |
| Anim Notify (BP) / Notify State | `AN_` / `ANS_` | `AN_JUN_Footstep` · `ANS_JUN_AttackWindow` | |

---

## 2. 애니메이션 이름 — 가장 많이 만들게 될 것

### 2.1 틀

```
AS_<Avatar>_<Group>[_<Style>]_<Action>[_<Phase>][_<Dir>][_<Foot>][_<Index>]
```

| Group | 범위 | Action 예 |
|-------|------|-----------|
| `Loco` | 서기 · 걷기 · 뛰기 · 스타트/스톱/피벗 | `Idle` · `Walk` · `Run` · `Sprint` |
| `Jump` | 점프 · 낙하 · 착지 | `Start` · `FallLoop` · `Land` |
| `Atk` | 공격 · 콤보 · 스킬 | `Combo` · `Empower` · `Skill` |
| `Hit` | 피격 | `Front` · `Back` |
| `Death` | 사망 | `Front` |
| `Emote` | 감정 · 연출 | `Wave` |
| `Test` | 기능 시험용. 게임에 쓰지 않는다 (2.5) | `SelfCol_ArmWrap` |

- **스타일(`Style`)** — 같은 동작을 다른 분위기로 만든 **한 벌**을 구분한다. 지금은 `Neutral`(GASP 마네킹의 기본 걸음을 리타깃한 세트) 하나. 아바타 고유 클립에는 붙이지 않는다 — `AS_Vivian_Loco_Walk_Fwd` 는 Vivian 고유, `AS_Vivian_Loco_Neutral_Walk_Fwd` 는 리타깃한 것. 폴더도 `Locomotion/<Style>/` 로 나눈다.
- **방향(`Dir`)** — `Fwd` · `Bwd` · `Left` · `Right` · `FwdLeft` · `FwdRight` · `BwdLeft` · `BwdRight`.
- **단계(`Phase`)** — `Start` · `Loop` · `Stop` · `Pivot` · `Turn` · `Land`. `Turn` 은 **몸이 도는** 방향 전환, `Pivot` 은 몸은 그대로 두고 이동 방향만 바꾸는 것(스트레이프). `Turn` 은 도는 방향 뒤에 각도를 붙인다 — `Run_Turn_Left_180`.
- **발(`Foot`)** — `L` · `R`. 왼발판 · 오른발판이 따로 있을 때만. `Stop` 은 **마지막에 앞으로 딛는 발**, `Start` · `Turn` 은 원본(GASP)의 `Lfoot` / `Rfoot` 을 그대로 옮긴다.
- **번호(`Index`)** — 콤보 1·2·3타, 같은 동작의 바리에이션. 항상 두 자리.

### 2.2 예 — Vivian 1단계 세트

| 에셋 | 뜻 |
|------|----|
| `AS_Vivian_Loco_Idle` | 대기 |
| `AS_Vivian_Loco_Walk_Fwd` | 걷기 앞 |
| `AS_Vivian_Loco_Run_Fwd` | 뛰기 앞 |
| `AS_Vivian_Loco_Neutral_Idle` · `AS_Vivian_Loco_Neutral_{Walk,Run}_Fwd` | 리타깃한 `Neutral` 세트의 대기 · 걷기 앞 · 뛰기 앞 |
| `AS_Vivian_Loco_Neutral_{Walk,Run}_{Start,Stop}_Fwd_{L,R}` | `Neutral` 세트의 걷기 · 뛰기 출발과 정지, 발마다 하나 |
| `AS_Vivian_Loco_Neutral_{Walk,Run}_Turn_{Left,Right}_180_{L,R}` | 걷다가 · 달리다 180도 돌아 반대로 가기. `Left` / `Right` = 도는 방향, `L` / `R` = 원본의 발 |
| `BS_Vivian_Loco_WalkRun` | 속도 1D 블렌드스페이스 (Idle–Walk–Run) |
| `AS_Vivian_Jump_Start` · `AS_Vivian_Jump_FallLoop` · `AS_Vivian_Jump_Land` | 점프 3단 |
| `AS_Vivian_Atk_Combo_01` ~ `_03` | 콤보 각 타 (시퀀스) |
| `AM_Vivian_Atk_Combo` | 위 셋을 섹션으로 묶은 몽타주 |

### 2.3 템플릿 · 공용 에셋

- 템플릿 애님 블푸는 `ABP_Template_<Body>` — `<Body>` 는 **같은 상태기계를 공유할 수 있는 몸 형태**(`Humanoid`, 나중에 `Quadruped` 등).
  아바타 이름을 넣지 않는다 — 템플릿은 어느 아바타도 몰라야 한다(의존 방향 — `JUN_Study/Graphics/005215` 10장 2번 *"의존 화살표는 위로만"*).
- 공용 게임플레이 에셋은 `Owner = JUN` — `BP_JUN_CharacterBase` · `BP_JUN_GameMode` · `IMC_JUN_Default`.

### 2.4 애님 블푸 안의 변수 이름

템플릿 안에서 자식이 채울 "애니메이션 칸" 과 런타임에 계산하는 값을 이름만 보고 구분한다.

| 범주 (Category) | 이름 규칙 | 예 | 누가 값을 넣나 |
|-----------------|-----------|----|----------------|
| `AnimSet` | `Anim_<Slot>` · `BS_<Slot>` | `Anim_Idle` · `BS_Locomotion` · `Anim_JumpStart` | **자식 애님 블푸** (Class Defaults) |
| `State` | 명사 · `b` 접두 불리언 | `GroundSpeed` · `Velocity` · `bIsFalling` · `bShouldMove` | 템플릿이 매 프레임 계산 |
| `Refs` | 참조 | `Character` · `MovementComponent` | 템플릿 초기화 |

### 2.5 시험용 애니메이션 (2026-12-20)

```
/Game/JUN/<아바타 폴더>/Animation/Test/<Topic>/AS_<Avatar>_Test_<Topic>_<Motion>_<Index>
```

| 토큰 | 뜻 | 예 |
|------|----|----|
| `Topic` | **무엇을 시험하나.** 폴더 이름 · 비교 레벨 이름과 같게 쓴다 | `SelfCol` → `LVL_Manny_SelfCol` |
| `Motion` | 동작을 보이는 대로 | `ArmWrap` (두 팔로 머리와 몸을 감쌈) |
| `Index` | 같은 동작의 변형. 하나뿐이어도 `01` 부터 | `01` |

- 예: `Animation/Test/SelfCol/AS_Manny_Test_SelfCol_ArmWrap_01`
- `test` · `new` · `final` 처럼 내용을 알 수 없는 이름은 쓰지 않는다.
- 게임 애니메이션은 `Test/` 를 참조하지 않는다. 그래야 시험이 끝나면 폴더째 지울 수 있다.
- `Level/` 폴더에는 레벨만 둔다. 레벨 안의 액터 이름은 `<Motion>_<Index>_Original` · `_Fixed`.

### 2.6 피직스 에셋 (2026-12-22)

```
DA_<Owner>_Kawaii<Kind>[_<Group>]
```

| `Kind` | 고를 클래스 (Kawaii Physics 1.22) | 담는 것 | 예 |
|--------|-----------------------------------|---------|----|
| `Limits` | `KawaiiPhysicsLimitsDataAsset` | 충돌체 (구 · 캡슐 · 박스 · 평면) | `DA_Vivian_KawaiiLimits_Hair` |
| `Constraints` | `KawaiiPhysicsBoneConstraintsDataAsset` | 이웃한 줄을 잇는 본 쌍 | `DA_Vivian_KawaiiConstraints_Skirt` |
| `Preset` | `KawaiiPhysicsPresetDataAsset` | 노드 설정 한 벌 | `DA_Vivian_KawaiiPreset_Hair_Back` |
| `Wind` | `KawaiiPhysicsWindPresetDataAsset` | 바람 프리셋 목록 | `DA_JUN_KawaiiWind` |

- **`Group`** 은 노드의 세팅 변수 `KPS_<Group>` 과 같은 말을 쓴다 — `Hair_Front` · `Hair_Side` · `Hair_Back` · `Ribbon` · `Skirt` · `Sleeve` · `Accessory`.
  여러 그룹이 함께 쓰는 에셋은 공통 부분까지만 적는다 — 앞 · 옆 · 뒷머리가 같이 쓰는 충돌체는 `_Hair`.
- **`Owner`** — 본 이름이 들어가는 `Limits` · `Constraints` · `Preset` 은 아바타 이름. 본을 모르는 `Wind` 만 공용 `JUN`.
- **`_v###` 를 붙이지 않는다.** 노드가 이름으로 참조한다 (3장).
- **`Rigid Body` 노드 전용 Physics Asset** 은 `PHY_<Avatar>_RigidBody`. 에디터에서 만드는 것이라 버전을 붙이지 않는다.
  메시의 기본 Physics Asset `PHY_<Avatar>_v###` 은 몸 충돌체만 담고, 흔들 몸체는 전용 에셋에 둔다.
- Kawaii 가 아닌 Data Asset 도 같은 틀이다 — `DA_<Owner>_<클래스 종류>[_<Variant>]`.

**`ABP_<Avatar>_PostProcess` 안의 변수** — Category 는 모두 `Physics`

| 변수 | 타입 | 담는 것 | KWI creator 가 붙인 이름 | 예 |
|------|------|---------|--------------------------|----|
| `KPS_<Group>` | `KawaiiPhysicsSettings` (구조체) | 흔들림 세팅 값 | `PS_base_0` | `KPS_Skirt` · `KPS_Hair_Back` |
| `KLD_<Group>` | `KawaiiPhysicsLimitsDataAsset` (오브젝트 참조) | 쓸 충돌체 에셋 | `LD_base_1` | `KLD_Skirt` · `KLD_Hair` |
| `bEnablePhysics` | Bool | 피직스 전체 켜고 끄기 | — | |

- 줄임말 — `KPS` = **K**awaii **P**hysics **S**ettings, `KLD` = **K**awaii **L**imits **D**ata Asset.
- `KPS_` 는 **노드마다 하나**, `KLD_` 는 **충돌체 에셋마다 하나**다. 앞 · 옆 · 뒷머리와 리본 노드는 `KLD_Hair` 하나를 같이 쓴다.
- `KLD_<Group>` 의 `Group` 은 기본값으로 넣는 에셋의 끝 이름과 같게 한다 — `KLD_Skirt` ← `DA_Vivian_KawaiiLimits_Skirt`.
- 변수에는 아바타 이름을 넣지 않는다. 다음 아바타의 포스트 프로세스 애님 블푸에서도 같은 이름을 쓴다.
- **KWI creator 의 노드를 붙여 넣으면 다음 그룹을 붙이기 전에 이름부터 바꾼다.** 툴은 그룹이 달라도 늘 `PS_base_0` · `LD_base_1` 로 만들어서, 그대로 두면 다음 그룹의 노드가 **앞 그룹의 세팅에 연결된다.**

### 2.7 `BP_JUN_CharacterBase` 의 카테고리 (2026-12-27)

변수와 함수에 **같은 카테고리 이름**을 쓴다. 타입이나 Pure 여부가 아니라 **어느 기능의 것인가**로 나눈다.

| 카테고리 | 담는 기능 | 변수 | 함수 |
|----------|-----------|------|------|
| `Movement` | 걷기 · 뛰기 속도와 감속 | `WalkSpeed` · `RunSpeed` · `WalkBraking` · `RunBraking` | — |
| `Movement\|Turn` | 급회전 | `TurnMontage` · `TurnMinSpeed` · `RunTurnMinSpeed` · `bIsTurning` · `TurnSection` | `CanTurn` · `GetTurnSection` |
| `Combat` | 공격 | `AttackMontage` | — |
| `Animation` | 애님 레이어 연결 | `AnimLayerClass` | — |
| `Camera` | 줌 · 카메라 전환 | `ZoomMin` · `ZoomMax` · `ZoomStep` · `ZoomTarget` · `ZoomFrom` | — |
| `Debug` | 비교 · 시험용. 게임에는 필요 없는 것 | `AnimFeatures` · `MirrorPawns` | `UpdateFeatureLabel` |

(표의 `\|` 는 에디터에 `|` 로 적는다. 하위 카테고리를 만드는 기호다.)

**새 함수를 만들 때**

1. 그 함수가 다루는 변수의 카테고리를 그대로 쓴다.
2. 맞는 기능이 없으면 새 카테고리를 만든다. `Default` 에 남겨 두지 않는다.
3. 큰 기능 안에서 한 묶음이 따로 생기면 하위로 나눈다 (`Movement|Turn` 처럼). 두 단계까지만 쓴다.
4. `Functions` · `Pure` · `Utility` 처럼 무슨 기능인지 알 수 없는 이름은 쓰지 않는다.

---

## 3. 버전 접미사 `_v###`

- **붙이는 것**: 마야에서 익스포트되는 **메시 · 스켈레톤**과 그때 함께 생기는 **피직스**(`SK_` `SKEL_` `PHY_`). 기존 `SK_Vivian_v001` 규칙을 잇는다.
- **붙이지 않는 것**: 애니메이션 · 블렌드스페이스 · 몽타주 · 애님 블푸 · BP · Data Asset · `PHY_<Avatar>_RigidBody`. 이들은 **다른 에셋이 이름으로 참조**하므로
  버전마다 이름이 바뀌면 참조를 매번 고쳐야 한다. 애니메이션의 버전은 마야 원본 파일 쪽에서 관리하고, 언리얼에서는 **재임포트로 덮어쓴다.**
- ⚠ 메시 버전을 올릴 때(`v002`)는 **스켈레톤을 새로 만들지 말고 기존 `SKEL_Vivian_v001` 에 임포트**하는 것이 원칙이다.
  스켈레톤이 바뀌면 그 아바타의 모든 애니메이션 · 자식 애님 블푸가 따라 바뀌어야 한다. 스켈레톤 이름의 `_v001` 은 "본 구조 버전" 으로 읽는다.

---

## 4. 현재 에셋과의 차이 (2026-12-10 관찰)

`/Game/JUN/000010_Vivian/` 의 기존 에셋 중 위 규칙과 다른 것. **지금 고치지 않는다** — 이름 변경은 리다이렉터를 만들고,
머티리얼은 메시 슬롯과 엮여 있어 에디터에서 한 번에 정리하는 게 안전하다. 정리할 때는 에디터에서 Rename → 폴더 우클릭 **Fix Up Redirectors**.

| 현재 | 규칙상 | 메모 |
|------|--------|------|
| `mtl_cloth` · `mtl_face_*` · `mtl_hair*` (17개) | `M_Vivian_*` 또는 `MI_Vivian_*` | 마야 셰이더 이름이 그대로 들어온 것. 공용 부모 `M_` + 인스턴스 `MI_` 로 정리 권장 |
| `lambert1` | 삭제 또는 `MI_Vivian_Default` | 마야 기본 셰이더가 따라 들어온 것 — 쓰이는 슬롯이 있는지 먼저 확인 |
| `TX_Body` · `TX_Cloth` · `TX_Face` · `TX_Hair` | `TX_Vivian_Body_D` … | 접두사는 그대로, Owner · 용도 접미사만 추가 |
| `SK_` · `SKEL_` · `PHY_Vivian_v001` | 그대로 | 규칙과 일치 |

> 새로 만드는 에셋은 **처음부터** 이 규칙을 따른다. 기존 에셋 정리는 별도 계획서로 뺀다.
