---
id: B000050-review
title: A000010-plan P5-3 · P5-4 피드백 1회차 — BP_JUN_CharacterBase · BP_JUN_PlayerController
type: review
status: 완료
created: 2026-12-15
updated: 2026-12-15
target: A000010-plan
phase: [P5-3, P5-4]
round: 1
tags: [unreal, character, player-controller, enhanced-input, blueprint, review, mcp]
---

# B000050 — A000010-plan P5-3 · P5-4 피드백 1회차 (BP_JUN_CharacterBase · BP_JUN_PlayerController)

> **상태** 완료 (고칠 것 3개 반영 확인. 단 P5-4 평가에 놓친 것이 있다 — 4장 · 다음 피드백 [B000060-review](B000060_character_p5-5_p5-8_r1.md))
> **대상** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P5-3 · P5-4 · **작업** 사용자, 에디터 · **피드백** 2026-12-15
> **이전 회차** 없음 (P5-3 · P5-4 첫 피드백. 직전 피드백은 P5-1 · P5-2 의 [B000040-review](B000040_character_p5-1_p5-2_r1.md))

---

## 0. 요청

> A000010_template_anim_blueprint_plan 의 P5-3. , P5-4. 까지 작업을 했어. 이제 BP_JUN_CharacterBase, BP_JUN_PlayerController 를 문서와 비교해서 피드백 문서를 만들어줘
> 위 작업을 진행하다 pc 가 두번이나 크래시가 났어. 크래시난 파일 있는지 확인하고 작업 재개해

## 1. 진단

**어떤 상황인가** — 두 블루프린트 모두 **계획의 뼈대를 그대로 옮겼다.** 컴포넌트 · Class Defaults · 변수 · 입력 이벤트 6묶음이 있고,
`BP_JUN_CharacterBase` 는 Vivian 에셋을 하나도 참조하지 않는다.
계획과 다른 것은 세 군데다. 회전 속도 500 이 Yaw 가 아니라 Pitch 칸에 들어갔고, 공격 입력이 `Started` 가 아니라 `Triggered` 에 물렸고, 두 에셋이 지금 **미저장(dirty)** 상태다.

**근거** — 다시 띄운 에디터에 `unreal-mcp` 로 연결해 읽은 것:
- 두 BP 의 부모 클래스, 그래프 목록, Event Graph 노드 35개의 핀 연결 (`BP_JUN_CharacterBase`) · 그래프 DSL (`BP_JUN_PlayerController`)
- `BP_JUN_CharacterBase` 의 클래스 기본값, `CharacterMovement` · `CameraBoom` · `FollowCamera` · `Mesh` 컴포넌트 값, 변수 목록 · 범주
- 두 BP 의 의존 · 참조 에셋, 미저장 여부
- `IMC_JUN_Default` 의 `IA_Look` 줄 (B000040-review 반영 확인)
- 저장본 `.uasset` 의 문자열 (옛 경로 `Bluprint` 잔재, 컴포넌트 부착 관계)

**확인하지 못한 것**
- 변수 3개의 **Instance Editable** 여부. MCP 에 읽는 도구가 없다. 에디터의 눈 아이콘으로 확인한다.
- 컴파일 상태(경고 · 오류). 읽기만 했고 컴파일을 실행하지 않았다.
- `FollowCamera` 가 `CameraBoom` 아래에 붙었는지는 저장본 문자열로 추정한 것이다(부착 노드가 1개, 네이티브 부모 1개 — `CameraBoom` → 캡슐, `FollowCamera` → `CameraBoom` 과 맞는 모양).
- 실제 조작(걷기 · 시점 · 점프 · 공격)은 재생해 보지 않았다. 확인은 P5-8.

**크래시 확인 (2026-12-15)**
- 이번 두 번은 언리얼이 아니라 **PC 전체가 꺼진 것**이다. Windows 이벤트 로그에 `Kernel-Power 41`(예기치 않은 종료)이 16:29:01 과 16:35:41 에 남아 있다. 같은 기록이 오늘만 9번, 11월부터 수십 번 있다(11월에는 블루스크린 `0x50` · `0x19` 도 있다). 이 프로젝트의 특정 파일이 원인이라고 볼 근거는 없다.
- 언리얼 자체의 크래시 리포트는 오늘 16:00 의 1건(`Saved/Crashes/UECC-Windows-7C5AA90B…`, GPU 크래시 — D3D 장치 응답 없음)이다. 두 번의 PC 종료에는 크래시 리포트가 남지 않았다.
- **손상된 파일은 없다.** 12월 14일 이후 저장된 `.uasset` 21개의 머리 · 꼬리 태그가 모두 정상이고, 0바이트 · 임시 파일이 없으며, `Saved/Autosaves/PackageRestoreData.json` 의 복구 대상이 비어 있다. 이 피드백 문서는 크래시 전에 만들어지지 않아 처음부터 다시 썼다.

## 2. 피드백

### 2.1 맞게 한 것

**P5-3 `BP_JUN_CharacterBase`** (부모 `Character` ✅)

| 계획 | 읽은 값 | |
|------|---------|---|
| `CameraBoom` — Use Pawn Control Rotation ✅ · Z 60 | ✅ · Z 60 | ✅ |
| `CameraBoom` — Target Arm Length 400 | **480** | 취향 범위. 그대로 둬도 된다 |
| `FollowCamera` — Use Pawn Control Rotation ✗ | ✗ | ✅ |
| Use Controller Rotation Yaw · Pitch · Roll ✗ | 셋 다 ✗ | ✅ |
| Orient Rotation to Movement ✅ | ✅ | ✅ |
| Jump Z Velocity 500 · Air Control 0.35 | 500 · 0.35 | ✅ |
| Max Walk Speed 건드리지 않음 | 600 (기본값) | ✅ |
| 변수 `WalkSpeed` · `RunSpeed` · `AttackMontage`, 기본값 비움 | 0 · 0 · `None` | ✅ |
| Mesh 의 Skeletal Mesh Asset · Anim Class 비움 | 둘 다 `None` | ✅ |

Event Graph — 계획의 그림과 한 줄씩 맞춰 본 결과:

- **BeginPlay** → `Set Max Walk Speed` ← `WalkSpeed` ✅
- **`IA_Move` [Triggered]** — `Get Control Rotation` → `Break Rotator` → `Make Rotator`(Yaw 만) → `Get Forward Vector` × `Action Value Y`, `Get Right Vector` × `Action Value X` ✅. 앞뒤 · 좌우 축이 바뀌지 않았다.
- **`IA_Look` [Triggered]** — `Add Controller Yaw Input` ← X, `Add Controller Pitch Input` ← Y ✅
- **`IA_Jump`** — Started → `Jump`, Completed → `Stop Jumping` ✅
- **`IA_Sprint`** — Started → `RunSpeed`, Completed → `WalkSpeed` ✅
- **`IA_Attack_Combo`** — `Is Valid`(`AttackMontage`) → `Montage Is Playing` → `Branch` 의 False → `Play Montage`(Mesh, `AttackMontage`) ✅. 실행 핀만 다르다(고칠 것 2).
- `IA_Attack_Empower` 이벤트는 만들지 않았다 ✅ (계획대로).

**의존 방향** — `BP_JUN_CharacterBase` 가 참조하는 프로젝트 에셋은 `000000_Common/Input/Action` 의 `IA_*` 5개뿐이다.
`000010_Vivian` 에셋이 0개이므로 **P5 완료 조건의 뒤 절반("Reference Viewer 에 Vivian 에셋 없음")은 이미 충족**한다.

**P5-4 `BP_JUN_PlayerController`** (부모 `PlayerController` ✅)

- BeginPlay → `Get Enhanced Input Local Player Subsystem` → `Add Mapping Context`(`IMC_JUN_Default`, Priority 0) ✅ — 계획과 같다.
- 참조하는 프로젝트 에셋은 `IMC_JUN_Default` 하나다. B000040-review 에서 "참조 0개" 였던 IMC 가 여기서 처음 쓰인다.
- 이 컨트롤러를 참조하는 에셋은 아직 0개다. `BP_JUN_GameMode` 에 지정하는 것이 P5-7 이므로 지금은 정상이다.

**B000040-review 의 고칠 것** — `IA_Look` / `Mouse2D` 에 Negate(X ✗ · Y ✅ · Z ✗)가 들어갔다 ✅. 그 문서는 `완료` 로 닫았다.

### 2.2 고칠 것

1. ☐ **두 블루프린트가 미저장 상태다 — 컴파일하고 저장한다.** (PC 가 또 꺼지면 잃는다. 가장 먼저.)
   - 에디터를 다시 띄운 직후인데 `BP_JUN_CharacterBase` · `BP_JUN_PlayerController` 둘 다 dirty 로 읽힌다.
     재시작 뒤에 직접 고친 것이 없다면, 불러올 때 에디터가 무언가를 고쳐 쓴 것이다. 원인은 확인하지 못했다.
   - 함께 볼 것: 16:32 에 저장된 파일 안에 **옛 경로 `/Game/JUN/000000_Common/Bluprint/…` 가 아직 남아 있고**, 에셋 레지스트리도 그 경로를 의존 대상으로 보고한다.
     계획서가 "내용을 채우고 저장하면 경로가 고쳐진다" 고 적었는데 **저장만으로는 지워지지 않았다** — 계획의 빈틈이라 계획서 표를 고쳤다.
   - 지금 동작에는 문제가 없다. `BP_Vivian` 의 부모가 새 경로 `…/Blueprint/BP_JUN_CharacterBase` 로 정상 연결돼 있다.
   - 고치는 방법: 두 BP 를 열어 **Compile → Save**. 그 뒤 콘텐츠 브라우저에서 `000000_Common` 폴더 우클릭 → **Fix Up Redirectors**(5.8 에서는 이름이 `Update Redirector References` 일 수 있다).
     다음 회차에 옛 경로 문자열이 사라졌는지 다시 읽는다. 남아 있어도 동작에 영향이 없으면 그대로 둔다.

2. ☐ **`Rotation Rate` 의 500 이 Yaw 가 아니라 Pitch 칸에 들어갔다.** 읽은 값은 Pitch 500 · **Yaw 360**(기본값) · Roll 0 이다.
   - 디테일 패널의 Rotation Rate 는 칸 순서가 **X = Roll · Y = Pitch · Z = Yaw** 다. 계획의 "Rotation Rate Z(Yaw) 500" 이 Y 칸에 들어간 것으로 보인다.
   - 결과: 이동 방향으로 몸이 도는 속도가 계획(초당 500°)보다 느린 초당 360° 다. Pitch 500 은 걷는 캐릭터에서는 쓰이지 않는 값이다.
   - 고치는 방법: `CharacterMovement` 선택 → Rotation Rate → **Y 를 0 으로, Z 를 500 으로.**

3. ☐ **`IA_Attack_Combo` 가 `Started` 가 아니라 `Triggered` 에 연결됐다.**
   - `IMC_JUN_Default` 의 공격 줄에는 Trigger 가 없다. 이 경우 `Triggered` 는 **버튼을 누르고 있는 동안 매 프레임** 실행된다.
   - `Montage Is Playing` 검사가 있어서 재생 중에는 막히지만, **몽타주가 끝나는 순간 다음 프레임에 다시 재생된다.** 좌클릭을 누르고 있으면 공격이 끝없이 반복된다.
   - 계획은 "한 번 누르면 한 번" 이다. 2단계 콤보(입력 창 안에서 다시 눌렀는지 판정)도 누른 순간을 알아야 만들 수 있다.
   - 고치는 방법: `IA_Attack_Combo` 노드의 `Triggered` 에서 나가는 선을 끊고 **`Started` 에서 `Is Valid` 로** 다시 잇는다.

### 2.3 개선 제안 (급하지 않음)

- **변수 범주** — 셋 다 `Default` 다. 계획은 `WalkSpeed` · `RunSpeed` = `Movement`, `AttackMontage` = `Combat`.
  `BP_Vivian` 의 Class Defaults 에서 값을 채울 때 찾기 쉬워진다. 변수 선택 → Details → Category 에 입력.
- **Instance Editable** — 위 "확인하지 못한 것". 꺼져 있어도 `BP_Vivian` 의 Class Defaults 에서는 채울 수 있으므로 P5-5 는 막히지 않는다. 레벨에 배치한 인스턴스에서 바꾸려면 켜야 한다.
- **쓰지 않는 기본 이벤트** — 두 BP 에 `Event Tick`(과 `Event ActorBeginOverlap`)이 연결 없이 남아 있다. 흐릿하게 표시된 기본 노드라면 컴파일에서 빠지므로 그대로 둬도 된다.
- **`WalkSpeed` 가 0 인 채로 Play 하면 움직이지 않는다** — BeginPlay 가 `MaxWalkSpeed` 를 0 으로 덮어쓴다. 지금은 의도한 동작이고("기본값 없음") P5-5 에서 `BP_Vivian` 이 채운다.
  P5-8 에서 "안 움직임" 이 나오면 IMC 보다 **이 값을 먼저** 본다. 계획서 P5-8 표에 한 줄 더했다.
- **Target Arm Length 480** — 계획 400 과 다르지만 P5-8 에서 화면을 보고 정하면 된다. 키 163cm 캐릭터라 400 ~ 480 모두 무난하다.

### 2.4 질문과 답

이번 요청에는 질문이 없었다.

## 3. 다음 작업 순서

1. 두 BP **Compile → Save** (고칠 것 1) — 먼저.
2. `Rotation Rate` Y 0 · Z 500 (고칠 것 2), `IA_Attack_Combo` 를 `Started` 로 (고칠 것 3) → 다시 Compile → Save.
3. 범주 · Instance Editable 확인 (2.3, 1분).
4. **P5-5 `BP_Vivian`** — 이미 새로 만들어져 부모가 `BP_JUN_CharacterBase` 로 연결돼 있다(2026-12-15 16:33 저장). Mesh · 캡슐 · 속도 · 몽타주 값을 채운다.
5. P5-6 속도 맞추기 → P5-7 GameMode · 레벨 → P5-8 확인표.

P5-8 에서 이번 피드백과 함께 볼 것:
- 방향을 바꿀 때 몸이 도는 속도 (2번)
- 좌클릭을 **누르고 있어도** 공격이 한 번만 나가는가 (3번)
- 마우스를 위로 밀면 위를 보는가 (B000040-review 1번의 실제 확인)

## 4. 반영 결과

| # | 항목 | 결과 | 확인 회차 |
|---|------|------|-----------|
| 1 | 두 BP 컴파일 · 저장, 옛 경로 `Bluprint` 잔재 | ✅ 저장됨. 문자열은 파일에 남았지만 동작에 영향이 없어 그대로 둔다 | [B000060-review](B000060_character_p5-5_p5-8_r1.md) (2026-12-15) |
| 2 | `Rotation Rate` Yaw 500 (Pitch 0) | ✅ | B000060-review |
| 3 | `IA_Attack_Combo` → `Started` | ✅ | B000060-review |

> **이 문서가 놓친 것 (2026-12-15, B000060-review)** — 2.1 에서 P5-4 를 "계획과 같다 ✅" 고 했지만 틀렸다.
> 서브시스템 노드의 Player Controller 핀이 비어 있었고, 그 때문에 첫 플레이에서 `Accessed None` 오류가 나고 입력이 들어가지 않았다.
