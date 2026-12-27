---
id: A000100-plan
title: 여러 카메라 · 숫자 키 교체 작업 계획서 — BP_JUN_CharacterBase
type: plan
status: 계획
created: 2026-12-26
updated: 2026-12-26
engine: UE 5.8.4
tags: [unreal, camera, spring-arm, camera-switch, enhanced-input, blueprint-inheritance, vivian]
---

# A000100 — 여러 카메라 · 숫자 키 교체 작업 계획서

> **상태** 계획 · **생성** 2026-12-26 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행** [A000010-plan](A000010_template_anim_blueprint_plan.md) P5 (입력 · 캐릭터 베이스 · 카메라)
> **함께 맞출 것** [A000090-plan](A000090_camera_wheel_zoom_plan.md) (휠 줌) — 어느 쪽을 먼저 해도 된다. 둘을 잇는 법은 V5
> **시선** [A000110-plan](A000110_head_look_at_camera_plan.md) (머리가 카메라를 바라보기) — 카메라를 바꾸면 보는 대상도 바꿔야 한다. 그 계획의 5장
> **키가 겹치는 것** [A000030-plan](A000030_locomotion_warping_compare_plan.md) 1.2 의 디버그 키 `1` ~ `6` — 2장 ④

---

## 0. 요청 · 결론 먼저

**요청 (2026-12-26)**

> vivian 캐릭터를 쫒아가는 여러개의 카메라를 만들고 지정된 인풋을 통해 카메라를 교체해서 보도록 하는 기능이 필요해.
> BP_JUN_CharacterBase 에 a, b, c .. 같이 n 개의 카메라를 생성하고 예를들어 숫자 1, 2, 3.. 을 누르면 카메라가 교체되어 보이는 것이지.
> 카메라의 디테일한 위치는 vivian 뿐 아니라 앞으로 BP_JUN_CharacterBase 의 자식으로 생성되는 블푸마다 조절할수 있도록 하고싶어.

**결론 — 부모에 "스프링 암 + 카메라" 쌍을 n 개 두고, 숫자 키로 하나만 켠다.**

```
숫자 키 ─► IA_CameraView (1, 2, 3 …) ─► ApplyView(번호) ─► 그 카메라만 Active
```

| 요청 | 방법 |
|------|------|
| 카메라 n 개 | `BP_JUN_CharacterBase` 에 쌍으로 추가. 처음에는 4개(A ~ D)로 시작하고 같은 방법으로 늘린다 |
| 숫자 키로 교체 | Input Action 하나에 숫자 키를 모두 매핑한다. 키마다 다른 숫자가 들어온다 |
| **자식마다 위치 조절** | 상속받은 컴포넌트는 **자식 블루프린트에서 값만 따로 고칠 수 있다.** 언리얼 기본 기능이라 만들 것이 없다 (V4) |

만드는 것은 **부모 한 곳**이고, 자식(`BP_Vivian` 등)은 위치 값만 고친다.

---

## 1. 지금 상태

2026-12-26 에 에디터에서 읽은 값이다 (읽기만 함).

| 항목 | 지금 | 이 계획에서 |
|------|------|-------------|
| 카메라 | `CameraBoom`(길이 400, 높이 +60, `Use Pawn Control Rotation` ✅) 아래 `FollowCamera`(FOV 90) 한 쌍 | **A 카메라로 그대로 쓴다.** 이름도 안 바꾼다 |
| `IMC_JUN_Default` | 숫자 키를 쓰지 않는다 | `1` ~ `4` 를 더한다 |
| 디버그용 `IMC_JUN_Debug` | 아직 만들지 않았다 (`IA_Debug_*` 만 있다) | 키를 지금 옮기면 고칠 에셋이 없다 |
| A000090 의 휠 줌 | 아직 만들지 않았다 (변수 없음) | V5 |

**엔진이 화면에 쓸 카메라를 고르는 방법** — 캐릭터가 가진 카메라 컴포넌트 중 **처음 만난 Active 카메라** 하나를 쓴다(`AActor::CalcCamera`). 그래서 언제나 하나만 Active 이면 된다.
새로 넣은 카메라는 `Auto Activate` 가 켜져 있으므로, 끄지 않으면 어느 것이 보일지 알 수 없다.

---

## 2. 결정

| # | 결정 | 이유 · 다른 길 |
|---|------|----------------|
| ① | **컴포넌트를 n 쌍** 둔다 | 자식의 뷰포트에서 눈으로 보며 끌어 옮길 수 있다. FOV · 피사계 심도도 카메라마다 따로다.<br>**다른 길** : 카메라는 하나만 두고 위치 값 배열을 바꿔 끼우기. 부드럽게 이어지지만 위치를 숫자로만 맞춰야 해서 요청에 덜 맞는다 |
| ② | 교체는 **바로 바뀐다**(컷) | `Set View Target with Blend` 는 **다른 액터**로 넘어갈 때만 섞는다. 같은 캐릭터 안의 카메라끼리는 아무 일도 하지 않는다(엔진 소스 확인). 부드러운 전환은 4장 |
| ③ | Input Action 은 **하나** (`IA_CameraView`) | 키마다 `Scalar` 로 1 · 2 · 3 … 을 넣는다. 카메라가 늘어도 매핑 한 줄만 더하면 되고, 이름 규칙의 "IA 하나 = 입력 의도 하나" 와 맞는다 |
| ④ | **숫자 키는 카메라가 쓴다.** 디버그 토글은 **Num Pad `1` ~ `6`** 으로 옮긴다 | `IMC_JUN_Debug` 는 우선순위가 더 높게 설계되어 있어, 같은 키를 쓰면 카메라 키를 가로챈다. `F1` ~ `F9` 는 엔진 뷰 모드와 창 크기 전환(B000020-plan)이 쓴다.<br>숫자 패드가 없는 키보드면 `Z` `X` `C` `V` `B` `N` |
| ⑤ | 화면에 안 쓰는 스프링 암은 **틱을 끈다** | 스프링 암은 보이지 않아도 매 프레임 충돌 검사(구 스윕)를 한 번씩 한다. 거울 캐릭터까지 있으면 `쌍 수 × 캐릭터 수` 만큼 는다. 카메라 컴포넌트 자체는 늘어도 **화면은 한 번만 그린다** |
| ⑥ | 거울(`MirrorPawns`)에는 전달하지 않는다 | `IA_Look` · 휠 줌과 같다 |

---

## 3. 단계

### V1. 카메라 만들기 ☐

`BP_JUN_CharacterBase` 의 Components. **스프링 암은 `CapsuleComponent` 아래, 카메라는 그 스프링 암 아래**에 둔다.

| 번호 | 스프링 암 | 카메라 | 종류 | 용도 |
|------|-----------|--------|------|------|
| 1 · A | `CameraBoom` (있음) | `FollowCamera` (있음) | 마우스로 돈다 | 기본 뒤쪽 |
| 2 · B | `CameraBoom_B` | `FollowCamera_B` | 마우스로 돈다 | 어깨 너머 가까이 |
| 3 · C | `CameraBoom_C` | `FollowCamera_C` | 고정 | 정면 — 얼굴 · 상체 |
| 4 · D | `CameraBoom_D` | `FollowCamera_D` | 고정 | 옆 — 걸음 · 발 확인 |

**시작값** (부모에 넣고, 캐릭터별 조정은 V4)

| 항목 | B | C | D |
|------|---|---|---|
| 스프링 암 `Location` | 0, 0, 60 | 0, 0, 50 | 0, 0, 0 |
| 스프링 암 `Rotation` | (쓰이지 않음) | Yaw : 180 | Yaw : −90<br>**Rotation 을 `World` 로** |
| `Target Arm Length` | 220 | 200 | 400 |
| `Socket Offset` | 0, 45, 10 | 0, 0, 0 | 0, 0, 0 |
| `Use Pawn Control Rotation` | ✅ | ✗ | ✗ |
| `Enable Camera Rotation Lag` | ✗ | ✅<br>`Camera Rotation Lag Speed` : 5 | ✗ |
| 카메라 `Field Of View` | 80 | 60 | 60 |

- **두 종류의 차이는 `Use Pawn Control Rotation` 하나**다. 켜면 마우스 방향을 따르고 스프링 암의 `Rotation` 은 **무시된다.** 끄면 `Rotation` 에 적은 방향에서 본다.
- C 는 몸에 붙어 있어 캐릭터가 돌면 카메라도 같이 돈다. 이 캐릭터는 1초에 500도로 빨리 돌기 때문에 `Rotation Lag` 로 늦춘다.
- D 는 `Rotation` 칸의 이름(`Rotation ▾`)을 눌러 **`World`** 로 바꾼다. 캐릭터가 돌아도 카메라는 늘 같은 방향에서 따라간다. 멈춤 · 급회전([A000080-plan](A000080_neutral_start_stop_turn_plan.md))을 볼 때 편하다.
- **B · C · D 의 카메라 컴포넌트는 `Auto Activate` ✗.** `FollowCamera` 만 켜 둔다.
- 카메라 컴포넌트 자신의 `Location` 은 0 으로 둔다. 거기서 옮기면 스프링 암의 벽 충돌이 그만큼을 모른다. 옆으로 비키는 것은 `Socket Offset` 이 맡는다.

> **이름을 먼저 확정하고 넘어간다.** 자식이 값을 고친 뒤에 부모에서 컴포넌트를 지우고 다시 만들면 자식이 맞춘 값이 사라진다.

### V2. 입력 ☐

**1) `IA_CameraView`** — `/Game/JUN/000000_Common/Input/Action/`, `Value Type` : **Axis1D (float)**

**2) `IMC_JUN_Default`** — `IA_CameraView` 아래에 키 4개. 키마다 Modifier 와 Trigger 를 하나씩 넣는다.

| 키 | Modifiers | Triggers |
|----|-----------|----------|
| `1` | `Scalar` X : 1 | `Pressed` |
| `2` | `Scalar` X : 2 | `Pressed` |
| `3` | `Scalar` X : 3 | `Pressed` |
| `4` | `Scalar` X : 4 | `Pressed` |

- 키를 누르면 1 이 들어오고 `Scalar` 가 곱해져 그 번호가 된다.
- `Pressed` 가 없으면 누르고 있는 동안 매 프레임 이벤트가 온다.
- 두 숫자를 **함께 누르고 있으면** 큰 번호가 이긴다. 값이 가장 큰 입력을 고르는 것이 기본 동작이다. 하나씩 누르면 문제없다.

### V3. 교체 그래프 ☐

**1) 변수** — `BP_JUN_CharacterBase`, 카테고리 `Camera`

| 이름 | 타입 | 값 | 뜻 |
|------|------|-----|-----|
| `ViewCameras` | Camera Component 배열 (Object Reference) | 비움 | 번호 순서대로 담긴 카메라 |
| `StartView` | Integer · Instance Editable | 0 | 처음 볼 카메라 (0 = 1번 키). 자식마다 다르게 할 수 있다 |
| `ActiveBoom` | Spring Arm Component (Object Reference) | 비움 | 지금 쓰는 스프링 암 |

**2) 함수 `ApplyView`** (입력 `ViewIndex` : Integer)

```
Branch: Is Valid Index (ViewCameras, ViewIndex)
  False → 끝 (카메라가 없는 번호는 무시)
  True  → For Each Loop (ViewCameras)
            Loop Body:
              ├─► Set Active (Target = Array Element, New Active = (Array Index == ViewIndex), Reset ✗)
              └─► Cast To SpringArmComponent ( Array Element → Get Attach Parent )
                     성공 → Set Component Tick Enabled (스프링 암,
                               Enabled = (Array Index == ViewIndex)
                                         OR Enable Camera Lag
                                         OR Enable Camera Rotation Lag)
                     실패 → 아무것도 안 한다
            Completed:
              └─► Cast To SpringArmComponent ( ViewCameras[ViewIndex] → Get Attach Parent )
                     → Set ActiveBoom        (실패하면 ActiveBoom 을 비운다)
```

- **배열은 카메라 하나만 둔다.** 스프링 암은 `Get Attach Parent` 로 찾으므로 두 배열의 순서가 어긋날 일이 없다. 스프링 암 없이 머리 소켓에 바로 붙인 카메라를 넣어도 된다.
- **Lag 를 쓰는 스프링 암은 틱을 끄지 않는다.** 꺼 두면 마지막 위치를 기억하고 있다가, 다시 켤 때 거기서부터 쓸려 온다.
- 꺼 둔 스프링 암은 키를 누른 그 프레임에 바로 다시 계산된다. 프레임 도중에 켠 틱도 같은 프레임에 넣어 주기 때문이다.

**3) `Event BeginPlay`** — `Set Max Walk Speed` 다음, `Branch`(`Is Valid Class`) **앞**에 끼운다.

```
실행 선 :  Set Max Walk Speed ─► Set ViewCameras ─► ApplyView ─► Branch

값 선   :  Get FollowCamera   ─► Make Array 의 [0] 핀
           Get FollowCamera_B ─► Make Array 의 [1] 핀
           Get FollowCamera_C ─► Make Array 의 [2] 핀
           Get FollowCamera_D ─► Make Array 의 [3] 핀
           Make Array 의 결과 ─► Set ViewCameras 의 ViewCameras 핀
           Get StartView      ─► ApplyView 의 ViewIndex 핀
```

`Get Components by Class` 로 모으지 않는다. 순서를 눈으로 확인할 수 없어 키 번호와 어긋날 수 있다.

**4) `IA_CameraView` 이벤트**

```
IA_CameraView [Triggered] (Action Value)
  → ApplyView ( ViewIndex = Round(Action Value) − 1 )
  → Get Player Camera Manager (0) → Set Game Camera Cut This Frame
```

마지막 노드는 "이번 프레임에 화면이 컷 됐다" 고 렌더러에 알린다. 없으면 교체 순간에 모션 블러나 잔상이 한두 프레임 보일 수 있다.

**5) 고정 카메라에서는 마우스를 막는다** — `IA_Look` 이벤트 맨 앞

```
IA_Look [Triggered]
  → Branch: Is Valid (ActiveBoom) AND ActiveBoom → Use Pawn Control Rotation
       True  → 지금 있던 Add Controller Yaw / Pitch Input
       False → 끝
```

막지 않으면 C · D 를 보는 동안 마우스가 **보이지 않게** 조작 방향을 돌려서, `W` 를 눌렀을 때 엉뚱한 쪽으로 간다.

> **C · D 에서의 이동 방향** — `W` 는 **마지막으로 마우스 카메라(A · B)가 보던 앞쪽**이다. 화면에 보이는 앞쪽으로 바꾸지 않는다.
> 정면 카메라(C)에서 그렇게 하면 캐릭터가 돌 때마다 카메라가 돌고, 그러면 앞쪽도 다시 바뀌어 제자리에서 빙글빙글 돈다.

**완료 조건** — `1` ~ `4` 로 화면이 바뀌고, 이동 · 점프 · 공격 중에도 된다. `5` 처럼 없는 번호는 아무 일도 없다.

### V4. 자식마다 위치 맞추기 ☐

**`BP_Vivian` 에서 맞추는 순서**

1. `BP_Vivian` 을 열고 Components 에서 `CameraBoom_C (Inherited)` 처럼 **상속된 스프링 암**을 고른다.
2. Details 에서 아래 값을 고친다. 뷰포트에서 화살표로 끌어도 된다.
3. 컴파일 → 저장. **부모와 다른 자식은 바뀌지 않는다.**

| 바꾸고 싶은 것 | 고칠 곳 |
|----------------|---------|
| 바라보는 높이 | 스프링 암 `Location` 의 Z |
| 거리 | 스프링 암 `Target Arm Length` |
| 화면에서 좌우 · 위아래로 비키기 | 스프링 암 `Socket Offset` 의 Y · Z |
| 보는 방향 (C · D) | 스프링 암 `Rotation` |
| 카메라만 살짝 숙이기 · 들기 | 카메라 `Rotation` 의 Pitch |
| 넓게 · 좁게 | 카메라 `Field Of View` |
| 처음 볼 카메라 | Class Defaults 의 `StartView` |

- 부모와 다른 값에는 **되돌리기 화살표**가 뜬다. 누르면 부모 값으로 돌아간다.
- **자식에서 한 번 고친 값은 부모를 나중에 바꿔도 따라가지 않는다.** 안 고친 값은 따라간다. 공통으로 쓸 값은 부모에서, 그 캐릭터만의 값은 자식에서 고친다.
- 키가 다른 캐릭터를 추가하면 먼저 네 스프링 암의 `Location` Z 부터 맞춘다. 바닥에서의 높이 = 캡슐 반높이 + Z 다. Vivian 은 82 + 60 = 142cm 로 머리 본(139cm)과 거의 같다.

**플레이하면서 맞추기** — PIE 중 `F8`(Eject) → 캐릭터 선택 → Details 에서 스프링 암 값을 바꾸면 바로 보인다. 플레이를 끝내면 사라지므로 **값을 적어 두었다가** `BP_Vivian` 에 옮긴다.

**카메라를 더 늘릴 때**

| 어디에 | 할 일 |
|--------|------|
| 모든 캐릭터에 (E · F …) | 부모에 쌍을 하나 더하고 → `Make Array` 에 핀 추가 → `IMC_JUN_Default` 에 키와 `Scalar` 5 추가 |
| 한 캐릭터에만 | 자식에 쌍을 더하고(`Auto Activate` ✗) → 자식 `Event BeginPlay` 에서 **부모 호출(`Parent: BeginPlay`) 다음에** `ViewCameras` → `Add`. 새 카메라는 다음 번호가 된다 |

자식에서 추가한 카메라의 스프링 암은 처음에 틱이 켜져 있다. `Add` 다음에 `ApplyView(StartView)` 를 한 번 더 부르면 정리된다.

### V5. 휠 줌과 잇기 ☐

[A000090-plan](A000090_camera_wheel_zoom_plan.md) 은 `CameraBoom` 하나만 움직인다. 그대로 두면 B · C · D 를 보는 동안 휠이 **안 보이는 A 카메라**를 움직인다. 둘 다 만든 시점에 다음을 고친다.

| ☐ | 고칠 곳 | 내용 |
|---|---------|------|
| ☐ | A000090 Z3 의 `CameraBoom` (`ZoomFrom` 읽기 · `Set Target Arm Length`) | **`ActiveBoom`** 으로 바꾼다. `IA_Zoom` 맨 앞에 `Is Valid (ActiveBoom)` |
| ☐ | A000090 Z3 의 1) `BeginPlay` 의 `Set ZoomTarget` | 지운다. 아래 줄이 대신한다 |
| ☐ | `ApplyView` 의 **맨 앞** (`Is Valid Index` 가 True 일 때) | 휠 줌이 쓰는 Timeline [`TL_Zoom`](A000090_camera_wheel_zoom_plan.md#2-tl_zoom-만들기) 을 멈춘다. 함수 안에는 Timeline 노드를 놓을 수 없으므로, My Blueprint 의 Components 에 생긴 `TL_Zoom` 을 끌어다 `Get` 으로 놓고 거기서 `Stop` 을 부른다.<br>재생 중인 줌이 교체된 카메라에 이어서 적용되는 것을 막는다 |
| ☐ | `ApplyView` 의 맨 끝, `Set ActiveBoom` 다음 | `Set ZoomTarget` 을 더한다.<br>값 선 : `Get ActiveBoom` ─► `Get Target Arm Length` ─► `Set ZoomTarget` 의 `ZoomTarget` 핀.<br>교체된 카메라의 거리를 읽어서 적어 두는 것이다 |

이렇게 하면 **카메라마다 줌 거리를 따로 기억한다.** B 를 당겨 놓고 A 를 보다가 돌아와도 그대로다.

### V6. 확인 ☐

| ☐ | 확인 | 기대 | 다르면 |
|---|------|------|--------|
| ☐ | 시작 화면 | A (또는 `StartView`) | 다른 카메라면 새 카메라의 `Auto Activate` |
| ☐ | 서서 · 이동 중 · 공격 중에 `1` ~ `4` | 바로 바뀌고 동작이 끊기지 않는다 | 반응이 없으면 `IMC_JUN_Default` 저장 여부, 뷰포트 클릭 |
| ☐ | 같은 번호를 다시 누르기 | 아무 변화 없다 | — |
| ☐ | A 에서 돌아본 뒤 B | 보는 방향이 이어진다 | `CameraBoom_B` 의 `Use Pawn Control Rotation` |
| ☐ | C 에서 `W` · `S` 로 방향 바꾸기 | 카메라가 늦게 부드럽게 돌아온다 | 어지러우면 `Rotation Lag Speed` 를 3 으로, 또는 D 처럼 `World` |
| ☐ | D 에서 사방으로 이동 | 카메라 방향이 그대로다 | 스프링 암 `Rotation` 이 `World` 인지 |
| ☐ | C 에서 마우스를 움직인 뒤 A | A 가 보던 방향이 그대로다 | V3 의 5) |
| ☐ | 오래 이동한 뒤 처음 쓰는 카메라로 교체 | 옛 위치가 한 프레임 비치지 않는다 | 비치면 그 스프링 암의 틱을 끄지 않는다 |
| ☐ | `BP_Vivian` 에서 C 의 거리만 바꾸기 | 부모의 C 는 그대로다 | 부모를 열고 고친 것 |
| ☐ | 벽 옆에서 네 카메라 | 벽을 뚫지 않는다 | 카메라 컴포넌트의 `Location` 이 0 인지 |

---

## 4. 나중에 할 만한 것

- **부드러운 전환** — 카메라를 하나 더 두고(전환용), 교체할 때 Timeline 으로 이전 카메라와 새 카메라의 위치 · 회전 · FOV 사이를 섞은 뒤 새 카메라를 켜는 방법이 있다. 컷으로 써 보고 필요할 때 더한다.
- **다음 · 이전 카메라 키** — 게임패드에는 숫자 키가 없다. `(지금 번호 + 1) % ViewCameras 의 Length` 로 `ApplyView` 를 부르면 된다. 지금 번호를 담을 변수가 하나 더 필요하다.
- **컷신 · 고정 카메라** — 레벨에 놓은 카메라는 다른 액터이므로 이 구조가 아니라 `Set View Target with Blend` 가 맞다.

---

## 5. 확인한 것 · 확인하지 못한 것

**엔진 소스(UE 5.8)로 확인**

| 사실 | 파일 |
|------|------|
| 캐릭터의 카메라 중 처음 만난 Active 카메라를 화면에 쓴다 | `Actor.cpp` (`CalcCamera`) |
| 이미 보고 있는 액터로 `Set View Target` 을 부르면 섞지 않는다 | `PlayerCameraManager.cpp` |
| 카메라 · 스프링 암은 `Auto Activate` 가 기본으로 켜져 있다 | `CameraComponent.cpp` · `SpringArmComponent.cpp` |
| `Use Pawn Control Rotation` 이 켜지면 스프링 암의 자기 회전 대신 컨트롤 회전을 쓴다 | `SpringArmComponent.cpp` |
| 프레임 도중에 켠 틱도 그 프레임의 실행 목록에 들어간다 | `TickTaskManager.cpp` |
| 같은 액션의 여러 키는 절댓값이 가장 큰 값이 이긴다 (기본값) | `EnhancedPlayerInput.cpp` |

**확인하지 못한 것**

- 이 계획대로 만들어 PIE 로 돌려 보지 않았다. V1 의 위치 · FOV 는 계산으로 잡은 시작값이다.
- 교체한 첫 프레임에 새 카메라 위치가 맞는지는 소스로만 판단했다. V6 에서 직접 본다.
- `BP_Vivian` 에 이미 따로 만든 `Event BeginPlay` 가 있는지는 보지 않았다. 있으면 `Parent: BeginPlay` 호출이 이어져 있어야 부모의 카메라 준비가 실행된다.

---

## 6. 만들고 고칠 에셋

| 에셋 | 새로 / 고침 | 단계 |
|------|-------------|------|
| `000000_Common/Input/Action/IA_CameraView` | 새로 | V2 |
| `000000_Common/Input/IMC_JUN_Default` | 고침 (키 4개) | V2 |
| `000000_Common/Blueprint/BP_JUN_CharacterBase` | 고침 (컴포넌트 3쌍 · 변수 3개 · 함수 · 이벤트) | V1 · V3 · V5 |
| `000010_Vivian/Blueprint/BP_Vivian` | 고침 (위치 값만) | V4 |
