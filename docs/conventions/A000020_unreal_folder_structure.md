---
id: A000020-convention
title: 언리얼 Content 경로 구조 규칙 — Project_JUN
type: convention
created: 2026-12-10
updated: 2026-12-25
tags: [unreal, folder, convention, build]
---

# A000020 — 언리얼 Content 경로 구조 규칙 — Project_JUN

> **생성** 2026-12-10 · **최종 갱신** 2026-12-25 (`Locomotion/<Style>/` — 리타깃한 `Neutral` 세트)
> 이전 갱신 2026-12-22 (아바타 폴더에 `Physics/` — Data Asset · `Rigid Body` 전용 Physics Asset, `ABP_Vivian_PostProcess`, `Rig/` 에 `CR_Vivian_Attach`)
> 2026-12-16 (5장 패키징 결과물 — 저장소 루트 `Build/` 버전 폴더) · 2026-12-13 (4장 원본 · FBX 관리 규칙 — 원본 루트 미러, FBX 이름 = 에셋 이름, 재임포트 경로) · 2026-12-11 (문서 ID · frontmatter, `AS_` 접두사, 레벨 폴더 `Map` → `Level`, 레벨 접두사 `LVL_`, 폴더 번호 6자리 · 공격 IA · 레이어 에셋)
> 이름 규칙은 [A000010-convention](A000010_unreal_naming_convention.md).

---

## 0. 세 줄 요약

1. **내가 만든 것은 전부 `/Game/JUN/` 아래.** 템플릿(ThirdPerson · Mannequins · LevelPrototyping · Input …)은 **읽기 전용 참고서**로 두고 고치지 않는다.
2. `/Game/JUN/` 바로 아래는 **번호 폴더** — `000000_Common`(공용) + 아바타마다 `000010_Vivian` · `000020_…`.
3. **의존 화살표는 아바타 → Common 한 방향.** Common 안의 에셋은 어느 아바타 폴더도 참조하지 않는다. 아바타 폴더끼리도 서로 참조하지 않는다.

---

## 1. 트리

```
/Game/
├── JUN/                              ← 이 프로젝트의 모든 자작 에셋
│   ├── 000000_Common/                  ← 아바타에 묶이지 않는 공용. 어느 아바타도 참조하지 않는다
│   │   ├── Animation/
│   │   │   ├── ABP_Template_Humanoid       템플릿 애님 블푸 (스켈레톤 없음)
│   │   │   └── (2단계) ALI_Humanoid_Layers · Enum / Struct
│   │   ├── Blueprint/
│   │   │   ├── BP_JUN_CharacterBase        모든 플레이어블의 부모 Character
│   │   │   ├── BP_JUN_GameMode
│   │   │   └── BP_JUN_PlayerController
│   │   ├── Input/
│   │   │   ├── IMC_JUN_Default
│   │   │   └── Action/  IA_Move · IA_Look · IA_Jump · IA_Sprint · IA_Attack_Combo · IA_Attack_Empower
│   │   ├── Physics/                    (필요할 때) DA_JUN_KawaiiWind — 본 이름이 없는 공용 바람 프리셋만
│   │   └── Level/
│   │       └── LVL_JUN_AnimTest            애니메이션 검증용 레벨
│   │
│   ├── 000020_Manny/                   ← 시험용. 템플릿 `Characters/Mannequins` 참조를 허용하는 예외 (2026-12-20)
│   │   ├── Rig/ · Blueprint/ · Level/      팔 침투 보정 시험 (`JUN_Study` 의 Graphics/005375)
│   │   └── Animation/Test/<Topic>/         시험용 애니메이션 (이름은 A000010 2.5)
│   │
│   ├── 000010_Vivian/                  ← 아바타 하나 = 폴더 하나
│   │   ├── Rig/          SK_Vivian_v001 · SKEL_Vivian_v001 · PHY_Vivian_v001 · CR_Vivian_FootIK
│   │   │                 CR_Vivian_Attach   (부착 본 컨스트레인트. ABP_Vivian_PostProcess 가 쓴다 — A000040 F2.5)
│   │   │                 IKR_Vivian · RTG_Mannequin_To_Vivian   (IK Rig · Retargeter — 리그 데이터라 Rig 에 둔다)
│   │   ├── Physics/      DA_Vivian_Kawaii* · PHY_Vivian_RigidBody   (흔들림 전용 데이터. 이름은 A000010 2.6)
│   │   ├── Material/     (기존)
│   │   ├── Texture/      (기존)
│   │   ├── Animation/
│   │   │   ├── Locomotion/   AS_Vivian_Loco_* · BS_Vivian_Loco_*
│   │   │   │   └── Neutral/      AS_Vivian_Loco_Neutral_*   (리타깃한 스타일 한 벌. 이름은 A000010 2.1)
│   │   │   ├── Jump/         AS_Vivian_Jump_*
│   │   │   └── Combat/       AS_Vivian_Atk_* · AM_Vivian_Atk_* · (Hit · Death)
│   │   └── Blueprint/
│   │       ├── ABP_Vivian                  자식 애님 블푸 (부모 = ABP_Template_Humanoid)
│   │       ├── ABP_Vivian_Layers           본 의존 레이어 (Warping · Foot IK) — A000020 · A000030
│   │       ├── ABP_Vivian_PostProcess      포스트 프로세스 애님 블푸 (피직스) — SK_Vivian_v001 에 지정, A000040
│   │       └── BP_Vivian                   플레이어블 (부모 = BP_JUN_CharacterBase)
│   │
│   └── 000020_<NextAvatar>/            ← 다음 아바타. 000010_Vivian 과 같은 하위 구조를 복제
│
├── Characters/ · ThirdPerson/ · Input/ · LevelPrototyping/ …   ← UE 템플릿. 참고만, 수정 · 참조 금지
└── Developers/                        ← 개인 실험장. 여기 것을 JUN/ 에서 참조하지 않는다
```

---

## 2. 규칙과 이유

| 규칙                                                                                         | 이유                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **루트 폴더 하나(`JUN/`)**                                                                       | 템플릿 · 마켓 · Fab 에셋과 섞이지 않는다. 다른 프로젝트로 옮길 때 **Migrate 한 번**에 끝난다                                                                                                                     |
| **번호 폴더 6자리, 10 단위**                                                                       | 에셋 종류가 늘어날 때 앞자리로 대역을 나눌 여유(2026-12-11 사용자 결정, 4자리 → 6자리). 정렬 순서 고정, 사이 끼우기 가능. `000000` 은 Common 예약. 대역표는 미정 — [A000010-review](../review/A000010_content_structure_review.md) 6장 |
| **폴더 · 에셋 이름은 에디터 콘텐츠 브라우저에서만 바꾼다**                                                        | 탐색기에서 바꾸면 에셋 안에 적힌 경로가 그대로 남아 **참조가 끊긴다**(2026-12-11 `Bluprint` → `Blueprint` 사례). 바꾼 뒤 상위 폴더 우클릭 **Fix Up Redirectors**                                                           |
| **하위 폴더 이름은 단수 · PascalCase** (`Rig` · `Material` · `Texture` · `Animation` · `Blueprint`) | 기존 폴더(`Rig` · `Material` · `Texture`)가 단수 — **기존 에셋을 옮기지 않고** 규칙을 맞추기 위해 단수로 통일                                                                                                    |
| **아바타 폴더 구조는 전부 같다**                                                                       | 새 아바타 추가 = 폴더 복제 + 이름 바꾸기. 스크립트(UE Python)로 일괄 처리할 때 경로를 추측할 수 있다                                                                                                                  |
| **템플릿 애님 블푸는 Common 에**                                                                    | 템플릿은 어떤 스켈레톤에도 속하지 않는다. 아바타 폴더에 두면 "Vivian 것" 처럼 보이고, Vivian 폴더를 지우거나 옮길 때 같이 딸려 간다                                                                                                |
| **자식 애님 블푸는 아바타 폴더에**                                                                      | 자식은 그 아바타의 스켈레톤 · 애니메이션을 하드 참조한다 — 데이터와 같은 곳에 둔다                                                                                                                                   |
| **템플릿 콘텐츠를 참조하지 않는다**                                                                      | `IA_Move` 같은 것도 `JUN/000000_Common/Input` 으로 **복제해서** 쓴다. 나중에 템플릿 폴더를 지워도 JUN 이 깨지지 않는다                                                                                            |
| **`Developers/` 를 참조하지 않는다**                                                               | 패키징에서 빠질 수 있는 폴더다                                                                                                                                                                  |

**피직스 데이터를 `Physics/` 에 모으는 이유 (2026-12-22)**

| 에셋 | 자리 | 이유 |
|------|------|------|
| `DA_<Avatar>_Kawaii*` | `<아바타>/Physics/` | 폴더를 `DataAsset/` 처럼 **종류**로 나누지 않고 **용도**로 나눈다. Data Asset 은 앞으로 피직스가 아닌 데도 쓰인다 |
| `PHY_<Avatar>_RigidBody` | `<아바타>/Physics/` | `Rigid Body` 노드 하나만 쓰는 흔들림 데이터 |
| `PHY_<Avatar>_v###` | `<아바타>/Rig/` (그대로) | `SK_` 를 임포트할 때 함께 생기고 메시가 참조한다 |
| `CR_<Avatar>_Attach` | `<아바타>/Rig/` | 피직스와 함께 돌지만 흔들림 데이터가 아니라 리그다. 다른 Control Rig 와 같은 자리 |
| `ABP_<Avatar>_PostProcess` | `<아바타>/Blueprint/` | 다른 애님 블푸와 같은 자리 |
| `DA_JUN_KawaiiWind` | `000000_Common/Physics/` | 스켈레톤 · 본을 참조하지 않는다. 나머지 Kawaii 에셋은 본을 참조하므로 Common 에 두지 않는다 |

### 의존 방향 (화살표 = 하드 참조)

```
BP_Vivian ──▶ BP_JUN_CharacterBase              (000010 → 000000)
    │
    └──▶ ABP_Vivian ──▶ ABP_Template_Humanoid    (000010 → 000000)
             │
             └──▶ AS_Vivian_* · BS_Vivian_* · SKEL_Vivian_v001   (000010 내부)

000000_Common 에서 000010 으로 가는 화살표 = 0 개   ← 이 숫자가 깨지면 구조가 무너진 것
```

**검사법** — `ABP_Template_Humanoid` · `BP_JUN_CharacterBase` 에 우클릭 **Size Map** / **Reference Viewer** 를 띄워
`Vivian` 이 보이면 누군가 아래쪽으로 참조를 걸었다(`JUN_Study/Graphics/005215` 3.4).

---

## 3. 기존 구조와의 관계 (2026-12-10 관찰)

- 현재 `/Game/JUN/000010_Vivian/{Rig, Material, Texture}` 만 있다 → **위 트리는 이 셋을 그대로 둔 채 확장**한다. 옮길 에셋 없음.
- `/Game/JUN/000000_Common/` · `000010_Vivian/Animation` · `000010_Vivian/Blueprint` 는 계획서 [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P1 에서 만든다.
- 템플릿 레벨 `Lvl_ThirdPerson` 은 참고용으로 남기고, 검증은 `LVL_JUN_AnimTest` 에서 한다.

## 4. 디스크 쪽 (원본 · FBX)

언리얼 밖의 원본(마야 씬 · FBX · 텍스처 이미지)은 이 저장소 밖, **원본 루트**에 두고 `/Game/JUN/` 과 같은 구조로 관리한다.
목적 — **FBX 경로와 이름만 보고 어느 언리얼 에셋을 만들거나 덮어쓰는 파일인지 바로 안다.**

### 4.1 원본 루트

```
E:\011_Project_JUN_Src\          ↔  /Game/JUN/
```

- 원본 루트는 언리얼 `Content/` **밖**에 둔다. 안에 두면 에디터 자동 임포트(Auto Reimport)가 FBX 를 건드릴 수 있다.
- 원본 루트는 git 에 들어가지 않는다 → **백업은 따로** 한다(클라우드 동기화 또는 LFS 저장소 — 미정).

### 4.2 대응 규칙 (한 줄)

```
<원본 루트>\<번호폴더>\<하위경로>\<에셋이름>.fbx   ↔   /Game/JUN/<번호폴더>/<하위경로>/<에셋이름>
```

| 원본 | 언리얼 에셋 |
| --- | --- |
| `E:\011_Project_JUN_Src\000010_Vivian\Rig\SK_Vivian_v001.fbx` | `/Game/JUN/000010_Vivian/Rig/SK_Vivian_v001` |
| `E:\011_Project_JUN_Src\000010_Vivian\Animation\Locomotion\AS_Vivian_Loco_Walk_Fwd.fbx` | `/Game/JUN/000010_Vivian/Animation/Locomotion/AS_Vivian_Loco_Walk_Fwd` |
| `E:\011_Project_JUN_Src\000010_Vivian\Texture\T_Vivian_Body_D.png` | `/Game/JUN/000010_Vivian/Texture/T_Vivian_Body_D` |

- **폴더 이름은 대소문자까지 언리얼과 같게** 쓴다(`Rig`, `RIg` 아님). 윈도우는 대소문자를 가리지 않아 티가 안 나지만, 스크립트 비교 · git 에서는 다른 경로다.
- **하위 폴더 깊이도 같게** 쓴다. 언리얼이 `Animation/Locomotion/` 이면 원본도 `Animation\Locomotion\`.
- 마야 씬(`.ma`)은 FBX 와 **같은 폴더 · 같은 이름**에 둔다 — `AS_Vivian_Loco_Walk_Fwd.ma` → `AS_Vivian_Loco_Walk_Fwd.fbx`.

### 4.3 미러는 "임포트로 생기는 에셋"만

원본 루트에는 **파일을 임포트해서 생기는 에셋의 폴더만** 만든다. 에디터에서 만드는 에셋은 원본 파일이 없다.

| 원본이 있음 (원본 루트에 폴더 있음) | 원본이 없음 (원본 루트에 폴더 없음) |
| --- | --- |
| `SK_` (스켈레탈 메시) → `Rig\` | `SKEL_` · `PHY_` — `SK_` 임포트 때 자동 생성 |
| `AS_` (애님 시퀀스) → `Animation\<분류>\` | `CR_` · `ABP_` · `BS_` · `AM_` — 에디터에서 생성 |
| `T_` (텍스처) → `Texture\` | `M_` · `MI_` → `Material/`, `BP_` → `Blueprint/` |
| | `DA_` · `PHY_<Avatar>_RigidBody` → `Physics/` |

`000000_Common` 은 지금 임포트 에셋이 없어 원본 루트에 **빈 번호 폴더만** 둔다. 공용 FBX 가 생기면 같은 규칙으로 하위 폴더를 만든다.

### 4.4 FBX 이름 = 덮어쓸 에셋 이름 (버전 번호 포함)

FBX 는 에셋을 **처음 만들 때와 업데이트해서 덮어쓸 때** 둘 다 같은 파일을 쓴다. 그래서 FBX 이름은 **덮어쓸 에셋 이름과 항상 똑같다.**

- 메시를 고쳐도 `SK_Vivian_v001.fbx` 를 **같은 이름으로 덮어쓴다.** `SK_Vivian_v002.fbx` 로 저장하지 않는다 — 이름이 어긋나거나, 새 에셋이 생겨 ABP · BP · 애니메이션의 스켈레톤 참조를 모두 바꿔야 한다.
- 작업 이력은 **마야 씬 쪽**에서 남긴다 — 예: `_History\SK_Vivian_v001_w003.ma`(작업 회차 `w###`). FBX 는 늘 최신 하나.
- 에셋 이름의 `v###` 은 **스켈레톤 호환이 깨지는 변경**(본 추가 · 삭제 · 이름 변경, 예: 루트 본 · `ik_foot_*` 추가)일 때만 올린다. 그때는 새 에셋 · 새 FBX 를 함께 만든다.

### 4.5 재임포트 경로를 PC 마다 같게 (권장, 미적용)

언리얼은 에셋 안에 원본 FBX 의 **절대 경로**를 적어 두고 Reimport 때 그 경로를 찾는다. 다른 PC 에서 원본이 다른 드라이브에 있으면 Reimport 가 파일을 못 찾는다.
→ 모든 PC 에서 같은 경로로 보이게 정션 · `subst` 로 고정하고(예: `C:\JUN\Src`), **임포트는 항상 그 경로로** 한다. PC 셋업 때 정한다.

### 4.6 자동화 (다음 단계)

4.2 가 1:1 이므로 UE Python 으로 경로를 계산할 수 있다 — 폴더 단위 일괄 임포트 · 재임포트, 폴더 종류별 임포트 설정(`Rig\` = 스켈레탈 메시, `Animation\` = 애니메이션 + 스켈레톤 `SKEL_<아바타>_v###` 지정), 짝 없는 FBX · 원본 없는 에셋 리포트.

---

## 5. 디스크 쪽 (패키징 결과물 — `Build/`)

실행 파일 빌드(패키징)의 결과물은 **저장소 루트의 `Build/`** 아래에 **버전 폴더**로 쌓는다. 2026-12-16 결정.
만드는 절차는 [B000010-plan](../plan/B000010_windows_packaging_build_plan.md), 여기는 폴더 규칙만 적는다.

### 5.1 트리

```
<저장소 루트>/
├── Project_JUN/                  언리얼 프로젝트
├── docs/
└── Build/                        ← git 제외 (.gitignore 의 /Build/)
    ├── v001_Dev_20261216/        ← 패키징 1회 = 폴더 1개. Package Project 의 폴더 선택 창에서 이 폴더를 고른다
    │   ├── Windows/              언리얼이 만드는 그대로 (Project_JUN.exe · Engine/ · Project_JUN/). 손대지 않는다
    │   ├── BuildInfo.txt         이 빌드의 기록 (5.3)
    │   └── UAT_Log.txt           패키징 로그 사본
    ├── v002_Dev_20261220/
    └── v003_Ship_20261222/
```

### 5.2 버전 폴더 이름

```
v<3자리 번호>_<구성>_<날짜 YYYYMMDD>
```

| 부분 | 값 | 메모 |
| --- | --- | --- |
| 번호 | `001` 부터 1씩 | **구성과 상관없이 하나로** 이어 붙인다. 이름순 정렬 = 시간순. 에셋 이름의 `_v001` 과 같은 모양 |
| 구성 | `Dev` (Development) · `Ship` (Shipping) · `Debug` (DebugGame) | 구성이 다르면 폴더가 달라 결과물이 섞이지 않는다 |
| 날짜 | 패키징한 날 | 폴더만 보고 언제 것인지 안다 |

### 5.3 규칙과 이유

| 규칙 | 이유 |
| --- | --- |
| **저장소 루트의 `Build/`** — `Project_JUN/Build/` 가 아니다 | `Project_JUN/Build/` 는 언리얼이 플랫폼 리소스(아이콘 등)에 쓰는 폴더 이름이다. `Project_JUN/Saved/` 아래는 캐시를 지울 때 함께 지워질 수 있다 |
| **`Build/` 는 git 에 넣지 않는다** | 수백 MB ~ 수 GB 의 생성물이다. 버전 이력은 B000010-plan 7장 실행 기록 표가 맡는다 — `Build/` 를 지워도 표는 남는다 |
| **`Windows/` 안은 손대지 않는다.** 기록 파일은 그 옆에 둔다 | 남에게 줄 때 `Windows/` 만 압축하면 된다 |
| **실패한 빌드는 번호를 쓰지 않는다** | 폴더를 비우고 같은 번호로 다시 한다. 번호 = 실행되는 결과물이 있는 빌드 |
| **한 번 만든 버전 폴더에 다시 패키징하지 않는다** | 덮어쓰면 그 버전이 무엇이었는지 알 수 없다. 다시 만들면 새 번호 |
| **오래된 버전 폴더는 지워도 된다** | 증분 쿠킹 캐시는 `Project_JUN/Saved/Cooked` 에 따로 있어서 다음 빌드 속도와 무관하다 |
| **저장소 루트까지의 경로는 짧게, 한글 · 공백 없이** | 버전 폴더가 약 20자를 더한다. 길면 Windows 260자 제한에 걸려 쿠킹이 실패할 수 있다 |

**`BuildInfo.txt`** — 형식은 자유, 아래 항목은 적는다.

```
Version   : v001_Dev_20261216
Date      : 2026-12-16
Config    : Development
Engine    : UE 5.8.4
Commit    : <git rev-parse --short HEAD>  (+ uncommitted asset changes: yes/no)
Map       : LVL_JUN_AnimTest
Duration  : <걸린 시간>
Size      : <Windows/ 폴더 크기>
Note      : <무엇을 확인하려는 빌드인가>
```
