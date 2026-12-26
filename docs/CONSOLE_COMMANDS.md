---
title: 콘솔 커맨드 색인 — Project_JUN 문서에 나온 커맨드
aliases: [CONSOLE_COMMANDS, 콘솔 커맨드, 콘솔 명령, console commands, cvar]
tags: [unreal, console, debug, index]
created: 2026-12-21
updated: 2026-12-27
---

# 콘솔 커맨드 색인 — Project_JUN 문서에 나온 커맨드

`docs/` 의 계획서 · 리뷰 · 작업 일지에 나온 **언리얼 콘솔 커맨드 · 콘솔 변수**를 한곳에 모은다.
어떤 커맨드를 어디에 왜 썼는지 찾을 때 이 표부터 본다. 커맨드 자체의 원리는 각 문서와 `JUN_Study` 에 둔다.

**갱신 규칙** — `docs/` 문서에 콘솔 커맨드를 새로 적는 커밋에서 이 표도 함께 고친다(작업 일지와 같은 방식).
- 표에 있는 커맨드면 **언급된 문서** 칸에 링크만 더한다.
- 처음 나오는 커맨드면 행을 하나 더하고, 맨 아래 **갱신 기록**에 한 줄 적는다.
- 이름은 문서에 쓴 그대로가 아니라 **엔진 소스의 대소문자**로 적는다(콘솔은 대소문자를 가리지 않는다).

> [!info] 콘솔 여는 법
> PIE · Development 빌드에서 `~` 키. **Shipping 빌드에는 콘솔이 없다.**
> 아래 표의 "빌드" 칸이 **디버그 전용**인 것은 엔진이 `ENABLE_ANIM_DEBUG` 일 때만 만드는 변수라 Shipping 에서는 없다.

---

## 1. 애니메이션 디버그

| 커맨드 | 용도 | 값 | 빌드 | 언급된 문서 |
|--------|------|----|------|-------------|
| `ShowFlag.Bones` | 플레이 중 본을 메시 위에 겹쳐 그린다. 화면의 **모든** 스켈레탈 메시에 나오고 색은 메시마다 다르다. 켜져 있는 동안 Temporal AA · 모션 블러 · 블룸이 꺼진다. `0` 은 "강제로 끔" 이라 끌 때는 `2` 를 쓴다 | `1` 켬 · `2` 끔 (기본 2) | Development 까지 | [WORKLOG](WORKLOG.md) 2026-12-27 (`JUN Debug Commands` 툴의 `Show Bones`) |
| `a.DebugDrawSimpleBones` | 위 `ShowFlag.Bones` 의 본을 가는 선으로 그린다. Vivian 처럼 본이 많을 때(432개) 잘 보인다 | `1` 켬 · `0` 끔 (기본 0) | Development 까지 | [WORKLOG](WORKLOG.md) 2026-12-27 (`Bones as Lines`) |
| `a.DebugDrawBoneAxes` | 위 `ShowFlag.Bones` 의 본마다 축을 그린다 (빨강 X · 초록 Y · 파랑 Z) | `1` 켬 · `0` 끔 (기본 0) | Development 까지 | [WORKLOG](WORKLOG.md) 2026-12-27 (`Bone Axes`) |
| `ShowFlag.Bounds` | 메시의 바운드를 그린다 — 파랑 = 월드 축 상자, 빨강 = 로컬 상자, 노랑 = 구. PIE 에서는 **모든** 메시, 에디터 뷰포트에서는 선택한 액터에만 나온다. 충돌 모양이 아니다. 끌 때는 `2` 를 쓴다 | `1` 켬 · `2` 끔 (기본 2) | Development 까지 | [WORKLOG](WORKLOG.md) 2026-12-27 (`JUN Debug Commands` 툴의 `Show Bounds`) |
| `a.AnimNode.StrideWarping.Debug` | Stride Warping 노드의 디버그 그림을 켠다 — 보폭 방향 화살표와 `Stride Scale` 숫자. 화살표가 캐릭터 옆을 향하면 `Stride Direction` 이 틀린 것 | `1` 켬 · `0` 끔 (기본 0) | 디버그 전용 | [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.4 디버그 표 · P3 풀이 F<br>[B000220-review](review/B000220_warping_compare_p3_r1.md)<br>[WORKLOG](WORKLOG.md) 2026-12-21 |
| `a.AnimNode.OrientationWarping.Debug` | Orientation Warping 노드의 디버그 그림을 켠다 | `1` 켬 · `0` 끔 (기본 0) | 디버그 전용 | [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.4 디버그 표 |
| `a.AnimNode.FootPlacement.Debug` | Foot Placement 노드의 디버그 그림을 켠다 — 발이 딛은(고정된) 상태인지 볼 때 | `1` 켬 · `0` 끔 (기본 0) | 디버그 전용 | [A000070-plan](plan/A000070_stop_transition_foot_lock_plan.md) P4 확인 |
| `a.AnimNode.FootPlacement.Enable.Lock` | Foot Placement 의 **발 고정만** 끈다(지면 맞춤은 남는다). **모든 캐릭터**에 적용되므로 쌍둥이 비교에는 쓰지 않는다 | `1` 켬 · `0` 끔 (기본 1) | 디버그 전용 | [A000070-plan](plan/A000070_stop_transition_foot_lock_plan.md) P4 확인 |
| `a.AnimNode.ControlRig.Debug` | 애님 블푸의 Control Rig 노드가 만든 디버그 선(`Draw Line` 등)을 게임 월드에 그린다. 아래 `ControlRig.EnableDrawInterfaceInGame` 과 **둘 다** 켜야 PIE 에서 보인다 | `1` 켬 (기본 0) | 디버그 전용 | [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P3 풀이 B (트레이스 + 디버그 선)<br>[WORKLOG](WORKLOG.md) 2026-12-20 |
| `ControlRig.EnableDrawInterfaceInGame` | PIE · 게임 중에도 Control Rig 이 디버그 선을 만들게 한다. 리그 변수 `bDebugDraw` 와 위 `a.AnimNode.ControlRig.Debug` 가 함께 필요 | `1` 켬 (기본 0) | — | [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P3 풀이 B (트레이스 + 디버그 선)<br>[WORKLOG](WORKLOG.md) 2026-12-20 |
| `p.VisualizeMovement` | 캐릭터 무브먼트의 상태를 캡슐 위에 그린다 — **초록 화살표 = `Velocity`**(길이 = 속도 cm/초), 노란 화살표 = 가속도(입력 방향), 글자로 위치 · 속도 · `MaxSpeed` · `MovementMode` · 점프 상태. 캐릭터마다 그려서 쌍둥이 둘 다 나온다 | `1` 켬 · `0` 끔 (기본 0) | 디버그 전용 (Shipping · Test 빌드에서 그리지 않는다) | [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.4 풀이 "벡터 디버그 세팅" 층 1<br>[WORKLOG](WORKLOG.md) 2026-12-21<br>[A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N6 급회전 확인 |
| `ShowDebug Animation` | 화면에 애님 인스턴스 정보를 글자로 띄운다 — 재생 중인 상태 · 애니메이션 · 가중치. Thread Safe 경고 확인에도 썼다 | 다시 입력하면 꺼짐 | Development 까지 | [A000010-plan](plan/A000010_template_anim_blueprint_plan.md) P6 검증 표 "스레드"<br>[B000010-plan](plan/B000010_windows_packaging_build_plan.md) "알아 둘 조작"<br>[B000120-review](review/B000120_jump_restart_foot_ik_blend_r1.md) (글자가 화면에 안 나왔다는 기록)<br>[A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N6 상태 전이 확인 |

## 2. 시간 · 재생

| 커맨드 | 용도 | 값 | 빌드 | 언급된 문서 |
|--------|------|----|------|-------------|
| `slomo` | 게임 시간을 느리게(빠르게) 돌린다. 점프 · 착지처럼 짧은 순간의 포즈와 값을 읽을 때 | `0.01` = 100배 느리게 · `1` = 원래대로 | Development 까지 | [B000120-review](review/B000120_jump_restart_foot_ik_blend_r1.md) PIE 실험<br>[WORKLOG](WORKLOG.md) 2026-12-18 (점프 · 발 IK 블렌드 실험 3건)<br>[A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N0 · N6 녹화 |

## 3. 성능 측정

| 커맨드 | 용도 | 값 | 빌드 | 언급된 문서 |
|--------|------|----|------|-------------|
| `stat anim` | 애니메이션 비용(애님 그래프 · 레이어 · Control Rig 등)을 화면에 숫자로 | 다시 입력하면 꺼짐 | Development 까지 | [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P5 검증 표 "성능"<br>[A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) P6 "전부 켠 상태의 성능"<br>[A000040-plan](plan/A000040_vivian_physics_ambient_overlay_plan.md) F7 최종 확인 표 |
| `stat fps` | 프레임 수(FPS)를 화면에. 패키징한 빌드에서 콘솔이 열리는지 확인하는 용도로도 썼다 | 다시 입력하면 꺼짐 | Development 까지 | [B000010-plan](plan/B000010_windows_packaging_build_plan.md) K4 실행 · 확인 표 |

## 4. 화면 · 해상도

| 커맨드 | 용도 | 값 | 빌드 | 언급된 문서 |
|--------|------|----|------|-------------|
| `r.SetRes` | 창 크기 · 창 모드를 바로 바꾼다. **임시 확인용** — 빌드에서 크기를 고르는 장치는 B000020-plan 의 `.bat` · 키 · 첫 실행 기본값 | `1280x720w` (`w` = 창, `f` = 전체 화면) | Development 까지 (Shipping 은 콘솔이 없어 못 쓴다) | [B000010-plan](plan/B000010_windows_packaging_build_plan.md) "알아 둘 조작"<br>[B000020-plan](plan/B000020_window_size_presets_plan.md) 0장 방법 비교 표 D<br>[WORKLOG](WORKLOG.md) 2026-12-16 |
| `r.ScreenPercentage` | 렌더링 해상도 배율. 창은 큰데 화면이 흐릴 때 100 인지 확인 | `100` = 창 크기 그대로 | — | [B000020-plan](plan/B000020_window_size_presets_plan.md) 4장 문제 해결 표 |

---

## 5. 문서에는 아직 없지만 같은 계열 — 참고

엔진 소스에 함께 정의된 변수다. 쓰게 되면 위 표로 옮기고 문서 링크를 단다.

| 커맨드 | 하는 일 (엔진 설명 그대로 옮김) |
|--------|------|
| `a.AnimNode.StrideWarping.Enable` | Stride Warping 을 전역으로 켜고 끈다 (기본 1). 노드 Alpha 와 별개로 **모든 캐릭터**에 적용된다 — 쌍둥이 비교에는 쓰지 않는다 |
| `a.AnimNode.StrideWarping.Verbose` | Stride Warping 의 그래프 디버그 정보를 자세히 |
| `a.AnimNode.OrientationWarping.Enable` | Orientation Warping 을 전역으로 켜고 끈다 |
| `a.AnimNode.OrientationWarping.Verbose` | Orientation Warping 의 디버그 정보를 자세히 |

> **확인 수준** — 1장 · 5장의 `a.AnimNode.*` 와 `ControlRig.EnableDrawInterfaceInGame` 은 UE 5.8 엔진 소스에서 이름 · 기본값 · `ENABLE_ANIM_DEBUG` 조건을 확인했다(2026-12-21, `AnimNode_StrideWarping.cpp` · `AnimNode_OrientationWarping.cpp` · `AnimNode_ControlRigBase.cpp` · `ControlRig.cpp`).
> `p.VisualizeMovement` 는 `CharacterMovementComponent.cpp` 에서 그리는 내용과 `!(UE_BUILD_SHIPPING || UE_BUILD_TEST)` 조건을 확인했다(2026-12-21).
> 나머지(`ShowDebug` · `slomo` · `stat` · `r.*`)는 엔진 기본 커맨드라 소스를 따로 보지 않았다. "빌드" 칸은 콘솔이 Shipping 에 없다는 사실에서 적은 것이다.

---

## 갱신 기록

최신 날짜가 위. 커맨드 행을 **새로 더한** 날만 적는다(언급 문서 링크만 늘린 것은 적지 않는다).

| 날짜 | 더한 커맨드 | 계기 |
|------|-------------|------|
| 2026-12-27 | `ShowFlag.Bounds` (1장) | 메시의 바운딩 박스 보기 — UE 5.8 `PrimitiveSceneProxy.cpp` 의 `RenderBounds` 로 확인 |
| 2026-12-27 | `ShowFlag.Bones` · `a.DebugDrawSimpleBones` · `a.DebugDrawBoneAxes` (1장) | 플레이 중 Vivian 의 본 보기 — UE 5.8 `ShowFlags.cpp` · `SkeletalMeshSceneProxy.cpp` 와 PIE 화면으로 확인 |
| 2026-12-22 | `a.AnimNode.FootPlacement.Debug` · `a.AnimNode.FootPlacement.Enable.Lock` (1장) | A000070-plan P4 "발 고정" — UE 5.8 `AnimNode_FootPlacement.cpp` 에서 이름 · 기본값 확인 |
| 2026-12-21 | `p.VisualizeMovement` (1장) | A000030-plan 1.4 풀이 "벡터 디버그 세팅" — `Velocity` 를 화살표로 보는 엔진 기본 도구 |
| 2026-12-21 | 처음 만듦 — 1 ~ 4장의 10개, 5장 참고 4개 | 사용자 요청. 기존 `docs/` 전체에서 커맨드를 찾아 모았다 |
