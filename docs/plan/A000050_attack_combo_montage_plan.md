---
id: A000050-plan
title: 콤보 공격 작업 계획서 — AM_*_Atk_Combo 섹션 · 입력 창 · 선입력
type: plan
status: 계획
created: 2026-12-16
updated: 2026-12-16
engine: UE 5.8.4
tags: [unreal, montage, combo, montage-section, anim-notify, input-buffer, inertialization, vivian]
---

# A000050 — 콤보 공격 작업 계획서 (`AM_*_Atk_Combo` 섹션 · 입력 창 · 선입력)

> **상태** 계획 · **생성** 2026-12-16 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행** [A000010-plan](A000010_template_anim_blueprint_plan.md) P5 (1타 공격이 도는 조작 가능한 Vivian). 이 문서는 그 6장 2번 "콤보" 를 푼 것이다.
> **근거 문서** `JUN_Study/Graphics/` — 005087 (Slot) · 005206 (Inertialization) · 005275 (루트모션)

---

## 0. 요청 · 목표 · 결론 먼저

**요청 (2026-12-16)**

> 이제 AM_*_Atk_Combo 에 대한 세팅을 하고싶어. 마우스 좌클릭을 연달아서 클릭하면 콤보공격의 애니인 AS_Vivian_Atk_Combo_01 ~ 03 이 연속으로 애니메이션 되도록 하고싶어.

**목표** — 좌클릭 한 번이면 1타만 나오고 로코모션으로 돌아온다. 1타 도중이나 직후에 다시 누르면 2타, 또 누르면 3타로 이어진다.
누르지 않으면 그 타에서 끝난다. 3타 뒤에는 더 이어지지 않는다.

**결정**

| # | 결정 | 이유 |
|---|------|------|
| ① | **몽타주 하나에 섹션 3개** — `AM_Vivian_Atk_Combo` 에 `_01` · `_02` · `_03` 을 이어 붙이고 섹션 `Atk1` · `Atk2` · `Atk3` 으로 나눈다. **섹션끼리의 연결은 끊는다** | 이름 규칙이 "콤보의 각 타는 몽타주 섹션으로 나눈다" 이다. 연결을 끊어야 누르지 않았을 때 그 타에서 끝난다 |
| ② | **입력 창은 엔진 기본 `Montage Notify Window`** (이름 `ComboWindow`) 로 표시하고, `Play Montage` 노드의 `On Notify Begin` · `On Notify End` 핀으로 받는다 | 블루프린트 노티파이 클래스(`ANS_JUN_AttackWindow`)를 새로 만들면 그 안에서 캐릭터를 찾아 알려 주는 코드가 또 필요하다. 기본 노티파이는 몽타주를 튼 노드로 바로 돌아온다 |
| ③ | **선입력을 받는다** — 창이 열리기 전에 누른 클릭은 기억해 두었다가 창이 열리는 순간 다음 타로 넘어간다. 창 안에서 누르면 바로 넘어간다 | "연달아 클릭" 은 대개 창보다 빨리 눌린다. 창 안의 클릭만 받으면 빨리 누를수록 콤보가 끊긴다 |
| ④ | **다음 타는 섹션 순서로 찾는다** (섹션 이름을 그래프에 적지 않는다) | `BP_JUN_CharacterBase` 가 타 수와 섹션 이름을 몰라도 된다. 아바타마다 2타든 5타든 몽타주만 다르게 만들면 된다 |
| ⑤ | 섹션을 넘길 때 **`Request Slot Group Inertialization` → `Montage Jump to Section`** | 섹션 점프에는 블렌드가 없어서 포즈가 한 프레임에 바뀐다. 템플릿 AnimGraph 의 `Slot` 뒤에 이미 있는 `Inertialization` 노드가 이 요청을 받아 이어 준다 |
| ⑥ | **템플릿 애님 블푸 · `ABP_Vivian` 은 고치지 않는다** | 바뀌는 곳은 몽타주(아바타 쪽 데이터)와 `BP_JUN_CharacterBase`(공용 로직) 둘뿐이다 |

**고르지 않은 방법**

| 방법 | 왜 안 골랐나 |
|------|--------------|
| `Montage Set Next Section` 으로 다음 섹션만 예약 | 전환이 **섹션 끝에서만** 일어난다. 타격 뒤의 마무리 동작(후딜)을 끝까지 본 다음에야 다음 타가 나와서 콤보가 느리다 |
| 타마다 몽타주를 따로 만들기 (`AM_Vivian_Atk_Combo_01` …) | 몽타주의 Blend In 이 전환을 이어 주는 장점은 있다. 대신 에셋 3개 + 배열 변수가 필요하고 이름 규칙과 어긋난다. ⑤ 로 같은 효과를 얻는다 |
| 블루프린트 Notify State (`ANS_JUN_AttackWindow`) | ② 의 이유. 나중에 타격 판정 · 이펙트처럼 **노티파이 쪽에 로직을 둘 일**이 생기면 그때 만든다 |

---

## 1. 지금 상태 (2026-12-16, 에디터에 `unreal-mcp` 로 연결해 읽음)

| 에셋 | 읽은 값 | 이 계획에서 |
|------|---------|-------------|
| `AS_Vivian_Atk_Combo_01` | 1.0초 (30프레임), `EnableRootMotion` ✅ | 그대로 |
| `AS_Vivian_Atk_Combo_02` | 1.0초 (30프레임), `EnableRootMotion` ✅ | 그대로 |
| `AS_Vivian_Atk_Combo_03` | 1.667초 (50프레임), `EnableRootMotion` ✅ | 그대로 |
| `AM_Vivian_Atk_Combo` | 길이 1.0초. 슬롯 `DefaultSlot` 에 `_01` 세그먼트 하나. Blend In 0.1 · Blend Out 0.2 · Blend Out Trigger Time −1 · Auto Blend Out ✅. 노티파이 없음 | C1 ~ C3 에서 고친다 |
| `BP_JUN_CharacterBase` | 변수 `WalkSpeed` · `RunSpeed` · `AttackMontage`. `IA_Attack_Combo` **Started** → `Is Valid` → `Montage Is Playing` 이 거짓일 때만 `Play Montage` (출력 핀은 전부 비어 있음) | C4 에서 고친다 |
| `BP_Vivian` | `AttackMontage` = `AM_Vivian_Atk_Combo` | 그대로 |
| `ABP_Template_Humanoid` | AnimGraph `LocomotionSM → Slot DefaultSlot → Inertialization → Output` | 그대로 |

**읽지 못한 것** — 몽타주의 섹션 목록과 섹션 연결은 MCP 로 읽히지 않는다. 지금은 기본 섹션 하나일 것으로 본다.
세 시퀀스의 **타격 프레임**과 끝 포즈 · 시작 포즈가 이어지는지는 재생해서 봐야 안다 (C0).

---

## 2. 동작 설계

### 2.1 시간 축

```
몽타주 시간   0.0                  1.0                  2.0                          3.667
슬롯 트랙     [ AS_..._Combo_01 ]  [ AS_..._Combo_02 ]  [ AS_..._Combo_03          ]
섹션          Atk1                 Atk2                 Atk3
노티파이           [ComboWindow]        [ComboWindow]        (없음 — 마지막 타)
                   ↑ 타격 직후 ~ 섹션 끝 0.2초 전
```

- 섹션 연결이 없으므로 `Atk1` 이 끝나면 몽타주가 끝난다 (끝나기 0.2초 전부터 Blend Out).
- `ComboWindow` 는 "여기서부터는 다음 타로 넘어가도 된다" 는 구간이다. 시작점이 빠를수록 콤보가 빨라지고 타격 동작이 잘린다.

### 2.2 클릭 한 번이 가는 길

```
좌클릭
 ├ 공격 몽타주가 재생 중이 아님          → 1타 시작 (Play Montage)
 └ 재생 중
     ├ 창이 열려 있음 (bComboWindowOpen)  → 바로 다음 섹션으로
     └ 창이 아직 안 열림                  → 기억만 한다 (bComboQueued = true)

ComboWindow 시작
 ├ 기억해 둔 클릭이 있음 (bComboQueued)   → 바로 다음 섹션으로
 └ 없음                                   → 창을 연다 (bComboWindowOpen = true)

ComboWindow 끝                            → 창을 닫는다. 이후 클릭은 다음 창이 없으므로 버려진다
```

### 2.3 창 위치를 정하는 규칙

1. **시작** = 타격이 끝난 프레임 (무기 · 손이 지나간 직후). C0 에서 기록한다.
2. **끝** ≤ 섹션 끝 − Blend Out 시간(0.2초). Blend Out 이 시작되면 몽타주가 "재생 중" 이 아니게 되어 섹션 점프가 먹지 않는다.
3. 마지막 섹션에는 창을 두지 않는다.

타격 프레임을 보기 전의 **임시 시작 값** (C5 에서 조정):

| 섹션 | 섹션 범위 | `ComboWindow` (몽타주 시간) | 프레임 (섹션 기준) |
|------|-----------|-----------------------------|--------------------|
| `Atk1` | 0.0 ~ 1.0 | 0.40 ~ 0.80 | 12 ~ 24 |
| `Atk2` | 1.0 ~ 2.0 | 1.40 ~ 1.80 | 12 ~ 24 |
| `Atk3` | 2.0 ~ 3.667 | 없음 | — |

---

## 3. 단계

각 단계는 **완료 조건**을 만족해야 다음으로 넘어간다. 메뉴 · 노드 이름은 UE 5.x 기준이고, **5.8 에디터에서 하나씩 눌러 본 것은 아니다** (4장).

### C0. 애니메이션 확인 (20분) ☐

세 시퀀스를 애니메이션 에디터에서 열어 아래를 적는다. 이 표가 C3 의 창 위치를 정한다.

| 시퀀스 | 타격이 끝나는 프레임 | 끝 포즈 → 다음 타 시작 포즈가 비슷한가 | 루트(`Armature`)가 앞으로 나가는가 |
|--------|----------------------|----------------------------------------|-------------------------------------|
| `_01` | | `_01` 끝 ↔ `_02` 시작: | |
| `_02` | | `_02` 끝 ↔ `_03` 시작: | |
| `_03` | | — | |

- 끝 포즈와 다음 시작 포즈가 달라도 된다. 창 안에서 넘어가면 어차피 중간 포즈에서 전환되고, 그 차이는 결정 ⑤ 가 이어 준다.
- 루트가 제자리면 공격 중 캡슐이 전진하지 않는다. 그래도 콤보는 동작한다.

**완료 조건** — 표의 타격 프레임 3칸이 채워졌다.

### C1. 몽타주에 `_02` · `_03` 이어 붙이기 ☐

1. `000010_Vivian/Animation/Combat/AM_Vivian_Atk_Combo` 를 연다.
2. 콘텐츠 브라우저(또는 Asset Browser 탭)에서 `AS_Vivian_Atk_Combo_02` 를 **`DefaultGroup.DefaultSlot` 트랙의 `_01` 뒤**로 끌어다 놓는다. 이어서 `_03` 을 그 뒤에.
3. 세그먼트 사이에 빈 틈이나 겹침이 없는지 본다 — 시작 위치가 `0.0` · `1.0` · `2.0`, 전체 길이 `3.667`.

**완료 조건** — 미리보기 재생 시 1 → 2 → 3타가 끊김 없이 한 번에 재생된다 (아직 섹션을 나누기 전이라 이어서 나오는 것이 맞다).

### C2. 섹션 나누기 · 연결 끊기 ☐

1. 타임라인의 **Montage** 트랙에 있는 기본 섹션 `Default` 를 선택 → Details 에서 Section Name 을 **`Atk1`** 로.
2. Montage 트랙에서 시간 `1.0` 위치를 우클릭 → **New Montage Section** → `Atk2`. 같은 방법으로 `2.0` 에 `Atk3`.
   섹션 표시가 세그먼트 경계에 정확히 붙었는지 확인한다 (어긋나면 다음 타의 첫 프레임이 섞인다).
3. **Montage Sections** 패널(Window 메뉴)을 연다. 새 섹션을 만들면 엔진이 **앞 섹션의 다음으로 자동 연결**하므로
   지금은 `Atk1 → Atk2 → Atk3` 한 줄로 이어져 있다. **Clear** 를 눌러 연결을 전부 끊는다 → 섹션 3개가 각각 한 줄씩 따로 보인다.
4. 저장.

**완료 조건** — Montage Sections 패널에서 `Atk1` 의 Preview 를 누르면 1타만 재생되고 멈춘다. `Atk2` · `Atk3` 도 각각 한 타만.

### C3. 입력 창 노티파이 ☐

1. 타임라인 **Notifies** 트랙(`1`)에서 C0 에 적은 1타 타격 끝 프레임 위치를 우클릭 → **Add Notify State…** → **Montage Notify Window**.
2. 만든 노티파이를 선택 → Details → **Notify Name = `ComboWindow`** (철자 그대로. C4 의 그래프가 이 이름을 비교한다).
3. 노티파이의 오른쪽 끝을 끌어 길이를 맞춘다 — 끝은 **섹션 끝 − 0.2초 이전** (2.3 규칙 2). 값을 모르겠으면 2.3 의 임시 값.
4. `Atk2` 구간에도 같은 방법으로 하나 더. **`Atk3` 에는 만들지 않는다.**
5. 저장.

> **Montage Notify** 와 헷갈리지 않는다 — 이름이 비슷한 **Montage Notify**(구간 없는 한 점)가 Add Notify 쪽에 있다. 여기서 쓰는 것은 **Add Notify State** 쪽의 **Montage Notify Window** 다.

**완료 조건** — 타임라인에 `ComboWindow` 막대가 2개, 각각 자기 섹션 안에 들어 있고 섹션 경계를 넘지 않는다.

### C4. `BP_JUN_CharacterBase` 그래프 ☐

**(a) 변수** — 범주 `Combat`, Instance Editable ✗, 기본값 `false`

| 이름 | 타입 | 뜻 |
|------|------|----|
| `bComboWindowOpen` | Bool | 지금 `ComboWindow` 안이다 |
| `bComboQueued` | Bool | 창이 열리기 전에 눌린 클릭이 있다 |

**(b) 함수 `AdvanceCombo`** — My Blueprint → Functions `+`. 다음 섹션이 있으면 넘어간다.

```
AdvanceCombo
  Set bComboQueued = false
  Set bComboWindowOpen = false
  AnimInst = Mesh → Get Anim Instance
  Cur      = AnimInst → Montage Get Current Section (Montage = AttackMontage)
  NextIdx  = AttackMontage → Get Section Index (Cur) + 1
  Branch: NextIdx < AttackMontage → Get Num Sections
    True →
      AnimInst → Request Slot Group Inertialization (Slot Group Name = DefaultGroup, Duration = 0.15)
      AnimInst → Montage Jump to Section (Section Name = AttackMontage → Get Section Name (NextIdx), Montage = AttackMontage)
    False → (아무것도 안 함 — 마지막 타)
```

- 섹션 번호는 **시간 순서**다. 그래서 "현재 섹션 번호 + 1" 이 다음 타다 (결정 ④).
- `Slot Group Name` 은 슬롯 이름(`DefaultSlot`)이 아니라 **그룹 이름 `DefaultGroup`** 이다.

**(c) Event Graph — `IA_Attack_Combo` 체인을 아래 모양으로 바꾼다**

```
EnhancedInputAction IA_Attack_Combo   [Started]
  → Is Valid (AttackMontage)
  → Branch: Mesh → Get Anim Instance → Montage Is Playing (AttackMontage)
      False →                                         — 1타 시작
          Set bComboQueued = false
          Set bComboWindowOpen = false
          Play Montage (In Skeletal Mesh Component = Mesh, Montage to Play = AttackMontage, Starting Section = None)
      True →
          Branch: bComboWindowOpen
            True  → AdvanceCombo
            False → Set bComboQueued = true

Play Montage 의 출력 핀
  On Notify Begin → Branch: Notify Name == ComboWindow
      True → Branch: bComboQueued
                True  → AdvanceCombo
                False → Set bComboWindowOpen = true
  On Notify End   → Branch: Notify Name == ComboWindow
      True → Set bComboWindowOpen = false
  On Completed · On Blend Out · On Interrupted → 연결하지 않는다
```

- 이미 있는 노드(`Is Valid` · `Montage Is Playing` · `Branch` · `Play Montage`)는 그대로 쓰고, `Branch` 의 True 쪽과 `Play Montage` 의 출력 핀만 새로 잇는다.
- `Notify Name ==` 는 `Equal (Name)` 노드. 오른쪽 값에 `ComboWindow` 를 직접 적는다.
- **`On Completed` · `On Interrupted` 에 플래그 초기화를 달지 않는다.** 이 핀들은 "그 번 재생" 이 끝날 때 나온다.
  앞 콤보의 Blend Out 도중에 새 콤보를 시작하면 앞 재생의 `On Completed` 가 새 콤보 도중에 나와 플래그를 지운다. 초기화는 1타 시작과 `AdvanceCombo` 에서만 한다.
- 이 BP 에 Vivian 에셋 · 섹션 이름(`Atk1` …)을 넣지 않는다. 들어가는 이름은 `ComboWindow` · `DefaultGroup` 둘뿐이다.
- 컴파일 → 저장.

**완료 조건** — 컴파일 오류 · 경고 0. `BP_JUN_CharacterBase` 의 Reference Viewer 에 `000010_Vivian` 에셋 0개.

### C5. 확인 (`LVL_JUN_AnimTest` 에서 플레이) ☐

| ☐ | 해 볼 것 | 기대 | 안 되면 |
|---|----------|------|---------|
| ☐ | 좌클릭 1번 | 1타만 나오고 로코모션으로 복귀 | 2 · 3타까지 이어짐 → C2 의 Clear(섹션 연결) |
| ☐ | 1타 시작 직후 빠르게 1번 더 (창 전) | 창이 열리는 순간 2타 | 안 이어짐 → `On Notify Begin` 연결 · Notify Name 철자 · `bComboQueued` 를 켜는 쪽 |
| ☐ | 1타 타격 뒤 천천히 1번 더 (창 안) | 누른 즉시 2타 | 안 이어짐 → `bComboWindowOpen` · 창의 끝이 Blend Out 구간에 걸쳤는지 (2.3 규칙 2) |
| ☐ | 좌클릭 3번 연타 | 1 → 2 → 3타, 3타는 끝까지 재생 후 복귀 | 2타에서 멈춤 → `Atk2` 구간의 `ComboWindow` |
| ☐ | 좌클릭 5번 이상 연타 | 3타에서 끝. 3타가 다시 시작되거나 1타로 돌아가지 않는다 | 3타가 끊기고 1타 → `Montage Is Playing` 분기 |
| ☐ | 1타가 거의 끝난 뒤(창 끝난 뒤) 클릭 | 무시되고, 완전히 끝난 뒤 클릭하면 1타부터 | — |
| ☐ | 넘어가는 순간의 포즈 | 튀지 않고 이어진다 | 튐 → `Request Slot Group Inertialization` 의 그룹 이름 · Duration (0.1 ~ 0.25 사이에서 조정) |
| ☐ | 콤보 중 캡슐 전진 | 타마다 루트 이동만큼 나아간다 | 제자리 → C0 의 루트 칸 |

창 위치는 여기서 조정한다 — 콤보가 느리면 창 시작을 앞으로, 타격이 잘려 보이면 뒤로.

**완료 조건** — 위 8줄 통과. 조정한 창 값을 2.3 표에 적는다.

### C6. 다듬기 (선택 — C5 통과 뒤 필요한 것만) ☐

| 항목 | 내용 |
|------|------|
| 공중 공격 막기 | 1타 시작 조건에 `Character Movement → Is Falling` 이 거짓일 것을 더한다. 지금은 점프 중에도 지상 공격이 나온다 |
| 공격 중 점프 막기 | `IA_Jump` Started 에 `Montage Is Playing (AttackMontage)` 가 거짓일 때만 `Jump` |
| 타마다 방향 전환 | 루트모션 재생 중에는 캐릭터가 회전하지 않아 콤보 내내 처음 방향으로만 나간다. `AdvanceCombo` 와 1타 시작에서 이동 입력 방향으로 `Set Actor Rotation` (입력이 있을 때만) |
| 선입력 범위 좁히기 | 지금은 1타 첫 프레임의 클릭도 기억한다. 더블클릭 실수로 2타가 나가는 게 거슬리면 타격 프레임에 `Montage Notify`(`BufferStart`)를 두고 그 뒤의 클릭만 기억 |
| 강화 공격 | `IA_Attack_Empower` 는 이 계획의 범위 밖 — 몽타주가 생기면 별도로 |

---

## 4. 확인한 것 · 확인하지 못한 것

**UE 5.8 엔진 소스로 확인**

| 내용 | 근거 |
|------|------|
| `Montage Jump to Section` · `Montage Get Current Section` · `Montage Is Playing` · `Request Slot Group Inertialization` 은 블루프린트에서 부를 수 있다 | `Animation/AnimInstance.h` |
| `Get Section Index` · `Get Section Name` · `Get Num Sections` 은 몽타주의 블루프린트 함수다 | `Animation/AnimMontage.h` |
| 새 섹션을 만들면 앞 섹션의 다음으로 자동 연결된다 (앞 섹션에 연결이 없을 때) | `AnimMontage.cpp` `AddAnimCompositeSection` |
| `Montage Notify Window` 는 엔진 기본 Notify State 이고, `Play Montage` 노드는 **자기가 튼 재생의** 노티파이만 `On Notify Begin` · `End` 로 내보낸다 | `AnimNotify_PlayMontageNotify.h` · `PlayMontageCallbackProxy.cpp` |

**확인하지 못한 것 — C5 에서 눈으로 본다**

- 에디터 메뉴 이름(New Montage Section · Montage Sections 패널의 Clear · Add Notify State)이 5.8 에서 그대로인지.
- 섹션 점프 때 `Inertialization` 이 실제로 포즈를 이어 주는지. 안 이어지면 결정 ⑤ 대신 "타마다 몽타주" 로 바꾸는 것을 검토한다.
- Blend Out 이 시작된 뒤에는 섹션 점프가 먹지 않는다는 2.3 규칙 2 는 `Montage Is Playing` 의 동작에서 추론한 것이다.
- 세 시퀀스의 타격 프레임 · 루트 이동 (C0).

**위험**

| 위험 | 영향 | 대응 |
|------|------|------|
| `ComboWindow` 철자가 몽타주와 그래프에서 다름 | 콤보가 전혀 안 이어짐 | C5 2 · 3번 줄에서 바로 드러난다 |
| 섹션 표시가 세그먼트 경계와 어긋남 | 타의 첫 프레임에 앞 타의 끝이 섞임 | C2 2번에서 확인 |
| 전신 몽타주라 콤보 중 이동 불가 | 달리며 공격하면 다리가 멈춘다 | A000010-plan 4장에 이미 적은 제한. 상하체 분리는 별도 계획 |

---

## 5. 다음 아바타가 지킬 것 (콤보 몽타주의 계약)

`BP_JUN_CharacterBase` 는 아래만 가정한다. 새 아바타의 `AM_<Avatar>_Atk_Combo` 가 이것을 지키면 그래프를 고치지 않고 콤보가 돈다.

1. 타 하나 = 섹션 하나, **시간 순서대로**. 섹션 이름은 자유 (권장 `Atk1` · `Atk2` …).
2. 섹션끼리의 연결은 **없음** (Montage Sections 패널 Clear).
3. 마지막을 뺀 각 섹션에 **`Montage Notify Window`, Notify Name `ComboWindow`**. 끝은 섹션 끝 − Blend Out 시간 이전.
4. 슬롯은 `DefaultGroup.DefaultSlot`.

타 수는 섹션 수로 정해진다. 1타짜리 몽타주(섹션 1개 · 창 없음)도 그대로 동작한다.
