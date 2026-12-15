---
id: B000060-review
title: A000010-plan P5-5 ~ P5-8 피드백 1회차 — 첫 플레이 (A 포즈 · 입력 없음 · Accessed None)
type: review
status: 완료
created: 2026-12-15
updated: 2026-12-15
target: A000010-plan
phase: [P4, P5-4, P5-5, P5-6, P5-7, P5-8]
round: 1
tags: [unreal, character, player-controller, enhanced-input, anim-blueprint, pie, review, mcp]
---

# B000060 — A000010-plan P5-5 ~ P5-8 피드백 1회차 (첫 플레이: A 포즈 · 입력 없음 · Accessed None)

> **상태** 완료 (고칠 것 3개 반영 확인 2026-12-15 — 4장)
> **대상** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P5-5 ~ P5-8 (원인은 P5-4 · P4 에 있다) · **작업** 사용자, 에디터 · **피드백** 2026-12-15
> **이전 회차** [B000050-review](B000050_character_p5-3_p5-4_r1.md) (P5-3 · P5-4 1회차 — 이번에 반영 확인하고 닫음)

---

## 0. 요청

> 고칠점을 고쳤어. 그리고 P5-7 까지 진행을 하고 이제 LVL_JUN_AnimTest 에서 P5-7 을 진행했어. 근데 vivian 아바타는 등장하는데 A 자 포즈로 서있고 움직임을 받지않아. 그래고 시작을 종료하면 아래와 같은 로그가 떠
>
> Blueprint Runtime Error: "Accessed None trying to read (real) property CallFunc_GetLocalPlayerSubSystemFromPlayerController_ReturnValue in not an UClass". Node: AddMappingContext Graph: EventGraph Function: Execute Ubergraph BP JUN Player Controller Blueprint: BP_JUN_PlayerController
>
> 피드백 문서 작성해

## 1. 진단

**어떤 상황인가** — 게임모드 · 폰 · 컨트롤러는 제대로 뜬다(Vivian 이 등장하고, 오류가 `BP_JUN_PlayerController` 에서 난다는 것이 그 증거다).
증상 두 개는 **원인이 서로 다르다.**

| 증상 | 원인 | 어디 |
|------|------|------|
| 움직임을 받지 않는다 + `Accessed None` 로그 | 서브시스템 노드의 **Player Controller 핀이 비어 있어** 결과가 `None` → `IMC_JUN_Default` 가 등록되지 않음 → 키 입력이 어떤 액션에도 닿지 않음 | P5-4 |
| A 자 포즈 | `ABP_Vivian` 의 **`AnimSet` 변수 5칸이 전부 `None`** → 모든 상태가 재생할 애니메이션이 없어 기준 포즈(A 포즈)가 나옴 | P4 |

입력을 고쳐도 A 포즈는 남는다(A 포즈인 채로 미끄러진다). 둘 다 고쳐야 한다.
여기에 플레이로는 아직 드러나지 않은 세 번째가 있다. `BP_Vivian` 의 `AttackMontage` 가 마네킹의 권총 몽타주를 가리킨다.

**이 두 원인은 앞선 피드백이 놓친 것이다.**
- [B000050-review](B000050_character_p5-3_p5-4_r1.md) 는 P5-4 를 "계획과 같다 ✅" 고 적었다. Player Controller 핀이 비어 있는 것을 읽고도 "비어 있으면 자기 자신이 들어간다" 고 가정했다. 틀린 가정이었다.
- [B000030-review](B000030_abp_template_p3-4_p4_r3.md) 는 P4 의 "`AnimSet` 5칸 지정" 을 **저장본이 애니메이션 5개를 참조한다**는 것만으로 ✅ 처리했다. 변수 값 자체는 읽지 않았다.

**근거** — 열려 있는 에디터에 `unreal-mcp` 로 읽은 것과 로그:
- `Saved/Logs/Project_JUN.log` — 17:08:25 PIE 시작 직후 같은 오류 1건. 다른 PIE 오류 · 경고는 없다.
- `BP_JUN_PlayerController` 그래프 — `Get Enhanced Input Local Player Subsystem` 노드의 `PlayerController` 입력 핀에 **연결이 없다.**
  오류 문구의 `GetLocalPlayerSubSystemFromPlayerController` 는 이 노드가 컴파일된 함수다. 컨트롤러를 받아 그 로컬 플레이어의 서브시스템을 돌려주는 함수라, 컨트롤러가 없으면 `None` 을 돌려준다.
- `ABP_Vivian` 클래스 기본값 — `Anim_Idle` · `BS_Locomotion` · `Anim_JumpStart` · `Anim_FallLoop` · `Anim_Land` 가 모두 `None` (저장된 상태, 미저장 변경 없음).
- `ABP_Vivian.uasset` 저장본 — 애니메이션 5개를 참조하지만 변수 이름(`Anim_Idle` 등)은 파일에 한 번도 나오지 않고, 대신 **`ParentAssetOverrides`** 가 있다.
  즉 애니메이션이 변수 칸이 아니라 **Asset Override Editor 쪽**에 들어가 있다.
- `BP_Vivian` · `BP_JUN_GameMode` 클래스 기본값, `BS_Vivian_Loco_WalkRun` 축 · 샘플, `BP_JUN_CharacterBase` 의 B000050-review 반영 여부.
- `Content/` 전체에서 몽타주 파일 검색.

**확인하지 못한 것**
- **고친 뒤에 실제로 움직이고 애니메이션이 나오는지.** 에셋을 고치지 않고 읽기만 했다. 아래 고칠 방법은 원인에서 끌어낸 것이고, 재생 확인은 다음 회차다.
- Asset Override 가 왜 화면에 반영되지 않는지의 엔진 내부 동작. 템플릿의 플레이어 노드는 Sequence 핀이 변수에 묶여 있어서 **매 프레임 변수 값(`None`)이 노드에 들어간다** — 그래서 노드에 덮어쓴 에셋이 밀려난다고 보는 것이 읽은 값과 맞는 설명이지만, 직접 실험해 확인한 것은 아니다.
- `LVL_JUN_AnimTest` 의 World Settings 값은 읽지 않았다. Vivian 이 등장하고 `BP_JUN_PlayerController` 가 실행된 것으로 보아 GameMode Override 는 들어가 있다.
- `AM_Vivian_Atk_Combo` 가 이 PC 에 왜 없는지(아래 고칠 것 3).

## 2. 피드백

### 2.1 맞게 한 것

**B000050-review 의 고칠 것 3개 — 전부 반영됐다** (4장 표는 그 문서에 채웠다)
- 두 BP 저장 ✅ (미저장 아님).
- `Rotation Rate` = Pitch 0 · **Yaw 500** ✅.
- `IA_Attack_Combo` 가 **`Started`** → `Is Valid` 로 이어진다 ✅ (`Triggered` 는 비어 있다).
- `AttackMontage` 의 범주도 `Combat` 으로 바뀌었다.

**P5-5 `BP_Vivian`** — 부모 `BP_JUN_CharacterBase` ✅

| 계획 | 읽은 값 | |
|------|---------|---|
| Skeletal Mesh Asset = `SK_Vivian_v001` | 같음 | ✅ |
| Anim Class = `ABP_Vivian` (Use Animation Blueprint) | 같음 | ✅ |
| Mesh Location Z −82 · Rotation Yaw −90 | −82 · −90 | ✅ |
| Capsule Half Height 82 · Radius 30 | 82 · 30 | ✅ |
| `WalkSpeed` · `RunSpeed` = P5-6 의 숫자 | 294 · 544 | ✅ |
| `AttackMontage` = `AM_Vivian_Atk_Combo` | `MM_Pistol_Fire_Montage` | 고칠 것 3 |

**P5-6 속도 맞추기** — 세 숫자가 서로 같다 ✅
- `BS_Vivian_Loco_WalkRun` 가로축 `Speed` 0 ~ **544**, 샘플 Idle 0 · Walk **294** · Run **544**.
- `BP_Vivian` 의 `WalkSpeed` 294 · `RunSpeed` 544 와 일치한다. 2026-12-14 의 "축 0~100, 샘플 0/50/100" 이 고쳐졌다.
- 294 · 544 가 애니메이션의 실제 루트 속도와 같은지는 읽은 값만으로는 알 수 없다. 발 미끄러짐으로 확인한다(P6).

**P5-7 `BP_JUN_GameMode`** — Default Pawn Class = `BP_Vivian`, Player Controller Class = `BP_JUN_PlayerController` ✅

### 2.2 고칠 것

1. ☐ **`BP_JUN_PlayerController` — 서브시스템 노드의 Player Controller 핀에 `Self` 를 연결한다.** (움직이지 않는 것 + 오류 로그의 원인)
   - 지금: `Get Enhanced Input Local Player Subsystem` 의 `Player Controller` 핀이 비어 있다. 이 핀은 비어 있어도 자기 자신으로 채워지지 않는다. 결과가 `None` 이 되고, `None` 에 대고 `Add Mapping Context` 를 불러서 오류가 난다.
   - 오류는 BeginPlay 때 한 번 나지만 에디터는 **플레이를 끝낼 때** 메시지 로그를 띄운다. 그래서 종료할 때 뜨는 것처럼 보인다.
   - `IMC_JUN_Default` 가 등록되지 않으면 WASD · 마우스 · Space · 클릭이 어느 `IA_*` 에도 연결되지 않는다. `BP_JUN_CharacterBase` 의 입력 이벤트는 한 번도 실행되지 않는다.
   - 고치는 방법: 그래프 우클릭 → `self` 검색 → **Get a reference to self** → 그 출력 핀을 서브시스템 노드의 **Player Controller** 핀에 연결 → Compile → Save.
   - 확인: 다시 Play 하고 종료했을 때 오류 로그가 없어야 한다. WASD 로 캡슐이 움직인다(2번을 고치기 전이면 A 포즈인 채로 움직인다).

2. ☐ **`ABP_Vivian` — Class Defaults 의 `AnimSet` 5칸을 채운다.** (A 포즈의 원인)
   - 지금: 5칸이 전부 `None` 이다. 애니메이션은 Asset Override Editor 쪽에 들어가 있는데, 템플릿의 플레이어 노드는 Sequence · Blend Space 핀을 **변수에서** 받으므로 화면에 나오는 것은 변수 값이다.
   - 고치는 방법: `ABP_Vivian` 을 열고 툴바 **Class Defaults** → Details 의 `AnimSet` 범주

     | 칸 | 넣을 에셋 |
     |----|-----------|
     | `Anim_Idle` | `AS_Vivian_Loco_Idle` |
     | `BS_Locomotion` | `BS_Vivian_Loco_WalkRun` |
     | `Anim_JumpStart` | `AS_Vivian_Jump_Start` |
     | `Anim_FallLoop` | `AS_Vivian_Jump_FallLoop` |
     | `Anim_Land` | `AS_Vivian_Jump_Land` |

     → Compile → Save. `AnimSet` 범주가 보이지 않으면 Details 검색창에 `Anim_` 을 넣는다.
   - Asset Override Editor(Window → Asset Override Editor)에 넣어 둔 5개는 지워도 되고 그대로 둬도 된다. 헷갈리지 않으려면 비운다 — 이 프로젝트는 계획서 결정 ② 대로 **변수 칸**만 쓴다.
   - 확인: `ABP_Vivian` 에디터의 프리뷰가 A 포즈가 아니라 Idle 을 재생한다. Play 에서도 같다.
   - 계획서의 P4 ✅ 는 근거가 약했던 것이라 ◐ 로 되돌렸다.

3. ☐ **`BP_Vivian` 의 `AttackMontage` 가 마네킹 몽타주다 — `AM_Vivian_Atk_Combo` 로 바꾼다.**
   - 지금 값: `/Game/Characters/Mannequins/Anims/Pistol/MM_Pistol_Fire_Montage`. 마네킹 스켈레톤용이라 Vivian 메시에서는 재생되지 않는다(1번을 고친 뒤 좌클릭해도 아무 일이 없다).
     그리고 `000010_Vivian` 이 템플릿 콘텐츠를 참조하게 된다 — 경로 규칙(`A000020-convention`)에 어긋난다.
   - **`AM_Vivian_Atk_Combo` 가 이 PC 의 `Content/` 에 없다.** `Combat/` 폴더에는 `AS_Vivian_Atk_Combo_01` ~ `_03` 만 있고, 프로젝트 전체에 `AM_` 파일이 없다. 오늘 로그 어디에도 이 이름이 나오지 않는다.
     [B000040-review](B000040_character_p5-1_p5-2_r1.md) 는 이 몽타주를 읽고 ✅ 했으므로 그때는 있었다. 그 문서에 "이 PC 에는 Third Person 템플릿 콘텐츠가 없다" 고 적혀 있는데 지금 이 PC 에는 있다 — **다른 PC 에서 만든 것**으로 보인다(`.uasset` 은 푸시하지 않으므로 넘어오지 않는다). 추정이다.
   - 고치는 방법: 계획서 P5-2 절차로 이 PC 에서 다시 만든다(`AS_Vivian_Atk_Combo_01` 우클릭 → Create → Create AnimMontage → `AM_Vivian_Atk_Combo`, 슬롯 `DefaultGroup.DefaultSlot`, Blend In 0.1 · Out 0.2). 2분이면 된다.
     그다음 `BP_Vivian` → Class Defaults → `AttackMontage` = `AM_Vivian_Atk_Combo` → Compile → Save.

### 2.3 개선 제안 (급하지 않음)

- **옛 경로 `Bluprint` 문자열** — 두 BP 를 다시 저장한 뒤에도 파일 안에 남아 있다. 부모 연결 · 플레이 모두 정상이라 그대로 둔다. 더 추적하지 않는다.
- **PC 사이의 에셋 차이** — 3번처럼 한 PC 에서 만든 에셋이 다른 PC 에 없으면 피드백 문서의 ✅ 가 그 PC 에서는 거짓이 된다.
  에셋을 푸시하지 않는 지금 규칙에서는, 다른 PC 로 옮겨 작업할 때 **무엇이 빠졌는지 먼저 확인**하는 것이 안전하다. 어떻게 할지는 사용자가 정한다(질문 1).

### 2.4 질문과 답

1. (내가 묻는 것) **`AM_Vivian_Atk_Combo` 는 다른 PC 에서 만든 것이 맞는가?** 맞다면 그 PC 의 `ABP_Vivian` · `ABP_Template_Humanoid` 도 이 PC 의 것과 다를 수 있다.
   지금까지의 피드백 문서(B000010 ~ B000040)가 어느 PC 의 에셋을 본 것인지 문서에 적혀 있지 않다. 다음 회차부터 진단에 적겠다.

## 3. 다음 작업 순서

1. `BP_JUN_PlayerController` 에 `Self` 연결 (고칠 것 1) → Play → 오류 로그가 없고 WASD 로 움직이는지.
2. `ABP_Vivian` 의 `AnimSet` 5칸 (고칠 것 2) → Play → Idle · 걷기 애니메이션이 나오는지.
3. `AM_Vivian_Atk_Combo` 다시 만들고 `BP_Vivian` 에 지정 (고칠 것 3).
4. 계획서 **P5-8 확인표** 6줄을 차례로 본다. 이번 피드백들에서 넘어온 확인:
   - 마우스를 위로 밀면 위를 보는가 (B000040-review)
   - 방향을 바꿀 때 몸이 도는 속도, 좌클릭을 누르고 있어도 공격이 한 번만 나가는가 (B000050-review)
   - 공격 중 캡슐이 앞으로 나가는가 (루트모션)
5. 안 되는 줄이 있으면 그 증상과 로그를 그대로 알려 주면 다음 회차에서 본다.

## 4. 반영 결과

2026-12-15 — 사용자가 "피드백대로 에셋을 고쳤고 기대대로 캐릭터가 움직인다" 고 알렸고, 같은 날 `unreal-mcp` 로 값을 읽어 확인했다.
새 회차 문서는 만들지 않았다(다음 요청이 피드백이 아니라 빌드 계획서 [B000010-plan](../plan/B000010_windows_packaging_build_plan.md) 이었다).

| # | 항목 | 결과 | 확인 |
|---|------|------|------|
| 1 | `BP_JUN_PlayerController` — Player Controller 핀에 `Self` | ✅ 그래프에서 `self` 연결 확인 | MCP, 2026-12-15 |
| 2 | `ABP_Vivian` — `AnimSet` 5칸 | ✅ 5칸 모두 계획의 에셋 | MCP, 2026-12-15 |
| 3 | `AM_Vivian_Atk_Combo` 재생성 · `BP_Vivian.AttackMontage` | ✅ `AttackMontage` = `Combat/AM_Vivian_Atk_Combo` | MCP, 2026-12-15 |

- 2.4 질문 1(몽타주를 다른 PC 에서 만들었는가)은 답을 받지 못했다. 열어 둔다.
- 공격 · 점프 · 시점까지 포함한 P5-8 6줄의 통과 여부는 사용자 보고("움직인다")만으로는 알 수 없다. B000010-plan K0 의 첫 줄로 넘겼다.
