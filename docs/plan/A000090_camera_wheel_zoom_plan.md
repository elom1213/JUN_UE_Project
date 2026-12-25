---
id: A000090-plan
title: 마우스 휠 카메라 확대 · 축소 작업 계획서 — BP_Vivian
type: plan
status: 계획
created: 2026-12-26
updated: 2026-12-26
engine: UE 5.8.4
tags: [unreal, camera, spring-arm, zoom, enhanced-input, timeline, vivian]
---

# A000090 — 마우스 휠 카메라 확대 · 축소 작업 계획서

> **상태** 계획 · **생성** 2026-12-26 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행** [A000010-plan](A000010_template_anim_blueprint_plan.md) P5 (입력 · 캐릭터 베이스 · 카메라)
> **다른 계획과** 서로 기다리지 않는다. [A000080-plan](A000080_neutral_start_stop_turn_plan.md) N1 도 `Event BeginPlay` 를 고치지만 노드가 겹치지 않는다

---

## 0. 요청 · 결론 먼저

**요청 (2026-12-26)**

> vivian 블루프린트의 카메라 세팅에 대해서 이동중 마우스 휠을 통해 보고 있는 장면에 대한 확대, 축소 기능이 있으면 좋겠어. 작업 계획서를 작성해

**결론 — 휠을 굴리면 스프링 암 `CameraBoom` 의 길이(`Target Arm Length`)를 바꾼다.**

```
휠 한 칸 ─► IA_Zoom ─► 목표 거리 계산(최소 ~ 최대 안에서) ─► Timeline 0.2초 ─► Target Arm Length
```

- 휠을 **위로** 굴리면 다가가고(확대), **아래로** 굴리면 멀어진다(축소).
- `IA_Zoom` 은 `IA_Move` 와 별개의 입력이라 **이동 중 · 점프 중 · 공격 중 · 서 있을 때 모두** 된다. 이동 쪽 그래프는 고치지 않는다.
- 만드는 곳은 `BP_Vivian` 이 아니라 부모 **`BP_JUN_CharacterBase`** 다. 카메라가 거기 있고, 다음 아바타도 그대로 쓴다. 거리 값만 `BP_Vivian` 에서 바꿀 수 있다.

> **카메라를 여러 개 쓰면** ([A000100-plan](A000100_multi_camera_switch_plan.md)) 아래의 `CameraBoom` 을 `ActiveBoom` 으로 바꾼다. 바꿀 곳은 그 계획의 V5 에 있다.

**고칠 에셋 3개** — `IA_Zoom`(새로) · `IMC_JUN_Default` · `BP_JUN_CharacterBase`.

---

## 1. 지금 상태

2026-12-26 에 에디터에서 읽은 값이다 (읽기만 함).

| 항목 | 값 | 이 계획에서 뜻하는 것 |
|------|-----|------------------------|
| `CameraBoom` 의 `Target Arm Length` | 400 | 시작 거리로 그대로 쓴다 |
| `CameraBoom` 의 위치 | 캡슐 중심에서 위로 60 | 바닥에서 142cm. Vivian 의 `Head` 본(139cm)과 거의 같아 **확대하면 얼굴로 다가간다.** 높이를 따로 보정하지 않아도 된다 |
| `Do Collision Test` | 켜짐 (`Probe Size` 12, `Camera` 채널) | 벽 앞에서 카메라가 당겨지는 기능은 그대로 동작한다 |
| `Enable Camera Lag` | 꺼짐 | 카메라가 캐릭터를 늦지 않게 따라간다. 줌과 섞일 지연이 없다 |
| `FollowCamera` 의 `Field Of View` | 90 | 바꾸지 않는다 |
| `IMC_JUN_Default` | 휠을 쓰는 액션 없음 | 충돌 없이 추가할 수 있다 |
| `Event Tick` | `FeatureLabel` 회전만 | 더하지 않는다 |

`BP_Vivian` 의 카메라 값은 부모와 모두 같다(따로 고친 것이 없다).

---

## 2. 결정

| # | 결정 | 이유 · 다른 길 |
|---|------|----------------|
| ① | **거리**를 바꾼다 (화각 FOV 가 아니라) | 3인칭 게임의 일반적인 휠 줌이다. 벽 충돌도 스프링 암이 알아서 처리한다.<br>**다른 길** : FOV 를 줄이면 망원렌즈처럼 배경까지 커지고 원근이 납작해진다. 조준 · 사진 모드에 어울린다 |
| ② | 한 칸마다 **같은 비율**로 바꾼다 (× 1.15) | 일정한 cm 로 바꾸면 가까이에서는 확 뛰고 멀리에서는 거의 안 변한다. 비율이면 화면에서 커지는 정도가 늘 같다 |
| ③ | 부드럽게 만드는 일은 **Timeline** 이 한다 | `Event Tick` + `FInterp To` 는 줌을 안 할 때도 매 프레임 돈다. Timeline 컴포넌트는 **재생 중에만** 틱이 켜지고 끝나면 스스로 꺼진다(엔진 소스 확인, 5장) |
| ④ | 이벤트 핀은 **`Triggered`** | 휠은 굴린 프레임에만 값이 들어온다. `Started` 를 쓰면 빠르게 굴려 연속된 프레임에 들어온 칸을 놓친다 |
| ⑤ | 거울 캐릭터(`MirrorPawns`)에 전달하지 않는다 | `IA_Look` 과 같다. 카메라는 조작 중인 캐릭터 것만 쓴다 |

---

## 3. 단계

### Z1. 입력 ☐

**1) `IA_Zoom`** — `/Game/JUN/000000_Common/Input/Action/` 에서 우클릭 → Input → Input Action

| 항목 | 값 |
|------|-----|
| `Value Type` | **Axis1D (float)** |
| Triggers · Modifiers | 비움 |

**2) `IMC_JUN_Default`** — Mappings 에 `IA_Zoom` 을 더하고 키를 **Mouse Wheel Axis** 로 고른다. Modifiers 는 비운다.

| 휠 | 들어오는 값 |
|----|-------------|
| 위로 한 칸 | +1 |
| 아래로 한 칸 | −1 |

> `Mouse Wheel Up` · `Mouse Wheel Down` 은 고르지 않는다. 버튼 두 개라 매핑도 두 줄이 되고 부호를 따로 뒤집어야 한다.
> 방향을 반대로 하고 싶으면 이 줄에 Modifier **Negate** 를 더한다. 그래프는 고치지 않는다.

### Z2. 변수 ☐

`BP_JUN_CharacterBase`, 카테고리 `Camera`

| 이름 | 타입 | 값 | Instance Editable | 뜻 |
|------|------|-----|-------------------|-----|
| `ZoomMin` | Float | 120 | ✅ | 가장 가까운 거리 (cm) |
| `ZoomMax` | Float | 800 | ✅ | 가장 먼 거리 (cm) |
| `ZoomStep` | Float | 1.15 | ✅ | 한 칸마다 곱하거나 나누는 비율. 1 보다 커야 한다 |
| `ZoomTarget` | Float | 0 | ✗ | 가려는 거리 (계산용) |
| `ZoomFrom` | Float | 0 | ✗ | 이번 줌을 시작한 거리 (계산용) |

16:9 화면 · FOV 90 에서 **화면에 담기는 높이 = 거리 × 1.125** 다. Vivian 의 키는 약 163cm 이다.

| 거리 | 담기는 높이 | 보이는 모습 | 400 에서 몇 칸 |
|------|-------------|-------------|----------------|
| 120 | 135cm | 얼굴이 가운데인 상반신 | 확대 약 9칸 |
| 200 | 225cm | 무릎 근처 위 | 확대 5칸 |
| 400 | 450cm | 전신 (지금) | — |
| 800 | 900cm | 전신과 넓은 주변 | 축소 5칸 |

### Z3. 그래프 ☐

`BP_JUN_CharacterBase` 의 Event Graph.

**1) `Event BeginPlay`** — `Set Max Walk Speed` 다음에 하나를 끼운다. `Branch`(`Is Valid Class`) **앞**이어야 어느 갈래로 가도 실행된다.

```
실행 선 :  Set Max Walk Speed ─► Set ZoomTarget ─► Branch
값 선   :  Get CameraBoom ─► Get Target Arm Length ─► Set ZoomTarget 의 ZoomTarget 핀
```

지금 카메라 거리(400)를 읽어서 `ZoomTarget` 에 적어 두는 것이다. `CameraBoom` 의 길이는 바꾸지 않는다.

첫 휠이 지금 거리(400)에서 시작하게 하는 줄이다. **빠뜨리면 `ZoomTarget` 이 0 이라 처음 한 칸에 카메라가 최소 거리로 붙는다.**

> **피드백 기록**
> - [B000230-review](../review/B000230_camera_zoom_z3_r1.md) — 2026-12-26, 1) 은 맞음. `ZoomMin` 이름 끝에 탭 문자

#### 2) TL_Zoom 만들기

`TL_Zoom` 은 **직접 만들어 이름을 붙이는 Timeline 노드**다. 원래 있는 노드가 아니라 검색해도 나오지 않는다.
하는 일은 하나다 — 0.2초 동안 0 에서 1 로 커지는 숫자(`Alpha`)를 매 프레임 내보낸다. 이 숫자로 카메라를 조금씩 옮긴다.

1. Event Graph 의 빈 곳 우클릭 → `Add Timeline` 검색 → 선택 → 이름 `TL_Zoom`
2. 노드를 더블클릭해 연다 → `+ Track` → `Add Float Track` → 이름 `Alpha`
3. 아래 값을 넣는다. 키는 트랙 위에서 우클릭 → `Add key`

| 항목 | 값 |
|------|-----|
| `Length` | 0.2 |
| `Alpha` 의 첫째 키 | `Time` : 0<br>`Value` : 0 |
| `Alpha` 의 둘째 키 | `Time` : 0.2<br>`Value` : 1 |
| `Loop` · `AutoPlay` | 끔 |

Event Graph 로 돌아오면 노드에 이 핀들이 있다. 쓰는 것은 셋뿐이다.

| 핀 | 자리 | 뜻 |
|----|------|-----|
| `Play from Start` | 왼쪽 실행 핀 | 여기로 실행이 들어오면 처음부터 재생한다 |
| `Update` | 오른쪽 실행 핀 | 재생하는 0.2초 동안 **매 프레임** 실행이 나간다 |
| `Alpha` | 오른쪽 값 핀 | 지금 숫자 (0 → 1) |

#### 3) Ease 노드 놓기

`Ease` 는 **엔진에 원래 있는 노드**다. `A` 에서 `B` 로 가는 중간 값을 계산한다. `Alpha` 가 0 이면 `A`, 1 이면 `B` 가 나온다.
그냥 섞는 `Lerp` 와 달리 빠르기를 고를 수 있어서, 처음에 빠르고 끝에서 부드럽게 멈추게 한다.

1. Event Graph 의 빈 곳 우클릭 → `Ease` 검색 → 선택
2. 노드에서 아래 두 값을 고른다

| 항목 | 값 |
|------|-----|
| `Function` | Ease Out |
| `Blend Exp` | 2 |

`A` · `B` 핀은 처음에 회색이다(아직 타입이 안 정해짐). 다음 단계에서 Float 값을 이으면 정해진다.

#### 4) IA_Zoom 이벤트

앞에서 만든 것을 여기서 잇는다 — [`TL_Zoom`](#2-tl_zoom-만들기) · [`Ease`](#3-ease-노드-놓기) · 변수 `ZoomTarget` 등은 [Z2](#z2-변수-).

**실행 선**

```
IA_Zoom 의 Triggered ─► Set ZoomTarget ─► Set ZoomFrom ─► TL_Zoom 의 Play from Start
TL_Zoom 의 Update    ─► Set Target Arm Length
```

**값 선 ①** — 새 목표 거리를 계산해서 `ZoomTarget` 에 넣는다.

```
IA_Zoom 의 Action Value ─► Multiply (× −1) ─► Power 의 Exp 핀
Get ZoomStep            ─► Power 의 Base 핀

Get ZoomTarget          ─► Multiply 의 A 핀
Power 의 결과           ─► Multiply 의 B 핀

Multiply 의 결과        ─► Clamp (Float) 의 Value 핀
Get ZoomMin             ─► Clamp (Float) 의 Min 핀
Get ZoomMax             ─► Clamp (Float) 의 Max 핀
Clamp 의 결과           ─► Set ZoomTarget 의 ZoomTarget 핀
```

**값 선 ②** — 지금 카메라 거리를 읽어서 `ZoomFrom` 에 적어 둔다. 여기서도 `CameraBoom` 의 길이는 바꾸지 않는다.

```
Get CameraBoom ─► Get Target Arm Length ─► Set ZoomFrom 의 ZoomFrom 핀
```

**값 선 ③** — Timeline 이 도는 동안 `CameraBoom` 의 길이를 **실제로 바꾼다.**

```
Get ZoomFrom            ─► Ease 의 A 핀
Get ZoomTarget          ─► Ease 의 B 핀
TL_Zoom 의 Alpha        ─► Ease 의 Alpha 핀

Ease 의 결과            ─► Set Target Arm Length 의 Target Arm Length 핀
Get CameraBoom          ─► Set Target Arm Length 의 Target 핀
```

- 위로 한 칸이면 Exp 가 −1 이라 거리를 1.15 로 **나누고**, 아래로 한 칸이면 1.15 를 **곱한다.** 한 프레임에 두 칸이 들어오면 값이 2 라서 두 칸만큼 한 번에 계산된다.
- 거리는 `Target Arm Length` 가 아니라 **`ZoomTarget` 에 쌓는다.** 움직이는 도중에 휠을 또 굴려도 칸 수만큼 정확히 간다.
- `ZoomFrom` 을 매번 다시 읽으므로 도중에 굴려도 카메라가 뒤로 튀지 않고 지금 자리에서 이어진다.

### Z4. 확인 ☐

PIE 에서 뷰포트를 한 번 클릭하고 시작한다(휠은 게임 창이 입력을 받을 때만 들어온다).

| ☐ | 확인 | 기대 | 다르면 |
|---|------|------|--------|
| ☐ | 서서 휠을 한 칸씩 | 위 = 다가감, 아래 = 멀어짐. 부드럽게 멈춘다 | 반대면 Z1 의 Negate. 아무 변화가 없으면 매핑 키가 Mouse Wheel **Axis** 인지 |
| ☐ | **걷기 · 뛰기 중** 휠 | 이동이 끊기지 않고 거리만 바뀐다 | — |
| ☐ | 게임 시작 후 첫 한 칸 | 400 에서 한 칸만 움직인다 | 갑자기 붙으면 Z3 의 1) |
| ☐ | 끝까지 굴린 뒤 반대로 한 칸 | 바로 반대로 움직인다 | 헛도는 칸이 있으면 `Clamp` 가 `ZoomTarget` 에 걸리지 않은 것 |
| ☐ | 빠르게 여러 칸 | 끊기거나 튀지 않는다 | `ZoomFrom` 을 매번 읽는지 |
| ☐ | 가장 가까이에서 위 · 아래로 둘러보기 | 머리카락 · 얼굴이 카메라에 뚫리지 않는다 | `ZoomMin` 을 150 으로 |
| ☐ | 벽을 등지고 축소 | 카메라가 벽 앞에서 멈춘다 | 아래 "알아 둘 것" |
| ☐ | 공격 · 점프 중 휠 | 동작과 줌이 함께 된다 | — |

**조정할 때** — 한 칸이 너무 크거나 작으면 `ZoomStep`(1.1 ~ 1.25), 굼뜨면 `TL_Zoom` 의 `Length`(0.12 ~ 0.3)를 바꾼다.

---

## 4. 알아 둘 것 · 나중에 할 만한 것

- **벽 앞에서 축소** — 벽 때문에 카메라가 이미 당겨져 있으면 휠을 내려도 화면이 안 변하는데, `ZoomTarget` 은 계속 커진다. 벽에서 벗어나면 그 거리로 멀어진다. 많은 3인칭 게임이 이렇게 동작하므로 그대로 둔다.
- **거울 캐릭터가 카메라를 막을 수 있다** — 캡슐과 메시가 `Camera` 채널을 막는다(Block). 축소해서 거울이 카메라와 Vivian 사이에 들어오면 카메라가 앞으로 튄다. 지금도 있는 동작이지만 멀어질수록 잦다. 거슬리면 레벨의 거울 액터에서 캡슐과 메시의 `Camera` 응답을 **Ignore** 로 바꾼다.
- **가까이에서 얼굴이 넓어 보이면** — FOV 90 은 넓은 편이라 가까이에서 원근이 강하다. `TL_Zoom` 의 Update 에 `Set Field Of View` 를 더해 거리 120 → 60, 400 이상 → 90 으로 함께 바꾸는 방법이 있다(`Map Range Clamped`). 단, FOV 60 이면 담기는 높이도 약 78cm 로 줄어드니 `ZoomMin` 을 함께 늘려야 한다. 먼저 이것 없이 본다.
- **게임패드** — 휠이 없다. 필요해지면 같은 `IA_Zoom` 에 버튼을 매핑한다. 누르고 있는 동안 매 프레임 들어오므로 Trigger 를 `Pulse` 로 둔다.
- **메뉴 · 스크롤 창이 생기면** — 창이 떠 있는 동안 휠이 줌으로 새지 않는지 본다.

**비용** — 휠을 굴릴 때 계산 한 번, 그 뒤 0.2초 동안만 매 프레임 `Target Arm Length` 를 넣는다. 스프링 암의 충돌 검사는 지금도 매 프레임 한 번 하고 있고, 횟수가 늘지 않는다.

---

## 5. 확인한 것 · 확인하지 못한 것

**엔진 소스(UE 5.8)로 확인**

| 사실 | 파일 |
|------|------|
| 휠을 굴리면 `MouseWheelAxis` 에 굴린 만큼의 값이 들어온다. 같은 프레임의 값은 더해지고, 굴리지 않은 프레임은 0 이 된다 | `SceneViewport.cpp` · `PlayerInput.cpp` |
| Trigger 를 비우면 값이 0 이 아닌 프레임마다 `Triggered` 가 된다 | `EnhancedPlayerInput.cpp` |
| Timeline 컴포넌트는 틱이 꺼진 채 시작하고, 재생할 때 켜지고 끝나면 꺼진다 | `Timeline.cpp` |
| 스프링 암은 매 프레임 `Target Arm Length` 로 위치를 다시 계산하고, 소유 캐릭터를 뺀 물체에 충돌 검사를 한다 | `SpringArmComponent.cpp` |

**확인하지 못한 것** — 이 계획대로 만들어 PIE 로 돌려 보지 않았다. 거리 범위와 화면에 담기는 높이는 계산값이고, `ZoomMin` 120 에서 머리카락이 카메라에 걸리는지는 Z4 에서 직접 봐야 한다.
