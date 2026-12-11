---
id: A000010-review
title: Content 경로 구조 검토 — 6자리 폴더 번호 · 공격 Input Action 분리 · 문서 대비 점검
type: review
status: 진행
created: 2026-12-11
updated: 2026-12-11
tags: [unreal, folder, naming, input, review]
---

# A000010 — Content 경로 구조 검토 (6자리 폴더 번호 · 공격 Input Action 분리 · 문서 대비 점검)

> **상태** 진행 (답변 대기 1건 — 6장 · 재점검 결과 7장) · **생성** 2026-12-11 · **엔진** UE 5.8.4
> **대상 규칙** [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md) · [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md)
> **관련 계획서** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md)

---

## 0. 질문 (원문)

> A000020_unreal_folder_structure 대로 프로젝트의 경로 구조를 구성했어. 근데 문서와 다른점은 다음과 같아
> - 경로의 접두사를 숫자 6자리로 바꿨어. 에셋의 종류가 늘어날 때의 상황을 대응하기 위해 늘렸어.
> - input action 에셋의 공격액션인 IA_Attack 하나가 아닌 기본공격, 강화공격으로 종류와 번호를 나눴어. 공격의 종류를 여러개로 할 때의 대응하기 위한 목적으로 나눴어.
>
> 위 목적대로 구조를 만든게 좋은지 판단해줘. 또한 내가 문서대로 경로, 에셋을 잘 생성했는지도 확인해줘

## 1. 결론

**전체 구조와 의존 방향은 문서대로 잘 만들었다.** 다만 폴더 이름 오타 2개 · 소문자 폴더 1개가 있고,
공격 Input Action 의 **번호 분리**(`_0010` · `_0020`)는 다시 생각해 보길 권한다.

| 항목 | 판단 |
|------|------|
| 폴더 번호 6자리 | 괜찮다 — 단, **앞자리 대역표**를 함께 정해야 목적(종류 확장)이 산다 |
| 공격 IA 를 `Default` / `Empower` 로 분리 | 좋다 — 서로 다른 버튼이라면 |
| 공격 IA 를 `_0010` · `_0020` 번호로 분리 | 권하지 않는다 — IA 는 "기술" 이 아니라 "버튼" |
| 문서 대비 경로 · 에셋 | 대부분 일치. 고칠 것 3개 · 확인할 것 5개 |

---

## 2. 폴더 번호를 6자리로 바꾼 것 — 괜찮다

**좋은 점**
- 문서 번호(`A000010`) · JUN_Study 번호(`005200`)와 자릿수가 같아져 번호 체계가 하나로 통일된다.
- 폴더 이름이 2글자 길어질 뿐이라 경로 길이 제한에 걸릴 일은 없다.

**다만 자리 수만 늘려서는 효과가 거의 없다.** 4자리 10 단위로도 이미 999칸이라 아바타 수가 모자랄 일은 없었다.
6자리의 진짜 장점은 **앞자리로 에셋 종류를 나눌 수 있다**는 것이다.

| 대역 (제안) | 종류 |
|-------------|------|
| `000000` | Common |
| `000010 ~ 009990` | 아바타 (`000010_Vivian` …) |
| `010000 ~` | 소품 · 무기 |
| `020000 ~` | 배경 · 환경 |
| `090000 ~` | 테스트 · 실험 |

"에셋 종류가 늘어날 때 대응" 이 목적이라면 이런 대역표를 경로 규칙 문서에 함께 정해 둔다 (JUN_Study 의 대역 방식과 같다).

---

## 3. 공격 Input Action 분리 — 절반만 찬성

**Input Action 은 "공격 기술" 이 아니라 "플레이어가 누르는 버튼" 하나를 뜻한다.**

- **`Default` / `Empower` 로 나눈 것은 좋다.** 기본 공격과 강화 공격이 서로 다른 버튼(예: 왼쪽 클릭 · 오른쪽 클릭)이라면 IA 도 따로 있는 게 맞다.
- **`_0010` · `_0020` 번호로 나눈 것은 권하지 않는다.**
  - 콤보 1타 · 2타라면 같은 버튼을 연달아 누르는 것이므로 IA 는 하나여야 한다. 몇 번째 타인지는 **몽타주 섹션과 캐릭터 로직**이 정한다
    (계획서도 `AM_Vivian_Atk_Combo` 섹션으로 처리한다).
  - 공격 종류가 늘 때마다 IA 를 만들면 어느 시점에 **키가 모자란다.** 공격 종류는 캐릭터 데이터(애니메이션 · 몽타주) 쪽에서 늘리고,
    IA 는 버튼 역할로만 두는 게 확장에 유리하다.
  - 형식도 이름 규칙과 다르다 — 번호는 두 자리(`_01`), 공격 종류 단어는 `Heavy` 가 예로 들어 있다.

**추천 이름** — `IA_Attack_Light` · `IA_Attack_Heavy`. 버튼이 더 생기면 `IA_Skill_01` · `IA_Skill_02`.

> `Default_0010` 과 `Default_0020` 이 각각 무엇인지(콤보의 각 타인지, 서로 다른 버튼인지)에 따라 답이 달라진다 — 6장 답변 대기.

---

## 4. 문서 대비 점검 결과

실제 `Content/JUN` 트리와, 에셋 파일 안의 패키지 참조 문자열을 직접 확인했다.

### 4.1 문서와 맞는 것

- **Common** — `Animation/ABP_Template_Humanoid` · `ALI_Humanoid_Layers`(문서상 2단계지만 미리 만듦, 문제없음) ·
  `BP_JUN_CharacterBase` · `BP_JUN_GameMode` · `BP_JUN_PlayerController` · `IMC_JUN_Default` ·
  `IA_Move` · `IA_Look` · `IA_Jump` · `IA_Sprint` · `Level/LVL_JUN_AnimTest`
- **Vivian** — `Rig` · `Material` · `Texture` · `Animation/{Locomotion, Jump, Combat}` · `Blueprint/ABP_Vivian` · `BP_Vivian`
- **의존 방향**
  - `ABP_Vivian` → `ABP_Template_Humanoid` · `SKEL_Vivian_v001`
  - `BP_Vivian` → `BP_JUN_CharacterBase`
  - **Common → Vivian 참조 0개** — 경로 규칙의 핵심 조건 충족
  - 템플릿 에셋 참조 없음 (레벨 하나 예외 — 4.3)
  - 옛 경로(`0010_Vivian`)를 참조하는 에셋 없음

### 4.2 고쳐야 할 것

| 현재 | 고칠 이름 | 문제 |
|------|-----------|------|
| `000000_Common/Bluprint/` | `Blueprint/` | 오타 (e 빠짐) |
| `000010_Vivian/Animaion/` | `Animation/` | 오타 (t 빠짐) |
| `000000_Common/input/` | `Input/` | 하위 폴더는 PascalCase 규칙과 다름 |

에디터에서 폴더 이름을 바꾼 뒤 상위 폴더 우클릭 → **Fix Up Redirectors**.
`input` → `Input` 처럼 대소문자만 바꾸는 경우 Windows 에서 바로 안 바뀔 수 있다 — `Input_tmp` 로 한 번 바꿨다가 `Input` 으로 다시 바꾼다.

### 4.3 확인할 것

| 항목 | 내용 |
|------|------|
| `LVL_JUN_AnimTest` → `Lvl_ThirdPerson` 참조 | 템플릿 레벨을 복제해 만들었다면 남은 흔적일 수 있다. **Reference Viewer** 로 실제 의존인지 확인. 템플릿은 공유 대상이 아니라 의존하면 다른 PC 에서 문제가 된다 |
| `IMC_JUN_Default` 에 연결된 IA 없음 | 계획서 다음 단계에서 채울 예정이면 괜찮다 |
| 머티리얼 이름에 Owner 없음 | `mtl_*` → `MI_cloth` 등으로 바뀌었는데, 규칙대로면 `MI_Vivian_Cloth`. 실제로 **머티리얼 인스턴스인지**도 확인 — 일반 머티리얼이면 접두사는 `M_`. `lambert1` 도 남아 있다. 이름 규칙 4장의 "따로 정리" 항목이라 급하지 않다 |
| 기본 맵 · 게임모드가 아직 ThirdPerson | `DefaultEngine.ini` 의 기본 맵 = `Lvl_ThirdPerson`, 게임모드 = `BP_ThirdPersonGameMode`. 계획서 뒷단계 항목 |
| `Plugins/JUN` 비어 있음 | Git 은 빈 폴더를 기록하지 않는다 — 파일이 생기기 전까지 공유 여부를 정할 필요 없다 |

---

## 5. 문서에 반영할 것 (제안)

- [ ] 폴더 번호 6자리 + 대역표 — 경로 규칙(A000020-convention) · 이름 규칙(A000010-convention) · 계획서(A000010-plan) · `docs/README.md`
- [ ] 공격 Input Action 이름 — 6장 답변을 들은 뒤 경로 규칙 트리 · 이름 규칙 표에 반영

## 6. 답변 대기

- ~~`IA_Attack_Default_0010` · `IA_Attack_Default_0020` 은 각각 무엇인가~~ → **콤보의 각 타** (2026-12-11 답변). `IA_Attack_Combo` 하나로 고침 — 7장.
- 폴더 번호 대역표를 2장의 제안대로 할 것인가, 다르게 나눌 것인가? — **아직 대기.** 6자리 번호 자체는 규칙 문서에 반영함.

---

## 7. 재점검 (2026-12-11, 사용자 수정 후)

### 7.1 질문 (원문 중 이 장에 해당하는 부분)

> Default 의 0010, 0020 은 각각 공격은 연속된 콤보의 공격 단위로 생각하고 만들었어. 그래서 이름을 IA_Attack_Combo 로 수정했으니 확인해.
> 또한 요청대로 오타를 수정했고 에셋 이름을 수정했으니 확인해줘

### 7.2 결과

| 항목 | 결과 |
|------|------|
| `IA_Attack_Default_0010` · `_0020` → **`IA_Attack_Combo`** | ✅ 좋다 — 같은 버튼을 연달아 누르는 콤보는 IA 하나, 각 타는 몽타주 섹션. 이름 규칙에 "IA 하나 = 버튼 하나" 를 적음 |
| `IA_Attack_Empower_0010` → **`IA_Attack_Empower`** | ✅ — 강화 공격 = 다른 버튼. 이름 규칙 `Atk` 그룹 Action 예에 `Empower` 추가 |
| 폴더 `Animaion` → `Animation` · `Bluprint` → `Blueprint` · `input` → `Input` | 디스크 폴더 이름은 ✅. **단, 아래 7.3 문제** |
| 머티리얼 `MI_cloth` … → `MI_Vivian_cloth` … (17개) · `lambert1` 삭제 | ✅ Owner 추가됨, `SK_Vivian_v001` 이 새 이름 17개를 참조하고 모두 실제 파일이 있음. 토큰 안 PascalCase(`MI_Vivian_Cloth`)는 남은 차이 — 급하지 않음 |
| `LVL_JUN_AnimTest` → `Lvl_ThirdPerson` 참조 | 아직 남아 있음 — Reference Viewer 로 확인 필요 (4.3 그대로) |
| `IMC_JUN_Default` 의 IA 연결 | 아직 없음 (A000010-plan P1 항목) |

### 7.3 ★ 문제 — `Blueprint/` · `Input/` 안의 에셋이 옛 경로를 기억하고 있다

- `000000_Common/Blueprint/` 의 `BP_JUN_CharacterBase` · `BP_JUN_GameMode` · `BP_JUN_PlayerController` 파일 안에는 **자기 경로가 아직 `/Game/JUN/000000_Common/Bluprint/…`** 로 적혀 있다.
  파일 수정 시각도 폴더 이름을 바꾸기 전(10:22) 그대로이고, 에디터 로그에도 새 경로로 저장한 기록이 없다 → **폴더 이름을 에디터 밖(탐색기)에서 바꾼 것으로 보인다.**
- `BP_Vivian` 은 부모를 **`/Game/JUN/000000_Common/Bluprint/BP_JUN_CharacterBase`** 로 참조한다. 그 경로에는 이제 파일이 없으므로 에디터에서 열면 **부모 클래스를 못 찾을** 가능성이 크다.
- `Input/` 의 `IA_Move` · `IA_Look` · `IA_Jump` · `IA_Sprint` · `IMC_JUN_Default` 도 안에 `…/input/…` 이 남아 있다. 대소문자만 다른 경우라 Windows 에서는 대체로 동작하지만, 같은 방식으로 정리하는 게 안전하다.
  (`IA_Attack_Combo` · `IA_Attack_Empower` 는 에디터에서 새 경로로 저장돼 문제없다.)

**고치는 법 (에디터를 닫고 시작)**

1. 탐색기에서 `Blueprint` → **`Bluprint` 로 이름을 되돌린다** (파일 안의 기록과 다시 맞춘다).
2. 에디터를 열고 **콘텐츠 브라우저에서** `Bluprint` 를 `Blueprint` 로 바꾼다 — 에디터가 세 BP 를 새 경로로 저장하고, `BP_Vivian` 의 참조를 고친다.
3. `Input` 은 대소문자만 다르므로 되돌리지 않아도 된다. 콘텐츠 브라우저에서 `Input` 을 `Input_tmp` → `Input` 으로 두 번 바꿔 다섯 에셋이 새 경로로 다시 저장되게 한다.
   `000000_Common` 우클릭 → **Fix Up Redirectors** → Save All.
4. `BP_Vivian` 을 열어 부모가 `BP_JUN_CharacterBase` 인지 확인.

> 이 사례로 경로 규칙([A000020-convention](../conventions/A000020_unreal_folder_structure.md) 2장)에 **"폴더 · 에셋 이름은 에디터 콘텐츠 브라우저에서만 바꾼다"** 를 추가했다.
> 언리얼 에셋 파일은 자기 경로와 참조하는 에셋의 경로를 **파일 안에** 적어 두기 때문에, 탐색기에서 바꾸면 그 기록이 따라 바뀌지 않는다.
