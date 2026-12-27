---
id: A000110-plan
title: 머리가 카메라를 바라보기 작업 계획서 — Vivian 목 · 머리 시선
type: plan
status: 계획
created: 2026-12-27
updated: 2026-12-27
engine: UE 5.8.4
tags: [unreal, look-at, head, neck, camera, thread-safe, linked-anim-layer, vivian]
---

# A000110 — 머리가 카메라를 바라보기 작업 계획서

> **상태** 계획 · **생성** 2026-12-27 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행** [A000010-plan](A000010_template_anim_blueprint_plan.md) P5 (캐릭터 · 카메라) · [A000020-plan](A000020_foot_ik_control_rig_plan.md) P2 · P4 (레이어 `LL_SkeletalControls`) — 둘 다 이미 되어 있다
> **함께 맞출 것** [A000100-plan](A000100_multi_camera_switch_plan.md) (여러 카메라) — 카메라가 여럿이 되면 5장

---

## 0. 요청 · 결론 먼저

**요청 (2026-12-27)**

> vivian 캐릭터의 머리 앞부분이 특정한 위치를 향하도록 하는 세팅을 하고싶어. vivian 의 머리 앞 특정한 각도 범위 안에서 FollowCamera 가 존재할 경우 머리 앞부분이 카메라를 바라보도록 해서 마치 캐릭터가 화면을 보고있는 느낌을 전하고 싶어
> vivian 이 앞의 지점(pos_origin) 을 바라보다가 카메라의 지점 (pos_cam) 을 바라볼때 목, 머리가 회전하는 속도, 그리고 카메라가 벗어나서 다시 pos_origin을 바라볼 때 목, 머리를 회전하는 속도 각각 내가 원하는 대로 회전 속도를 조절할수 있도록 하고싶어.

**결론 — 바라볼 각도를 템플릿이 계산하고, 목과 머리를 돌리는 노드 두 개를 Vivian 의 레이어에 둔다.**

```
[템플릿 ABP_Template_Humanoid]                                    [ABP_Vivian_Layers]
카메라가 앞쪽 범위 안에 있나 ─► 목표 각도 ─► 정한 속도로 회전 ─►  목(Neck) 일부 ─► 머리(Head) 나머지
                               안 : pos_cam     안 : LookInSpeed
                               밖 : pos_origin  밖 : LookOutSpeed
```

| 요청 | 이 계획의 값 | 시작값 |
|------|--------------|--------|
| 머리 앞 특정한 각도 범위 | `LookYawRange` (좌우) · `LookPitchRange` (위아래) | 60도 · 35도 |
| `pos_origin` → `pos_cam` 으로 돌 때의 속도 | **`LookInSpeed`** | 1초에 120도 |
| `pos_cam` → `pos_origin` 으로 돌아올 때의 속도 | **`LookOutSpeed`** | 1초에 80도 |

- `pos_origin` 은 **캐릭터 정면, 머리 높이의 점**이다. 캐릭터가 돌면 같이 돈다.
- 고칠 에셋 5개 — `F_JUN_AnimFeatures` · `ABP_Template_Humanoid` · `ALI_Humanoid_Layers` · `ABP_Vivian_Layers` · 레벨 `LVL_JUN_AnimTest` 의 스위치. 캐릭터 블루프린트의 그래프는 고치지 않는다.
- **언제 보이나** — 평소 카메라는 등 뒤에 있어 아무 일도 없다. 서 있을 때 마우스로 카메라를 앞쪽으로 돌리거나, 카메라 쪽으로 걸어올 때 바라본다.

---

## 1. 지금 상태

2026-12-27 에 에디터에서 읽고 잰 값이다 (읽기만 함).

| 항목 | 값 | 이 계획에서 뜻하는 것 |
|------|-----|------------------------|
| 목 · 머리 본 | `Chest` → `Neck` → `Head` | 목 본은 하나다 |
| `Head` 본의 높이 (Idle) | 바닥에서 139cm, 캡슐 중심에서 위로 57cm | `LookHeight` : 57 |
| `Head` 본의 축 | **비스듬하다.** 얼굴 앞은 X · Y · Z 어느 축과도 맞지 않는다 | `Look At` 의 기본값(Y 축)을 쓰면 머리가 엉뚱한 쪽으로 꺾인다. 잰 값을 직접 넣는다 (L3) |
| `Neutral_Idle` 의 얼굴 방향 | 좌우 0 ~ 2도, 위아래 −8 ~ −2도 | 원래 거의 정면을 본다. `pos_origin` 으로 고정해도 달라 보이지 않는다 |
| `Neutral_Idle` 의 가슴 방향 | **오른쪽으로 21 ~ 24도** | 몸이 비스듬히 서 있다. 같은 각도라도 **왼쪽을 볼 때 목이 더 많이 꼬인다** |
| `Orient Rotation to Movement` | ✅ (컨트롤러 Yaw 는 안 따름) | 서 있을 때 카메라만 앞으로 돌릴 수 있다. 이 기능이 보일 수 있는 이유다 |
| 머리카락 · 리본 물리 | `ABP_Vivian_PostProcess` 의 Kawaii Physics | 메인 애님 블푸 **다음**에 돈다. 머리를 돌리면 머리카락이 알아서 따라 흔들린다 |
| 레이어의 순서 | Stride Warping → Leg IK → Control Rig(발 IK) → 출력 | 머리는 **맨 뒤**에 붙인다. 발 IK 가 골반을 내린 다음의 머리 위치에서 카메라를 봐야 맞는다 |

---

## 2. 결정

| # | 결정 | 이유 · 다른 길 |
|---|------|----------------|
| ① | 돌리는 속도는 **각도**(1초에 몇 도)로 정하고, 템플릿의 함수에서 계산한다 | 요청의 "회전하는 속도" 그대로다. 가는 속도와 오는 속도를 따로 둘 수 있다.<br>**다른 길** : `Look At` 노드의 `Interpolation Time`. 시간이 하나뿐이라 두 속도를 나눌 수 없고, 매 프레임 움직이는 목표를 따라가는 용도에 맞지 않는다 |
| ② | 목은 `Transform (Modify) Bone`, 머리는 `Look At` | 목은 각도의 일부(40%)만 더하고, 나머지는 머리가 **카메라에 정확히** 맞춘다. 둘 다 본 하나를 돌리는 가벼운 노드다.<br>**다른 길** : Control Rig 의 `Aim`. 눈 · 척추까지 함께 돌릴 때는 낫지만, 본 두 개에는 과하다 |
| ③ | 본 이름이 드는 노드는 **`ABP_Vivian_Layers`** 에 둔다 | 템플릿에는 스켈레톤이 없다. 계산은 템플릿에 있으므로 다음 아바타도 같은 값을 쓴다 (발 IK 와 같은 구조) |
| ④ | 범위의 **들어올 때와 나갈 때 각도를 다르게** 둔다 (`LookRangeMargin`) | 경계가 하나면 카메라가 경계 근처에 있을 때 봤다 안 봤다를 반복한다 |
| ⑤ | **몽타주가 나오는 동안은 끈다** | 공격 · 180도 회전 · 아이들 브레이크는 머리 동작까지 만들어진 클립이다. 머리만 카메라에 고정하면 어색하다 |
| ⑥ | 스위치를 `AnimFeatures` 에 둔다 | 발 IK · 워핑과 같은 자리에서 켜고 끄며 비교한다 |

**이 방법으로 잃는 것** — 스위치를 켜면 카메라를 안 볼 때도 머리는 `pos_origin` 을 똑바로 본다. 그래서 숨쉴 때 고개가 2 ~ 3도 흔들리던 움직임이 없어지고, 달릴 때 숙이던 얼굴(약 −17도)이 들린다. 원래 고개 움직임을 살리고 싶으면 6장의 1번이다.

---

## 3. 단계

### L1. 스위치와 변수 ☐

**1) 원본 스위치** — `F_JUN_AnimFeatures` 에 칸을 하나 더한다. 이름 `bLookAtCamera`, 타입 Boolean, 기본값 false.

더한 뒤 `BP_JUN_CharacterBase` · `BP_Vivian` · `ABP_Template_Humanoid` 를 열어 컴파일하고 저장한다.

**2) 템플릿의 변수** — `ABP_Template_Humanoid` 에 만든다. 이름은 모두 이 계획에서 붙였다.

| 카테고리 | 이름 | 타입 | 기본값 | 뜻 |
|----------|------|------|--------|-----|
| `Features` | `bUseLookAt` | Boolean | false | 스위치의 사본. 매 프레임 덮어쓴다 |
| `LookAt` | `LookYawRange` | Float | 60 | 정면에서 **좌우로** 몇 도까지 카메라를 보나 |
| `LookAt` | `LookPitchRange` | Float | 35 | 정면에서 **위아래로** 몇 도까지 보나 |
| `LookAt` | `LookRangeMargin` | Float | 8 | 보기 시작한 뒤에는 범위를 이만큼 넓힌다. 60도에 들어오고 68도에 나간다 |
| `LookAt` | **`LookInSpeed`** | Float | 120 | **카메라를 향해** 도는 속도 (도/초) |
| `LookAt` | **`LookOutSpeed`** | Float | 80 | **정면으로 돌아오는** 속도 (도/초) |
| `LookAt` | `LookSmooth` | Float | 10 | 출발과 도착을 부드럽게. 작을수록 부드럽고 늦다. 0 이면 끔 |
| `LookAt` | `NeckShare` | Float | 0.4 | 전체 각도 중 목이 맡는 비율 |
| `LookAt` | `LookHeight` | Float | 57 | 캡슐 중심에서 머리까지의 높이 (cm) |
| `LookAt` | `LookAlphaSpeed` | Float | 5 | 기능이 켜지고 꺼지는 빠르기. 걸리는 시간 = 1 ÷ 값 (5 이면 0.2초) |
| `State` | `bLookAtCam` | Boolean | false | 지금 카메라를 보는 중인가 |
| `State` | `LookRaw` | Rotator | 0, 0, 0 | 정한 속도로 움직이는 각도 (부드럽게 하기 전) |
| `State` | `LookAngle` | Rotator | 0, 0, 0 | 실제로 쓰는 각도. **캐릭터 정면이 0 도** |
| `State` | `NeckLookRotation` | Rotator | 0, 0, 0 | 목에 더할 회전 → 레이어로 보낸다 |
| `State` | `LookAtLocation` | Vector | 0, 0, 0 | 머리가 바라볼 월드 위치 → 레이어로 보낸다 |
| `State` | `LookAtAlpha` | Float | 0 | 기능의 세기 0 ~ 1 → 레이어로 보낸다 |

`LookAt` 카테고리의 값은 `ABP_Vivian` 의 Class Defaults 에서 아바타마다 바꿀 수 있다.

> **범위는 85도를 넘기지 않는다.** 90도를 넘으면 왼쪽 끝에서 오른쪽 끝으로 옮길 때 정면이 아니라 등 뒤로 도는 쪽이 가까워진다.

### L2. 각도 계산 — 함수 `UpdateLookAt` ☐

#### 1) 함수 만들고 부르기

1. `ABP_Template_Humanoid` 의 Functions 옆 `+` → 이름 `UpdateLookAt`.
2. 함수를 고르고 Details → **`Thread Safe`** ✅. 켜지 않으면 작업 스레드에서 도는 함수가 이 함수를 부를 수 없다.
3. Inputs 에 `DeltaTime` (Float) 하나를 더한다.
4. `Blueprint Thread Safe Update Animation` 을 열어 **맨 끝 노드 뒤에** `UpdateLookAt` 을 잇고, 같은 자리에서 스위치도 읽어 온다.

```
실행 선 :  (지금 맨 끝에 있는 Set 노드) ─► Set bUseLookAt
실행 선 :  Set bUseLookAt ─► UpdateLookAt
값 선   :  Property Access (Character.AnimFeatures.bLookAtCamera) 의 출력 ─► Set bUseLookAt 의 입력 핀
값 선   :  Blueprint Thread Safe Update Animation 의 Delta Time ─► UpdateLookAt 의 DeltaTime
```

`Property Access` 는 다른 객체의 값을 작업 스레드에서도 안전하게 읽는 엔진 노드다. 쓰는 법은 [A000080-plan](A000080_neutral_start_stop_turn_plan.md) N3 의 2-1) 과 같다.

아래 2) ~ 6) 은 모두 **`UpdateLookAt` 안**이고, 적힌 순서대로 실행 선을 잇는다.

**처음 나오는 노드** — 모두 엔진 노드이고 작업 스레드에서 쓸 수 있다.

| 노드 | 하는 일 |
|------|---------|
| `Find Look at Rotation` | `Start` 에서 `Target` 을 바라보는 방향을 Rotator 로 준다 |
| `Delta (Rotator)` | 두 방향의 차이(A − B)를 −180 ~ 180도로 준다 |
| `RInterp To Constant` | `Current` 를 `Target` 쪽으로 **1초에 `Interp Speed` 도씩** 돌린다. 목표를 넘지 않는다 |
| `RInterp To` | 남은 각도에 비례해 돌린다. 처음은 빠르고 끝은 느리다 |
| `Combine Rotators` | A 회전을 한 뒤 B 회전을 한 결과 |
| `Is Slot Active` | 그 슬롯에서 몽타주가 재생 중인가 |

#### 2) 재료 모으기

함수 안에서만 쓰는 **지역 변수** 넷을 만든다. My Blueprint 맨 아래의 Local Variables 옆 `+` 다.

| 지역 변수 | 타입 | 뜻 |
|-----------|------|-----|
| `CamPos` | Vector | 카메라 위치 (`pos_cam`) |
| `ActorRot` | Rotator | 캐릭터가 향한 방향 |
| `HeadPos` | Vector | 머리 위치 |
| `CamAngle` | Rotator | **정면을 0 으로 본** 카메라의 각도 |

```
값 선   :  Property Access (Character.FollowCamera.Get World Location) ─► Set CamPos 의 입력 핀
값 선   :  Property Access (Character.Get Actor Rotation) ─► Set ActorRot 의 입력 핀

값 선   :  Get LookHeight ─► Make Vector 의 Z                     (X : 0, Y : 0)
값 선   :  Property Access (Character.Get Actor Location) ─► Add 의 위 핀
값 선   :  Make Vector 의 Return Value ─► Add 의 아래 핀
값 선   :  Add 의 출력 ─► Set HeadPos 의 입력 핀

값 선   :  Get HeadPos ─► Find Look at Rotation 의 Start
값 선   :  Get CamPos  ─► Find Look at Rotation 의 Target
값 선   :  Find Look at Rotation 의 Return Value ─► Delta (Rotator) 의 A
값 선   :  Get ActorRot ─► Delta (Rotator) 의 B
값 선   :  Delta (Rotator) 의 Return Value ─► Set CamAngle 의 입력 핀

실행 선 :  함수 시작 ─► Set CamPos
실행 선 :  Set CamPos ─► Set ActorRot
실행 선 :  Set ActorRot ─► Set HeadPos
실행 선 :  Set HeadPos ─► Set CamAngle
```

카메라와 캐릭터는 읽기만 한다. `CamAngle` 의 Yaw 가 +30 이면 카메라가 정면에서 오른쪽 30도, Pitch 가 +20 이면 위쪽 20도에 있다.

> 머리 위치를 본이 아니라 캡슐 높이로 잡는 이유 — 본 위치를 읽는 `Get Socket Location` 은 작업 스레드에서 쓸 수 없다.
> 달릴 때 머리가 앞으로 나가 조금 어긋나지만, 마지막에 `Look At` 이 **실제 머리 본에서** 카메라를 다시 겨누므로 결과는 정확하다.

#### 3) 범위 안인가 — `bLookAtCam`

세 가지가 모두 맞아야 한다 — 스위치가 켜져 있고, 좌우 각도가 범위 안이고, 위아래 각도가 범위 안이다.
이미 보고 있는 중이면 범위에 `LookRangeMargin` 을 더한다.

```
값 선   :  Get bLookAtCam ─► Select Float 의 Pick A
값 선   :  Get LookRangeMargin ─► Select Float 의 A              (B : 0.0)           → "여유"

값 선   :  Get CamAngle ─► Break Rotator 의 Rotation
값 선   :  Break Rotator 의 Z (Yaw)   ─► Absolute ① 의 입력
값 선   :  Break Rotator 의 Y (Pitch) ─► Absolute ② 의 입력

값 선   :  Get LookYawRange ─► Add ① 의 위 핀
값 선   :  Select Float 의 Return Value ─► Add ① 의 아래 핀
값 선   :  Get LookPitchRange ─► Add ② 의 위 핀
값 선   :  Select Float 의 Return Value ─► Add ② 의 아래 핀

값 선   :  Absolute ① ─► Less Equal ① 의 위 핀
값 선   :  Add ①      ─► Less Equal ① 의 아래 핀                                    → "좌우가 범위 안"
값 선   :  Absolute ② ─► Less Equal ② 의 위 핀
값 선   :  Add ②      ─► Less Equal ② 의 아래 핀                                    → "위아래가 범위 안"

값 선   :  Get bUseLookAt ─► AND 의 첫째 핀
값 선   :  Less Equal ① ─► AND 의 둘째 핀
값 선   :  Less Equal ② ─► AND 의 셋째 핀                         (AND 의 Add pin 으로 핀을 하나 더한다)
값 선   :  AND 의 출력 ─► Set bLookAtCam 의 입력 핀

실행 선 :  Set CamAngle ─► Set bLookAtCam
```

`Get bLookAtCam` 은 **지난 프레임의 값**이다. 그래서 "이미 보고 있었나" 를 알 수 있다.

#### 4) 정한 속도로 돌리기 — 요청의 핵심

**첫째, 어디를 볼지와 얼마나 빨리 돌지를 고른다.**

| `bLookAtCam` | 목표 각도 | 속도 |
|--------------|-----------|------|
| true | `CamAngle` (`pos_cam`) | `LookInSpeed` |
| false | 0, 0, 0 (`pos_origin`) | `LookOutSpeed` |

**둘째, 그 속도로 `LookRaw` 를 돌리고, 셋째, 부드럽게 다듬어 `LookAngle` 에 넣는다.** `LookRaw` 만 쓰면 일정한 속도로 돌다가 뚝 멈춰 기계처럼 보인다.

```
값 선   :  Get bLookAtCam ─► Select 의 Index
값 선   :  Get CamAngle ─► Select 의 True                         (False : 0, 0, 0)  → "목표 각도"

값 선   :  Get bLookAtCam ─► Select Float 의 Pick A
값 선   :  Get LookInSpeed  ─► Select Float 의 A
값 선   :  Get LookOutSpeed ─► Select Float 의 B                                     → "속도"

값 선   :  Get LookRaw ─► RInterp To Constant 의 Current
값 선   :  Select 의 Return Value ─► RInterp To Constant 의 Target
값 선   :  함수 입력 DeltaTime ─► RInterp To Constant 의 Delta Time
값 선   :  Select Float 의 Return Value ─► RInterp To Constant 의 Interp Speed
값 선   :  RInterp To Constant 의 Return Value ─► Set LookRaw 의 입력 핀

값 선   :  Get LookAngle ─► RInterp To 의 Current
값 선   :  Get LookRaw ─► RInterp To 의 Target
값 선   :  함수 입력 DeltaTime ─► RInterp To 의 Delta Time
값 선   :  Get LookSmooth ─► RInterp To 의 Interp Speed
값 선   :  RInterp To 의 Return Value ─► Set LookAngle 의 입력 핀

실행 선 :  Set bLookAtCam ─► Set LookRaw
실행 선 :  Set LookRaw ─► Set LookAngle
```

**속도 고르기** — 정면에서 60도를 도는 데 걸리는 시간이다 (60fps 로 계산, 목표와 2도 이내가 될 때까지).

| 속도 (도/초) | `LookSmooth` 10 | `LookSmooth` 0 | 느낌 |
|--------------|-----------------|----------------|------|
| 60 | 1.10초 | 0.97초 | 느긋하게 |
| 80 ~ 90 | 약 0.8 ~ 0.9초 | 약 0.65 ~ 0.75초 | 돌아올 때의 시작값 |
| 120 | 0.65초 | 0.48초 | 볼 때의 시작값 |
| 180 | 0.52초 | 0.33초 | 빠르게 |
| 360 | 0.40초 | 0.17초 | 화들짝 |

- `LookInSpeed` 는 **이미 보고 있는 동안 카메라를 따라가는 속도**이기도 하다. 카메라를 이보다 빨리 돌리면 머리가 뒤늦게 따라온다.
- 180 을 넘기면 `LookSmooth` 가 시간을 더 많이 차지한다. 더 빠르게 하려면 `LookSmooth` 도 20 쯤으로 올린다.
- **속도에 0 을 넣지 않는다.** `RInterp To Constant` 는 0 이면 멈추는 것이 아니라 목표로 바로 튄다.

#### 5) 목과 머리에 줄 값

**목** — 각도에 `NeckShare` 를 곱한 회전이다.

```
값 선   :  Get LookAngle ─► Break Rotator 의 Rotation
값 선   :  Break Rotator 의 Y (Pitch) ─► Multiply ① 의 위 핀
값 선   :  Get NeckShare ─► Multiply ① 의 아래 핀
값 선   :  Multiply ① 의 출력 ─► Multiply ② 의 위 핀             (아래 핀 : -1.0)
값 선   :  Break Rotator 의 Z (Yaw) ─► Multiply ③ 의 위 핀
값 선   :  Get NeckShare ─► Multiply ③ 의 아래 핀

값 선   :  Multiply ② 의 출력 ─► Make Rotator 의 X (Roll)        (Y (Pitch) : 0.0)
값 선   :  Multiply ③ 의 출력 ─► Make Rotator 의 Z (Yaw)
값 선   :  Make Rotator 의 Return Value ─► Set NeckLookRotation 의 입력 핀
```

> **Pitch 를 Roll 핀에, 부호를 바꿔 넣는 것이 맞다.** 캐릭터의 메시는 캡슐 안에서 −90도 돌아가 있어, 메시의 눈으로 보면 앞이 X 가 아니라 **+Y** 다.
> 앞이 Y 일 때 고개를 끄덕이는 축은 X 이고, 그것이 Roll 이다. 엔진 함수로 네 방향을 계산해 맞는 것을 확인했다.

**머리** — 바라볼 **월드 위치**다. 머리에서 `LookAngle` 방향으로, 카메라까지의 거리만큼 나간 점이다.

```
값 선   :  Get LookAngle ─► Combine Rotators 의 A
값 선   :  Get ActorRot  ─► Combine Rotators 의 B
값 선   :  Combine Rotators 의 Return Value ─► Get Forward Vector 의 In Rot

값 선   :  Get HeadPos ─► Distance (Vector) 의 V1
값 선   :  Get CamPos  ─► Distance (Vector) 의 V2
값 선   :  Distance (Vector) 의 Return Value ─► Max (Float) 의 위 핀     (아래 핀 : 100.0)

값 선   :  Get Forward Vector 의 Return Value ─► Multiply (Vector × Float) 의 위 핀
값 선   :  Max (Float) 의 출력 ─► Multiply (Vector × Float) 의 아래 핀
값 선   :  Get HeadPos ─► Add 의 위 핀
값 선   :  Multiply (Vector × Float) 의 출력 ─► Add 의 아래 핀
값 선   :  Add 의 출력 ─► Set LookAtLocation 의 입력 핀

실행 선 :  Set LookAngle ─► Set NeckLookRotation
실행 선 :  Set NeckLookRotation ─► Set LookAtLocation
```

이 점은 `LookAngle` 이 0 이면 **`pos_origin`**, 다 돌고 나면 **`pos_cam` 과 같은 자리**다. 그 사이에는 두 점 사이를 정한 속도로 옮겨 간다.

#### 6) 켜고 끄기 — `LookAtAlpha`

스위치가 켜져 있고 몽타주가 나오지 않을 때만 1 로 간다.

```
값 선   :  Is Slot Active 의 Return Value ─► NOT 의 입력          (Slot Node Name : DefaultSlot)
값 선   :  Get bUseLookAt ─► AND 의 위 핀
값 선   :  NOT 의 출력 ─► AND 의 아래 핀
값 선   :  AND 의 출력 ─► Select Float 의 Pick A                  (A : 1.0, B : 0.0)

값 선   :  Get LookAtAlpha ─► FInterp To Constant 의 Current
값 선   :  Select Float 의 Return Value ─► FInterp To Constant 의 Target
값 선   :  함수 입력 DeltaTime ─► FInterp To Constant 의 Delta Time
값 선   :  Get LookAlphaSpeed ─► FInterp To Constant 의 Interp Speed
값 선   :  FInterp To Constant 의 Return Value ─► Set LookAtAlpha 의 입력 핀

실행 선 :  Set LookAtLocation ─► Set LookAtAlpha
```

**확인** — 컴파일 경고 0 (*is not thread safe* 가 없어야 한다). PIE 를 하기 전에 레벨 `LVL_JUN_AnimTest` 의 `Vivian_Play` → Details → `AnimFeatures` → `bLookAtCamera` ✅.
서서 카메라를 앞쪽으로 돌리며 템플릿의 디버그 대상을 `Vivian_Play` 로 잡고 본다. 머리는 L3 전이라 아직 움직이지 않는다.

| 볼 것 | 기대 |
|-------|------|
| 카메라가 등 뒤 | `bLookAtCam` false, `LookAngle` 0 |
| 카메라가 얼굴 앞 60도 안 | `bLookAtCam` true, `LookAngle` 이 카메라 쪽으로 커진다 |
| 다 돌고 난 뒤의 `LookAtLocation` | 카메라의 월드 위치와 같다 |
| 공격 (좌클릭) | `LookAtAlpha` 가 0 으로 내려갔다가 끝나면 1 로 |

### L3. 목과 머리 돌리기 — 레이어 ☐

**1) 레이어에 입력 더하기** — `ALI_Humanoid_Layers` 를 열고 `LL_SkeletalControls` 의 `Input Pose` 노드를 고른다. Details 의 Inputs 에 셋을 더하고 컴파일 · 저장한다.

| 이름 | 타입 |
|------|------|
| `NeckLookRotation` | Rotator |
| `LookAtLocation` | Vector |
| `LookAtAlpha` | Float |

**2) 템플릿에서 값 보내기** — `ABP_Template_Humanoid` 의 AnimGraph 에 있는 `LL_SkeletalControls` 노드에 핀 셋이 새로 보인다. 안 보이면 노드를 우클릭해 `Refresh Node` 를 누른다.

```
값 선   :  Get NeckLookRotation ─► LL_SkeletalControls 의 NeckLookRotation
값 선   :  Get LookAtLocation   ─► LL_SkeletalControls 의 LookAtLocation
값 선   :  Get LookAtAlpha      ─► LL_SkeletalControls 의 LookAtAlpha
```

**3) 노드 두 개 넣기** — `ABP_Vivian_Layers` 의 `LL_SkeletalControls` 그래프. 지금 맨 끝의 `Control Rig` 와 `Output Pose` 사이다.

| 노드 | 하는 일 |
|------|---------|
| `Transform (Modify) Bone` | 본 하나의 위치 · 회전 · 크기를 바꾼다. 여기서는 목에 회전을 **더한다** |
| `Look At` | 본 하나를 돌려, 정한 축이 목표 위치를 향하게 한다 |

```
포즈 선 :  Control Rig 의 Pose ─► Local To Component 의 Local Pose          (선을 이으면 저절로 생긴다)
포즈 선 :  Local To Component ─► Transform (Modify) Bone 의 Component Pose
포즈 선 :  Transform (Modify) Bone ─► Look At 의 Component Pose
포즈 선 :  Look At ─► Component To Local                                    (저절로 생긴다)
포즈 선 :  Component To Local ─► Output Pose 의 Result

값 선   :  Input Pose 의 NeckLookRotation ─► Transform (Modify) Bone 의 Rotation
값 선   :  Input Pose 의 LookAtAlpha      ─► Transform (Modify) Bone 의 Alpha
값 선   :  Input Pose 의 LookAtLocation   ─► Look At 의 Look at Location
값 선   :  Input Pose 의 LookAtAlpha      ─► Look At 의 Alpha
```

**`Transform (Modify) Bone` 의 설정**

| 항목 | 값 |
|------|-----|
| `Bone to Modify` | `Neck` |
| `Rotation Mode` | **Add to Existing** |
| `Rotation Space` | **Component Space** |
| `Translation Mode` · `Scale Mode` | Ignore |

**`Look At` 의 설정**

| 항목 | 값 |
|------|-----|
| `Bone to Modify` | `Head` |
| `Look at Target` | 비움 (None). 비워야 `Look at Location` 을 월드 위치로 읽는다 |
| `Look at Location` | 핀으로 꺼낸다 (`Expose As Pin`) |
| **`Look at Axis`** → `Axis` | X : 0.418<br>Y : 0.206<br>Z : −0.885 |
| `Look at Axis` → `In Local Space` | ✅ |
| `Use Look Up Axis` | ✗ |
| `Look at Clamp` | 0 (제한 없음. 각도 제한은 L2 의 범위가 한다) |
| `Interpolation Time` | 0 (속도는 L2 가 맡는다) |

> **`Look at Axis` 의 값은 어디서 나왔나** — 기준 포즈에서 얼굴이 향한 방향을 `Head` 본의 축으로 옮긴 값이다. 메시의 옆모습으로 기준 포즈의 얼굴이 수평으로 정면을 보는 것을 확인했다. **Vivian 에만 맞는 값**이라 다른 아바타는 다시 재야 한다.

**얼굴이 조금 들리거나 숙여 보이면** 축을 바꾼다.

| 바꾸고 싶은 것 | X | Y | Z |
|----------------|---|---|---|
| 5도 **들기** | 0.347 | 0.171 | −0.922 |
| 그대로 | 0.418 | 0.206 | −0.885 |
| 5도 **숙이기** | 0.486 | 0.239 | −0.841 |

### L4. 확인 · 튜닝 ☐

레벨의 `Vivian_Play` 는 `bLookAtCamera` ✅, `Vivian_Mirror` 는 ✗ 로 두면 나란히 비교된다.

| ☐ | 해 볼 것 | 기대 |
|---|----------|------|
| ☐ | 카메라를 등 뒤에 두고 서기 | 정면을 본다. 켜기 전과 거의 같다 |
| ☐ | 서서 카메라를 천천히 앞으로 돌리기 | 60도 안에 들어오면 목 · 머리가 돌아 화면을 본다 |
| ☐ | 카메라를 다시 옆으로 빼기 | 68도를 넘으면 정면으로 돌아온다. **볼 때보다 느리다** |
| ☐ | 카메라를 경계(60 ~ 68도) 근처에서 흔들기 | 봤다 안 봤다를 반복하지 않는다 |
| ☐ | `LookInSpeed` 를 30, `LookOutSpeed` 를 300 으로 | 천천히 보고 빨리 돌아온다. **두 속도가 따로 바뀐다** |
| ☐ | 보는 중에 좌클릭 공격 | 공격 동작의 머리가 그대로 나오고, 끝나면 다시 본다 |
| ☐ | 카메라 쪽으로 걷기 · 달리기 | 몸은 움직여도 얼굴은 화면을 본다 |
| ☐ | 왼쪽 끝 · 오른쪽 끝에서 목 보기 | 피부가 심하게 꼬이지 않는다 |

**이상할 때**

| 보이는 것 | 볼 곳 |
|-----------|-------|
| 머리가 전혀 안 움직인다 | 레벨의 `bLookAtCamera` → `LookAtAlpha` 가 1 인가 → 레이어의 Alpha 선 |
| 정면을 볼 때부터 고개가 꺾여 있다 | `Look at Axis` 의 값과 `In Local Space` |
| 고개를 들어야 하는데 숙인다 (목만) | 5) 의 `-1.0` 을 곱하는 노드 |
| 순식간에 돌아간다 | 속도가 0 이거나, `Delta Time` 선이 빠짐 |
| 카메라가 앞에 있는데 안 본다 | 위아래 각도. 카메라가 높으면 `LookPitchRange` 를 넘는다 |
| 왼쪽을 볼 때 목이 꺾여 보인다 | 몸이 오른쪽으로 23도 틀어져 있기 때문이다. `LookYawRange` 를 50 으로 줄이거나 `NeckShare` 를 0.5 로 올린다 |
| 머리카락이 너무 흔들린다 | 속도를 낮춘다. 그래도면 Kawaii 의 `Damping` |

**완료 조건** — 위 표가 모두 ✅ 이고, 두 속도를 `ABP_Vivian` 의 Class Defaults 에서 따로 바꿀 수 있다.

---

## 4. 바뀌는 에셋

| 에셋 | 무엇 | 단계 |
|------|------|------|
| `000000_Common/Blueprint/F_JUN_AnimFeatures` | `bLookAtCamera` 추가 | L1 |
| `000000_Common/Animation/ABP_Template_Humanoid` | 변수 16개 · 함수 `UpdateLookAt` · 레이어 노드의 핀 3개 | L1 · L2 · L3 |
| `000000_Common/Animation/ALI_Humanoid_Layers` | `LL_SkeletalControls` 의 입력 3개 | L3 |
| `000010_Vivian/Blueprint/ABP_Vivian_Layers` | `Transform (Modify) Bone` · `Look At` | L3 |
| `000000_Common/Level/LVL_JUN_AnimTest` | `Vivian_Play` 의 스위치 | L2 |

---

## 5. 다른 계획과

- **[A000100-plan](A000100_multi_camera_switch_plan.md) (여러 카메라)** — 이 계획은 `FollowCamera` 의 위치만 본다. 카메라가 바뀌면 **화면과 다른 곳을 본다.** 그 계획을 하면 `BP_JUN_CharacterBase` 에 변수 `ActiveCamera`(Camera Component)를 두고 카메라를 바꿀 때마다 채운 뒤, L2 2) 의 경로를 `Character.ActiveCamera.Get World Location` 으로 바꾼다. 정면 카메라(C)에서 특히 잘 보인다.
- **[A000080-plan](A000080_neutral_start_stop_turn_plan.md)** — 같은 `Blueprint Thread Safe Update Animation` 의 끝에 노드를 붙인다. `Set MaxSpeed` 를 넣었으면 그 뒤에 잇는다. 180도 회전은 몽타주라 그동안 이 기능이 꺼진다.
- **거울 캐릭터** — `Vivian_Mirror` 에게는 자기 `FollowCamera` 가 따로 있고, 조종하는 사람이 없어 늘 등 뒤에 있다. 스위치를 켜도 플레이어의 화면은 보지 않는다.

---

## 6. 나중에 더할 수 있는 것

1. **카메라를 안 볼 때는 원래 고개 움직임 살리기** — L2 6) 의 `AND` 에 `bLookAtCam` 을 더하면, 범위 밖에서는 기능이 꺼지고 애니메이션의 머리가 그대로 나온다. 단, 돌아오는 시간이 `LookOutSpeed` 와 `LookAlphaSpeed` **둘 중 빠른 쪽**에 끌려간다. 이때는 `LookAlphaSpeed` 를 1 쯤으로 낮춘다.
2. **눈동자** — `Eye_L` · `Eye_R` 본이 있다. 머리보다 눈이 먼저 움직이면 훨씬 살아 있어 보인다. 머리 뒤에 `Look At` 을 두 개 더하고, 눈의 가동 범위를 따로 재야 한다.
3. **카메라 말고 다른 것 보기** — `CamPos` 자리에 적 · 아이템의 위치를 넣으면 같은 함수가 그대로 동작한다.

---

## 7. 확인 수준

| 내용 | 근거 |
|------|------|
| 본 이름 · 높이 · 축 · 클립의 얼굴 방향 | 에디터에서 기준 포즈와 클립을 읽어 계산 |
| 목 회전의 부호, `Combine Rotators` · `Delta (Rotator)` 의 순서 | 엔진 함수를 에디터에서 실행해 확인 |
| 노드의 동작 · 스레드 안전 | UE 5.8 소스 (`KismetMathLibrary` · `AnimInstance` · `AnimNode_LookAt` · `AnimNode_ModifyBone`) |
| 속도별 시간 | 같은 식을 계산한 값. 게임에서 잰 것이 아니다 |
| **완성된 그래프의 모습** | **아직 만들어 보지 않았다.** 범위 · 속도 · `NeckShare` 의 시작값은 눈으로 보고 맞춘다 |
