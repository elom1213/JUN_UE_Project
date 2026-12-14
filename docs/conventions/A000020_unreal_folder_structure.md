---
id: A000020-convention
title: 언리얼 Content 경로 구조 규칙 — Project_JUN
type: convention
created: 2026-12-10
updated: 2026-12-11
tags: [unreal, folder, convention]
---

# A000020 — 언리얼 Content 경로 구조 규칙 — Project_JUN

> **생성** 2026-12-10 · **최종 갱신** 2026-12-11 (문서 ID · frontmatter, `AS_` 접두사, 레벨 폴더 `Map` → `Level`, 레벨 접두사 `LVL_`, 폴더 번호 6자리 · 공격 IA · 레이어 에셋)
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
│   │   └── Level/
│   │       └── LVL_JUN_AnimTest            애니메이션 검증용 레벨
│   │
│   ├── 000010_Vivian/                  ← 아바타 하나 = 폴더 하나
│   │   ├── Rig/          SK_Vivian_v001 · SKEL_Vivian_v001 · PHY_Vivian_v001 · CR_Vivian_FootIK
│   │   │                 IKR_Vivian · RTG_Mannequin_To_Vivian   (IK Rig · Retargeter — 리그 데이터라 Rig 에 둔다)
│   │   ├── Material/     (기존)
│   │   ├── Texture/      (기존)
│   │   ├── Animation/
│   │   │   ├── Locomotion/   AS_Vivian_Loco_* · BS_Vivian_Loco_*
│   │   │   ├── Jump/         AS_Vivian_Jump_*
│   │   │   └── Combat/       AS_Vivian_Atk_* · AM_Vivian_Atk_* · (Hit · Death)
│   │   └── Blueprint/
│   │       ├── ABP_Vivian                  자식 애님 블푸 (부모 = ABP_Template_Humanoid)
│   │       ├── ABP_Vivian_Layers           본 의존 레이어 (Warping · Foot IK) — A000020 · A000030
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

## 4. 디스크 쪽 (마야 원본)

언리얼 밖의 원본(마야 씬 · FBX)은 이 저장소에 두지 않는다면 최소한 **같은 번호 · 같은 이름**을 쓴다.

```
<원본 루트>/000010_Vivian/Animation/Locomotion/AS_Vivian_Loco_Walk_Fwd.ma   → 같은 이름 .fbx → 같은 이름 에셋
```
