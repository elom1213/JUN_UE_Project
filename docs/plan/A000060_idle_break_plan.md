---
id: A000060-plan
title: 아이들 브레이크 작업 계획서 — 가만히 둘 때 나오는 1회성 대기 모션
type: plan
status: 계획
created: 2026-12-16
updated: 2026-12-16
engine: UE 5.8.4
tags: [unreal, idle-break, fidget, dynamic-montage, slot, random, character-blueprint, vivian]
---

# A000060 — 아이들 브레이크 작업 계획서 (가만히 둘 때 나오는 1회성 대기 모션)

> **상태** 계획 · **생성** 2026-12-16 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행** [A000010-plan](A000010_template_anim_blueprint_plan.md) P5 (조작 가능한 Vivian) · **함께 보는 문서** [A000050-plan](A000050_attack_combo_montage_plan.md) (같은 `BP_JUN_CharacterBase` · 같은 슬롯을 쓴다) · [A000040-plan](A000040_vivian_physics_ambient_overlay_plan.md) (앰비언트 오버레이 — Idle 위의 또 다른 층)

---

## 0. 요청 · 목표 · 결론 먼저

**요청 (2026-12-16)**

> vivian 아바타가 반복되지 않는 idle 모션이 조건을 만족시키면 재생되도록 하고싶어. 계획은 다음과 같아
> vivian 아바타가 idle 루프 애니매이션이 재생중이고 사용자가 마우스를 제외한 입력 디바이스(키보드, 게임 패드)에 입력을 하지 않으면 내가 만들어 놓은 루프가 아닌 idle 애니 n개 중 하나가 1/n 확률로 재생되도록 하고 싶어. 주로 게임에서 캐릭터를 가만히 놔둘때 재생되는 애니 표현을 따라하기 위한 작업이야. 그 후 해당 idle 애니가 재생이 끝난후 다시 루프인 idle 애니가 재생되었다가 m 초 이후에 1/n 확률로 특정 idle 애니 하나가 재생이 되도록 하고싶어.
> 위 계획중 개선하거나 보완해야할 점이 있다면 개선 시켜. 또 이 루프가 아닌 idle 애니메이션, 이에 대한 세팅을 어떤 용어로 부르면 좋을지 알려줘

**목표** — 캐릭터를 가만히 두면 Idle 루프가 돌다가, 일정 시간 뒤 1회성 대기 모션 하나가 무작위로 나오고, 끝나면 Idle 루프로 돌아온다. 가만히 두는 동안 이것이 되풀이된다. 움직이거나 점프 · 공격하면 즉시 끊기고 시간을 처음부터 다시 센다.

**용어** — 이 1회성 대기 모션을 **아이들 브레이크 (Idle Break)** 라고 부른다 (1장).

**결정**

| # | 결정 | 이유 |
|---|------|------|
| ① | 로직은 **`BP_JUN_CharacterBase`** 에, 애니메이션 목록은 **`BP_Vivian`** 의 배열 변수에 둔다. **템플릿 애님 블푸 · `ABP_Vivian` 은 고치지 않는다** | 무작위 뽑기 노드(`Random Integer in Range` 등)는 애님 블푸의 Thread Safe 함수에서 쓸 수 없다(4장). 캐릭터 BP 는 게임 스레드라 제약이 없다. `AttackMontage` 가 이미 같은 자리(공용 로직 = Base, 데이터 = 아바타 BP)에 있다 |
| ② | 재생은 **`Play Slot Animation as Dynamic Montage`** — 시퀀스를 `DefaultSlot` 에 바로 튼다 | 아이들 브레이크마다 몽타주 에셋을 만들 필요가 없다. 배열에 시퀀스만 넣으면 된다. 공격 몽타주와 같은 슬롯 그룹이라 **공격이 시작되면 엔진이 알아서 끊는다** |
| ③ | "입력이 없다" 는 **캐릭터가 한가한 상태가 이어진 시간**으로 잰다 — 이동 입력 없음 · 속도 0 · 공중 아님 · 재생 중인 몽타주 없음 | 키보드든 게임패드든 이동 입력은 `IA_Move` 를 거쳐 가속도로 나타나므로 **장치를 가릴 필요가 없다.** 마우스로 카메라만 돌리는 것(`IA_Look`)은 이 조건에 걸리지 않아 요청대로 무시된다 (2.1) |
| ④ | 대기 시간은 고정 `m` 초가 아니라 **범위 `[최소, 최대]` 에서 매번 무작위** (기본 8 ~ 15초) | 정확히 같은 간격으로 되풀이되면 기계처럼 보인다. 최소 = 최대로 두면 요청한 고정 `m` 초가 된다 |
| ⑤ | **첫 번째 아이들 브레이크도 같은 대기 시간 뒤**에 나온다 | 조건을 만족하는 즉시 틀면 멈춰 설 때마다 바로 나와서 Idle 루프를 볼 틈이 없다 |
| ⑥ | 뽑기는 **직전 것을 뺀 나머지에서 균등** (기본). 스위치를 끄면 요청한 순수 `1/n` | 순수 `1/n` 은 같은 모션이 연달아 나올 확률이 `1/n` 이다 (3개면 세 번에 한 번). 가만히 지켜보는 상황이라 반복이 가장 눈에 띈다 |
| ⑦ | 재생 중 이동 · 점프 입력이 오면 **그 프레임에 `Montage Stop`** (블렌드 0.25초) | 슬롯은 상태기계를 덮는다. 끊지 않으면 아이들 브레이크 포즈로 미끄러지며 이동한다 |

**고르지 않은 방법**

| 방법 | 왜 안 골랐나 |
|------|--------------|
| 템플릿 상태기계에 `IdleBreak` 상태 추가 (Lyra 방식 — 배열을 `AnimSet` 에, 타이머를 Thread Safe Update 에) | 이동 · 점프로 끊기는 전이를 상태기계가 맡아 주는 장점이 있다. 대신 무작위 노드를 못 써서 뽑기 · 대기 시간을 순서 돌리기나 위치 값으로 흉내 내야 하고, 공격 몽타주는 상태를 바꾸지 않아 "공격 중에는 세지 않기" 를 따로 넣어야 하며, 템플릿을 고쳐야 한다. NPC · 다수 캐릭터로 넓힐 때 다시 검토한다 (6장) |
| `Random Sequence Player` 노드 | 엔진에 있는 "무작위 시퀀스" 노드. 목록이 **노드 안에** 들어가서 템플릿이 Vivian 에셋을 참조하게 된다 (템플릿 규칙 위반) |
| 키 입력을 직접 감지 (`Any Key` · 장치별 판별) | 입력 장치마다 코드가 필요하고, 이 프로젝트의 입력은 전부 Enhanced Input 액션을 거친다. 결정 ③ 이 같은 결과를 더 적은 부품으로 낸다. 엄격한 판정이 필요하면 B5 |
| 아이들 브레이크마다 몽타주 에셋 (`AM_Vivian_Loco_IdleBreak_01` …) | 노티파이 · 섹션이 필요해지면 그때 만든다. 지금은 에셋만 늘어난다 |

---

## 1. 용어

**추천: 아이들 브레이크 (Idle Break)**. 에셋 · 변수 이름에는 `IdleBreak` 를 쓴다.

| 후보 | 판단 |
|------|------|
| **Idle Break** | 추천. "Idle 루프를 잠깐 깨는 동작" 이라는 뜻 그대로이고, Epic 의 Lyra 샘플이 같은 기능을 이 이름으로 부른다. 검색 · 자료 찾기에 유리하다 |
| Fidget (피젯) | 애니메이터들이 자주 쓰는 말 — "꼼지락거림". 작은 몸짓에는 맞지만, 기지개 · 주위 둘러보기처럼 큰 동작까지 담기에는 좁다 |
| Idle Variation | "Idle 루프의 다른 버전(루프)" 으로도 읽혀 헷갈린다. 1회성이라는 뜻이 없다 |
| Random Idle | 뽑는 방법을 말할 뿐 무엇인지는 말하지 않는다 |
| Bored / AFK 애니메이션 | 플레이어 쪽에서 부르는 말. 문서 · 에셋 이름으로는 쓰지 않는다 |

**이 문서의 용어**

| 말 | 뜻 | 이름에 쓰는 형태 |
|----|----|------------------|
| **Idle 루프** | 지금 있는 반복 대기 애니메이션 | `AS_Vivian_Loco_Idle` |
| **아이들 브레이크** | Idle 루프 사이에 한 번 재생되고 끝나는 대기 모션 | `AS_Vivian_Loco_IdleBreak_01` ~ |
| **아이들 브레이크 세트** | 한 아바타가 가진 아이들 브레이크 목록 (`n` 개) | 변수 `IdleBreakAnims` |
| **아이들 브레이크 설정** | 세트 + 대기 시간 범위 + 블렌드 시간 + 반복 방지 스위치 | 변수 범주 `IdleBreak` |
| **대기 시간 (Delay)** | 한가한 상태가 이어져야 하는 시간. 요청의 `m` 초 | `IdleBreakDelayMin` · `IdleBreakDelayMax` |
| **한가한 상태** | 이동 입력 없음 · 속도 0 · 공중 아님 · 재생 중인 몽타주 없음 | — |

---

## 2. 동작 설계

### 2.1 "입력이 없다" 를 무엇으로 재나

| 사용자가 한 것 | 캐릭터에 나타나는 것 | 대기 시간 | 재생 중인 아이들 브레이크 |
|----------------|----------------------|-----------|---------------------------|
| WASD · 게임패드 스틱 (`IA_Move`) | 가속도 ≠ 0 | 0 으로 | **즉시 끊는다** |
| Space (`IA_Jump`) | 공중 (`Is Falling`) | 0 으로 | **즉시 끊는다** |
| 좌클릭 (`IA_Attack_Combo`) | 공격 몽타주 재생 | 0 으로 (공격이 끝난 뒤부터 다시 센다) | 엔진이 끊는다 (같은 슬롯 그룹) |
| 마우스 이동 (`IA_Look`) | 카메라만 돈다 | **그대로 센다** | 그대로 재생 |
| Left Shift 만 (`IA_Sprint`) · 우클릭 · `F6` ~ `F8` | 아무 변화 없음 | 그대로 센다 | 그대로 재생 |

- 요청은 "마우스를 제외한 입력" 이었다. **마우스 이동**은 요청대로 무시되지만, **좌클릭은 공격이 나가므로 시간을 다시 센다** — 공격 도중이나 직후에 아이들 브레이크가 나오면 어색해서다.
- 마지막 줄(캐릭터에 아무 변화도 없는 키)까지 "입력" 으로 치고 싶으면 B5 에서 한 줄씩 더한다. 기본은 넣지 않는다 — 눈에 보이는 차이가 없다.
- 게임패드는 스틱 · 버튼을 `IMC_JUN_Default` 에서 기존 액션(`IA_Move` · `IA_Jump` …)에 매핑하면 **이 계획의 그래프를 고치지 않고** 그대로 적용된다.

### 2.2 한 프레임의 판단

```
매 프레임 (Event Tick → UpdateIdleBreak)

아이들 브레이크가 재생 중인가
 ├ 예 ─ 이동 입력이 있거나 공중인가
 │        ├ 예 → Montage Stop (0.25초 블렌드)
 │        └ 아니오 → 그대로 둔다
 └ 아니오 ─ 한가한 상태인가 (이동 입력 없음 · 속도 ≤ 3 · 공중 아님 · 재생 중인 몽타주 없음)
          ├ 아니오 → IdleQuietTime = 0
          └ 예 → IdleQuietTime += DeltaSeconds
                  IdleQuietTime ≥ IdleBreakNextDelay 이면
                    → 세트에서 하나 뽑아 재생, 다음 대기 시간을 새로 뽑고 IdleQuietTime = 0
```

### 2.3 시간 축

```
        멈춰 섬                                     이동 입력
          │                                            │
Idle 루프 ├──── 대기 11.2초 ────┤            ├─ 대기 9.4초 ─┤       ├ (Move)
슬롯                            [ IdleBreak_02 ]            [ IdleBr│ ← 즉시 끊김
                                 ↑ 블렌드 인 0.25  ↑ 블렌드 아웃 0.25
한가한 시간    0 ───────▶ 11.2   (0 에 고정)    0 ────▶ 9.4   (0)   0
```

- 아이들 브레이크가 재생되는 동안(블렌드 아웃 포함)에는 "재생 중인 몽타주 있음" 이라 시간이 0 에 머문다. 그래서 **다음 대기 시간은 아이들 브레이크가 완전히 끝난 뒤부터** 센다 — 요청의 "다시 루프가 재생되었다가 `m` 초 이후" 와 같다.
- 슬롯 아래에서는 Idle 루프가 계속 돌고 있다. 아이들 브레이크는 그 위를 잠깐 덮었다가 걷히는 것이다.

### 2.4 뽑기

| 스위치 `bIdleBreakNoRepeat` | 식 (`n` = 세트 크기, `Last` = 직전 번호) | 결과 |
|------------------------------|------------------------------------------|------|
| ✗ (요청 원안) | `Random Integer in Range(0, n−1)` | 각각 `1/n`. 연달아 같은 것이 나올 수 있다 |
| ✅ (기본) | `(Last + Random Integer in Range(1, n−1)) % n` | 직전 것을 뺀 나머지가 각각 `1/(n−1)` |

`n` 이 1 이거나 아직 한 번도 재생하지 않았으면(`Last` = −1) 스위치와 상관없이 첫 번째 식을 쓴다.

---

## 3. 단계

각 단계는 **완료 조건**을 만족해야 다음으로 넘어간다. 단계 기호는 **B**(Break). 메뉴 · 노드 이름은 UE 5.x 기준이고, **5.8 에디터에서 하나씩 눌러 본 것은 아니다** (4장).

### B0. 아이들 브레이크 애니메이션 제작 규칙 (마야) ☐

| 규칙 | 이유 |
|------|------|
| 이름 `AS_Vivian_Loco_IdleBreak_01` · `_02` … (두 자리 번호) | 이름 규칙 2.1 — Group `Loco`, Action `IdleBreak`, Index |
| **첫 프레임과 끝 프레임의 포즈 = Idle 루프의 포즈** (Idle 루프 0 프레임을 복사해서 시작) | 아이들 브레이크가 시작될 때 Idle 루프는 아무 지점에나 있다. 블렌드 0.25초가 그 차이를 메우는데, 시작 포즈가 Idle 과 멀면 메우지 못하고 튄다 |
| **제자리** — 루트(`Armature`) 고정, 발 위치가 끝에서 처음과 같다 | 루트가 움직이면 캡슐이 따라 움직이거나(루트모션 켬) 메시만 나갔다가 순간이동한다(끔). 발이 옮겨진 채 끝나면 Idle 로 돌아올 때 발이 미끄러진다 |
| 길이 2 ~ 6초, 루프 아님 | 길면 "조작이 안 먹는 것처럼" 보이는 시간이 늘어난다(실제로는 즉시 끊기지만) |
| 30 fps, 0 프레임 시작, FBX 이름 = 에셋 이름, `dyn_*` 본 키 없음 | [A000010-plan](A000010_template_anim_blueprint_plan.md) P0 · P2 공통 규칙 |
| 서로 **성격이 다른** 동작으로 (예: 주위 둘러보기 · 기지개 · 옷 매만지기) | 비슷한 동작 3개는 1개처럼 보인다 |

**완료 조건** — FBX 가 2개 이상 있다 (1개여도 동작은 한다. 반복 방지는 2개부터 의미가 있다).

### B1. 임포트 · 확인 ☐

1. `000010_Vivian/Animation/Locomotion/` 에 임포트, 스켈레톤 `SKEL_Vivian_v001`.
2. 각 시퀀스를 열어 확인 — **Loop** 재생으로 끝 → 처음이 튀지 않는가(= 첫 · 끝 포즈가 같은가), `EnableRootMotion` ✗, Additive 설정 `No additive`.
3. 길이를 적는다.

| 시퀀스 | 길이(초) | 내용 |
|--------|----------|------|
| `AS_Vivian_Loco_IdleBreak_01` | | |
| `AS_Vivian_Loco_IdleBreak_02` | | |
| `AS_Vivian_Loco_IdleBreak_03` | | |

4. 이름 규칙 문서 2.1 표의 `Loco` 줄 Action 예에 `IdleBreak` 를, 2.2 표에 `AS_Vivian_Loco_IdleBreak_01 ~` 줄을 더한다.

**완료 조건** — 표가 채워졌고 콘텐츠 브라우저에 에셋이 보인다.

### B2. `BP_JUN_CharacterBase` — 변수 ☐

범주는 전부 **`IdleBreak`**.

| 이름 | 타입 | Instance Editable | 기본값 | 뜻 |
|------|------|-------------------|--------|----|
| `IdleBreakAnims` | Anim Sequence Base (Object Reference) 의 **Array** | ✅ | 빈 배열 | 아이들 브레이크 세트. 아바타 BP 가 채운다 |
| `IdleBreakDelayMin` | Float | ✅ | `8.0` | 대기 시간 최소(초) |
| `IdleBreakDelayMax` | Float | ✅ | `15.0` | 대기 시간 최대(초). 최소와 같게 두면 고정 `m` 초 |
| `IdleBreakBlendTime` | Float | ✅ | `0.25` | 블렌드 인 · 아웃 · 끊을 때의 블렌드 시간 |
| `bIdleBreakNoRepeat` | Bool | ✅ | `true` | 직전 것을 다시 뽑지 않는다 (2.4) |
| `IdleQuietTime` | Float | ✗ | `0.0` | 한가한 상태가 이어진 시간 |
| `IdleBreakNextDelay` | Float | ✗ | `0.0` | 이번에 기다릴 시간 (범위에서 뽑은 값) |
| `LastIdleBreakIndex` | Integer | ✗ | `-1` | 직전에 재생한 번호 |
| `IdleBreakMontage` | Anim Montage (Object Reference) | ✗ | None | 지금(또는 마지막에) 재생한 아이들 브레이크 |

- 배열 기본값은 **비워 둔다.** 이 BP 에 Vivian 에셋을 넣지 않는다.
- 세트가 비어 있으면 아무것도 재생하지 않는다 — 아이들 브레이크가 없는 아바타도 같은 Base 를 쓴다.

**완료 조건** — 변수 9개, 컴파일 오류 0.

### B3. `BP_JUN_CharacterBase` — 함수 3개와 Tick ☐

**(a) 함수 `PickIdleBreakDelay`** — 다음 대기 시간을 뽑고 시간을 0 으로.

```
PickIdleBreakDelay
  Set IdleBreakNextDelay = Random Float in Range (Min = IdleBreakDelayMin, Max = IdleBreakDelayMax)
  Set IdleQuietTime = 0
```

**(b) 함수 `PlayIdleBreak`** — 하나 뽑아 재생.

```
PlayIdleBreak
  N = IdleBreakAnims → Length
  Branch: N > 0
    False → PickIdleBreakDelay → 끝
    True →
      Branch: bIdleBreakNoRepeat AND N > 1 AND LastIdleBreakIndex >= 0
        True  → Index = (LastIdleBreakIndex + Random Integer in Range (1, N − 1)) % N
        False → Index = Random Integer in Range (0, N − 1)
      Anim = IdleBreakAnims → Get (Index)
      Branch: Is Valid (Anim)
        True →
          Mesh → Get Anim Instance → Play Slot Animation as Dynamic Montage
              Asset = Anim
              Slot Node Name = DefaultSlot
              Blend In Time = IdleBreakBlendTime
              Blend Out Time = IdleBreakBlendTime
              In Play Rate = 1.0
              Loop Count = 1
              (나머지 핀은 기본값)
          Set IdleBreakMontage = (위 노드의 Return Value)
          Set LastIdleBreakIndex = Index
      PickIdleBreakDelay            ← Is Valid 가 거짓이어도 호출한다 (빈 칸이 있어도 멈추지 않게)
```

- `Slot Node Name` 은 **슬롯 이름 `DefaultSlot`** 이다 (A000050-plan 의 `Request Slot Group Inertialization` 은 그룹 이름 `DefaultGroup` 이었다 — 서로 다른 칸이다).
- `%` 는 `% (Integer)` 노드.

**(c) 함수 `UpdateIdleBreak`** — 입력 `DeltaSeconds` (Float).

```
UpdateIdleBreak (DeltaSeconds)
  AnimInst   = Mesh → Get Anim Instance            (Is Valid 가 거짓이면 끝)
  bWantsMove = Vector Length Squared (Character Movement → Get Current Acceleration) > 0
               OR  Character Movement → Is Falling

  Branch: Is Valid (IdleBreakMontage) AND AnimInst → Montage Is Playing (IdleBreakMontage)
    True →                                              — 아이들 브레이크 재생 중
      Branch: bWantsMove
        True → AnimInst → Montage Stop (In Blend Out Time = IdleBreakBlendTime, Montage = IdleBreakMontage)
      끝
    False →
      bBusy = bWantsMove
              OR  Vector Length XY (Get Velocity) > 3
              OR  AnimInst → Is Any Montage Playing
      Branch: bBusy
        True  → Set IdleQuietTime = 0
        False → Set IdleQuietTime = IdleQuietTime + DeltaSeconds
                Branch: IdleQuietTime >= IdleBreakNextDelay
                  True → PlayIdleBreak
```

- **`Is Valid (IdleBreakMontage)` 를 빼지 않는다.** `Montage Is Playing` 은 몽타주 칸이 비어 있으면 "아무 몽타주나 재생 중인가" 로 동작이 바뀐다 — 공격 중에 이동하면 공격 몽타주를 끊게 된다.
- `Montage Is Playing` 은 블렌드 아웃이 시작되면 거짓이 된다. 그래서 `Montage Stop` 은 한 번만 불린다. 반대로 `Is Any Montage Playing` 은 블렌드 아웃 중에도 참이다 — 시간이 블렌드가 끝난 뒤부터 세어진다.

**(d) Event Graph**

```
Event BeginPlay   (이미 있으면 그 체인 끝에 이어 붙인다)
  → PickIdleBreakDelay

Event Tick
  → UpdateIdleBreak (DeltaSeconds = Delta Seconds)
```

- `Event Tick` 이 이미 쓰이고 있으면 `Sequence` 노드로 갈라 한 갈래에 붙인다.
- 공격 그래프(`IA_Attack_Combo`)는 **고치지 않는다.** 공격의 `Play Montage` 가 같은 슬롯 그룹의 아이들 브레이크를 끊는다.
- 컴파일 → 저장.

**완료 조건** — 컴파일 오류 · 경고 0. `BP_JUN_CharacterBase` 의 Reference Viewer 에 `000010_Vivian` 에셋 0개.

### B4. `BP_Vivian` 에 세트 지정 · 확인 ☐

1. `BP_Vivian` → Class Defaults → `IdleBreak` 범주 → `IdleBreakAnims` 에 `+` 로 칸을 만들고 B1 의 시퀀스를 넣는다. 저장 후 **값이 남아 있는지 한 번 더 본다** (B000060-review 교훈).
2. 확인하는 동안은 `IdleBreakDelayMin` = `2`, `IdleBreakDelayMax` = `3` 으로 줄여 둔다. 끝나면 되돌린다.
3. `LVL_JUN_AnimTest` 에서 플레이.

| ☐ | 해 볼 것 | 기대 | 안 되면 |
|---|----------|------|---------|
| ☐ | 가만히 둔다 | 2 ~ 3초 뒤 아이들 브레이크 하나 → Idle 루프 → 2 ~ 3초 뒤 또 하나 | 전혀 안 나옴 → `Event Tick` 연결 · `IdleBreakAnims` 값 · `BeginPlay` 의 `PickIdleBreakDelay` (안 불리면 대기 시간 0 이라 **즉시** 나온다) |
| ☐ | 1분쯤 지켜본다 | 세트의 모든 모션이 나오고, 같은 것이 연달아 나오지 않는다 | 연달아 나옴 → `bIdleBreakNoRepeat` · `LastIdleBreakIndex` 를 쓰는 줄 |
| ☐ | 마우스만 움직인다 | 카메라가 돌아도 아이들 브레이크가 나오고, 재생 중에도 끊기지 않는다 | — |
| ☐ | 재생 중에 `W` | 그 순간 끊기고 걷기로 이어진다. 미끄러지지 않는다 | 미끄러짐 → `bWantsMove` 분기 · `Montage Stop` |
| ☐ | 재생 중에 `Space` | 끊기고 점프 | 같음 |
| ☐ | 재생 중에 좌클릭 | 끊기고 공격 1타. 콤보도 전과 같이 이어진다 | 공격이 안 나감 → 공격 그래프의 `Montage Is Playing (AttackMontage)` 칸이 비어 있지 않은지 |
| ☐ | 공격 직후 가만히 | 공격이 끝난 뒤 **2 ~ 3초를 새로 세고** 나온다 | 공격 직후 바로 나옴 → `Is Any Montage Playing` 줄 |
| ☐ | 걷다가 멈춤 | 멈춘 뒤 2 ~ 3초를 새로 센다 | — |
| ☐ | 시작 · 끝의 포즈 | Idle 루프와 튀지 않고 이어진다 | 튐 → `IdleBreakBlendTime` 을 0.3 ~ 0.4 로. 그래도 튀면 B0 의 첫 · 끝 포즈 |
| ☐ | `IdleBreakAnims` 를 비우고 플레이 | 아무 일도 없다. 오류 로그 없음 | — |

4. 대기 시간을 `8` · `15` 로 되돌린다 (값은 취향 — 다른 게임은 대개 10 ~ 30초).

**완료 조건** — 위 10줄 통과, 대기 시간 값을 되돌렸다.

### B5. 다듬기 (선택 — B4 통과 뒤 필요한 것만) ☐

| 항목 | 내용 |
|------|------|
| 캐릭터에 변화가 없는 키도 "입력" 으로 | `IA_Sprint` Started 등 원하는 입력 이벤트에 `Set IdleQuietTime = 0` 한 줄. 재생 중인 것까지 끊으려면 `Montage Stop (IdleBreakBlendTime, IdleBreakMontage)` 도 (앞에 `Is Valid`) |
| 첫 번째만 더 빨리 / 더 늦게 | `IdleBreakFirstDelay` (Float) 를 더하고 `BeginPlay` 에서 `IdleBreakNextDelay` 에 직접 넣는다 |
| 모션마다 나올 확률을 다르게 | 배열을 구조체(시퀀스 + 가중치) 배열로 바꾸고 누적 가중치로 뽑는다. 드물게 나오는 "특별한" 모션을 넣을 때 |
| 끊지 않고 끝까지 보여 주기 | 짧은 모션은 이동 입력에도 끊지 않는 편이 자연스러울 수 있다. 그러면 재생 중 이동을 막아야 해서 조작감이 나빠진다 — 권하지 않는다 |
| 앰비언트 오버레이와 함께 | [A000040-plan](A000040_vivian_physics_ambient_overlay_plan.md) F6 의 앰비언트는 `Idle` 상태 안에 있어서, 아이들 브레이크가 슬롯을 덮는 동안 **같이 가려진다.** 머리 · 치마는 그동안 피직스(Kawaii)만으로 움직인다. 바람이 끊기는 것이 거슬리면 앰비언트를 A000040 4.1 의 C 안(슬롯 뒤)으로 옮긴다 |

---

## 4. 확인한 것 · 확인하지 못한 것

**UE 5.8 엔진 소스로 확인**

| 내용 | 근거 |
|------|------|
| `Play Slot Animation as Dynamic Montage` 는 블루프린트에서 부를 수 있고 만든 몽타주를 돌려준다. 기본 블렌드 0.25초 · Loop Count 1. **슬롯 그룹 하나에 한 번에 하나만** 재생된다 | `Animation/AnimInstance.h` |
| `Montage Stop` · `Montage Is Playing` · `Is Any Montage Playing` 은 블루프린트 함수. `Montage Is Playing` 은 몽타주 칸이 비면 "아무 몽타주" 판정으로 바뀐다 | `AnimInstance.h` · `AnimInstance.cpp` |
| `Is Any Montage Playing` 은 블렌드 아웃 중에도 참 | `AnimInstance.h` 주석 |
| `Random Integer in Range` · `Random Float in Range` 는 **`NotBlueprintThreadSafe`** — 애님 블푸의 Thread Safe 함수에서 못 쓴다 (결정 ① 의 근거) | `Kismet/KismetMathLibrary.h` |
| `Get Current Acceleration` 은 "입력 벡터로 매 업데이트 계산한 가속도" | `GameFramework/CharacterMovementComponent.h` |

**확인하지 못한 것**

- **지금 에디터의 상태.** 이 문서를 쓸 때 `unreal-mcp` 가 연결되지 않아 `BP_JUN_CharacterBase` 의 현재 그래프(`Event Tick` · `BeginPlay` 사용 여부, [A000050-plan](A000050_attack_combo_montage_plan.md) C4 반영 여부)를 읽지 못했다. B3 (d) 는 "이미 있으면 이어 붙인다" 로 적었다.
- 아이들 브레이크 시퀀스는 아직 없다 (`Animation/Locomotion/` 에 `AS_Vivian_Loco_Idle` · `Walk_Fwd` · `Run_Fwd` · `BS_Vivian_Loco_WalkRun` 만 있음 — 파일 목록으로 확인).
- 에디터의 핀 · 노드 표시 이름이 5.8 에서 그대로인지.
- 블렌드 0.25초가 Idle 루프의 임의 지점과 아이들 브레이크의 첫 포즈를 충분히 이어 주는지 — Idle 루프의 움직임 크기에 달렸다 (B4 9번 줄).
- "Lyra 가 Idle Break 라고 부른다" 는 기억으로 적었다. 이 PC 에서 Lyra 프로젝트를 열어 확인하지는 않았다.

**위험**

| 위험 | 영향 | 대응 |
|------|------|------|
| `IdleBreakMontage` 의 `Is Valid` 를 빠뜨림 | 공격 중 이동하면 공격이 끊긴다 | B4 6번 줄 다음에 "공격 중 `W`" 를 한 번 해 본다 |
| 아이들 브레이크의 루트가 움직임 | 캡슐이 밀리거나 끝에서 순간이동 | B0 제자리 규칙 · B1 `EnableRootMotion` ✗ |
| 입력 없이 밀려서 움직이는 경우 (발판에서 떨어짐 등) | 떨어지면 `Is Falling` 으로 끊긴다. 평지에서 밀리는 경우는 끊기지 않는다 | 지금 레벨에는 없다. 생기면 `bWantsMove` 에 `속도 > 3` 을 더한다 |
| 전신 슬롯이라 재생 중 Foot IK · 상태기계 포즈가 가려짐 | 경사면에서 아이들 브레이크가 나오면 발이 뜰 수 있다 | Foot IK 가 슬롯 **뒤**에 있으면 문제없다 — [A000020-plan](A000020_foot_ik_control_rig_plan.md) 의 노드 위치를 따른다 |
| `Event Tick` 비용 | 캐릭터 1명에서는 무시할 수준 | 캐릭터가 많아지면 6장 1번 |

---

## 5. 다음 아바타가 지킬 것 (아이들 브레이크의 계약)

`BP_JUN_CharacterBase` 는 아래만 가정한다. 새 아바타는 `BP_<Avatar>` 의 `IdleBreakAnims` 만 채우면 된다.

1. 시퀀스는 **제자리**, 루프 아님, `EnableRootMotion` ✗, additive 아님.
2. 첫 · 끝 포즈가 그 아바타의 Idle 루프와 이어진다.
3. 이름 `AS_<Avatar>_Loco_IdleBreak_##`, 위치 `Animation/Locomotion/`.
4. 세트가 비어 있으면 기능이 꺼진다. 대기 시간 · 블렌드는 아바타 BP 에서 따로 정할 수 있다.

---

## 6. 이후 확장 (이 계획서 범위 밖)

1. **상태기계로 옮기기** — NPC · 다수 캐릭터가 생겨 애니메이션 표현을 애님 블푸 안에 모으고 싶을 때. 템플릿에 `IdleBreak` 상태 + `AnimSet` 배열, 뽑은 번호만 캐릭터 BP 가 넘긴다.
2. **상황별 세트** — 무기를 들었을 때 · 지쳤을 때 · 비 올 때의 세트를 따로 두고 고른다.
3. **오래 방치했을 때의 단계** — 30초는 작은 몸짓, 2분이 지나면 앉기처럼 시간에 따라 세트를 바꾼다.
4. **얼굴 · 시선** — 아이들 브레이크 대신(또는 함께) 눈 깜빡임 · 시선 이동을 additive 층으로.
5. **계약 검증** — [A000010-plan](A000010_template_anim_blueprint_plan.md) 6장 5번의 검사에 "`IdleBreakAnims` 의 시퀀스가 제자리 · 비루프인가" 를 넣는다.
