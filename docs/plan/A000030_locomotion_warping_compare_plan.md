---
id: A000030-plan
title: Distance Matching · Orientation / Stride Warping ON/OFF 비교 장치 작업 계획서
type: plan
status: 계획
created: 2026-12-11
updated: 2026-12-18
engine: UE 5.8.4
tags: [unreal, distance-matching, stride-warping, orientation-warping, comparison, vivian]
---

# A000030 — Distance Matching · Orientation / Stride Warping ON/OFF 비교 장치 작업 계획서

> **상태** 계획 · **생성** 2026-12-11 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행 계획서** [A000010-plan](A000010_template_anim_blueprint_plan.md) (템플릿 · 캐릭터) · [A000020-plan](A000020_foot_ik_control_rig_plan.md) (P1 발 IK 본 · P2 레이어 구조)

---

## 0. 목표 · 결론 먼저

**요청 (2026-12-11)**

> Distance Matching, Orientation/Stride Warping 을 쓴 상태와 안 쓴 상태를 눈으로 비교할 수 있도록 하도록 에셋을 만들고 싶어.
> 쓴것, 안쓴것 두가지의 에셋을 만들어도 좋고 에셋 하나에서 두가지 상태를 비교할 수 있도록 설계해도 돼.

**결론 — 에셋은 하나, 스위치로 켜고 끄며, 레벨에 쌍둥이 둘을 나란히 세운다.**

| 안 | 내용 | 판단 |
|----|------|------|
| ON 용 · OFF 용 애님 블푸를 **따로** | `ABP_Vivian_On` / `ABP_Vivian_Off` | ✗ — 상태기계 · 전이를 두 벌 고쳐야 하고, 조금만 어긋나도 "기능 차이" 가 아니라 "그래프 차이" 를 보게 된다 |
| **하나의 애님 블푸 + 기능별 스위치** | 같은 그래프 안에서 `bUse…` 플래그로 분기 | ✅ — 비교 대상이 **딱 그 기능 하나**로 좁혀진다. 템플릿 하나라는 A000010 구조와도 맞는다 |
| + **쌍둥이 비교** | 같은 입력을 받는 캐릭터 둘(OFF · ON)을 나란히 | ✅ — 한 화면에서 동시에 본다. 녹화 한 번으로 비교 영상이 나온다 |

```
                  같은 입력 (WASD · Sprint · Jump)
        ┌──────────────────┴──────────────────┐
   BP_Vivian  [OFF]                      BP_Vivian  [ON]
   AnimFeatures = 전부 끔                AnimFeatures = 전부 켬 (또는 하나만)
   (머리 위 라벨: OFF)                   (머리 위 라벨: DM · SW · OW · IK)
        └──── 같은 ABP_Vivian · 같은 애니메이션 · 같은 캡슐 ────┘
```

**네 가지 기능과 "안 쓰면 보이는 것"**

| 기능 | 하는 일 | OFF 일 때 눈에 보이는 문제 | 필요한 애니메이션 |
|------|---------|-----------------------------|-------------------|
| **Distance Matching** (DM) | 스타트 · 스톱 애니메이션을 **시간이 아니라 남은 / 지나온 거리**로 재생 | 멈출 때 발이 미끄러지며 정지 지점을 지나치거나 못 미침, 출발 때 발이 헛돎 | 걷기 · 뛰기 **Start · Stop** (루트모션 + 거리 커브) |
| **Stride Warping** (SW) | 실제 이동 속도에 맞게 **보폭**을 늘이고 줄임 | 애니메이션 속도와 이동 속도가 다르면 발이 미끄러짐 (빠르면 스케이트, 느리면 문워크) | 지금 있는 Walk · Run Fwd 로 충분 |
| **Orientation Warping** (OW) | 몸통은 앞을 보고 **하체를 이동 방향으로** 비틂 | 대각선 이동을 블렌드스페이스로 섞으면 다리가 엉키거나 미끄러짐 | 방향별 사이클 Fwd · Bwd · Left · Right + **스트레이프 모드** |
| (Foot IK) | 발을 바닥에 붙임 — [A000020-plan](A000020_foot_ik_control_rig_plan.md) | 계단 · 경사에서 발이 뜨거나 묻힘 | — |

> **진행 순서는 "새 애니메이션이 적게 드는 순"** — SW(추가 애니메이션 없음) → DM(스타트 · 스톱 4개) → OW(방향 사이클 + 모드 변경).

---

## 1. 비교 장치 설계

### 1.1 스위치 — `F_JUN_AnimFeatures`

| 필드 | 타입 | 효과 (false 일 때) |
|------|------|--------------------|
| `bDistanceMatching` | Bool | 스타트 · 스톱을 **보통 재생**(시간 기준) |
| `bStrideWarping` | Bool | Stride Warping 노드 Alpha 0 |
| `bOrientationWarping` | Bool | Orientation Warping 노드 Alpha 0 (OFF 비교용 방향 블렌드스페이스로 대체 — P4) |
| `bFootIK` | Bool | `FootIKAlpha` 0 ([A000020-plan](A000020_foot_ik_control_rig_plan.md)) |

- 위치 `000000_Common/Blueprint/F_JUN_AnimFeatures` (Blueprint Struct).
- `BP_JUN_CharacterBase` 의 변수 `AnimFeatures`(Instance Editable) — 레벨에 놓은 캐릭터마다 다르게 줄 수 있다.
- 템플릿은 Thread Safe Update 에서 Property Access 로 읽는다 (`Character` → `AnimFeatures`). 위쪽 Cast 라 의존 방향은 그대로다.

### 1.2 런타임 토글 — `IMC_JUN_Debug`

| 키 | Input Action | 동작 |
|----|--------------|------|
| `1` | `IA_Debug_ToggleDistanceMatching` | 조작 중인 캐릭터의 DM 토글 |
| `2` | `IA_Debug_ToggleStrideWarping` | SW 토글 |
| `3` | `IA_Debug_ToggleOrientationWarping` | OW 토글 |
| `4` | `IA_Debug_ToggleFootIK` | Foot IK 토글 |
| `5` | `IA_Debug_ToggleStrafe` | 이동 방향 회전 ↔ 스트레이프(카메라 방향) 모드 |
| `[` · `]` | `IA_Debug_SpeedScale` | `MaxWalkSpeed` 배율 0.6 ~ 1.4 (SW 시험용) |

- `IMC_JUN_Debug` 는 `BP_JUN_PlayerController` 가 **개발 빌드에서만** 추가한다 (우선순위를 기본 IMC 보다 높게).
- 위치 `000000_Common/Input/` · `Input/Action/`.

### 1.3 쌍둥이 — 같은 입력을 두 캐릭터에

| ☐ | 작업 |
|---|------|
| ☐ | `BP_JUN_PlayerController` 에 `MirrorPawns`(Pawn 배열). 이동 · 점프 · 스프린트 입력을 조작 중인 캐릭터와 **배열의 캐릭터에도 똑같이** 전달 |
| ☐ | 거울 캐릭터는 AI Controller 로 빙의(Auto Possess AI = Placed in World) — 컨트롤러가 있어야 이동 입력이 캐릭터 무브먼트에 들어간다. 스트레이프 모드에서는 컨트롤 회전도 플레이어와 같게 맞춘다 |
| ☐ | 머리 위 라벨(Text Render) — `AnimFeatures` 를 문자열로 (`OFF` / `DM SW OW IK`) |
| ☐ | 두 캐릭터는 옆으로 200cm 떨어뜨리고, 서로 Pawn 충돌 · 발 IK 트레이스를 무시 |

> **확인 수준** — "거울 캐릭터에 같은 입력을 넣으면 같은 궤적이 나온다" 는 같은 캐릭터 무브먼트 설정 · 같은 프레임 입력을 전제로 한 설계다. 실제로 조금씩 어긋나면 **녹화 재생**(Rewind Debugger)으로 하나씩 번갈아 보는 방법으로 보완한다.

### 1.4 디버그 그리기

| 기능 | 보여 줄 것 |
|------|-----------|
| DM | 예측 정지 지점에 구 하나, 남은 거리 숫자 (Print / Text Render) |
| SW · OW | 엔진의 노드 디버그 콘솔 변수(`a.AnimNode.StrideWarping.Debug` · `a.AnimNode.OrientationWarping.Debug` 계열 — **이름은 P0 에서 5.8 로 확인**) |
| Foot IK | Control Rig `bDebugDraw` (트레이스 · 맞은 점 · 법선) |
| 공통 | 바닥에 1m 눈금 · 정지 목표선 — 미끄러짐이 눈금 대비로 보이게 |

---

## 2. 단계 (Phase)

### P0. 사전 확인 · 플러그인 (반나절) ☐

| ☐ | 확인 | 왜 | 실패 시 |
|---|------|----|---------|
| ☐ | 플러그인 **Animation Locomotion Library** 켜기 (`.uproject`) + 에디터 재시작 | DM 함수(`Advance Time by Distance Matching` · `Distance Match to Target`)가 여기 있다 | — |
| ☐ | 플러그인 **Animation Warping** 켜기 + 재시작 | Stride · Orientation Warping 노드 | — |
| ☐ | 2026-12-11 에디터 로그 기준 위 두 플러그인은 **아직 로드 목록에 없다** | — | — |
| ☐ | **루트 본 · 루트모션** — [A000010-plan](A000010_template_anim_blueprint_plan.md) P0 | DM 의 거리 커브는 애니메이션의 **루트 이동**에서 만든다. 루트가 없으면 DM 불가 | A000010 P0 의 `_v002` |
| ☐ | **발 IK 본** — [A000020-plan](A000020_foot_ik_control_rig_plan.md) P1 | Stride · Orientation Warping 은 발 IK 본을 옮긴다 | A000020 P1 B안 |
| ☐ | Warping 노드가 요구하는 본 입력(골반 · 허벅지 · IK 발 · FK 발)과 **가상 본을 받는지** | 노드 설정 칸이 본 이름을 받는다 — 템플릿이 아니라 아바타 레이어에 둬야 하는 이유 | A000020 P1 B안 |
| ☐ | 거리 커브 생성 방법 (Animation Modifier — 거리 커브 모디파이어 계열) · 이름 (`Distance`) | DM 노드가 이 커브 이름을 읽는다 | 5.8 에디터에서 모디파이어 목록 확인 |
| ☐ | DM 대상 시퀀스의 **압축 설정** — 공식 문서는 거리 커브를 런타임에 읽으려면 **Uniform Indexable** 압축 설정을 요구한다 | 기본 압축이면 커브 조회가 안 된다 | 압축 설정 에셋을 하나 만들어 DM 시퀀스에 지정 |
| ☐ | 정지 위치 예측 함수 (`Predict Ground Movement Stop Location` 계열, Animation Locomotion Library) 이름 · 위치 | DM 스톱의 목표 거리 | 직접 계산: 속도² ÷ (2 × 제동 감속) |

> **확인 수준** — DM 노드 이름 · 플러그인 · 압축 요구는 Epic 공식 *Distance Matching* · *Pose Warping* 문서로 확인했다.
> 정지 위치 예측 함수 이름, 디버그 콘솔 변수 이름, 가상 본 지원 여부는 **5.8 에디터에서 직접 확인하지 않았다.**

### P1. 시험 구역 (반나절) ☐

`LVL_JUN_AnimTest` 에 구역을 나눈다 (새 레벨을 만들지 않는다 — 발 IK 시험 구역과 한 레벨).

| 구역 | 구성 | 보는 기능 |
|------|------|-----------|
| 직선 주로 | 길이 20m, 바닥 1m 눈금, 정지선 | DM (출발 · 정지), SW (속도 배율) |
| 원형 · 8방향 마당 | 지름 10m, 바닥에 8방향 선 | OW (스트레이프 대각선 · 뒷걸음) |
| 계단 · 경사 · 턱 | 높이 15 · 20 · 30cm, 경사 10 · 20 · 30° | Foot IK ([A000020-plan](A000020_foot_ik_control_rig_plan.md) P5) |
| 출발 지점 | 쌍둥이 자리 둘(OFF · ON), 200cm 간격 | 전부 |

#### P1 배치 결과 (2026-12-18, `unreal-mcp` 로 배치)

방 안쪽은 40m × 40m 이고 가운데에 원판 · 경사로 · 계단이 있어서, 빈 바닥을 높이 스캔(100cm 간격)으로 찾아 아래처럼 나눴다. 좌표는 월드 cm.

| 구역 | 아웃라이너 폴더 | 위치 | 구성 |
|------|-----------------|------|------|
| 직선 주로 | `Playground/Warp_Lane` (35) | x −1050(0m) → 950(20m), y 1160 ~ 1490 (폭 330). **+X 방향으로 달린다** | 1m 마다 흰 눈금, 5m 마다 굵은 눈금 + 숫자, **출발선(노랑) 0m**, **정지선(빨강) 10m · 20m**. 20m 뒤로 여유 약 2m |
| 출발 지점 | 위와 같은 폴더 | `OFF` (−1140, 1225) · `ON` (−1140, 1425) — 200cm 간격 | 파란 패드 80cm + 글자. 출발선 90cm 뒤 |
| 8방향 마당 | `Playground/Warp_Yard` (61) | 중심 (−950, −700), 반지름 500 (지름 10m) | 원 테두리, 중심 점(빨강), 8방향 선(45° 간격, +X 선은 노랑), 글자 `F` `FR` `R` `BR` `B` `BL` `L` `FL` — **+X 가 앞(F), +Y 가 오른쪽(R)** |
| 경사 | `Playground/FootIK_Slopes` (12) | x −1400 ~ −800, y 300 부터 +Y 방향. 줄 폭 180 | **10°**(높이 50 · 경사 길이 284) · **20°**(75 · 206) · **30°**(100 · 173). 각 줄 = 오르막 → 참(150) → 내리막 |
| 턱 | `Playground/FootIK_Curbs` (6) | x −770 ~ −570, y 300 · 550 · 800 (각 200 × 200) | 높이 **15 · 20 · 30cm** 블록 |
| 계단 | `Playground/Stairs` · `Stairs_Large` | [A000020-plan](A000020_foot_ik_control_rig_plan.md) P5 의 표 | 15 · 20 · 30cm, 22.5 · 30 · 45cm (이미 있던 것) |

- **바닥 선과 패드는 `SM_Plane` 을 바닥 위 0.2 ~ 0.4cm 에 놓은 것이다.** 두께가 없어 걸리지 않지만 **충돌은 켜져 있다** (MCP 로 충돌을 끌 수 없었다) — 발 IK 트레이스가 선 위에서 최대 0.4cm 높게 잡힌다. 거슬리면 폴더를 통째로 선택해 Collision Presets 를 `NoCollision` 으로 바꾼다.
- 선 색은 새 머티리얼 인스턴스 넷 — `000000_Common/Material/MI_JUN_Mark_White` · `_Yellow` · `_Red` · `_Blue` (부모 `LevelPrototyping/Materials/M_FlatCol`).
- 글자는 `TextRenderActor` 를 바닥에 눕힌 것이다 (+X 를 보고 섰을 때 바로 읽히도록 돌렸다 — **화면으로는 확인하지 않았다**).
- `PlayerStart` 는 옮기지 않았다 (원판 위 (0, 0)). 주로에서 바로 시작하려면 `OFF` 패드 쪽으로 옮기고 Yaw 0 으로 둔다 — 쌍둥이(P2)를 만들 때 함께 정한다.
- **확인한 것** — 경사 세 줄의 높이(중간 · 꼭대기 · 앞뒤 바닥)와 턱 높이를 트레이스로 쟀다. **확인하지 못한 것** — 캐릭터로 걸어 본 것, 선 · 글자가 화면에서 잘 보이는지.

### P2. 비교 장치 (1일) ☐

1장 설계대로: `F_JUN_AnimFeatures` · `AnimFeatures` 변수 · `IMC_JUN_Debug` + 토글 IA · 쌍둥이 · 라벨 · 디버그 그리기.

**완료 조건** — 기능이 아직 하나도 없는 상태에서도 쌍둥이가 같은 입력으로 나란히 움직이고, 키 `1~5` 로 라벨이 바뀐다.

### P3. Stride Warping (반나절, 새 애니메이션 없음) ☐

| ☐ | 작업 |
|---|------|
| ☐ | `ABP_Vivian_Layers` 의 `LL_SkeletalControls` 에 **Stride Warping** 노드 — Foot IK(Control Rig) **앞** |
| ☐ | 모드 **Manual**, `Stride Scale` ← 레이어 입력 `StrideScale` |
| ☐ | 템플릿에서 `StrideScale = Clamp(GroundSpeed / 애니메이션 원래 속도, 0.5, 1.5)` — 원래 속도는 A000010 P2 에서 기록한 걷기 · 뛰기 속도 (자식이 채우는 `AnimSet` 변수 `WalkAnimSpeed` · `RunAnimSpeed` 로 추가) |
| ☐ | Alpha ← `bUseStrideWarping` |
| ☐ | 비교: 키 `]` 로 속도 1.4 배 / `[` 로 0.6 배 — OFF 는 발이 미끄러지고 ON 은 보폭이 바뀌어야 한다 |

> **Graph 모드**는 루트모션 시퀀스에서 속도를 스스로 계산한다(공식 문서). 루트 본이 확정되면(A000010 P0) Graph 모드와 Manual 모드도 비교해 본다.
> 실무에서는 재생 속도(Play Rate)를 어느 범위까지 맞추고 나머지를 SW 로 맡기는 조합을 많이 쓴다 — P6 선택 과제.

### P4. Distance Matching (1일 + 애니메이션 제작) ☐

**애니메이션 (사용자 작업 · 마야)** — 루트모션 있음, 30fps, 이름은 이름 규칙 2장

| 에셋 | 내용 | 루트 |
|------|------|------|
| `AS_Vivian_Loco_Walk_Start_Fwd` | 정지 → 걷기 속도까지 가속 | 이동 (루트모션) |
| `AS_Vivian_Loco_Walk_Stop_Fwd` | 걷기 → 정지 | 이동 |
| `AS_Vivian_Loco_Run_Start_Fwd` · `AS_Vivian_Loco_Run_Stop_Fwd` | 뛰기 판 | 이동 |

- 임포트 후: 거리 커브 모디파이어 적용(커브 `Distance`) → Uniform Indexable 압축 지정.

**템플릿 변경**

| ☐ | 작업 |
|---|------|
| ☐ | `AnimSet` 변수 추가: `Anim_WalkStart` · `Anim_WalkStop` · `Anim_RunStart` · `Anim_RunStop` (자식이 채움) |
| ☐ | `LocomotionSM` 에 상태 `Start` · `Stop` — Idle → **Start** → Move → **Stop** → Idle |
| ☐ | `Start` = Sequence Evaluator. **On Become Relevant**: 시퀀스 지정 · 시간 0. **On Update**: `bDistanceMatching` 이면 `Advance Time by Distance Matching`(이번 프레임 이동 거리), 아니면 시간만큼 보통 진행 |
| ☐ | `Stop` = Sequence Evaluator. **On Update**: `bDistanceMatching` 이면 `Distance Match to Target`(예측 정지 지점까지 남은 거리), 아니면 보통 진행 |
| ☐ | Thread Safe Update 에 `DisplacementSinceLastUpdate` · 예측 정지 거리 계산 |

> DM 은 **본 이름을 쓰지 않는다** — 그래서 템플릿에 둘 수 있다. 스위치가 같은 상태 안의 분기라서 ON / OFF 의 차이는 **재생 시간을 정하는 방식 하나**뿐이다.

**비교** — 직선 주로에서 출발 · 정지. OFF 는 정지선을 지나치거나 못 미치며 발이 미끄러지고, ON 은 정지 지점에서 발이 멈춰야 한다.

### P5. Orientation Warping (1일 + 애니메이션 제작) ☐

OW 는 **몸이 보는 방향과 이동 방향이 다를 때**만 의미가 있다. 지금 캐릭터는 이동 방향으로 몸을 돌리는 방식이라, 먼저 **스트레이프 모드**를 만든다.

**애니메이션 (사용자 작업)** — `AS_Vivian_Loco_Walk_{Fwd, Bwd, Left, Right}` · `AS_Vivian_Loco_Run_{Fwd, Bwd, Left, Right}` (Fwd 는 이미 있음)

| ☐ | 작업 |
|---|------|
| ☐ | `BP_JUN_CharacterBase` 스트레이프 모드: `Orient Rotation to Movement` 끄고 `Use Controller Desired Rotation` 켬 (키 `5` 로 전환) |
| ☐ | 템플릿: `LocomotionAngle` = 이동 방향 − 몸 방향 (−180 ~ 180) |
| ☐ | **OFF 판** — 8방향 **2D 블렌드스페이스** `BS_Vivian_Loco_Walk_Dir` (가로 = 방향, 세로 = 속도). 흔한 기본 방식 |
| ☐ | **ON 판** — 가장 가까운 **카디널 사이클 하나**(Fwd / Bwd / Left / Right)를 고르고, 남은 각도(`LocomotionAngle − 카디널 각`)만큼 **Orientation Warping** 으로 하체를 비틂 |
| ☐ | OW 노드는 `ABP_Vivian_Layers` 의 `LL_SkeletalControls` — **Stride Warping 앞** (순서: OW → SW → Foot IK) |
| ☐ | 템플릿 `Move` 상태: `bOrientationWarping` 에 따라 블렌드스페이스(OFF) / 카디널 + 레이어 입력 `LocomotionAngle`(ON) 선택 |

**비교** — 8방향 마당에서 대각선 · 뒷걸음 대각선. OFF 는 두 방향 애니메이션이 섞이며 다리가 꼬이거나 미끄러지고, ON 은 한 방향 사이클의 발 디딤이 유지된 채 하체만 돌아야 한다.

### P6. 정리 · 녹화 (반나절) ☐

| ☐ | 항목 |
|---|------|
| ☐ | 기능마다 OFF / ON 쌍둥이 녹화 (DM · SW · OW · Foot IK, 각 10~20초) |
| ☐ | 전부 켠 상태의 성능 — `stat anim` · Unreal Insights 의 애님 스레드 시간 |
| ☐ | 결과를 `docs/review/` 에 검토 문서로 (무엇이 보였나 · 값 튜닝 기록) |
| ☐ | (선택) 재생 속도 맞춤 + SW 조합, Graph 모드 SW, 피벗(Pivot) DM |

---

## 3. 레이어 안의 노드 순서 (A000020 과 합친 최종형)

```
LL_SkeletalControls (ABP_Vivian_Layers)
  Input Pose
    → Orientation Warping   (Alpha ← bUseOrientationWarping, Angle ← LocomotionAngle 나머지)
    → Stride Warping        (Alpha ← bUseStrideWarping,     Scale ← StrideScale)
    → Control Rig  CR_Vivian_FootIK   (Alpha ← FootIKAlpha)
  Output Pose
```

- Warping 둘은 **발 IK 본을 옮기고**, Control Rig 는 **그 본 위치 + 바닥 높이**로 다리를 푼다 ([A000020-plan](A000020_foot_ik_control_rig_plan.md) 결정 ④).
- Distance Matching 은 레이어가 아니라 **템플릿 상태기계 안**(재생 시간을 정하는 일)이다.

---

## 4. 만들 에셋 목록

| 에셋 | 위치 | 계획 |
|------|------|------|
| `F_JUN_AnimFeatures` | `000000_Common/Blueprint/` | P2 |
| `IMC_JUN_Debug` · `IA_Debug_*` (6개) | `000000_Common/Input/` · `Input/Action/` | P2 |
| `ABP_Vivian_Layers` | `000010_Vivian/Blueprint/` | A000020 P2 |
| `CR_Vivian_FootIK` | `000010_Vivian/Rig/` | A000020 P3 |
| `AS_Vivian_Loco_{Walk,Run}_{Start,Stop}_Fwd` | `000010_Vivian/Animation/Locomotion/` | P4 |
| `AS_Vivian_Loco_{Walk,Run}_{Bwd,Left,Right}` | `000010_Vivian/Animation/Locomotion/` | P5 |
| `BS_Vivian_Loco_Walk_Dir` (· `_Run_Dir`) | `000010_Vivian/Animation/Locomotion/` | P5 (OFF 판) |
| 압축 설정 에셋 (Uniform Indexable) | `000000_Common/Animation/` | P4 |

---

## 5. 위험 · 미확인 사항

| 위험 | 영향 | 대응 |
|------|------|------|
| 루트 본 없음 | DM 거리 커브 불가 · SW Graph 모드 불가 | A000010 P0 → `_v002`. SW 는 Manual 모드로 먼저 진행 가능 |
| 발 IK 본 없음 · 가상 본 미지원 | SW · OW 불가 | A000020 P1 B안 |
| 쌍둥이 궤적이 어긋남 | 나란히 비교가 흐려짐 | Rewind Debugger 녹화로 번갈아 보기 |
| 템플릿 상태기계가 커짐 (Start · Stop · 방향) | A000010 의 단순 구조가 복잡해짐 | 상태 Alias · 상태 안의 분기로 선을 줄이고, 바뀐 상태기계를 A000010 P3-4 그림에 반영 |
| 디버그 입력이 출시 빌드에 남음 | — | `IMC_JUN_Debug` 는 개발 빌드에서만 추가 |
| 이 계획서의 UE 동작 서술 중 에디터에서 직접 확인하지 않은 것 | — | P0 표의 확인 수준 참고. `unreal-mcp` 가 연결되면 MCP 로 점검 |

---

## 6. 참고

- Epic — [Distance Matching](https://dev.epicgames.com/documentation/en-us/unreal-engine/distance-matching-in-unreal-engine) (노드 · 플러그인 · 거리 커브 · Uniform Indexable 압축)
- Epic — [Pose Warping](https://dev.epicgames.com/documentation/en-us/unreal-engine/pose-warping-in-unreal-engine) (Stride · Orientation Warping, Graph / Manual 모드)
- Epic — [UAnimDistanceMatchingLibrary (API)](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationLocomotionLibraryRuntim-/UAnimDistanceMatchingLibrary)
- `JUN_Study/Graphics/005200` 커리큘럼 M2 (Distance Matching · Warping) · `005250` 캡슐 속도와 루트 속도
