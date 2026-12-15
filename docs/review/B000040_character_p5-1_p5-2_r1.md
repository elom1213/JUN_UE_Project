---
id: B000040-review
title: A000010-plan P5-1 · P5-2 피드백 1회차 — 입력 액션 · IMC · 공격 몽타주
type: review
status: 완료
created: 2026-12-15
updated: 2026-12-15
target: A000010-plan
phase: [P5-1, P5-2]
round: 1
tags: [unreal, enhanced-input, montage, character, review, mcp]
---

# B000040 — A000010-plan P5-1 · P5-2 피드백 1회차 (입력 액션 · IMC · 공격 몽타주)

> **상태** 완료 (고칠 것 1번 반영 확인 — 다음 피드백 [B000050-review](B000050_character_p5-3_p5-4_r1.md))
> **대상** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P5-1 · P5-2 · **작업** 사용자, 에디터 · **피드백** 2026-12-15
> **이전 회차** 없음 (P5 첫 피드백. 직전 피드백은 P3-4 · P4 의 [B000030-review](B000030_abp_template_p3-4_p4_r3.md))

---

## 0. 요청

> P5-2 까지 작업을 했어. 언리얼 에셋을 확인하고 리뷰 문서를 작성해.

## 1. 진단

**어떤 상황인가** — P5 의 **데이터 쪽 준비가 끝난 단계**다. 입력 액션 타입, 키 매핑, 몽타주가 계획대로 저장돼 있다.
다만 지금은 이 셋을 쓰는 쪽(`BP_JUN_CharacterBase` · `BP_JUN_PlayerController`, P5-3 · P5-4)이 없다.
그래서 `IMC_JUN_Default` 와 `AM_Vivian_Atk_Combo` 를 참조하는 에셋이 **0개**이고, 키를 눌러 확인하는 것은 P5-8 에서야 할 수 있다.
값을 읽어 보면 한 줄만 계획과 다르다. 마우스 상하 반전을 막는 Negate 가 빠졌다.

**근거** — 열려 있는 에디터에 `unreal-mcp` 로 연결해 읽은 것:
- `IA_*` 6개의 `ValueType`
- `IMC_JUN_Default` 의 `defaultKeyMappings`(키 · Modifier 하위 객체의 `Order` · `bX/bY/bZ`)
- `AM_Vivian_Atk_Combo` 의 슬롯 · 세그먼트 · 블렌드 값과 의존 · 참조 관계
- `Project_JUN/Config/DefaultInput.ini`

모든 에셋은 저장된 상태다(`is_dirty` = false).

**확인하지 못한 것**
- 몽타주의 섹션(`CompositeSections`) · 노티파이는 MCP 로 읽히지 않는다. 1단계에서는 기본 섹션 하나면 되므로 영향은 없다.
- 루트모션이 실제로 캡슐을 전진시키는지(전진 값이 루트 본 `Armature` 에 있는지)는 재생해 봐야 안다. 확인은 P5-8.
- 이 PC 에는 Third Person 템플릿 콘텐츠가 설치돼 있지 않아 `IMC_Default` 와 직접 비교하지 못했다.

## 2. 피드백

### 2.1 맞게 한 것

**P5-1 입력**
- `IA_Move` · `IA_Look` = **Axis2D**. 2026-12-14 의 `Boolean` 을 고쳤다. 나머지 4개(`IA_Jump` · `IA_Sprint` · `IA_Attack_Combo` · `IA_Attack_Empower`)는 `Boolean` 그대로다.
- `IMC_JUN_Default` 매핑 9개는 계획 표와 같다.

  | 액션 | 키 | Modifier (읽은 값) | 결과 |
  |------|----|--------------------|------|
  | `IA_Move` | `W` | Swizzle `YXZ` | Y = +1 ✅ |
  | `IA_Move` | `S` | Swizzle `YXZ` → Negate (X ✗ Y ✅ Z ✗) | Y = −1 ✅ |
  | `IA_Move` | `D` | 없음 | X = +1 ✅ |
  | `IA_Move` | `A` | Negate (X ✅ Y ✗ Z ✗) | X = −1 ✅ |
  | `IA_Look` | `Mouse2D` | **없음** | 아래 고칠 것 1 |
  | `IA_Jump` | `SpaceBar` | — | ✅ |
  | `IA_Sprint` | `LeftShift` | — | ✅ |
  | `IA_Attack_Combo` | `LeftMouseButton` | — | ✅ |
  | `IA_Attack_Empower` | `RightMouseButton` | — | ✅ |

  `S` 의 순서(Swizzle 다음 Negate)가 맞다. Modifier 는 배열 순서대로 적용되므로, 값이 Y 로 옮겨진 뒤에 Y 를 뒤집어야 한다.
  `A` · `S` 의 Negate 를 축 하나만 켠 것도 좋다. 계획서의 "Negate"(기본값은 세 축 모두)보다 의도가 분명하다.
- Trigger 는 모두 비어 있다. 기본 동작(누르고 있는 동안 Triggered)이고, P5-3 에서 `Started` · `Completed` 를 쓰는 것과 충돌하지 않는다.

**P5-2 몽타주**
- `AM_Vivian_Atk_Combo` 위치는 `000010_Vivian/Animation/Combat/` ✅. 스켈레톤은 `SKEL_Vivian_v001` ✅.
- 슬롯 트랙은 하나이고 이름은 `DefaultSlot`(그룹 `DefaultGroup`)이다. 템플릿 AnimGraph 의 `Slot 'DefaultSlot'` 과 같은 이름이라 재생된다 ✅.
- 세그먼트는 하나다. `AS_Vivian_Atk_Combo_01` 을 0 ~ 1.0초, 재생 속도 1로 쓴다. 1단계 "1타만" 과 같다 ✅.
- Blend In 0.1초 · Blend Out 0.2초(둘 다 Standard · HermiteCubic), Auto Blend Out ✅ — 계획 값 그대로다.
- 루트모션 준비: 원본 시퀀스가 `bEnableRootMotion` ✅ · `bForceRootLock` ✗ 이다. 몽타주 재생 중 캡슐이 따라가는 설정이 맞다.
- 의존 관계는 같은 `000010_Vivian` 폴더의 스켈레톤과 시퀀스 1개뿐이다. 바깥 에셋을 끌어오지 않는다.

### 2.2 고칠 것

1. ☐ **`IA_Look` 의 `Mouse2D` 에 Negate (X ✗ · Y ✅ · Z ✗) 가 없다.** 계획 P5-1 표에 있는 줄이다.
   - 이 프로젝트는 `DefaultInput.ini` 가 `bEnableLegacyInputScales=True` 다. 그래서 `Add Controller Pitch Input` 에 엔진의 Pitch 배율 **−2.5** 가 곱해진다.
   - 마우스를 위로 밀면 `Mouse2D` 의 Y 는 +이다. 여기에 −2.5 가 곱해지면 피치가 내려가 **아래를 보게 된다**(상하 반전).
     Third Person 템플릿이 마우스 줄에 Negate Y 를 두는 것도 이 때문이다.
   - 고치는 방법: `IMC_JUN_Default` → `IA_Look` / `Mouse XY 2D-Axis` 줄을 펼쳐 Modifiers `+` → **Negate** → X 끄고 Y 만 켬 → 저장.
   - ✅ 2026-12-15 반영 (4장).
   - 반전을 일부러 원한다면 그대로 둬도 된다. 다만 그 경우 P5-3 그래프에서 따로 뒤집지 말고, 한쪽에서만 정한다.

### 2.3 개선 제안 (급하지 않음)

- 게임패드를 쓸 생각이라면 2단계에서 `IA_Move` 에 `Gamepad Left Thumbstick 2D-Axis`(+ Dead Zone)를, `IA_Look` 에 오른쪽 스틱을 같은 IMC 에 더한다. 지금은 필요 없다.
- 몽타주에 콤보 섹션(`_02` · `_03`)을 붙이는 것은 계획대로 2단계에서 한다. 그때 섹션 이름을 `Atk1` · `Atk2` · `Atk3` 처럼 정해 두면 P5-3 의 `Montage Jump to Section` 에서 쓰기 쉽다.

## 3. 다음 작업 순서

`IA_Look` Negate Y(1분) → **P5-3 `BP_JUN_CharacterBase`** → P5-4 PlayerController(여기서 `IMC_JUN_Default` 가 처음으로 참조된다) → P5-5 `BP_Vivian` 재생성 → P5-8 확인표.
P5-8 에서 함께 볼 것:
- 마우스를 위로 밀면 위를 보는가 (1번)
- 좌클릭 시 1타가 재생되는가
- 공격 중 캡슐이 앞으로 나가는가 (루트모션)

## 4. 반영 결과

| # | 항목 | 결과 | 확인 회차 |
|---|------|------|-----------|
| 1 | `IA_Look` / `Mouse2D` 에 Negate (X ✗ · Y ✅ · Z ✗) | ✅ MCP 로 값 확인. 실제 시점 방향은 P5-8 에서 | [B000050-review](B000050_character_p5-3_p5-4_r1.md) (2026-12-15) |
