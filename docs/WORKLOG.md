---
title: 작업 일지 (WORKLOG) — Project_JUN
aliases: [WORKLOG, 작업일지, devlog, Project_JUN 작업일지]
tags: [worklog, unreal, project-jun]
updated: 2026-12-28
---

# 작업 일지 (WORKLOG) — Project_JUN

git 커밋 기록을 근거로 하루 작업을 요약한다. 최신 날짜가 위.
마야 툴 일지는 `Maya_Python/JUN_All/docs/WORKLOG.md`, 언리얼 툴 일지는 `JUN_UE/Docs/WORKLOG.md` 에 따로 있다.

**이 파일은 현재 월을 담는다.** 월이 바뀌면 지난 달을 `docs/worklog/YYYY-MM.md` 로 내린다 —
파일 자체는 늘 이 경로에 있으므로 이 문서를 가리키는 링크는 깨지지 않는다.
절차는 마야 저장소의 `JUN_All/docs/worklog/README.md` 와 같다 (본문은 그대로 옮기고, 상대 링크에만 `../` 를 붙인다).

> [!info] 보기
> Obsidian 에서 `docs` 를 vault(또는 폴더)로 열면 속성/태그/링크가 동작한다.
> 굵게/링크가 별표째 보이면 소스 모드이므로 `Ctrl+E` 로 읽기/라이브 프리뷰 전환.

> [!warning] 언리얼 에셋 푸시 규칙
> `.uasset` · `.umap` (Git LFS 대상)은 **"언리얼 에셋 푸시해"** 처럼 에셋을 콕 집어 요청할 때만 푸시한다.
> 단순한 "푸시해" 는 에셋을 뺀 나머지만 올린다 — 로컬 `main` 에 미푸시 에셋 커밋(`e4d7c16`)이 있어서,
> 에셋 없는 변경은 `origin/main` 기반 임시 브랜치로 푸시한 뒤 로컬 `main` 에 병합한다.

---

## 2026-12-28

> [!summary] **B000290 반영 확인, 몽타주 `Blend In` · `Blend Out` 설명 추가** `#review` `#montage`
- 요청: B000290 의 반영 결과 표를 갱신하고, `Blend In` · `Blend Out` 수치에 대한 답변을 문서로 정리.
- 확인: ① ~ ④ 와 노드 정리가 모두 반영됐다. 에디터의 그래프 · 몽타주 값을 읽어 확인했고 PIE 는 돌리지 않았다.
- 한 일: [B000290-review](review/B000290_neutral_turn_n5_r2.md) · [B000280-review](review/B000280_neutral_turn_n5_r1.md) 완료. [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N5 에 1-3) 을 더했다. 값을 키우면 몽타주만 보이는 구간이 줄어드는 이유와 `End Time` 과의 관계를 적고, UE 5.8 소스로 확인했다. 에셋은 고치지 않았다.

## 2026-12-27

> [!summary] **A000080 N5 급회전 피드백 2회차 B000290** `#review` `#montage` `#blueprint`
- 요청: `A` · `D` 로 이동 중 +X 를 보면 회전이 안 나오고 +Y 를 보면 나온다. 사실인지 확인하고 해결 방법까지 담아 N6 앞까지의 작업을 리뷰 문서로.
- 진단: 사실이다. 누른 방향의 `Multiply` 두 개가 아직 벡터 × 벡터라, +X 를 보면 오른쪽 방향 (0, 1, 0) 에 (1, 0, 0) 이 곱해져 0 이 된다. B000280 의 ① 과 같은 원인이고 `W` · `S` 도 같다. 섹션 연결은 끊겼고 7) 의 점프 연결도 맞다.
- 한 일: [B000290-review](review/B000290_neutral_turn_n5_r2.md), [B000280-review](review/B000280_neutral_turn_n5_r1.md) 의 반영 결과. 저장 안 한 변경이 있어 PIE 는 돌리지 않았다. 에셋은 고치지 않았다.

> [!summary] **A000080 N5 급회전 1) ~ 6) 피드백 B000280** `#review` `#montage` `#blueprint`
- 요청: N5 의 7) 전까지 작업했으니 리뷰 문서로.
- 진단: 뼈대(몽타주 · 변수 · 함수 2개 · `Act_Turn`)는 맞다. 급한 것 둘 — 누른 방향의 `Multiply` 가 벡터 × 벡터라 카메라가 +X 를 보면 급회전이 안 나온다. 섹션 연결을 안 끊어 한 번 돌면 남은 회전까지 이어진다(뛰기에서 약 7.5초). PIE 로 확인.
- 한 일: [B000280-review](review/B000280_neutral_turn_n5_r1.md). 핀 타입은 계획의 빈틈이라 [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N5 의 6) 도 고쳤다. [B000260-review](review/B000260_neutral_start_n4_r2.md) 는 커브 압축 반영을 확인해 완료로 바꿨다. 에셋은 고치지 않았다.

> [!summary] **Distance Matching 이해 점검 B000270** `#review` `#distance-matching` `#concept`
- 요청: N5 전까지 작업하며 이해한 Distance Matching 을 설명할 테니 맞는 곳 · 틀린 곳을 짚어 문서로.
- 맞은 것: 정지 거리 예측, 클립 고르기, `Start` 를 처음부터 재생.
- 고친 것: 속도가 아니라 거리를 맞춘다. 구간을 정하는 것이 아니라 `On Update` 가 매 프레임 시각을 고른다. 1.25 · 0.70 은 미리 적은 고정값, 1.00 · 0.97 은 재생 시간이 아니라 클립 안의 위치다.
- 한 일: [B000270-review](review/B000270_distance_matching_understanding_r1.md). 실제 그래프 · 클립 커브 · UE 5.8 소스와 대조했다. 에셋은 고치지 않았다.
- 이어서 (질문 "시작 시각을 고정했는데 왜 `RunBraking` 에 따라 바뀌나"): 첫 프레임에 `On Update` 가 고정값을 덮어쓰고 그 뒤에 자세를 뽑는다. 2.3 에 순서와 감속 2000 · 1000 의 비교를 더했다.
- 이어서 (질문 "양수를 꽂았는데 커브의 음수를 찾나"): `Distance Match to Target` 이 안에서 부호를 뒤집는다(`-DistanceToTarget`). 2.3 과 [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N3 의 노드 표에 적었다.
- 이어서 (질문 "섹션을 둔다는 게 무슨 뜻이고 어떻게 하나"): A000080 N5 의 1) 에 섹션의 뜻, 두는 순서, 섹션마다 둘 시각을 더했다.
- 이어서 (N5 변수의 카테고리 정리): 다섯 개 모두 `Movement|Turn`. 기존 변수의 카테고리를 읽어 같은 기준(기능별)으로 정했다. A000080 N5 의 2).
- 이어서 (질문 "`GetTurnSection` 을 왜 Pure 로 했나"): 체크박스의 역할 · 켠 이유 · 조심할 것을 A000080 N5 의 3-1) 로 더했다.
- 이어서 (질문 "`WorldDirection` 의 정체가 뭐고 상수인가"): 누른 방향을 월드 기준으로 나타낸 입력이고 매번 다시 계산된다. 좌우를 고를 때 필요한 이유와 정확히 180도일 때의 동작을 A000080 N5 의 3-2) 로 더했다.
- 이어서 (함수 3개의 카테고리): `CanTurn` · `GetTurnSection` 은 `Movement|Turn`, `UpdateFeatureLabel` 은 `Debug`. 변수까지 묶은 기준을 [A000010-convention](conventions/A000010_unreal_naming_convention.md) 2.7 로 더했다.

> [!summary] **걷기 180도 회전 4개 리타깃, A000080 N5 를 걷기 · 뛰기 급회전으로** `#retarget` `#locomotion` `#montage`
- 요청: 걷다가 180도 도는 모션이 있는지 확인 → 리타깃하고 N5 도 맞춰 갱신.
- 한 일: `M_Neutral_Walk_Turn_{L,R}_180_{L,R}foot` 을 `AS_Vivian_Loco_Neutral_Walk_Turn_{Left,Right}_180_{L,R}` 로 출력. 루트 회전 180도 · 이동 경로가 원본과 같고 발목 · 발가락 오차 0. `Enable Root Motion` · `Force Root Lock` 켜짐. 에셋(`.uasset`)은 `Content/` 가 git 제외라 커밋되지 않는다.
- N5: 몽타주 하나에 섹션 8개. 걷기 · 뛰기는 지금 속도(300)로 가른다. 실제 `IA_Move` 그래프에 맞춰 노드 · 핀 단위로 다시 썼다. 자르는 시각은 새 클립에서 쟀다. [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md)
- 확인하지 못한 것: 화면으로 보지 않았다. N5 의 블루프린트는 아직 만들지 않았으므로 PIE 로도 돌려 보지 않았다.

> [!summary] **A000080 N2 — `Curve Compression Settings` 설명 추가** `#distance-matching` `#curve-compression`
- 요청: `Curve Compression Settings` 세팅에 대한 설명을 문서에 추가.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N2 에 무엇인지 · 왜 바꾸는지 · 만드는 순서 · 확인법을 넣고, [B000260-review](review/B000260_neutral_start_n4_r2.md) 2.2 에서 연결했다. 메뉴 위치와 압축 방식은 UE 5.8 소스로 확인했다.

> [!summary] **A000080 N4 2회차 B000260 — B000250 전부 반영, 커브 압축이 빠져 있음** `#review` `#locomotion` `#distance-matching`
- 요청: B000250 대로 작업했으니 확인하고 빠진 것이 있는지.
- 확인: ① ~ ⑥ 전부 반영. PIE 에서 뛰기 출발이 약 0.70초 나오고 나갈 때 몸과 클립의 차이가 7cm 다. 출발 도중 점프 · `Shift` 전환 · 짧게 누르기도 의도대로다.
- 찾은 것: 출발 · 멈춤 클립 6개의 커브 압축이 `Uniform Indexable` 이 아니다. 엔진 경고문에 따르면 패키징한 게임에서 `Distance` 커브를 못 읽는다. B000250 때도 경고가 있었는데 짚지 못했다.
- 한 일: [B000260-review](review/B000260_neutral_start_n4_r2.md) 작성, [B000250-review](review/B000250_neutral_start_n4_r1.md) 완료, [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N2 의 압축 항목을 풀어 썼다. 에셋은 고치지 않았다.

> [!summary] **A000080 N4 점검 B000250 — 뛰기 출발이 바로 `Move` 로 넘어가는 원인** `#review` `#locomotion` `#distance-matching`
- 요청: N5 전까지 작업했으니 리뷰. `Shift` 를 누르고 출발하면 `Start` 에 잠깐만 있다가 `Move` 로 간다. 사실인지, 원인과 해결법.
- 확인: 사실이다. PIE 에서 1 ~ 2프레임만 머문다. 최고 속도 340 이면 1.40초, 360 이면 2프레임으로 기준값 350 에서 갈린다.
- 원인: `Start_OnBecomeRelevant` 가 `MaxSpeed` 대신 `GroundSpeed` 를 봐서 `bStartIsRun` 이 늘 false 다. 전이는 `Shift` 가 바뀐 것으로 알고 내보낸다.
- 함께 찾은 것: `Distance Curve Name` 이 비어 걷기 출발이 0.75배로만 재생되고, 나갈 때 몸이 클립보다 81cm 앞선다.
- 한 일: [B000250-review](review/B000250_neutral_start_n4_r1.md) 작성, [B000240-review](review/B000240_neutral_stop_n3_r1.md) 는 전부 반영 확인 후 완료, [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N4 의 확인 표에 두 증상을 더했다. 에셋은 고치지 않았다.

> [!summary] **머리가 카메라를 바라보기 계획서 A000110** `#plan` `#look-at` `#camera`
- 요청: `FollowCamera` 가 머리 앞 각도 범위 안에 있으면 카메라를 보게. 볼 때와 돌아올 때의 회전 속도를 따로 조절.
- 한 일: [A000110-plan](plan/A000110_head_look_at_camera_plan.md) (L1 ~ L4). 각도와 속도는 템플릿의 함수가, 목 · 머리 회전은 `ABP_Vivian_Layers` 의 노드 두 개가 맡는다.
- 잰 것: `Head` 본의 축이 비스듬해 `Look At` 의 기본 축을 못 쓴다. 기준 포즈로 얼굴 앞 축을 구했다. Idle 은 가슴이 오른쪽으로 약 23도 틀어져 있어 왼쪽을 볼 때 목이 더 꼬인다.
- 에셋은 고치지 않았다.

> [!summary] **A000080 N4 — `Start` 상태 안의 함수를 노드 단위로 풀어 씀** `#locomotion` `#distance-matching`
- 요청: N4 4) 의 "할 일" 을 `Stop` 처럼 구체적으로.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N4 에 4-1) 설정 · 4-2) 함수(`Start_OnBecomeRelevant` · `Start_OnUpdate`)를 연결 순서까지 적었다.
- 보충: `MaxSpeed` 를 채우는 단계가 없어 2-2) 를 더했다. 겹치는 전이의 우선순위(`Start` → `Stop` 1 · `Start` → `Idle` 2 · `Stop` → `Move` 2)도 표에 넣었다.

> [!summary] **바운딩 박스 보기** — `JUN Debug Commands` 에 `Show Bounds` 버튼 `#debug` `#bounds`
- 요청: 바운딩 박스를 보이게 하는 토글 버튼.
- 한 일: 툴은 `JUN_UE` 의 A00510 v02.05. 여기서는 [CONSOLE_COMMANDS](CONSOLE_COMMANDS.md) 1장에 `ShowFlag.Bounds` 를 더했다.

> [!summary] **A000080 N4 — `Start` → `Move` 조건 풀이** `#locomotion` `#state-machine`
- 요청: `bStartIsRun` ≠ (`MaxSpeed` > 350) 이 왜 있는지 설명이 없으면 추가.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N4 에 3-1) 을 더했다. 출발하는 도중에 `Shift` 가 바뀌어 클립과 속도가 어긋난 경우를 잡는 조건이다.
- 찾은 것: 들어온 프레임에는 지난번 출발의 값이 남아 있어 두 번째 출발부터 `Start` 를 건너뛸 수 있다. `Current State Time` > 0 을 조건에 더했다 (엔진 소스로 확인, PIE 는 `Start` 를 만든 뒤).

> [!summary] **A000080 N4 2-1) `bHasStartAnim` 을 루프로 만드는 방법 추가** `#locomotion` `#animation-blueprint`
- 요청: `AND Boolean` 대신 루프로 만들었다. 정상인지 확인하고, 정상이면 그 방법도 문서에.
- 확인: 연결이 맞고, PIE 에서 칸을 비워 보면 하나라도 비었을 때만 false 가 된다. `bHasStopAnim` 에는 영향이 없다.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N4 의 2-1) 을 방법 A(루프) · 방법 B(`AND Boolean`)로 나눴다.

> [!summary] **플레이 중 Vivian 의 본 보기** — `JUN Debug Commands` 에 버튼 3개 `#debug` `#bones`
- 요청: 플레이하면서 아바타의 본을 켜고 끄는 버튼.
- 한 일: 툴은 `JUN_UE` 의 A00510 v02.04. 여기서는 [CONSOLE_COMMANDS](CONSOLE_COMMANDS.md) 1장에 `ShowFlag.Bones` · `a.DebugDrawSimpleBones` · `a.DebugDrawBoneAxes` 를 더했다.
- 확인: `LVL_JUN_AnimTest` PIE 에서 `Vivian_Play` · `Vivian_Mirror` 에 서로 다른 색으로 나온다.

## 2026-12-26

> [!summary] **A000080 N3 점검 B000240 — `Stop` 에 들어가지 않는 원인** `#review` `#locomotion` `#unreal-mcp`
- 요청: N4 전까지 만들고 움직여 보니 `Stop` 에 들어가지 않는 것 같다. 진단하고 리뷰 문서로.
- 원인: `Move` → `Idle` 과 `Move` → `Stop` 의 `Priority Order` 가 둘 다 1. 키를 뗀 순간 두 조건이 함께 참이고 `Idle` 이 먼저 잡힌다 (PIE 에서 확인). 함수 · 클립 · 조건 · 별칭은 맞다.
- 한 일: [B000240-review](review/B000240_neutral_stop_n3_r1.md) 작성, [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N3 의 3) 에 우선순위 넣는 법을 보충.
- 사고: 진단 스크립트가 에디터를 크래시시켰다. 상태 이름을 읽는 함수에 상태기계가 아닌 노드 번호를 넣은 탓이다. 템플릿은 크래시 전과 같았고, 재발 방지를 메모리에 적었다.

> [!summary] **A000080 N3 의 4-2) — 시작 시각 0.70 · 1.25 의 뜻 보충** `#plan` `#locomotion`
- 요청: 두 값이 재생 배율로 읽힌다. 왜 그 값인지.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) 에 배율이 아니라 클립 안의 위치(초)라는 것과, 캡슐의 정지 거리와 `Distance` 커브 값을 비교한 표를 더했다.

> [!summary] **A000080 N3 의 4-2) — `Stop` 의 두 함수를 노드 단위로 풀어 쓰기** `#plan` `#locomotion` `#distance-matching`
- 요청: 표의 "할 일" 이 `Create Binding` 으로 만든 함수 안에서 할 작업이 맞는지, 그리고 더 자세한 설명.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) 의 4-2) 를 함수 만들기 → 클립 고르기 → 시각 옮기기 → `bInTransitionAnim` 되돌리기 → 확인 순서로 다시 썼다. 시작 시각은 스위치와 상관없이 늘 넣도록 단순하게 바꿨다. 노드와 핀은 UE 5.8 소스로 확인했고 PIE 는 안 해 봤다.

> [!summary] **A000080 N3 의 4) — Sequence Evaluator 설정을 절로 풀어 쓰기** `#plan` `#locomotion`
- 요청: "`Explicit Time` 은 `Always Dynamic`" 이 핀을 `Dynamic Value` 로 바꾸라는 뜻인지.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) 에 4-1) 을 더했다. 메뉴의 실제 이름은 `Dynamic Value` 다 (UE 5.8 소스). 빠져 있던 `Sequence` 의 `Dynamic Value` 와 `Should Loop` 끄기도 넣었다. [A000070-plan](plan/A000070_stop_transition_foot_lock_plan.md) 의 같은 표현도 고쳤다.

> [!summary] **A000080 N3 의 3-2) — 별칭 `Grounded` 에 `Stop` 을 넣는 이유와 방법** `#plan` `#locomotion`
- 요청: "빠뜨리면 멈추는 중에 점프가 안 된다" 가 이해되지 않는다.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) 에 별칭의 뜻 · 빠뜨렸을 때 보이는 것 · 체크하는 법을 절로 더했다. "점프가 안 된다" 는 부정확해서 "점프 **동작이** 나오지 않는다" 로 고쳤다.

> [!summary] **A000080 N3 의 2-2) — `bHasStopAnim` 검사를 `For Each Loop` 로** `#plan` `#locomotion`
- 요청: 멈춤 클립 네 칸을 루프로 검사하고 싶다. 템플릿도 그렇게 만드는 중이다.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N3 의 2-2) 를 `Make Array` → `For Each Loop` → `Branch` 로 다시 쓰고 자주 하는 실수를 더했다. N4 의 `bHasStartAnim` 은 루프의 `Completed` 에 잇는다.
- 에디터에서 본 것: `ABP_Vivian` 의 `Anim_WalkStop_L` · `Anim_WalkStop_R` 에 `Walk_Start` 클립이 들어 있다. 빈 칸 검사로는 걸리지 않아 계획서에 주의를 적었다.

> [!summary] **A000080 — `bHasStopAnim` · `bHasStartAnim` 채우는 단계 추가** `#plan` `#locomotion`
- 요청: 두 변수를 채우는 단계를 추가. 계획서에 변수만 있고 값을 넣는 법이 없어, 그대로 만들면 `Stop` · `Start` 에 들어가지 않는다.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N3 의 2-2) 와 N4 의 2-1). 클립 칸은 게임 중에 바뀌지 않으므로 `Event Blueprint Initialize Animation` 에서 한 번만 계산한다.

> [!summary] **A000080 N3 의 2) — `PredictedStopDistance` 풀어 쓰기** `#plan` `#distance-matching`
- 요청: 한 줄로만 적혀 있어 무엇을 해야 할지, 이 변수가 무엇인지 알 수 없다.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N3 의 2) 를 뜻 → 노드 → 만들기 → 확인 순서로 다시 썼다. 핀은 UE 5.8 소스로 확인했다.

> [!summary] **A000080 — `Stop` · `Start` 에서 나가는 전이를 `Inertialization` 으로, `Always Reset on Entry` 설명** `#plan` `#locomotion`
- 요청: 나가는 전이를 모두 고치고 체크박스 설명도 기록.
- 이유: 두 상태는 `On Become Relevant` 에서 클립을 고르는데, 보통 블렌드로 나가는 도중 다시 들어오면 이 함수가 불리지 않는다 (UE 5.8 소스로 확인, PIE 는 안 해 봄).
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N3 · N4 의 전이 5개 수정, N3 의 3-1) 추가, N1 에 짧은 정의. 원리는 `JUN_Study` 의 `Graphics/005206` 4.4.

> [!summary] **`Braking Deceleration Walking` 용어 설명 기록** `#plan` `#locomotion`
- 요청: 이 용어의 설명을 알맞은 문서에 기록.
- 판단: 원리라서 본문은 `JUN_Study` 의 `Graphics/005267` 4.1 에 두고, [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N1 에는 짧은 정의와 위치만 적었다.

> [!summary] **A000080 N3 에 Distance Matching 스위치 읽는 단계 추가** `#plan` `#distance-matching`
- 요청: `bDistanceMatching` 을 템플릿으로 읽어 오는 단계를 N3 에 추가.
- 이유: 계획서가 이 스위치를 조건으로 쓰면서 캐릭터에서 가져오는 법을 빠뜨렸다. 그대로 만들면 스위치를 바꿔도 반응이 없다.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) N3 의 2-1). 템플릿 변수 `bUseDistanceMatching` 을 만들어 Thread Safe Update 에서 채우고, N3 · N4 의 조건을 이 변수로 바꿨다. 에셋은 고치지 않았다.

> [!summary] **휠 줌 Z3 의 1) 점검 B000230** `#review` `#camera`
- 요청: `BeginPlay` 의 `Set ZoomTarget` 을 맞게 했는지.
- 결과: 맞다. 다만 변수 `ZoomMin` 의 이름 끝에 탭 문자가 들어가 있어 다시 입력해야 한다(표에서 복사할 때 들어온 것으로 보인다).
- 한 일: [B000230-review](review/B000230_camera_zoom_z3_r1.md). 헷갈리게 적힌 A000090 Z3 의 1) 을 실행 선과 값 선으로 나눠 고쳤다.
- 이어서 (사용자 지정): 앞으로 그래프 연결은 실행 선과 값 선을 나누고 핀 이름까지 적는다. 메모리에 저장하고 A000080 · A000090 · A000100 에 남은 `←` 표기를 고쳤다.
- 이어서 (사용자 질문 "`TL_Zoom` 이 뭔지 모르겠다"): A000090 Z3 에서 Timeline 만들기를 `IA_Zoom` 이벤트 앞으로 옮기고 핀 설명을 더했다.
- 이어서 (사용자 지정): 처음 나오는 것은 만드는 법을 먼저 적거나 설명한 곳에 링크를 단다. 메모리에 저장하고, A000090 의 `Ease` 를 쓰기 전으로 옮기고 A000100 의 `TL_Zoom` 에 링크를 달았다.

> [!summary] **여러 카메라 · 숫자 키 교체 계획서 A000100** `#plan` `#camera` `#enhanced-input`
- 요청: `BP_JUN_CharacterBase` 에 카메라를 n 개 두고 숫자 키로 교체. 위치는 자식 블루프린트마다 조절.
- 판단: 스프링 암 + 카메라를 쌍으로 두고 하나만 Active. 자식별 위치는 상속 컴포넌트 값 덮어쓰기(기본 기능)로 된다. Input Action 은 하나이고 키마다 `Scalar` 로 번호를 넣는다.
- 알게 된 것: 같은 액터 안의 카메라끼리는 `Set View Target with Blend` 가 섞지 않는다. 스프링 암은 안 보여도 매 프레임 충돌 검사를 하므로 안 쓰는 것은 틱을 끈다.
- 한 일: [A000100-plan](plan/A000100_multi_camera_switch_plan.md) (V1 ~ V6). 키가 겹치는 A000030 1.2 와, `CameraBoom` 을 쓰는 A000090 에 안내를 넣었다. 에셋은 고치지 않았다.
- 확인하지 못한 것: PIE 로 돌려 보지 않았다.

> [!summary] **마우스 휠 카메라 확대 · 축소 계획서 A000090** `#plan` `#camera` `#enhanced-input`
- 요청: 이동 중에 마우스 휠로 보고 있는 장면을 확대 · 축소하는 기능의 작업 계획서.
- 판단: 화각이 아니라 `CameraBoom` 의 `Target Arm Length` 를 바꾼다. 한 칸마다 같은 비율(1.15), 부드러움은 `Event Tick` 대신 Timeline 0.2초. 카메라가 있는 부모 `BP_JUN_CharacterBase` 에 만든다.
- 알게 된 것: `CameraBoom` 의 높이(바닥에서 142cm)가 Vivian 의 머리 본(139cm)과 거의 같아 확대하면 얼굴로 다가간다. 높이 보정이 필요 없다.
- 한 일: [A000090-plan](plan/A000090_camera_wheel_zoom_plan.md) (Z1 ~ Z4). 에셋은 고치지 않았다.
- 확인하지 못한 것: PIE 로 돌려 보지 않았다. 가장 가까운 거리 120 에서 머리카락이 걸리는지는 Z4 에서 본다.

## 2026-12-25

> [!summary] **출발 · 멈춤 · 급회전 연결 계획서 A000080** `#plan` `#locomotion` `#distance-matching` `#root-motion`
- 요청: 급회전뿐 아니라 리타깃한 Start · Stop 모션까지 연결하는 법에 대한 계획서.
- 판단: 출발 · 멈춤은 템플릿 상태기계(Distance Matching), 급회전은 섹션 4개짜리 몽타주(루트모션). 몽타주 루트모션 중에는 엔진이 캡슐 자동 회전을 건너뛰어 회전이 겹치지 않는다. Idle · 걷기 · 뛰기도 `Neutral` 로 함께 바꾼다.
- 알게 된 것: Stop · Turn 의 `_L` / `_R` 은 **감속이 시작될 때 공중에 있는 발**이라 `FootSpeed_*` 커브(Neutral 클립에 이미 있음)로 고른다. 뛰기 감속 2000 은 클립과 이미 맞는다. `WalkBraking` 이 `BeginPlay` 에서 설정되지 않아 `Shift` 를 누르기 전에는 적용되지 않는다.
- 한 일: [A000080-plan](plan/A000080_neutral_start_stop_turn_plan.md) (N0 ~ N6). A000070 의 P2 · P3 과 A000030 P4 의 Start 를 넘겨받았다고 표시. 콘솔 커맨드 색인에 링크 3개.
- 확인하지 못한 것: 계획대로 만들어 PIE 로 돌려 보지 않았다. 애님 그래프의 현재 전이 시간은 읽지 못했다.

> [!summary] **GASP `Neutral` 걷기 세트 6개를 Vivian 으로 리타깃** `#retarget` `#locomotion` `#naming`
- 요청: `UEFN_Mannequin` 의 Idle · Walk Loop / Start / Stop 6개를 `RTG_Mannequin_To_Vivian` 으로 리타깃할 때 경로 · 이름 추천 → 그 이름으로 확정, 규칙 문서에 추가하고 리타깃 · 이름 수정까지.
- 판단: `Neutral` 을 빼면 이미 쓰는 `AS_Vivian_Loco_Idle` · `AS_Vivian_Loco_Walk_Fwd` 와 이름이 같아진다. 스타일 토큰 `<Style>` 과 `Locomotion/<Style>/` 폴더로 한 벌씩 나눈다.
- 한 일: `000010_Vivian/Animation/Locomotion/Neutral/` 에 `AS_Vivian_Loco_Neutral_{Idle, Walk_Fwd, Walk_Start_Fwd_L, _R, Walk_Stop_Fwd_L, _R}` (Python 원격 실행, `IKRetargetBatchOperation`). [A000010-convention](conventions/A000010_unreal_naming_convention.md) 2.1 · 2.2, [A000020-convention](conventions/A000020_unreal_folder_structure.md) 트리.
- 확인: 길이 · 이동 거리가 원본과 맞다(걷기 4초에 808cm = 약 202cm/s, 기존 Vivian 걷기는 294). `Enable Root Motion` · `Force Root Lock` 켜짐. Stop 의 `_L` / `_R` 은 앞으로 딛는 발과 일치. 화면으로 보지는 않았다.
- 문제 → 해결: 첫 출력은 `ik_foot_l` · `ik_foot_r` 이 루트에 고정돼 발목과 최대 44cm 떨어졌다. 이어서 (사용자 "리타게터에서 발목을 따라가게") `RTG_Mannequin_To_Vivian` 맨 아래에 **`Pin Bones`** op 을 더하고(`Left_ankle` → `ik_foot_l`, `Right_ankle` → `ik_foot_r`, 전역 위치 · 회전 복사) 6개를 같은 이름으로 다시 출력했다. 프레임 위에서는 오차 0, 프레임 사이 보간 구간은 최대 0.24cm. 다른 본은 그대로다.
- 이어서: 사용자가 `Pin Bones` 에 발가락 두 쌍(`Left_toe` → `ToeTipIK_L`, `Right_toe` → `ToeTipIK_R`)을 더함 → 걷기 5개를 다시 출력. `ToeTipIK_*` 이 발가락에서 최대 56cm 떨어져 있던 것이 0 이 됐다. 이어서 `AS_Vivian_Loco_Neutral_Idle` 도 다시 출력해(17cm → 0) 6개가 모두 같은 설정이다.
- 이어서 (사용자 "run 도"): 같은 구성의 뛰기 5개 `AS_Vivian_Loco_Neutral_Run_{Fwd, Start_Fwd_L, _R, Stop_Fwd_L, _R}` 를 같은 폴더에 출력. 발목 · 발가락 오차 0, Stop 의 `_L` / `_R` 은 앞으로 딛는 발과 일치. 뛰기 속도 505cm/s(기존 Vivian 뛰기 578). Stop 클립은 425cm 를 가지만 앞 0.8초는 같은 속도로 달리는 구간이고 실제 감속은 끝의 짧은 구간이다.
- 이어서: `W → S` 처럼 갑자기 반대로 갈 때 쓸 클립을 찾음 → `M_Neutral_Run_Turn_{L,R}_180_{L,R}foot`(500 → 거의 0 → 500cm/s, 몸은 약 0.5초에 180도). `Run_Pivot_F_B` 는 루트가 돌지 않는 스트레이프용, `Run_Spin_F_B` 는 가던 방향으로 계속 가며 몸만 돈다.
- 한 일: 위 4개를 `AS_Vivian_Loco_Neutral_Run_Turn_{Left,Right}_180_{L,R}` 로 리타깃. 루트 회전 180도 · 이동 경로가 원본과 일치, 발목 · 발가락 오차 0. 애님 블푸 연결은 아직 — 캡슐의 자동 회전(Yaw 500 이면 180도에 0.36초)과 클립의 회전이 겹치지 않게 해야 한다.
- 참고: `RTG_Mannequin_To_Vivian` 의 디스크 저장본에는 Source IK Rig · 메시 지정이 빠져 있었다. 에디터에 있던 설정에 op 을 더해 저장했다.
- 남은 것: `Distance` 커브는 아직 없다. 에셋(`.uasset`)은 `Content/` 가 git 제외라 커밋되지 않는다.

## 2026-12-22

> [!summary] **피직스 에셋 이름 · 경로 규칙 — `DA_` · `Physics/` 폴더** `#convention` `#physics` `#kawaii-physics`
- 요청: A000040 의 피직스를 포스트 프로세스 애님 블푸(`Input Pose` → Kawaii Physics → Rigid Body → `Output Pose`)로 넣으려는 계획의 평가, Data Asset 의 이름 · 저장 경로 규칙.
- 한 일: [A000010-convention](conventions/A000010_unreal_naming_convention.md) 2.6 (`DA_<Owner>_Kawaii<Kind>_<Group>` · `PHY_<Avatar>_RigidBody` · `ABP_<Avatar>_PostProcess`), [A000020-convention](conventions/A000020_unreal_folder_structure.md) 트리에 `Physics/`.
- 평가에서 나온 것: `Rigid Body` 노드는 `Simulated` 몸체만 흔들어서 F1 정리 뒤의 `PHY_Vivian_v001` 로는 할 일이 없다 · 치마 15줄은 **노드 하나**에 넣어야 Bone Constraints 가 걸린다 · Kawaii Physics 1.22.1 에 UE 5.8 용 배포본이 있다.
- 이어서 (사용자 "반영해"): [A000040-plan](plan/A000040_vivian_physics_ambient_overlay_plan.md) 에 보완 6가지를 넣었다 — 그룹마다 Kawaii 노드 하나(30개+ → 7개), `Limits` Data Asset 3개, 치마는 노드 하나, `Rigid Body` 는 양 끝 고정 끈에만, `Teleport Rotation Threshold` 30, 튜닝은 A000070 P1 뒤.
- 이어서 (사용자 질문 "컨스트레인트용 Control Rig 도 포스트 프로세스 애님 블푸에?"): 그렇다, 피직스보다 **앞에**. A000040 에 **F2.5 부착** 단계, 두 규칙 문서에 `CR_Vivian_Attach`(`Rig/`) 추가.
- 이어서: 사용자가 `ABP_Vivian_PostProcess` 와 치마 Kawaii 노드(15줄을 노드 하나로)를 만듦. KWI creator 가 남긴 변수 `PS_base_0` · `LD_base_1` 의 이름을 `KPS_<Group>` · `KLD_<Group>` 으로 정해 A000010-convention 2.6 에 추가.

> [!summary] **멈춤 동작 계획서 A000070 — Stop 전이 + 발 고정** `#plan` `#locomotion` `#foot-locking`
- 요청: Stride Warping 은 당분간 멈추고, 멈출 때 idle 로 선형 보간되는 느낌을 GameAnimationSample 처럼(발이 딛고 버텼다가 살짝 떼어 idle 자리로) 바꾸고 싶다. 용어 · 공부 주제 · 작업 계획서 · 관련 문서 링크.
- 알게 된 것: 버텼다가 떼어 옮기는 발은 GASP 의 **Stop 클립 안에** 있고 `Foot Placement` 는 딛은 발을 붙들 뿐이다. 지금 `BP_Vivian` 은 뛰다가 0.11초 · 22cm 만에 서서 Stop 동작이 나올 자리가 없다. 노티파이 · 싱크 마커는 보조이고 접촉 정보는 커브로 쓴다.
- 한 일: [A000070-plan](plan/A000070_stop_transition_foot_lock_plan.md) (P1 정지 거리 → P2 클립 → P3 `Stop` 상태 → P4 발 고정 → P5 다듬기), `JUN_Study` 의 `Graphics/005267_stop_transition_foot_locking_plant_and_settle.md`. A000030 은 잠시 멈춤 표시, P4 의 Stop 은 A000070 으로 넘김. 콘솔 커맨드 색인 2개 추가.
- 확인하지 못한 것: 계획대로 만들어 PIE 로 돌려 보지는 않았다. `unreal-mcp` 가 연결되지 않아 애님 블푸 그래프의 현재 값도 못 읽었다.

## 2026-12-21

> [!summary] **A000030 1.4 풀이 — 벡터 디버그 세팅 (화살표로 `Velocity` 보기)** `#debug` `#anim-blueprint`
- 요청: 템플릿 스레드 세이프 함수의 `MovementComponent.Velocity` 를 플레이 중 화살표로 보고 싶다 → 벡터를 디버깅하는 편한 일반 세팅 → 1.4 에 추가.
- 한 일: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.4 에 "1.4 풀이 — 벡터 디버그 세팅" — 층 1 엔진 도구(`p.VisualizeMovement 1` · Visual Logger · Rewind Debugger), 층 2 `BPFL_JUN_Debug` → `DrawDebugVector`(화살표 + 이름 + 길이), 층 3 `BPC_JUN_DebugVectors`(Tick 은 켤 때만, `Post Update Work`, 키 `6` 으로 쌍둥이 함께). 1.2 키 표에 `6` `IA_Debug_ToggleVectors`.
- 판단: Draw Debug 는 게임 스레드 전용이라 스레드 세이프 함수 안에서 그리지 않는다(값만 Set). `VisLog Arrow` 는 `BlueprintThreadSafe` 라 예외. `AC_` 는 Animation Composite 접두사라 컴포넌트는 `BPC_` — [A000010-convention](conventions/A000010_unreal_naming_convention.md) 에 `BPFL_` · `BPC_` 를 더함.
- 근거: UE 5.8 소스 — `CharacterMovementComponent.cpp` `VisualizeMovement()`, `VisualLoggerKismetLibrary.h`, `KismetSystemLibrary.h`, `ActorComponent.h`. 에디터에서 만들어 보지 않았다. [CONSOLE_COMMANDS](CONSOLE_COMMANDS.md) 에 `p.VisualizeMovement` 추가.

> [!summary] **B000220 반영 확인 → 완료, A000030 P3 · A000020 스위치 연결 진행 표시** `#stride-warping` `#foot-ik` `#review`
- 요청: B000220 내용을 반영했으니 문서의 진행 체크박스 등을 갱신.
- 확인(`unreal-mcp`): `Set bIsFalling` → **`Set bUseFootIK`** ← Property Access → `Set FootIKAlpha`. Leg IK `Alpha Bool Blend` 0.15 / 0.15. `Move` 상태의 남은 `Get GroundSpeed` 삭제. 선택 항목 `Stride Scale Modifier` → `Interp Result` 도 켬.
- 한 일: [B000220-review](review/B000220_warping_compare_p3_r1.md) 반영 결과 4줄 ✅ → `완료`. [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) `status: 진행`, P3 표 ✅ 4 · ◐ 1(제목 ◐), 풀이 F 확인 표 2줄 ✅ · 발 IK 스위치 연결 완료 메모 · 확인 수준 보강, 피드백 기록에 "반영 확인(완료)". [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) "스위치 연결" 에 ① ② ✅ · ③ ☐ 진행 줄.
- 확인 못 한 것: F 표의 컴파일 경고 · `RunSpeed` 809 · `a.AnimNode.StrideWarping.Debug 1` · 서기 · 점프 · 공격 줄은 사용자 확인 여부를 몰라 ☐ 로 둠. Property Access 경로 문자열은 MCP 로 읽히지 않음.

> [!summary] **콘솔 커맨드 색인 `docs/CONSOLE_COMMANDS.md` 신설** `#docs` `#console`
- 요청: 문서마다 나오는 디버그용 등 콘솔 커맨드를 커맨드 · 언급 문서 · 용도 표로, 작업 일지처럼 계속 쌓이는 문서로. JUN_Study 가 좋은지, 더 나은 위치가 있으면 제안.
- 판단: "언급된 문서" 가 전부 이 저장소의 `docs/` 라 상대 링크가 동작하고 같은 커밋으로 갱신할 수 있는 **이 저장소 `docs/`** 를 제안 → 사용자 선택. JUN_Study 에 두면 링크를 글자로만 적어야 하고 커밋이 두 저장소로 갈린다.
- 한 일: 기존 `docs/` 전체에서 커맨드 10개를 찾아 분류별 표(애니메이션 디버그 · 시간 · 성능 · 화면)로 정리, 같은 계열 참고 4개. `a.AnimNode.*` · `ControlRig.EnableDrawInterfaceInGame` 은 UE 5.8 소스로 이름 · 기본값 · `ENABLE_ANIM_DEBUG` 조건 확인. `docs/README.md` 트리, 저장소 `CLAUDE.md` 에 "커맨드를 적으면 같은 커밋에서 색인도" 규칙.

> [!summary] **B000220 정정 — AND 조건은 4개 모두 연결돼 있었다** `#review` `#unreal-mcp`
- 요청: 리뷰가 "AND 에 조건 2개가 빠졌다" 고 했는데 ThreadSafe 함수에는 4개가 다 꽂혀 있다. 다시 진단.
- 원인: `read_graph_dsl` 이 핀을 더한 AND 노드를 A · B 두 핀만 보여 준다. 그 출력을 `get_node_infos` 로 다시 확인하지 않았다.
- 확인: AND 의 C = NOT `bIsFalling`, D = NOT `Is Slot Active(DefaultSlot)`. 실행 선을 노드 정보로 따라가 `Set bUseFootIK` 가 없다는 진단은 그대로임을 확인.
- 한 일: [B000220-review](review/B000220_warping_compare_p3_r1.md) 를 고침(정정 상자, 2.2 ① 삭제 → 2.1 로, 다음 작업 순서 갱신). 계획서 링크 · `docs/README.md` 한 줄 요약도 고침.

> [!summary] **A000030 P3 리뷰 — Stride Warping 구현 점검 (B000220)** `#stride-warping` `#review`
- 요청: "P3 풀이" F 까지 작업하고 두 아바타로 ON / OFF 육안 비교를 마쳤다. 문서와 비교해 빠진 작업 · 개선점 리뷰.
- 확인(`unreal-mcp`): A · B · C-0 · C-1 ① ~ ⑤ · D · E · 레벨 지정은 계획대로. **C-1 ⑧ 의 AND 가 입력 2개**(`bStrideWarping` · `bShouldMove`)뿐 — 움직이며 점프 · 공격할 때도 SW · Leg IK 가 켜져, 발목이 18 ~ 174cm 떨어진 `ik_foot` 으로 끌려갈 수 있다. `bUseFootIK` 를 `AnimFeatures.bFootIK` 로 Set 하는 노드가 없어 발 IK 는 두 아바타 모두 켜져 있다. Leg IK blend 0(SW 는 0.15), `Move` 상태에 쓰지 않는 `Get GroundSpeed` 노드.
- 한 일: [B000220-review](review/B000220_warping_compare_p3_r1.md) 작성, 계획서 P3 에 피드백 기록 링크, `docs/README.md` 트리에 추가. 에셋은 고치지 않았고 PIE 도 돌리지 않았다.

> [!summary] **설정 값 표기를 "이름 : 값" 한 줄씩으로** `#docs`
- 요청: "IK Foot `ik_foot_l` · FK Foot `Left_ankle` · …" 처럼 이름과 값을 `·` 로 잇는 표기는 읽기 어렵다 → "이름 : 값" 을 줄마다.
- 한 일: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 풀이 E 의 `Foot Definitions` · `Alpha Bool Blend` · `Legs Definition` 칸을 `<br>` 로 줄을 나눠 고침. 이름은 엔진 소스(UE 5.4/5.5 헤더의 `IKFootBone` · `FKFootBone` · `ThighBone`)에 맞춰 Details 라벨로 통일. 앞으로의 규칙은 메모리 `feedback-setting-value-format`.

> [!summary] **A000030 — Vivian 메시가 Yaw −90° 인 이유와 `Stride Direction` = Y** `#stride-warping` `#anim-blueprint`
- 요청: Vivian 메시를 처음에 Yaw −90° 돌린 이유를 묻고, 그 설명을 계획서에 넣어 달라.
- 한 일: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 풀이 E 의 "`Stride Direction` 이 X 가 아니라 Y 인 이유" 아래에 설명을 덧붙였다 — 액터의 앞은 +X, 메시 에셋은 +Y(FBX 축 변환 · 마네킹도 같음), 컴포넌트를 −90° 돌려 맞춤, 그래서 메시 기준인 노드는 (0, 1, 0).
- 확인 못 한 것: `unreal-mcp` 연결이 끊겨 Vivian 메시가 +Y 를 보는지 에디터에서 다시 보지 않았다(계획서의 기존 기록과 엔진 관례를 근거로 함).

> [!summary] **`Content/` 를 git 관리에서 뺌 — 당분간 압축 파일로 PC 간 이동** `#git` `#gitignore`
- 요청: Content 아래 에셋은 자주 바뀌니 당분간 GitHub 관리 대상에서 빼고 압축 파일로 옮기겠다.
- 한 일: `.gitignore` 를 `Content/JUN/` 화이트리스트에서 `Project_JUN/Content/` 전체 제외로 바꿈(예전 두 줄은 주석으로 남김). 추적 중이던 26개는 `git rm --cached` 로 추적만 해제 — 로컬 파일은 그대로.
- 주의: 이 커밋을 받은(pull) PC 에서는 git 이 그 26개 파일을 **작업 폴더에서 지운다.** pull 한 뒤 압축 파일을 풀어 덮는다. LFS 에 이미 올라간 객체는 지난 기록에 남아 용량을 계속 차지한다.

> [!summary] **Stride Warping 풀이 C — `bStrideWarping` 이 안 보이는 원인** `#stride-warping` `#anim-blueprint`
- 요청: C 단계 ⑥ 의 Property Access 에서 `Character` → `AnimFeatures` → `bStrideWarping` 을 찾을 수 없다.
- 원인(`unreal-mcp`): 템플릿 변수 `Character` 가 아직 엔진 `Character` 타입이다. `AnimFeatures` 는 `BP_JUN_CharacterBase` 에만 있다. 계획서가 타입 변경을 C 첫머리 한 문장으로만 적어 놓치기 쉬웠다.
- 한 일: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) "P3 풀이" C 에 **C-0**(변수 타입 · Cast 노드 바꾸기 → Compile) 단계를 넣고, F 에 발 IK 를 끄려면 A000020 "스위치 연결" ② 가 먼저 필요하다고 적었다.
- 확인 못 한 것: 타입을 바꾼 뒤 목록에 나오는지 화면으로 보기. 에셋은 바꾸지 않았다.

## 2026-12-20

> [!summary] **Stride Warping 작업 순서를 풀어 씀 — A000030 "P3 풀이"** `#stride-warping` `#anim-blueprint`
- 요청: "템플릿에서 `StrideScale = …`" 이 무슨 뜻인지 몰라 진행할 수 없다. 부족한 설명을 구체적으로 보완.
- 한 일: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) P3 에 변수 · 노드 · 핀 · 본 설정 · 확인 방법을 순서대로 적었다. 3장 노드 순서에 Leg IK 를 더하고 [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) 의 "`ik_foot_l` 로 바꾼다" 를 거둬들였다.
- 고친 계획: 나누는 값을 걷기 · 뛰기 속도 중 하나가 아니라 지금 재생 중인 속도(`MoveAnimSpeed`)로. 블렌드스페이스가 이미 맞춘 보폭을 두 번 늘이지 않기 위해서다.
- 알게 된 것: 뛰기 클립의 실제 속도는 578 인데 블렌드스페이스 · `RunSpeed` 는 544. 메시가 Yaw −90° 라 `Stride Direction` 은 (0, 1, 0). `ik_foot_*` 은 걷기 · 뛰기 클립에서만 발목에 붙어 있다.
- 확인 못 한 것: 풀이대로 만들어 PIE 로 돌려 보기. 에셋은 바꾸지 않았다.

> [!summary] **Foot IK 디버그 선 켜는 절차 — 계획서 두 곳 보충** `#foot-ik` `#control-rig`
- 요청: `bDebugDraw` 를 콘솔에 쳐도 디버그 선이 안 나온다. 켜는 방법을 계획서에 적는다.
- 한 일: [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) "P3 풀이" B 와 [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.4 에 절차를 더했다.
- 알게 된 것: `bDebugDraw` 는 리그 변수다. PIE 에서는 `ControlRig.EnableDrawInterfaceInGame 1` 과 `a.AnimNode.ControlRig.Debug 1` 도 켜야 보인다 (UE 5.8 소스).
- 확인 못 한 것: PIE 에서 선이 실제로 나오는지.

> [!summary] **"SelfCol 세팅" 용어 · 손으로 하는 절차 문서** `#selfcol`
- 요청: 마네킹이 아닌 아바타에 같은 세팅을 손으로 하는 안내 문서와, 이 세팅을 부르는 이름.
- 한 일: 이름을 **SelfCol 세팅**으로 정하고 메모리에 저장. 문서는 `JUN_Study` 의 `Graphics/005387`.
- 알게 된 것: `PHY_Vivian_v001` 은 바디 36개의 모든 쌍(630개)이 충돌 꺼짐이라, 그대로 쓰면 손이 판정되지 않는다. 사본에서 켜고 다시 재니 손 – 머리 1.9 → 0 cm.
- 확인 못 한 것: 편집기에서 손으로 끝까지 따라 하기. 프로젝트 에셋은 바꾸지 않았다.

> [!summary] **팔이 몸을 뚫지 않게 하는 보정 — Manny 시험 에셋** `#self-penetration` `#retarget` `#post-process`
- 요청: C++ 플러그인 없이 진행, `JUN_UE` 에 도구 추가, 시험 폴더 생성. Vivian 등에 의존하지 않고 Third Person 에셋만으로 동작할 것.
- 한 일: `/Game/JUN/000020_Manny/` 에셋 6개(메시 사본 · 판정용 피직스 에셋 · IK Rig · IK Retargeter · Post Process 애님 블푸 · 비교 레벨), `.uproject` 에 엔진 플러그인 `RelativeIKOp` 추가. 도구는 `JUN_UE` 의 `A00560_retarget_toolset`.
- 결과(스크래치 프로젝트에서 PIE): 최대 침투 10.5 → 0.04 cm, 벽 차기는 위팔이 1.8 cm 남음. 자세한 것은 `JUN_Study` 의 `Graphics/005375`.
- 확인 못 한 것: 이 프로젝트의 켜진 에디터에서의 실행(플러그인 적용에 재시작 필요), 화면에서 자연스러운지, 패키지 빌드.

> [!summary] **시험용 애니메이션 이름 · 폴더 규칙, `ArmWrap_01` 비교 배치** `#A000010` `#self-penetration`
- 요청: `Animation/test` 를 `LVL_Manny_SelfCol` 에 원본 · 보정으로 배치하고, 시험용 애니메이션의 이름 · 폴더 규칙을 정해 적용한다.
- 한 일: `test` → `Animation/Test/SelfCol/AS_Manny_Test_SelfCol_ArmWrap_01`. 레벨 맨 앞줄에 배치하고 `PlayerStart` 를 뒤로 옮김. 규칙은 [A000010](conventions/A000010_unreal_naming_convention.md) 2.5.
- 결과: 최대 침투 왼팔 15.9 → 2.3 cm, 오른팔 17.0 → 1.5 cm. 그러나 깊이 들어간 순간 밀어내는 방향이 뒤집혀 **한 프레임(60 fps)에 34 ~ 41 cm 튄다.**

## 2026-12-19

> [!summary] **쌍둥이 완성 · 발 IK 스위치 연결 방법** `#foot-ik` `#warping` `#anim-blueprint` `#plan`
- 요청: "둘이 같이 움직인다. 이제 발 IK 스위치 연결 방법을 알려 달라".
- 확인(`unreal-mcp`): `Vivian_Play` = `Player 0`. 템플릿의 `Character` 는 엔진 `Character` 타입이라 `AnimFeatures` 를 꺼낼 수 없다. 두 캐릭터 모두 `bFootIK` 는 꺼져 있다.
- 한 일: [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P2 풀이에 "스위치 연결"(타입 변경 → Property Access → 레벨 값 → 비교 위치) 추가, [B000210](review/B000210_warping_compare_p1-3_r6.md) → `완료`, B000200 반영 결과. 에셋은 고치지 않았다.
- 확인 못 한 것: 안내한 연결을 에디터에서 만들어 보지 않았다.

> [!summary] **A000030 1.3 피드백 6회차 — 플레이하면 새 Vivian 이 생기고 둘은 안 움직임** `#warping` `#level` `#review`
- 요청: "`LVL_JUN_AnimTest` 를 보고 진단하라. `BP_Vivian` 을 두 개 두고 시작하면 둘은 안 움직이고 새 Vivian 이 등장한다".
- 원인(`unreal-mcp` · 5.8 소스): `Vivian_Play` 의 `Auto Possess Player` 가 `Disabled` 라 게임 모드가 조작용 폰을 새로 만든다. `MirrorPawns` 지정과 블루프린트는 맞다.
- 한 일: [B000210-review](review/B000210_warping_compare_p1-3_r6.md) 작성, B000200 반영 결과, [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 의 잘못된 대처(`Default Pawn Class` = `None`) 정정, README 트리. 레벨은 고치지 않았다.
- 확인 못 한 것: PIE.

> [!summary] **A000030 1.3 피드백 5회차 — 캐릭터 블루프린트 확인 · 레벨 배치 안내** `#warping` `#blueprint` `#review`
- 요청: "B000190 대로 고쳤으니 확인하라. 이후 할 작업을 설명하라. 당장의 목적은 디버그용 캐릭터가 같이 움직이는 것을 보는 것".
- 확인(`unreal-mcp` · 로그 · 5.8 소스): `BP_JUN_CharacterBase` 반영 ✅, 컴파일 오류 없음. `GetMirrors` 는 지우고 변수를 직접 읽게 바꿨다. 컨트롤러의 `MirrorPawns` 만 남아 있다(무해).
- 판단: 다음 작업은 A000020 이 아니라 A000030 1.3 풀이 3) 이다 — 레벨에 폰이 하나도 없다. 발 IK 스위치 연결은 그 다음 비교 대상으로 둔다.
- 한 일: [B000200-review](review/B000200_warping_compare_p1-3_r5.md) 작성, B000190 반영 결과, [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 갱신, README 트리. 에셋과 레벨은 고치지 않았다.
- 확인 못 한 것: PIE, `MirrorPawns` 의 Instance Editable 여부.

> [!summary] **A000030 1.3 — 캐릭터에 `MirrorPawns` 가 생기기 전과 후 비교** `#warping` `#blueprint` `#plan`
- 요청: "`GetMirrors` 에서 왜 노드를 지워야 하나", "`MirrorPawns` 변수가 생기기 전과 후의 차이를 문서에 추가하라".
- 한 일: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 1)-(b) 에 전 · 후 비교표와 노드를 지우는 이유 추가.

> [!summary] **A000030 1.3 피드백 4회차 — `Get MirrorPawns` 컴파일 오류** `#warping` `#blueprint` `#review`
- 요청: "계획서 2) 까지 작업했는데 오류가 났다. `BP_JUN_CharacterBase` 를 분석해 원인과 고치는 방법을 알려 달라".
- 원인(`unreal-mcp` · 로그): 캐릭터에 `MirrorPawns` 변수가 없어 `BeginPlay` 의 `Get MirrorPawns` 가 컨트롤러의 변수를 가리키고, `Target` 이 비어 있다. `GetMirrors` 도 예전 `Cast` 그대로다.
- 함께 찾은 것: 두 번째 `Ignore Actor when Moving` 의 `Actor` 핀이 비어 있다. 컴파일 오류는 없지만 동작하지 않는다(5.8 소스 확인).
- 한 일: [B000190-review](review/B000190_warping_compare_p1-3_r4.md) 작성, B000170 · B000180 → `완료`, [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 에 두 함정 추가, README 트리. 블루프린트는 고치지 않았다.
- 확인 못 한 것: PIE, 레벨에 놓은 캐릭터의 값.

> [!summary] **A000030 1.3 — `Get All Actors Of Class` 를 직접 참조로 교체 · 계획서 노드 추천 규칙** `#warping` `#blueprint` `#optimization` `#plan`
- 요청: "`Get All Actors Of Class` 는 무거워서 실제 게임에서 잘 안 쓰이는 걸로 안다. 더 가벼운 노드를 추천해 달라. 앞으로 계획서에는 실제 게임에서 쓰이고 최적화에 맞는 노드를 위주로 언급하라".
- 확인(5.8 엔진 소스): 게임 빌드에서 이 노드는 전체 액터가 아니라 그 클래스의 객체만 모은다. `BeginPlay` 에 한 번이면 무시할 비용이고, `Tick` 호출 · 많은 개수에서 무거워진다.
- 판단: 거울은 레벨에 미리 놓인 정해진 대상이라 **직접 참조**로 바꾼다. `MirrorPawns` 를 컨트롤러에서 `BP_JUN_CharacterBase`(Instance Editable)로 옮기면 `Cast` 와 빙의 순서 문제도 없어진다.
- 한 일: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 1)-(b) · 2) · 3) · 6) 수정, `CLAUDE.md` 에 노드 추천 규칙 추가. 블루프린트는 고치지 않았다.
- 확인 못 한 것: 바꾼 구조를 에디터에서 만들거나 PIE 로 돌려 보지 않았다.

> [!summary] **A000030 1.3 피드백 3회차 — 카메라 방향에 따라 이동이 느려지는 원인** `#warping` `#blueprint` `#review`
- 요청: "B000170 의 2.2 가 잘 됐는지 진단. 카메라가 월드 ±Y 를 보면 아주 느리고 ±X 를 보면 정상이다. 원인과 해결법 정리".
- 원인(`unreal-mcp`): `Act_Move` 호출의 `World Direction` 에 벡터 전체가 아니라 Forward 의 Y · Right 의 X 만 이어졌다. 입력 크기가 sin(Yaw) 의 크기 로 줄고, 무브먼트가 그만큼 최대 속도를 낮춘다.
- 해결: 핀을 `Recombine Struct Pin` 으로 합치고 벡터를 통째로 잇는다. 블루프린트는 고치지 않았다.
- 어긋나는 점: 그래프대로면 느린 쪽은 ±X 다(요청과 축 이름이 반대). 고친 뒤 다시 확인이 필요하다.
- 한 일: [B000180-review](review/B000180_warping_compare_p1-3_r3.md) 작성, B000170 의 헷갈리는 표기(`Forward · Y`) 정정 · 반영 결과 갱신, [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1)-(a) 보강, README 트리.
- 확인 못 한 것: PIE. 속도 비율은 식으로 계산한 값이다.

> [!summary] **A000030 1.3 피드백 2회차 — `Act_Move` 와 행동 이벤트** `#warping` `#blueprint` `#review`
- 요청: "`Act_Move` 의 입력 핀을 Details 에서 만드는 게 맞는지, `Add Movement Input` 에 잇는 게 맞는지, 기존 `Get Forward Vector` 는 끊는지 모르겠다. 지금 상태를 보고 리뷰 문서를 써 달라".
- 확인(`unreal-mcp`): `Act_*` 5개의 이름 · 입력 타입 ✅, 뒤는 아직 비었고 입력 이벤트는 예전 노드에 이어져 있다. B000160 의 3개(`MirrorPawns` · `Mirrors` 배열 · 실행 선) 반영 ✅.
- 답: 셋 다 맞다. `Get Forward Vector` 는 지우지 않고 `IA_Move` 쪽 `Act_Move` 호출 노드로 옮겨 잇는다.
- 한 일: [B000170-review](review/B000170_warping_compare_p1-3_r2.md) 작성, B000160 → `완료`, [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1)-(a) 에 정의 · 호출 구분 추가, README 트리. 블루프린트는 고치지 않았다.
- 확인 못 한 것: PIE.

> [!summary] **A000030 1.3 피드백 1회차 — `GetMirrors` 함수** `#warping` `#blueprint` `#review`
- 요청: "`GetMirrors` 를 `BP_JUN_CharacterBase` 에 만들고 있는데 맞게 하고 있는지 진단하고 부연 설명을 해줘".
- 확인(`unreal-mcp`): 함수 자리 ✅. 출력이 `NewParam`(Boolean), 실행 선이 `Cast` 를 거치지 않음, `BP_JUN_PlayerController` 에 `MirrorPawns` 변수가 없음. 블루프린트는 고치지 않았다.
- 계획서의 빈틈: 변수를 만드는 단계가 함수보다 뒤에 적혀 있었다.
- 한 일: [B000160-review](review/B000160_warping_compare_p1-3_r1.md) 작성, [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 1)-(b) 에 만드는 순서 ① ~ ⑦ 추가, README 트리.
- 확인 못 한 것: PIE, 함수의 `Pure` 체크 여부.

> [!summary] **Foot IK — `Accumulate Lerp` 의 `Blend` 와 보간 속도 풀이** `#foot-ik` `#control-rig` `#plan`
- 요청: "`Blend` 가 작으면 빠르고 크면 느리게 보간되던데 관계가 이해가 안 간다. 60fps 에서 프레임마다 출력값을 비교해 달라. 공부 문서를 만들고 계획서도 필요하면 갱신".
- 확인(5.8 엔진 소스): `Blend` 는 초당 비율이라 **클수록 빠르다** — 관찰과 반대. 0 이면 `FInterp To` 와 달리 움직이지 않는다.
- 확인(`CR_Vivian_FootIK.uasset` 10:48 저장본): 보간 노드 5개 모두 `Integrate Delta Time` 켬. **`FootInterpSpeed` 기본값이 2** 다(계획 시작값 15, 어제는 15). `PelvisInterpSpeed` 는 8. 에셋은 고치지 않았다.
- 추정: 늦춰지는 것은 발이 아니라 보정량이라, 값이 작으면 턱에서 발이 캡슐을 따라 즉시 튀어 "빠르게" 보였을 수 있다.
- 한 일: `JUN_Study` 의 `Graphics/005243_accumulate_lerp_blend_vs_speed_frame_by_frame.md` 작성, [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) 풀이 D 에 프레임별 표 · 변수 표 · "자주 막히는 곳" 한 줄 추가.
- 확인 못 한 것: PIE 를 돌리지 않았다. 표는 식으로 계산한 값이다.

## 2026-12-18

> [!summary] **A000030 1.3 쌍둥이 — 만드는 순서를 풀어 씀** `#warping` `#blueprint` `#plan`
- 요청: "1.3 쌍둥이 작업을 하려는데 구체적으로 뭘 해야 할지 정리해서 문서를 보완해줘".
- 한 일: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) 1.3 아래 "1.3 풀이" 추가 — 입력 이벤트를 행동 이벤트(`Act_Move` · `Act_Jump` · `Act_SetSprint` · `Act_Attack`)로 나누고 거울에게 전달, `MirrorPawns` 채우기 · 캡슐 충돌 무시, 라벨, 레벨 배치 표, 확인표.
- 계획과 달라진 점: 입력 이벤트가 컨트롤러가 아니라 `BP_JUN_CharacterBase` 에 있어서, 전달도 캐릭터가 한다. 발 IK 트레이스 무시는 할 일이 없다(캡슐 · 메시 프로파일이 Visibility 를 무시).
- 확인: 엔진 5.8 소스 — 컨트롤러 없는 캐릭터는 이동 계산을 안 함, 레벨에 놓은 폰은 AI Controller 가 자동 빙의, AI Controller 가 컨트롤 회전을 덮어씀(스트레이프는 P5 로 미룸).
- 확인 못 한 것: 블루프린트는 에디터에서 만들어 보지 않은 설계다.

> [!summary] **`LVL_JUN_AnimTest` 에 Warping 비교용 시험 구역 배치 (A000030 P1)** `#warping` `#level` `#mcp`
- 요청: "A000030 계획서의 P1. 시험 구역대로 레벨에 필요한 것을 추가해줘".
- 한 일(`unreal-mcp`): 높이 스캔으로 빈 바닥을 찾아 구역 넷을 놓았다 — 직선 주로 20m(1m 눈금 · 출발선 · 정지선 10m / 20m) + 쌍둥이 자리 `OFF` · `ON`(200cm 간격), 8방향 마당(지름 10m), 경사 10 · 20 · 30°, 턱 15 · 20 · 30cm. 액터 114개, 폴더 `Playground/Warp_Lane` · `Warp_Yard` · `FootIK_Slopes` · `FootIK_Curbs`.
- 새 에셋: 선 색용 머티리얼 인스턴스 `000000_Common/Material/MI_JUN_Mark_White` · `_Yellow` · `_Red` · `_Blue`.
- 확인: 경사 · 턱 높이를 트레이스로 쟀다(10° 50 · 20° 75 · 30° 100cm, 턱 15 · 20 · 30). 레벨 파일에 새 액터 이름이 저장돼 있다.
- 확인 못 한 것: 걸어 보기, 선 · 글자가 화면에서 보이는 모습. 바닥 선은 충돌이 켜진 `SM_Plane` 이다(끄지 못함).
- 기록: [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md) P1 에 배치 표.

> [!summary] **Foot IK P3 피드백 6회차 — 풀이 E (발 회전) 연결 확인 · 쿼터니언 변수 · 이펙터를 Transform 변수로** `#foot-ik` `#control-rig` `#review`
- 요청: "풀이 E 까지 했고 에디터에서 발목이 기대대로 도는 것을 확인했다. 리뷰 문서 작성. 발 회전 쿼터니언을 변수에 담아 선을 정리하고 싶은데 쿼터니언 타입 변수가 없는 것 같다".
- 확인(`CR_Vivian_FootIK.uasset` 15:54 저장본, 연결 116개): 풀이 E ⑫ ~ ⑯ 좌우 맞음(`MaxFootAngle` → `Radians`, 곱하는 순서 포함). B000140 의 `Draw Line` `B.X` · `FootOffset_L` / `_R` 반영됨. 고칠 것 없음.
- 답: 쿼터니언 변수는 만들 수 있다 — 타입 칸에서 `Quat` 검색(`Structure` 아래). 엔진 소스로 확인(변수 타입 칸이 블루프린트 타입 목록을 쓰고 `FQuat` 은 BlueprintType), 에디터에서 만들어 보지는 않음. 더 좋은 방법은 이펙터 전체를 Transform 변수 `FootTarget_L` · `_R` 에 담아 `Basic IK` 로 가는 선을 하나로 줄이는 것.
- 볼 것: 계단 모서리에서 구 트레이스의 법선이 비스듬해져 발이 기울 수 있다(예상) — `MaxFootAngle` · `TraceRadius` 로 조정.
- 한 일: [B000150-review](review/B000150_foot_ik_p3_r6.md) 작성, B000140 반영 결과 ✅ → `완료`, 계획서 피드백 기록 링크 · ⑯ 주석, README 트리.
- 확인 못 한 것: PIE 를 돌리지 않았다(파일만 읽음).

> [!summary] **Foot IK P3 피드백 5회차 — B000130 반영 확인 · 보간 결과를 변수에 담아 선 정리** `#foot-ik` `#control-rig` `#review`
- 요청: "B000130 대로 고쳤다. 다시 피드백. 노드 선을 정리하고 싶다 — Accumulate Lerp 결과를 변수에 set 해서 쓰는 건 어떤가".
- 확인(`CR_Vivian_FootIK.uasset` 15:17 저장본, 연결 83개): 발목 목표 ← 보간 결과 ✅, `Clamp.Maximum` = 0 ✅. 새 문제 — 왼발 `Draw Line` 의 `B.X` 에 `Translation.Y`(디버그 선만 비뚤어짐).
- 답: 변수에 담는 방법 권함(`FootOffset_L` · `_R`, 내부용 Float). `Set` 을 `Set AnkleAnim_R` 뒤 · `Set Translation(Hips)` 앞에 둔다 — `Get` 보다 뒤면 오류 없이 지난 프레임 값을 읽는다. 보간 노드는 그대로 둔다.
- 한 일: [B000140-review](review/B000140_foot_ik_p3_r5.md) 작성, B000130 반영 결과 2개 ✅ → `완료`, 계획서 피드백 기록 링크, README 트리.
- 확인 못 한 것: 이번에는 PIE 를 돌리지 않았다(파일만 읽음). 걸어서 계단을 오르내리는 모습.

> [!summary] **`LVL_JUN_AnimTest` 에 1.5배 큰 계단 3줄 추가 (단 높이 22.5 · 30 · 45cm)** `#foot-ik` `#level` `#mcp`
- 요청: "계단 크기가 지금보다 1.5배 더 큰 계단을 추가로 만들어".
- 한 일(`unreal-mcp`): 기존 계단은 그대로 두고, 반대쪽 빈 바닥(x 570 ~ 1430 · y −1190 ~ −250)에 `SM_Cube` 액터 33개. 모든 치수 1.5배 — 디딤판 45cm · 폭 300cm · 참 높이 180cm. 폴더 `Playground/Stairs_Large`.
- 확인: 놓기 전 자리가 비어 있는지, 놓은 뒤 단마다 22.5 / 30 / 45cm 씩 오르내리는지 트레이스로 확인. 걸어서 오르내리는 것은 보지 못했다.
- 주의: 45cm 줄은 `MaxStepHeight`(45)와 같은 높이라 못 올라설 수 있다. **레벨은 여전히 저장되지 않았다** — 에디터에서 Ctrl + S. [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P5 에 위치 표를 더했다.

> [!summary] **`LVL_JUN_AnimTest` 에 시험 계단 3줄 (단 높이 15 · 20 · 30cm)** `#foot-ik` `#level` `#mcp`
- 요청: "LVL_JUN_AnimTest 에 vivian 이 올라가고 내려갈 수 있는 계단을 만들어. 경사로밖에 없다".
- 한 일(`unreal-mcp`): 빈 바닥(x 600 ~ 1450 · y 300 ~ 1150)에 `SM_Cube` 액터 33개 — 줄마다 올라가는 단 · 꼭대기 참(120cm) · 내려가는 단. 디딤판 30cm · 폭 200cm, 폴더 `Playground/Stairs`, 머티리얼은 기존 블록과 같은 `MI_PrototypeGrid_Gray`.
- 확인: 위에서 아래로 쏜 트레이스로 단마다 높이가 15 / 20 / 30cm 씩 오르내리는 것 확인. 걸어서 오르내리는 것은 보지 못했다.
- 남은 것: **레벨이 저장되지 않았다**(MCP 로 저장하지 못함) — 에디터에서 Ctrl + S. [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P5 에 위치 표를 적었다.

> [!summary] **Foot IK P3 피드백 4회차 — 풀이 D: 골반 · 양발은 동작, 보간이 발에 안 걸림 · `Clamp` 의 `Maximum`** `#foot-ik` `#control-rig` `#review` `#mcp`
- 요청: "A000020 P3 의 D 까지 작업해서 vivian 컨트롤릭 에셋을 업데이트했다. 리뷰 문서를 작성해".
- 확인(`CR_Vivian_FootIK.uasset` 14:38 저장본 — 연결 81개 · 핀 값 · 변수 기본값, 변수 노드 이름까지 읽음): 오른발 블록 · 실행 순서 · 골반 · 보간 노드 설정 · 기본값 9개 맞음.
- 계획과 다른 곳 2개: ① 발 보간 결과가 `Minimum` 으로만 가고 발목 목표(`Add.B.Z`)는 보간 전 값을 받는다 → 발에 보간 없음, 골반에 두 번. ② `Clamp.Maximum` 에 `MaxPelvisDrop` → 골반이 위로도 올라갈 수 있다.
- 실험(PIE, 에셋 수정 없음): 원판 가장자리(B000110 실험 "나" 와 같은 자리)에서 오른발이 아래 바닥에 닿고 왼발은 원판 위, 경사로에서 낮은 쪽 발이 닿음. 캡슐 높이는 지난 회차와 같다.
- 한 일: [B000130-review](review/B000130_foot_ik_p3_r4.md) 작성, B000110 반영 결과 ✅ → `완료`, [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P4 셋째 줄 ✅ · "자주 막히는 곳" 두 줄 · 피드백 기록 링크, README 트리.
- 확인 못 한 것: 걷는 중의 모습(① 의 영향은 연결에서 읽은 것), 골반이 내려간 양, 계단.

> [!summary] **B000120 반영 확인 — `FootIKBlendOutSpeed` 30, 공중에서 `FootIKAlpha` 0** `#foot-ik` `#jump` `#review` `#mcp`
- 요청: "FootIKBlendOutSpeed 기본값 30 넣었어. 확인해줘".
- 확인(`unreal-mcp`): 템플릿 · `ABP_Vivian` 기본값 30 (템플릿 12:57 저장).
- 실험(PIE · `slomo 0.01`, 에셋 수정 없음): 점프 직후 1초에 30 씩 줄어 0.05초 시점에 `FootIKAlpha` 0, 하강 중 지면 위 약 39cm 에서도 0(무릎을 굽힌 낙하 포즈 그대로), 착지 뒤에 다시 오름.
- 한 일: [B000120-review](review/B000120_jump_restart_foot_ik_blend_r1.md) 반영 결과 2 · 3번 ✅ → `완료`.
- 확인 못 한 것: 경사 · 계단 위 점프와 착지, 이동 중 점프, Space 키 입력.

> [!summary] **점프 피드백 추가 — 착지 때 양발이 먼저 내려옴 = `FootIKBlendOutSpeed` 기본값 0 · Up / Down 분리 계획 평가** `#foot-ik` `#jump` `#review` `#mcp`
- 요청: B000120 의 4번까지 반영. 재점프 `JumpStart` 는 해결. 착지할 때 양발만 hip 과 다른 속도로 먼저 내려온다 — `bIsFallingUp` / `bIsFallingDown` 으로 나눠 내려올 때 속도 10 을 쓰는 계획을 평가하고 B000120 에 추가.
- 확인(`unreal-mcp`): 그래프는 제안대로(`Select Float`, `Pick A` ← `bIsFalling`). **`FootIKBlendOutSpeed` 값이 0** — 템플릿 · `ABP_Vivian` 기본값 · PIE 인스턴스 모두.
- 실험(PIE · `slomo 0.01`, 에셋 수정 없음): 공중에서 `FootIKAlpha` 가 상승 · 하강 내내 **1**. 지면 위 31cm 에서 양다리가 펴져 발끝이 바닥 쪽으로 내려가 있다.
- 원인: `FInterp To Constant` 는 속도 0 이면 움직이지 않는다(5.8 소스 확인). IK 가 공중에서 꺼지지 않아, 캡슐이 지면 60cm(`TraceDown`) 안으로 들어오는 순간 발이 바닥으로 끌려간다.
- 평가: Up / Down 분리는 권하지 않음 — 공중에서는 목표가 0 이라 내려올 때 고를 속도가 없고, 착지 뒤는 이미 8 이다. 만들면 증상은 가려지지만 올라가는 동안은 여전히 1 로 남는다. 고칠 것은 기본값 30 하나.
- 한 일: [B000120-review](review/B000120_jump_restart_foot_ik_blend_r1.md) 5장 추가 · 반영 결과 갱신(1 ✅ · 2 ◐ · 3 추가), [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) 튜닝 줄에 기본값 주의 한 줄. 사용자 요청으로 새 회차 파일 대신 같은 문서에 이어 씀.
- 확인 못 한 것: 이륙 때는 왜 괜찮아 보였는지 · 새 리그(12:22 저장본) 그래프 · 고친 뒤의 모습.
- 대기: 기본값 30 입력 — 사용자.

> [!summary] **점프 피드백 — 착지 직후 재점프에 JumpStart 없음 · 점프 때 발 IK 가 늦게 풀림** `#state-machine` `#jump` `#foot-ik` `#review` `#mcp`
- 요청: 점프 현상 두 가지 — ① 레이어 없이도, 착지 후 바로 다시 점프하면 `AS_Vivian_Jump_Start` 가 안 나오고 조금 뒤에 뛰면 나온다(사실인지 확인 · 개선법) ② 레이어를 쓸 때 점프 후 발이 IK 에서 풀리는 시간이 느리다. 개선 방법을 리뷰 문서로.
- 확인(`unreal-mcp`): `LocomotionSM` 전이 8개의 규칙 · 블렌드, Thread Safe Update 의 `FootIKAlpha` 계산(`FootIKBlendSpeed` 8), 점프 클립 길이(Start · Land 0.867초).
- 실험(PIE · `slomo 0.01` · `bPressedJump` 로 점프 · 옆에서 화면 캡처, 에셋 · 레벨 수정 없음):
  서 있다가 점프하면 0.35초 시점에 `JumpStart` 포즈, **착지 0.05초 뒤 점프하면 같은 시점에 선 자세 그대로 떠 있다** — ① 은 사실.
  `FootIKAlpha` 는 점프 후 1초에 8 씩 줄어 0.037초에 0.70(캡슐 +18cm, 왼발이 바닥 가까이 남음) · 0.113초에 0.10 — ② 도 사실.
- 원인: ① `Land` 에서 점프로 나가는 전이가 없다(별칭 = Idle + Move). `Land` 는 0.78초 뒤에야 풀리는데 점프 정점은 0.51초. ② 꺼질 때도 켜질 때와 같은 속도 8(0.125초)이고 그동안 트레이스가 계속 바닥을 잡는다.
- 제안: ① 별칭에 `Land` 체크 ② `FootIKBlendOutSpeed`(30) + `Select Float`(`Pick A` ← `bIsFalling`).
- 한 일: [B000120-review](review/B000120_jump_restart_foot_ik_blend_r1.md) 작성, [A000010-plan](plan/A000010_template_anim_blueprint_plan.md) P3-4 별칭 줄 · [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P2 튜닝 첫 줄 정정(계획의 빈틈) · 피드백 기록 링크, B000030 반영 결과 1 · 3번 ✅, README 트리.
- 확인 못 한 것: 별칭의 체크 목록(MCP 로 안 읽힘 — 실험 결과와 계획서 그림으로 판단) · 상태 이름(포즈로 판단) · Space 키 입력 · 레이어를 뺀 상태 · 이동 중 착지.
- 대기: 고칠 것 2개 — 사용자.

> [!summary] **Foot IK P3 피드백 3회차 — 턱을 밟아도 왼발이 안 변해 보이는 원인 = 캡슐이 먼저 올라간다** `#foot-ik` `#control-rig` `#capsule` `#review` `#mcp`
- 요청: "B000100_foot_ik_p3_r2 대로 고쳤어. 근데 계단같은 높이 있는 물건을 밟을 때 왼쪽발이 해당 높이에 맞춰 변하지 않아. 원인 파악해줘".
- 확인: 10:12 저장본 `CR_Vivian_FootIK.uasset` 에서 연결 · 핀 값 · 변수 기본값(`TraceUp` 50 · `TraceDown` 60 · `Alpha` 1)을 읽음 — B000100 의 두 수정이 들어가 있다. 레이어 노드의 핀은 `Alpha` 하나, 레벨의 턱은 10cm 원판과 경사로.
- 실험(`unreal-mcp` 로 PIE 실행 · 캐릭터 이동 · 화면 캡처, 에셋 · 레벨 수정 없음): 원판 가장자리에서 **캡슐 반지름을 5 로 줄이면 왼발이 원판 위로 올라가고 무릎이 앞으로 굽는다**(`dZ` +7.6).
  반지름 30 그대로면 캡슐이 원판 위로 올라타(캡슐 바닥 211.5) 포즈가 평지와 같고 오른발이 11cm 뜬다. 경사로에서는 캡슐이 경사면보다 5.9cm 떠 있어 `dZ` 가 −11.4.
- 원인: 리그 고장이 아니다. 캡슐이 발보다 먼저 턱에 올라가서 위쪽 발의 `dZ` ≈ 0, 아래쪽 발은 음수 — 음수는 골반 내리기(풀이 D)가 있어야 풀린다. 지금 단계(왼발만 · 골반 없음)에서는 안 변해 보이는 것이 정상.
  **B000100 3장 4번의 "턱에 왼발만 올려 본다" 는 PIE 에서 만들 수 없는 자세였다(안내 오류).**
- 한 일: [B000110-review](review/B000110_foot_ik_p3_r3.md) 작성, B000100 반영 결과 2개 ✅ → `완료` · 3장 4번 정정, [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) "자주 막히는 곳" 한 줄 · 피드백 기록 링크, README 트리.
- 확인 못 한 것: 사용자가 본 10:05 PIE 때의 리그 내용(09:40 저장본, 덮어써짐) · 걷는 중의 모습(실험은 Idle).
- 대기: 풀이 D(오른발 · 골반 · 보간) — 사용자.

> [!summary] **프로젝트 세팅 공유 점검 — `EngineAssociation` · `FileOpenOrder` 로그 제외** `#git` `#config` `#uproject`
- 요청: "어떤 pc에서든 공유되면 좋을 프로젝트 세팅을 최대한 깃허브로 관리하고 싶어. Config 경로안의 모든 파일들과 Project_JUN.uproject 파일을 깃허브로 공유하면 좋을 것 같은데 어떻게 생각하는지 말해" → "1번, 3번 작업 진행해. 그리고 이 두 개는 따로 푸시할 수 있도록 커밋해".
- 확인: `Config/` 5개 파일과 `Project_JUN.uproject` 는 이미 추적 중. `EngineAssociation` 이 PC 레지스트리에만 있는 GUID 였고(런처 설치 5.8 을 가리킴), `.gitignore` 의 `/Build/` 는 저장소 루트만 막아 `Project_JUN/Build/Windows/FileOpenOrder/` 로그(2.5MB)가 미추적으로 보였다.
- 판단: GUID 는 다른 PC 에서 엔진 선택 창을 띄우고 `.uproject` 를 다시 쓰게 만든다 → 런처 버전 문자열 `"5.8"`. `Project_JUN/Build/` 는 아이콘 · 스플래시가 들어갈 자리라 통째로 막지 않고 `FileOpenOrder/` 만 제외.
- 한 일: `Project_JUN.uproject` 의 `EngineAssociation` → `"5.8"`, `.gitignore` 에 `Project_JUN/Build/**/FileOpenOrder/` 추가. 파일별로 따로 커밋.
- 푸시: 요청("푸시해")으로 `40fa9d7` · `d9dffdc` · `1ddc2e6` 을 `origin/main` 에 올렸다. 에셋 없음.
- 이어서: 요청 "config 경로안의 데이터도 푸시해도 문제없지 않을까? 여기있는 언리얼 에셋들은 모두 다른 pc 에도 있는 상태야".
  `DefaultEngine.ini`(시작 맵 · 게임 모드 → `/Game/JUN/000000_Common/...`) · `DefaultGame.ini`(패키징 설정 · `MapsToCook` · 표시 제목)에 PC 고유 경로가 없음을 확인하고 커밋.
  참조하는 `LVL_JUN_AnimTest` · `BP_JUN_GameMode` 는 git 에 없다 — 다른 PC 에 같은 경로로 있다는 것은 사용자 확인이고 직접 보지는 못했다.
- 대기: Config 커밋의 푸시는 요청 전. `"5.8"` 로 바꾼 뒤 에디터로 열어 보는 확인은 아직이다.

## 2026-12-17

> [!summary] **Foot IK P3 피드백 2회차 — 발이 앞으로 나가면 무릎이 꺾이는 원인 = 폴 벡터** `#foot-ik` `#control-rig` `#two-bone-ik` `#review`
- 요청: "wasd 키를 눌러서 아바타를 걷게 할 때 왼발이 몸의 뒤쪽에 있으면 무릎이 기대하는 각도로 회전하는데 몸의 앞쪽에 있을때는 꺾여보여. 해당 원인이 뭔지 파악하고 개선을 위한 방법을 알려줘. 개선 방법에 대한 문서가 필요하면 문서도 작성해".
- 원인: `Basic IK` 는 `Pole Vector Space` 가 None 이면 `Kind`(Direction)를 보지 않고 `Pole Vector` (0, 1, 0) 을 **리그 공간의 점**으로 쓴다(5.8.4 소스). 원점 1cm 앞의 점이라 발목이 그보다 앞이면 무릎이 뒤로 굽는다. **계획서 풀이 C 의 값이 틀렸던 것.**
- 확인: 저장된 `.uasset` 에서 핀 값 · 연결 목록을 읽음. Walk · Run · Idle 의 다리 본을 별도 프로세스(`UnrealEditor-Cmd`, 읽기 전용)로 40프레임씩 뽑아 엔진 풀이식으로 계산 — 왼다리 뒤집힌 프레임 Walk 17/40 · Run 11/40 · Idle 40/40 → 고친 값에서 전부 0.
- 해결(안내): `Pole Vector` (0, 0, 50) · `Location` · Space = `Left_knee`. 별도로 `Sphere Trace` 의 `Start.Z` 에 `TraceUp` 대신 `Negate(TraceDown)` 이 이어진 것을 발견 — 평지에서는 안 보이고 계단에서 발이 안 올라간다.
- 한 일: [B000100-review](review/B000100_foot_ik_p3_r2.md) 작성, [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) ⑦ 핀 표 · 확인표 · 풀이 D · "자주 막히는 곳" 정정, README 트리 추가.
- 대기: 고칠 것 2개 반영(사용자). 에셋은 고치지 않았고, 고친 값의 PIE 확인은 아직이다.

> [!summary] **Foot IK P2 · P3 · P4 피드백 1회차 — `ABP_Vivian_Layers` 가 템플릿의 자식 · P4 풀이** `#foot-ik` `#anim-layer` `#control-rig` `#review` `#mcp`
- 요청: "'P3 풀이' 의 '확인 (가짜 값으로)' 단계 전까지 하고 … 'P2. 레이어 구조' 의 표에 체크 안 된 마지막 두 항목 또한 하려고 했어. … 'ABP_Vivian_Layers 의 LL_SkeletalControls: Input Pose → (A000030 의 Warping 자리) → Control Rig(CR_Vivian_FootIK) → Output' 이 단계를 어떻게 해야하는지 잘 모르겠어. 내가 작업한 내용중에 틀린 내용이 있는지 알려주고 리뷰문서를 작성해. 그리고 위 단계를 어떻게 해야하는지 자세히 알려줘".
- 진단(`unreal-mcp`): 막힌 원인 = `ABP_Vivian_Layers` 의 부모가 `ABP_Template_Humanoid`(자식 애님 블푸) → 그래프가 `EventGraph` 뿐이라 레이어 그래프를 열 수 없다. 미저장(디스크에 파일 없음).
  `BP_JUN_CharacterBase` 의 `AnimLayerClass` 가 Object Reference + `Get Class` → 늘 None 이라 연결 안 됨. `Is Valid Class` 없음. `BP_Vivian` 의 값 None.
  `CR_Vivian_FootIK` 는 MCP 로 못 읽어 `.uasset` 문자열로 확인 — 변수 12개 · 노드 종류(`Get Transform` · `Sphere Trace` · `If` · `Add` · `Basic IK` · `Draw Line`)는 있음, `Negate` 흔적 없음. 선 연결 · 핀 값은 미확인.
- 판단: 가짜 값 확인은 P4 없이 Control Rig 에디터 프리뷰에서 한다. 레이어 애님 블푸는 독립(부모 `AnimInstance`)으로 다시 만든다. 계획서가 "템플릿의 자식이 아니다" 를 적지 않은 것은 계획의 빈틈.
  **정정** — `FootIKAlpha` 는 리그 변수가 아니라 Control Rig 애님 노드의 기본 `Alpha` 핀에 잇는다(5.8 소스: 기본으로 핀이 보이는 속성. 오전의 "P3 풀이" 표가 반대로 적혀 있었다).
- 한 일: [B000090-review](review/B000090_foot_ik_p2_p3_p4_r1.md) 작성. [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) 에 "P4 풀이"(독립 애님 블푸 만들기 → ALI 구현 → Control Rig 노드 연결 → 캐릭터 연결 → 확인표) 추가, P2 5 · 6번째 줄 · P4 둘째 줄 · "P3 풀이" `Alpha` 표 수정, 피드백 기록 링크 3곳. README 트리 추가.
- 대기: 고칠 것 4개 반영(사용자). 에셋은 읽기만 했고 고치지 않았다 — 컴파일 · 저장도 실행하지 않음.
- 재확인(같은 날): 요청 "… '가짜 값 10 을 넣은 채로 돌리면 걷는 중에도 왼발이 10cm 떠 있어야 한다' 까지 진행을 했어. Negate 로 TraceDown 값 또한 - 로 만들었어. 상태를 확인하고 문서를 업데이트 해".
  `ABP_Vivian_Layers` 부모 = `AnimInstance` · `LL_SkeletalControls` 그래프 있음(`Input Pose → Control Rig(CR_Vivian_FootIK) → Output`, `FootIKAlpha → Alpha`). `BP_JUN_CharacterBase` 는 `Is Valid Class → Branch → Link Anim Class Layers`, `Get Class` 제거. `BP_Vivian.AnimLayerClass` = `ABP_Vivian_Layers`. 에셋에 `Negate` 노드 생김. 전부 저장됨, 컴파일 오류 기록 없음.
  → B000090-review `완료`, 계획서 P2 5 · 6번째 줄 · P4 1 · 2번째 줄 ✅. PIE 화면과 Control Rig 내부 연결은 직접 보지 못함. 다음은 가짜 값 제거 → 턱에 왼발 올려 보기 → 풀이 D.

> [!summary] **Foot IK 계획서 P3 풀이 — `CR_Vivian_FootIK` 노드를 하나씩 만드는 순서** `#foot-ik` `#control-rig` `#plan`
- 요청: "A000020_foot_ik_control_rig_plan 에서 P3. CR_Vivian_FootIK 만 보고 컨트롤릭 CR_Vivian_FootIK 의 노드를 어떻게 만들지 잘 모르겠어. 컨트롤릭의 노드를 어떻게 만들지 구체적으로 알려주는 내용을 A000020_foot_ik_control_rig_plan 에 추가해".
- 확인(5.8 엔진 소스): `Sphere Trace By Trace Channel` 은 입력 · 출력이 리그 공간이고 자기 액터를 자동으로 무시한다(P0 미확인 항목 해소). `Basic IK` 핀 · 기본값, `Accumulate Lerp` 계산식(`Lerp(지난 값, 목표, Clamp(Δt × Blend))`), `Set Translation` · `Draw Line` 핀.
  확인(마야 `0010_vivian_rig_05.mb`, `mayapy` 읽기 전용): 다리 본은 자식 쪽 +X · 앞쪽 +Z, 좌우 같음 → `Primary Axis` (1,0,0) · `Secondary Axis` (0,0,1).
- 판단: 리그 공간 Z = 0 이 캡슐 바닥이라 `dZ = Hit.Z` 로 끝난다. 5단계(준비 → 트레이스 → `Basic IK` → 오른발 · 골반 · 보간 → 경사 회전)로 나눠 단계마다 가짜 값으로 프리뷰에서 확인.
  `ik_foot_*` 가상 본 없이도 P3 를 끝낼 수 있게 발목 본을 직접 읽는다(Warping 때 `Item` 하나만 교체).
- 한 일: [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P3 아래 "P3 풀이" 절 추가. **계획의 빈틈 3개 정정** — 보정량 공식(`Hit.Z + FootSoleOffset − 발 Z` 는 걷는 중 발 들림을 지운다 → `dZ = Hit.Z`), `FootSoleOffset` 시작값 17 → 0, 골반 이동 `Offset Transform`(로컬 축) → `Set Translation`(Global). P0 트레이스 칸 · 4장 위험 · P4 `Alpha` 줄 갱신.
- 대기: 실행은 사용자. `CR_Vivian_FootIK` 의 현재 그래프는 읽지 못했다 — 5.8 의 새 에셋 클래스 `ControlRigRuntimeAsset` 을 `unreal-mcp` Control Rig 툴이 받지 않는다. 폴 벡터 방향(+Y) · 쿼터니언 곱 순서 · 프리뷰 장면의 트레이스는 에디터 미확인(풀이에 표시). 에셋은 고치지 않았다.

## 2026-12-16

> [!summary] **Foot IK P2 피드백 1회차 — 레이어 자리 · `FootIKAlpha` 계산** `#foot-ik` `#anim-blueprint` `#anim-layer` `#review` `#mcp`
- 요청: "A000020_foot_ik_control_rig_plan 작업을 이제 진행하고 있어. 계획서의 P2 의 2) 인 'Blueprint Thread Safe Update Animation 함수에 노드 추가' 까지 작업을 했어. 작업 진행에 관련된 리뷰 문서를 작성해".
- 진단(`unreal-mcp`): 함수 그래프가 계획과 같다 — `Set bIsFalling` 뒤에 `NOT` → `AND bUseFootIK` → `Select Float`(1.0 / 0.0) → `FInterp To Constant` → `Set FootIKAlpha`. 컴파일 오류 · 경고 없음.
  요청보다 더 나가 있다 — `ALI_Humanoid_Layers` 의 `LL_SkeletalControls`(입력 5개), 템플릿의 통과 구현, AnimGraph `Slot → LL_SkeletalControls → Inertialization`, 레이어 노드 `FootIKAlpha` 핀 연결까지 됨.
  계획서의 미확인 항목 두 개("ALI 레이어 입력 핀" · "템플릿이 ALI 구현")가 5.8.4 에서 되는 것으로 확인됐다.
- 고칠 것: `bUseFootIK` 기본값이 false(계획 true) → `FootIKAlpha` 가 항상 0. `ABP_Template_Humanoid` 미저장.
- 한 일: [B000080-review](review/B000080_foot_ik_p2_r1.md) 작성. [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P2 표 1 ~ 3번째 줄 ✅ · 4번째 ◐, "확인 수준" 메모 갱신, 피드백 기록 링크, 풀이 2) 에 `Get DeltaTime` / `Get Delta Time` 구분(로그에 남은 16:30 컴파일 오류가 계기)과 Bool 기본값 주의 추가. README 트리 추가.
- 재확인(같은 날): `bUseFootIK` 기본값 true(자식 `ABP_Vivian` 도 true) · 저장됨 → B000080-review `완료`, 계획서 P2 넷째 줄 ✅.
- 대기: PIE 에서 값 확인, `ABP_Vivian_Layers` · `AnimLayerClass`. 읽는 도중 MCP 로 컴파일을 한 번 실행했다(저장 · 그래프 수정 없음). 에셋은 커밋하지 않음.

> [!summary] **Foot IK 계획서 P2 풀이 — `FootIKAlpha` 를 Thread Safe Update 에서 계산하는 법** `#foot-ik` `#anim-blueprint` `#thread-safe` `#plan`
- 요청: "A000020_foot_ik_control_rig_plan 계획대로 작업을 진행중이야. p2 에서 '템플릿 Thread Safe Update 에서 입력 핀 값 계산 — FootIKAlpha = (bUseFootIK AND NOT bIsFalling) 을 0 ↔ 1 로 보간' 라는 부분을 어떻게 구현하면 좋을지 이해를 못했어. 더 자세히 설명한 설명문을 계획서에 추가해줘".
- 판단: 참 / 거짓을 0 ~ 1 숫자로 바꾸고 `FInterp To Constant` 로 일정 속도 보간(걸리는 시간 = 1 ÷ 속도, 시작값 8 → 0.125초). 변수 3개(`bUseFootIK` · `FootIKBlendSpeed` · `FootIKAlpha`), 노드 5개(`NOT` → `AND` → `Select Float` → `FInterp To Constant` → `Set`)를 `Set bIsFalling` 뒤에 잇는다. 자기 변수만 읽으므로 Property Access 불필요.
  스위치 `bUseFootIK` 는 지금은 기본값 true 인 변수로 두고, A000030-plan 의 `AnimFeatures.bFootIK` 는 그 계획서를 만들 때 Property Access 로 잇는다.
  5.8 엔진 소스로 확인 — `KismetMathLibrary` 는 클래스 전체가 `BlueprintThreadSafe`, `BlueprintThreadSafeUpdateAnimation(float DeltaTime)`.
- 한 일: [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) P2 아래 "P2 풀이" 절 추가 (조각별 뜻 · 값의 흐름 · 변수 · 노드 순서 · 프레임별 숫자 예 · 확인표 · 튜닝). P2 표 넷째 줄에 안내 한 줄.
- 대기: 실행은 사용자. ALI 레이어 입력이 Linked Anim Layer 노드에 핀으로 나오는지는 5.8 에디터에서 미확인(기존 "확인 수준" 항목). 에셋은 고치지 않았다.

> [!summary] **아이들 브레이크 계획서 — 가만히 둘 때 나오는 1회성 대기 모션** `#idle-break` `#montage` `#character-blueprint` `#plan`
- 요청: "vivian 아바타가 반복되지 않는 idle 모션이 조건을 만족시키면 재생되도록 하고싶어. … 마우스를 제외한 입력 디바이스(키보드, 게임 패드)에 입력을 하지 않으면 … idle 애니 n개 중 하나가 1/n 확률로 재생 … 끝난후 다시 루프인 idle … m 초 이후에 1/n 확률로 … 개선하거나 보완해야할 점이 있다면 개선 시켜. 또 … 어떤 용어로 부르면 좋을지 알려줘. 위 작업에 대한 작업 계획서를 작성해".
- 판단: 용어는 **아이들 브레이크 (Idle Break)**, 이름 `AS_Vivian_Loco_IdleBreak_##`. 로직은 `BP_JUN_CharacterBase`(Tick), 세트는 `BP_Vivian` 의 배열 `IdleBreakAnims`, 재생은 `Play Slot Animation as Dynamic Montage`(`DefaultSlot`) — 템플릿 애님 블푸는 무수정.
  "입력 없음" 은 장치를 가리지 않고 한가한 상태(이동 입력 없음 · 속도 0 · 공중 아님 · 몽타주 없음)가 이어진 시간으로 잰다 — 마우스 이동은 자연히 무시된다. 고친 점: 대기 시간은 범위에서 무작위(8 ~ 15초), 첫 번째도 대기 후, 직전 것 제외 뽑기(스위치로 순수 `1/n`), 이동 · 점프 입력 시 즉시 끊기.
  5.8 엔진 소스로 확인 — 무작위 노드는 `NotBlueprintThreadSafe`(애님 블푸 Thread Safe 함수에서 못 씀 → 캐릭터 BP 에 둔 근거), `Montage Is Playing` 은 칸이 비면 "아무 몽타주" 판정, `Is Any Montage Playing` 은 블렌드 아웃 중에도 참.
- 한 일: [A000060-plan](plan/A000060_idle_break_plan.md) 작성 (B0 ~ B5, 계약 4줄). README 트리 추가.
- 대기: 실행은 사용자. `unreal-mcp` 가 연결되지 않아 `BP_JUN_CharacterBase` 의 현재 그래프는 읽지 못했다. 아이들 브레이크 시퀀스는 아직 없다. 에셋은 고치지 않았다.

> [!summary] **`ToeTipIK_L` · `ToeTipIK_R` 의 정체와 용도 — Foot IK 계획서 8장** `#foot-ik` `#skeleton` `#maya` `#plan`
- 요청: "vivian 아바타에는 발 끝에 위치한 ToeTipIK_L, ToeTipIK_R 본이 있어 … ik_foot_l · ik_foot_r 두 본만 필요하다면 ToeTipIK_L, ToeTipIK_R 은 어떤 용도로 쓸 수 있는지 정리해서 A000020_foot_ik_control_rig_plan 에 정리해줘. … 0010_vivian_rig_04.mb 을 참고해".
- 조사: 마야 원본을 `mayapy` 로 읽기 전용으로 열었다. `ToeTipIK_*` 는 루트 `Armature` 의 자식 · 자식 없음 · 가중치 없음 · 들어오는 연결 없음, 기준 포즈 위치는 `Left_toe` 와 같다(바닥에서 4.9cm). 컨트롤 리그 파일에도 컨스트레인이 없어 애니메이션에서 키가 들어가지 않는다. `HandTipIK_*` 도 같은 처지.
  함께 확인된 것 — 가중치 체인 `Left_leg → Left_knee → Left_ankle → Left_toe`, 루트 본 `Armature` 있음, 발목 높이 17.0cm, `AnkleAux_*` 는 무릎의 자식.
- 판단: 지금은 멈춰 있는 본이라 IK 목표로 못 쓰고, 발목 자리가 아니라 `ik_foot_*` 를 대신하지도 못한다. 발끝을 따라가게 만들면 발의 두 번째 접지점 — 계단 모서리 발끝 보정(7장 3번)에 가장 쓸모 있다. 1단계에서는 쓰지 않고 그대로 둔다.
- 한 일: [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) 에 8장(조사 · 못 쓰는 이유 · 용도 5개 · 따라가게 만드는 방법 3개 · 결정) 추가, P0 에 마야 확인 결과, P1 A안 확정, 4장 위험 2줄, 5장 본 대응표 갱신.
- 대기: 언리얼 시퀀스 안에서 `ToeTipIK_*` 가 실제로 멈춰 있는지는 미확인(마야 쪽에서 추론). 마야 파일 · 에셋은 고치지 않았다.

> [!summary] **콤보 공격 계획서 — 몽타주 섹션 · 입력 창 · 선입력** `#montage` `#combo` `#anim-notify` `#plan`
- 요청: "이제 AM_*_Atk_Combo 에 대한 세팅을 하고싶어. 마우스 좌클릭을 연달아서 클릭하면 콤보공격의 애니인 AS_Vivian_Atk_Combo_01 ~ 03 이 연속으로 애니메이션 되도록 하고싶어. 해당 작업에 대한 계획서를 작성해".
- 판단: 몽타주 하나에 섹션 3개(`Atk1` ~ `Atk3`, 연결 끊음). 입력 창은 엔진 기본 `Montage Notify Window`(`ComboWindow`)를 `Play Montage` 의 `On Notify Begin` · `End` 로 받는다 — `ANS_JUN_AttackWindow` 는 만들지 않는다. 창 전 클릭은 기억(선입력), 다음 타는 섹션 순서로 찾아 `BP_JUN_CharacterBase` 가 타 수 · 섹션 이름을 모른다. 전환은 `Request Slot Group Inertialization` + `Montage Jump to Section`. 템플릿 애님 블푸는 무수정.
  MCP 로 읽은 현재 상태 — 시퀀스 1.0 · 1.0 · 1.667초, 몽타주는 `_01` 하나(1.0초), 공격 그래프는 1타용. 5.8 엔진 소스로 블루프린트 함수와 "새 섹션은 앞 섹션에 자동 연결" 을 확인.
- 한 일: [A000050-plan](plan/A000050_attack_combo_montage_plan.md) 작성 (C0 ~ C6, 계약 4줄). A000010-plan 6장 2번에 링크, README 트리 추가.
- 대기: 실행은 사용자. 타격 프레임(C0) · 섹션 점프 때 Inertialization 이 실제로 이어 주는지(C5)는 미확인. 에셋은 고치지 않았다.

> [!summary] **빌드 화면 크기 전환 계획서 — 작은 · 중간 · 큰 창** `#packaging` `#window` `#game-user-settings` `#plan`
- 요청: "프로젝트 빌드시 작은 화면, 중간화면, 큰 화면으로 볼 수 있는 세팅이 필요해. 해당 세팅을 하는 법을 문서에 추가 혹은 문서로 제작해".
- 판단: 크기는 1280 × 720 · 1600 × 900 · 1920 × 1080 (16:9 창). 방법은 셋 — A 실행 인자 `.bat`(다시 빌드 불필요), B `BP_JUN_PlayerController` 의 `F6` · `F7` · `F8` + Game User Settings, C `Config/DefaultGameUserSettings.ini` 로 첫 실행을 중간 창. B + C 를 채택하고 A 는 바로 쓸 수 있게 적었다. 콘솔 `r.SetRes` 는 Shipping 에 없어 참고로만.
  5.8 엔진 소스로 확인 — 실행 인자(`GameEngine.cpp`), 블루프린트 함수(`GameUserSettings.h`), 첫 실행 설정은 `Version=5` 가 있어야 읽힌다(`GameUserSettings.cpp`), `F1` ~ `F5` · `F9` 는 디버그 키(`BaseInput.ini`).
- 한 일: [B000020-plan](plan/B000020_window_size_presets_plan.md) 작성 (W1 ~ W4, 문제 해결, 미확인). B000010-plan K4 에 링크 한 줄, README 트리 추가.
- 대기: 실행은 사용자. `DefaultGameUserSettings.ini` 가 빌드에 실려 적용되는지는 빌드에서 확인. 에셋 · 설정 파일은 만들지 않았다.

> [!summary] **첫 패키징 실패 진단 — `GameFeatureData` · K1 K2 미반영** `#packaging` `#cook` `#game-features` `#review`
- 요청: "플랜대로 빌드했는데 아래 오류가 발생해 — `Cook failed` … `ExitCode=25 (Error_UnknownCookFailure)` … 또 다른 로그리포트가 있으면 검사하고 오류 원인 파악해".
- 판단: 컴파일은 성공(임시 타깃, 34초 — B000010-plan 위험 1 해소), 쿠킹도 584개를 완주했다. 실패 사유는 쿠킹 로그의 유일한 `Error` — `Asset manager settings do not include a rule for assets of type GameFeatureData`. `AllToolsets` → `GameFeaturesToolset` → `GameFeatures` 로 켜진 플러그인이 내는 오류이고 에디터를 켤 때도 난다.
  별개로 `DefaultEngine.ini` 의 `GameDefaultMap` 이 아직 템플릿 레벨이고 `DefaultGame.ini` 에 패키징 설정이 없어, 쿠킹 결과에 `LVL_JUN_AnimTest` 가 없다.
- 한 일: [B000070-review](review/B000070_packaging_k3_r1.md) 작성. B000010-plan K3 에 피드백 기록, 6장에 `GameFeatureData` 줄, 4장 위험 1 · 2 에 확인 결과. README 트리 추가.
- 대기: 사용자가 Asset Manager 항목 추가 · K1 K2 재설정 후 다시 패키징. 설정 파일은 고치지 않았다.
- 이어서 "빌드 오류에 대한 상황과 해결 과정을 정리한 리뷰 문서를 제작해" → [A000030-review](review/A000030_first_packaging_cook_failure_review.md) 작성 — 시간 순서, 원인을 찾은 순서 · 지운 가설, 플러그인 사슬, 해결 선택지(A 채택 · B C 기각), 해결 진행표(3 ~ 7 미완), 남길 것 6개. 해결은 아직 적용 전이라 `status: 진행`.

> [!summary] **패키징 결과물 폴더 — 저장소 루트 `Build/` 버전 폴더** `#packaging` `#build` `#convention`
- 요청: "패키지 결과로 나온 파일을 모두 D:\D__2050_Project_JUN 경로에 버전 별로 관리하려고 하는데. 경로 구조를 어떻게 하면 좋을지 추천해줘" → "/Build/ 를 제외대상으로 해. 그리고 B000010-plan의 결정 ④ · K0 · 5장 · 7장을 고치고 A000020_unreal_folder_structure 문서에 방금 말한 폴더 구조를 추가해".
- 판단: B000010-plan 은 결과물을 저장소 밖에 두라고 했다(안에 두면 추적 대상으로 보인다). `.gitignore` 에 `/Build/` 를 더하면 저장소 안에 둘 수 있다.
  구조는 `Build/v<3자리>_<구성>_<날짜>/` — 패키징 1회 = 폴더 1개, 번호는 구성과 상관없이 하나로. `Project_JUN/Build/` 는 언리얼이 쓰는 이름이라 피했다.
- 한 일: `.gitignore` 에 `/Build/` 추가. [B000010-plan](plan/B000010_windows_packaging_build_plan.md) 결정 ④ · K0 · K5 · 5장 · 7장(버전 · 커밋 열) 수정. [A000020-convention](conventions/A000020_unreal_folder_structure.md) 에 5장(트리 · 이름 규칙 · `BuildInfo.txt`) 추가. README 트리 설명 갱신.
- 대기: 첫 패키징(K0 ~ K4)은 아직 하지 않았다. `Build/` 폴더도 아직 없다.

> [!summary] **끊긴 소프트 참조(자기 옛 경로) 수정 → `JUN_UE` 툴 Asset Doctor** `#asset` `#soft-reference` `#asset-doctor`
- 요청: "Fix Up Redirectors 해도 아래같은 메시지가 뜬다 — `…/Blueprint/BP_JUN_CharacterBase soft references a missing package: …/Bluprint/BP_JUN_CharacterBase` … 세 파일 백업하고 A 안대로 진행해" → "asset_doctor 라는 이름으로 해당 툴을 만들어 … PC 가 크래시났어. 크래시난 파일 있는지 조사하고 작업 재개해".
- 원인: 폴더 이름을 `Bluprint` → `Blueprint` 로 고친 뒤에도 옛 경로가 리다이렉터가 아니라 **파일 안의 소프트 경로 목록**에 남아 있었다. 에디터로 다시 저장해도 지워지지 않는다.
- 한 일: `000000_Common/Blueprint` 의 `BP_JUN_CharacterBase` · `BP_JUN_GameMode` · `BP_JUN_PlayerController` 에서 옛 경로를 가리키는 이름 테이블 인덱스(4 바이트)를 현재 경로의 인덱스로 덮어썼다 (파일 크기 그대로, 파일당 7 ~ 8 바이트 차이). 원본은 `Project_JUN/Saved/JUN_Backup/2026-12-16_stale_soft_path_fix/` (git 제외 폴더).
  같은 기능을 `JUN_UE` 의 **`A00560_asset_doctor`**(`Tools > JUN > Asset > Asset Doctor...`, UE 5.4+)로 만들었다 — 가이드는 `JUN_UE/Docs/Tools/A00560_AssetDoctor.md`.
- 크래시 조사: PC 가 두 번 꺼졌다(윈도우 이벤트 Kernel-Power 41, 09:10 · 09:33). `git fsck` 정상, Asset Doctor `cli.py scan` 으로 `/Game` 539개 — **손상된 파일 0**, 고칠 수 있는 옛 경로 0.
- 남은 것: `Report only` 13건 — `MM_Attack_*` · `MM_WallJump` · `AS_Vivian_Atk_Combo_01~03` 이 없는 패키지(`/Game/Characters/Mannequins/Animations/EditableAnimations/LS_*`, `/Game/Characters/Mannequins/Meshes/SKM_Manny`)를 소프트 참조한다. 자기 옛 경로가 아니라 다른 에셋이라 툴이 고치지 않는다.

> [!summary] **피직스 질문 — Post Process 없이 하는 길 · 평가 순서** `#physics` `#post-process-anim-blueprint` `#review`
- 요청: "Post Process 를 안쓰고 같은 피직스 세팅을 할 수 있는지 … ABP_Vivian.uasset 이 작동한 뒤에 해당 애님블푸가 출력하는 애니를 Post Process 가 받아서 처리하는 건지 … 문서로 정리해".
- 판단: 할 수 있다 — Linked Anim Layer(`LL_Physics` in `ABP_Vivian_Layers`)가 플레이 화면에서 같은 결과. `ABP_Vivian`(자식, 그래프 편집 불가) · 템플릿(스켈레톤 없음)에는 못 넣는다. Post Process 를 유지하는 이유는 템플릿 무변경 · 미리보기와 시퀀서에서도 동작.
  순서는 엔진 소스(UE 5.7 `SkeletalMeshComponent.cpp`)로 확인 — 메인 평가 → 결과 포즈 · 커브 · 어트리뷰트를 Post Process 의 `Input Pose` 에 복사 → Post Process 평가 → 물리 · 렌더. 메인 커브는 Post Process 로 복사된다.
- 한 일: [A000020-review](review/A000020_physics_post_process_vs_alternatives_review.md) 작성. A000040-plan 결정 표 아래 링크 한 줄, README 트리 추가.
- 대기: 5.8 소스 확인, 자식 애님 블푸가 레이어를 덮어쓸 수 있는지(미확인).

## 2026-12-15

> [!summary] **Vivian 피직스 + 앰비언트 오버레이 계획서** `#physics` `#kawaii-physics` `#additive` `#plan`
- 요청: "이제 움직이는 아바타 vivian 에 대한 피직스 세팅을 할거야 … 허브의 A000010_MayaTool, A000020_JUN_Study 을 보고 내 언리얼 피직스 세팅 수준이 어느정도인지 참고해 … 앰비언트 피직스 애니 … ambient 슬롯 … 더 좋은 방법이 있다면 알려주고 계획서에 기록해."
- 판단: 수준 — 솔버 원리(`JUN_Study` 006000 · 006012 · 006025 · 006075)와 Kawaii 실무 · 마야 툴(`A00080_KWI_creator_V03` · `A00390_WindTool_V03` · `A00410_SecondaryMotion`)은 상급이라 원리는 생략하고, 템플릿 구조에 끼우는 배선을 자세히 썼다.
  피직스는 메시의 **Post Process 애님 블푸** 에 Kawaii, 치마(15줄 × 11본 원형)는 Bone Constraints 로 가로 연결. `PHY_Vivian_v001` 은 자동 생성(dyn 몸체 22개)이라 충돌체 전용으로 정리.
  앰비언트는 Slot · 몽타주 대신 **템플릿 `Idle` 상태 안의 `Apply Additive`** 를 추천 — non-additive 면 몸이 A 포즈로 덮이고, 같은 슬롯 그룹이면 공격 몽타주와 서로 끊고, 켜고 끄는 배선이 필요하다. Slot 안은 "돌풍" 같은 이벤트용으로 확장 과제에 남김. 용어는 "앰비언트 피직스 애니" 대신 **앰비언트 오버레이** 를 제안.
  이 PC 에는 KawaiiPhysics 가 로드되지 않았고(로그), 기존 애니메이션 10개가 `dyn_*` 트랙을 담고 있다 — 키가 움직이는지는 미확인(F0).
- 한 일: [A000040-plan](plan/A000040_vivian_physics_ambient_overlay_plan.md) 작성 — 용어, 수준 · 초점, 지금 상태(dyn 본 그룹표), 앰비언트 설계 비교(A ~ D 안), 위험, 그룹별 솔버표, F0 ~ F8. README 트리 추가.
- 대기: A000010-plan P5-8 · B000010-plan 첫 빌드 후 F0 부터. 에셋은 만들지 않음.

> [!summary] **Windows 실행 파일 빌드 계획서** `#packaging` `#build` `#plan` `#mcp`
- 요청: "피드백대로 에셋을 고쳤고 기대대로 캐릭터가 움직인다 … LVL_JUN_AnimTest 에서 vivian 캐릭터가 움직이는 빌드를 만들고 싶어. 빌드를 하는 법을 안내해주는 plan 문서를 제작해." (Foot IK 계획 전 또는 후)
- 판단: 먼저 B000060 고칠 것 3개를 MCP 로 확인 — `Self` 연결, `AnimSet` 5칸, `AttackMontage` = `AM_Vivian_Atk_Combo` 전부 반영.
  빌드는 **Foot IK 전에 한 번** 권장 — 구성이 가장 단순할 때 통과시켜 두면 뒤에 깨졌을 때 원인을 좁힐 수 있다.
  프로젝트는 블루프린트 전용이고 Game Default Map 이 아직 템플릿 레벨이다. 기본값이 아닌 런타임 플러그인(`GameplayStateTree` · `ModelContextProtocol`) 때문에 임시 컴파일이 필요할 수 있는데, 실제로 일어나는지는 첫 빌드에서야 안다(미확인으로 적음).
  빌드 계획은 애니메이션 분류가 아니라서 `plan/` 에 `B` 분류(빌드 · 패키징 · 배포)를 새로 열었다.
- 한 일: [B000010-plan](plan/B000010_windows_packaging_build_plan.md) 작성 — 용어, 지금 상태, K0(사전 · `Esc` 종료) ~ K5(Shipping), 위험, 문제 해결 표, 명령줄 참고. [B000060-review](review/B000060_character_p5-5_p5-8_r1.md) 를 `완료` 로. A000010-plan P4 · P5-4 ✅ 와 P5 현재 상태 메모. README 에 `B` 분류 줄 · 트리 추가.
- 대기: A000010-plan P5-8 6줄 → B000010-plan K0 ~ K4 → A000020-plan. 에셋(`.uasset`)은 커밋하지 않음.

> [!summary] **첫 플레이 피드백 — A 포즈 · 입력 없음 · Accessed None** `#character` `#input` `#anim-blueprint` `#review` `#mcp`
- 요청: "고칠점을 고쳤어. P5-7 까지 진행 … vivian 아바타는 등장하는데 A 자 포즈로 서있고 움직임을 받지않아" + `Accessed None … AddMappingContext` 로그. "피드백 문서 작성해".
- 판단: 원인이 둘이다. ① `BP_JUN_PlayerController` 의 서브시스템 노드 Player Controller 핀이 비어 있어 결과가 `None` → IMC 미등록 → 입력 없음 + 오류.
  ② `ABP_Vivian` 의 `AnimSet` 변수 5칸이 전부 `None`(애니메이션은 Asset Override 쪽에 들어가 있음) → A 포즈.
  둘 다 앞선 피드백이 놓쳤다 — B000050 은 빈 핀을 "자기 자신이 들어간다" 고 가정했고, B000030 은 P4 를 저장본 참조만 보고 ✅ 했다.
  추가로 `BP_Vivian.AttackMontage` 가 마네킹 `MM_Pistol_Fire_Montage` 이고, `AM_Vivian_Atk_Combo` 는 이 PC 에 없다(다른 PC 에서 만든 것으로 추정).
  맞게 된 것 — B000050 고칠 것 3개, `BP_Vivian` 메시 · 캡슐, 속도 294 / 544 와 블렌드스페이스 축 일치, GameMode.
- 한 일: [B000060-review](review/B000060_character_p5-5_p5-8_r1.md) 작성. [B000050-review](review/B000050_character_p5-3_p5-4_r1.md) 반영 결과를 채우고 `완료` 로(놓친 것 명시). 계획서 P4 ✅ → ◐, P5-3 ✅, P5-4 에 `Self` 연결 줄 추가, P5-8 표 보강. README 트리 추가.
- 대기: `Self` 연결, `AnimSet` 5칸, 몽타주 재생성 → P5-8 확인표. 고친 뒤의 동작은 아직 확인하지 않음. 에셋(`.uasset`)은 커밋하지 않음.

> [!summary] **P5-3 · P5-4 피드백 (BP_JUN_CharacterBase · BP_JUN_PlayerController)** `#character` `#input` `#review` `#mcp`
- 요청: "P5-3. , P5-4. 까지 작업을 했어. BP_JUN_CharacterBase, BP_JUN_PlayerController 를 문서와 비교해서 피드백 문서를 만들어줘" + "pc 가 두번이나 크래시가 났어. 크래시난 파일 있는지 확인하고 작업 재개해".
- 판단: 크래시는 언리얼이 아니라 PC 전체 종료(`Kernel-Power 41`, 16:29 · 16:35)였다. 12월 14일 이후 저장된 `.uasset` 21개의 머리 · 꼬리 태그가 정상이고 복구 대상 패키지도 없어 **손상 파일 없음**.
  `unreal-mcp` 로 두 BP 의 그래프 · 컴포넌트 · 클래스 기본값 · 의존 관계를 읽었다. 뼈대는 계획대로이고 `BP_JUN_CharacterBase` 의 Vivian 참조는 0개.
  고칠 것 — 두 BP 가 미저장 상태(옛 경로 `Bluprint` 문자열도 저장본에 남음), `Rotation Rate` 500 이 Yaw 가 아니라 Pitch 칸, `IA_Attack_Combo` 가 `Started` 가 아니라 `Triggered`(누르고 있으면 공격 반복).
- 한 일: [B000050-review](review/B000050_character_p5-3_p5-4_r1.md) 작성. [B000040-review](review/B000040_character_p5-1_p5-2_r1.md) 반영 결과를 채우고 `완료` 로(`IA_Look` Negate Y 확인). 계획서 P5-1 ✅ · P5-3 ◐ · P5-4 ◐, 피드백 링크, "저장하면 경로가 고쳐진다" 정정, Rotation Rate 칸 순서 · P5-8 `WalkSpeed` 0 확인 줄 추가. README 트리 추가.
- 대기: 고칠 것 3개, P5-5 이후. 에셋(`.uasset`)은 커밋하지 않음.

> [!summary] **P5-1 · P5-2 피드백 (입력 액션 · IMC · 공격 몽타주)** `#input` `#montage` `#review` `#mcp`
- 요청: "P5-2 까지 작업을 했어. 언리얼 에셋을 확인하고 리뷰 문서를 작성해."
- 판단: `unreal-mcp` 로 `IA_*` 타입, `IMC_JUN_Default` 매핑 · Modifier 값, `AM_Vivian_Atk_Combo` 슬롯 · 세그먼트 · 블렌드, 의존 · 참조를 읽었다. 전부 저장된 상태.
  계획대로 된 것 — `IA_Move` · `IA_Look` Axis2D, WASD 의 Swizzle · Negate(축 하나만), 점프 · 달리기 · 공격 키, 몽타주(`DefaultSlot`, `_01` 1개, Blend 0.1 / 0.2).
  고칠 것 — `IA_Look` 의 `Mouse2D` 에 Negate Y 가 없다. `bEnableLegacyInputScales=True` 라 Pitch 배율 −2.5 가 곱해지므로 상하가 반전된다.
- 한 일: [B000040-review](review/B000040_character_p5-1_p5-2_r1.md) 작성. 계획서 P5-1 ◐ · P5-2 ✅ 와 피드백 링크 추가. [B000030-review](review/B000030_abp_template_p3-4_p4_r3.md) 반영 결과 표를 채움(셋 다 P5 중 처리 예정이라 그대로). README 트리 추가.
- 대기: `IA_Look` Negate Y, P5-3 이후. 에셋(`.uasset`)은 커밋하지 않음.

## 2026-12-14

> [!summary] **계획서 피드백을 `review/B*` 로 분리** `#docs` `#review` `#convention`
- 요청: 계획서 일부를 작업하고 피드백을 받는 일이 반복되니, "진단 → 피드백" 문서를 따로 두고 계속 쌓을 경로를 만들자 (`plan_review` 처럼 `{대상}_review` 폴더 제안). 이어서 "추천한 방식대로 진행하고, 다른 PC 에서도 이 방식대로 쓰도록 기억해".
- 판단: 대상별 폴더 대신 기존 `review/` 에 분류 글자 `B`(계획서 실행 피드백)를 더함 — 검토 기록이 한 곳에 모이고, 대상은 frontmatter `target` · `phase` · `round` 로 가리킨다. 피드백 1회 = 파일 1개.
  "기억" 은 git 으로 따라가야 다른 PC 에 닿으므로 저장소 루트 `CLAUDE.md`(신설)와 `docs/README.md` 에 규칙으로 적음 — 이 저장소의 Claude 메모리 폴더는 저장소와 연결돼 있지 않다.
- 한 일: [A000010-plan](plan/A000010_template_anim_blueprint_plan.md) P3-4 의 평가 3회를 [B000010](review/B000010_abp_template_p3-4_r1.md) · [B000020](review/B000020_abp_template_p3-4_r2.md) · [B000030-review](review/B000030_abp_template_p3-4_p4_r3.md) 로 옮기고 계획서에는 링크 목록만 남김. 각 문서에 진단 · 반영 결과 표 추가.
  [README](README.md) 에 "계획서 피드백 문서" 절 · `B` 분류 · 트리 추가. 루트 `CLAUDE.md` 신설.
- 대기: 다음 피드백 때 B000030 의 반영 결과 표 채우기.

> [!summary] **템플릿 애님 블푸 P3 마무리 · P4 확인 + P5 상세 절차** `#abp` `#template` `#character` `#input` `#plan` `#mcp`
- 요청: P4 까지 했고 고칠 부분도 고쳤다 — 계획대로 됐는지 보고 피드백. P5 를 할 건데 뭘 해야 할지 구체적으로 모르겠으니 P5 각 작업의 구체적인 방법을 계획서에 추가.
- 판단: `unreal-mcp` 로 그래프 재확인 + 저장된 `.uasset` 의 참조 경로 + 에디터 로그.
  계획대로 — Property Access 3개 연결, `Grounded → FallLoop` 가 `Velocity.Z <= 0`, `Land → Idle` getter 교체, `Grounded → JumpStart` 크로스페이드 0.05초, 템플릿 저장본에 `Vivian` 문자열 0개 · 컴파일 경고 없음 → P3-4 완료 조건 충족.
  P4 — `ABP_Vivian` 저장본이 5칸 에셋 + `SKEL_Vivian_v001` 참조, 그래프 무편집 (MCP 의 CDO 읽기는 `None` 을 돌려줘 파일 참조를 근거로 삼음).
  다듬을 것 — `Land → Idle` 에 끊어진 `NOT bIsFalling` → `AND` 노드, `BS_Vivian_Loco_WalkRun` 축이 0~100(샘플 0 / 50 / 100)이라 실제 속도와 안 맞음, `AS_Vivian_Jump_Start` 0.87초로 길어 FallLoop 이 거의 안 보임(클립을 줄이거나 규칙에 `OR Velocity.Z <= 0`).
  P5 현재 상태 — `BP_JUN_CharacterBase` · `GameMode` · `PlayerController` 는 빈 껍데기, `BP_Vivian` 은 부모 `None`(옛 `Bluprint` 경로), `IA_Move` · `IA_Look` 이 `Boolean`, `IMC_JUN_Default` 매핑 0개, 공격 몽타주 없음.
- 한 일: [A000010-plan](plan/A000010_template_anim_blueprint_plan.md) — P3-3 · P3-4 · P4 ✅, P3-4 에 3차 확인 기록, **"P5 상세 절차"** 신설(P5-1 입력 값 타입 · IMC 매핑표, P5-2 몽타주, P5-3 `BP_JUN_CharacterBase` 컴포넌트 · 변수 · 이벤트 그래프, P5-4 PlayerController, P5-5 `BP_Vivian` 재생성 · 캡슐 82 / 30 · 메시 오프셋, P5-6 속도 맞추기, P5-7 GameMode · 레벨, P5-8 확인표).
  메뉴 · 노드 이름은 5.8 에서 하나씩 눌러 확인하지 않았다고 문서에 표시. GameMode 가 `BP_Vivian` 을 참조하는 의존 방향 메모 포함.
- 대기: 사용자 P5 작업. 걷기 · 뛰기 실제 속도 측정값을 P2 표에 기록. 에셋(`.uasset`)은 커밋하지 않음.
- 푸시: "docs 푸시해" → 계획서 · 이 일지만 `origin/main` 기반 임시 브랜치로 푸시. 에셋 · `DefaultEngine.ini` 는 제외.

> [!summary] **템플릿 애님 블푸 P3-4 2차본 평가 + 전이 조건 변수화 질문** `#abp` `#template` `#state-machine` `#review` `#mcp`
- 요청: `/Game/JUN` 에셋, 특히 `ABP_Template_Humanoid` 를 관찰 — 계획 P3-4 와 최근 피드백대로 작업했으니 계획서와 비교해 평가하고 고칠 점 · 다음 작업을 안내.
  이어서 ① "고칠 것 2번을 했다. `JumpStart → FallLoop` 조건이 `AS_Vivian_Jump_Start` 라는 특정 에셋의 남은 시간이라 다른 아바타가 못 쓰지 않나 — 전이 조건도 변수화가 되나" ② "그 전이 안의 노드를 지우고 다시 만들었다, 옳은 노드인지" ③ "작업 상황 · 피드백 · 질문을 기록해".
- 판단: 이번에는 에디터가 열려 있어 `unreal-mcp` 로 그래프 노드 · 핀 · 전이 속성을 직접 읽었다(Alias 목록과 전이 방향은 MCP 로 안 읽혀 규칙 내용 · 컴파일 메시지로 맞춤).
  맞음 — AnimGraph 순서, 상태 5개 재생 노드 · 루프, `Grounded → JumpStart` = `bIsFalling AND Velocity.Z > 0`, 비어 있던 전이 4개 채움, 컴파일 경고 0, `ABP_Vivian` 은 그래프 무편집.
  고칠 것 — (1) P3-3 Property Access 3개 여전히 없음 → 실행하면 항상 Idle. (2) 상태 5개가 Vivian 에셋을 직접 참조, `AnimSet` 변수 미사용 → 결정 ② · "구체 에셋 0개" 위반. (3) `Grounded → FallLoop` 가 `Velocity.Y <= 0` — 수평축이라 제자리 점프에서 JumpStart 와 동시에 참, 우선순위도 같음 → `Velocity.Z`.
  질문 ① — 변수화 불필요. `Time Remaining (ratio)` 는 에셋이 아니라 상태 안의 **재생 노드**를 가리키고, 제목의 에셋 이름은 라벨로 남은 것. 라벨이 거슬리면 getter 를 다시 만들거나 전이의 Automatic Rule 을 쓴다.
  질문 ② — 사용자가 만든 것은 `Get Relevant Anim Time Remaining Fraction (JumpStart)` `<= 0.1`. **상태**를 가리키는 getter 라 옳고, 템플릿에는 이전 것보다 더 맞다.
- 한 일: (사용자) 재생 노드 5개를 `AnimSet` 변수 Get 연결로 바꿈 — 노드의 에셋이 전부 `None` 인 것을 MCP 로 확인. `JumpStart → FallLoop` getter 교체.
  (문서) [A000010-plan](plan/A000010_template_anim_blueprint_plan.md) P3-4 에 2026-12-14 평가 · 질문과 답 · 남은 순서 기록, P3-0 의 변수 바인딩 두 항목 ✅.
  확인 중 템플릿을 MCP 로 한 번 컴파일함(저장 안 함, 경고 0).
- 대기: Property Access 3개, `Velocity.Y → Z`, `Land → Idle` getter 교체(아직 `Time Remaining (ratio)` · 라벨 `AS_Vivian_Jump_Land`), 저장 후 Reference Viewer 로 `000010_Vivian` 참조 0개 확인 → P4. `AM_Vivian_Atk_Combo` 는 아직 없음(P5). 에셋(`.uasset`)은 커밋하지 않음.
- 푸시: "docs 푸시해" → 사용자 확인 후 `docs/` 전부(이 항목 + 아래 오전 IK Rig 항목 2개 + 경로 규칙 1줄)를 `origin/main` 기반 임시 브랜치로 푸시. 에셋 · `DefaultEngine.ini`(`bRemoteExecution`)는 제외.

> [!summary] **Vivian IK Rig · Retargeter 이름 정리 + Full Body IK 솔버** `#ik-rig` `#retarget` `#fbik` `#naming` `#mcp`
- 요청: `/Game/JUN/000010_Vivian/Rig` 에 리타게터와 `SK_Vivian_v001` 용 IK Rig 를 만들었으니 이름 · 경로를 규칙에 맞게 고치고, IK Rig 에 Full Body IK 세팅. IK Goal 은 만들지 않는다.
- 판단: 접두사는 [이름 규칙](conventions/A000010_unreal_naming_convention.md) 의 `IKR_` / `RTG_`. IK Rig 는 다른 에셋이 이름으로 참조하므로 `_v###` 를 붙이지 않는다(3장).
  경로는 `Rig/` 그대로 — 리그 데이터이고 Vivian 스켈레톤에 묶인다. 리타게터는 Source · Target IK Rig 가 둘 다 비어 있어 소스를 알 수 없었고, 규칙 문서의 예(`RTG_Mannequin_To_Vivian`)를 따랐다 — 소스가 마네킹이 아니면 다시 바꾼다.
  unreal-mcp 에는 IK Rig 전용 툴이 없고 Python 원격 실행도 꺼져 있어, 솔버 설정은 IK Rig 에디터 UI 를 Slate 자동화로 눌러서 했다.
- 한 일: `IK_Vivian_v001` → `IKR_Vivian`, `RTG_NewRetargeter` → `RTG_Mannequin_To_Vivian` (에디터에서 이름 변경, 참조하는 에셋 0개 · 리다이렉터 남지 않음).
  `IKR_Vivian` 의 Full Body IK 솔버(이미 스택에 1개 있었음) Root Bone = `Hips`. 나머지 솔버 값은 기본(Iterations 20 · Root Behavior Pre Pull). Goal · Bone Settings · Retarget Chain 은 없음.
  저장 후 다시 열어 경고가 *"Missing start bone."* → *"Missing goals."* 로 바뀐 것, 로그 *"ready to run on SK_Vivian_v001"* 확인. [경로 규칙](conventions/A000020_unreal_folder_structure.md) 트리에 두 에셋 추가.
- 대기: IK Goal 생성 · 솔버 연결, 리타게터의 Source / Target IK Rig 지정. 에셋(`.uasset`)은 커밋하지 않음.

> [!summary] **`IKR_Vivian` Retarget Chain 17개** `#ik-rig` `#retarget` `#python`
- 요청: Add New Chain 으로 허리 · 목 · 머리 · 팔 · 다리 · 손가락 체인 생성.
- 판단: Add New Chain 은 하이어라키에서 선택한 본으로 체인을 만들고 **모달** "Add New Retarget Chain" 창을 띄운다 — 창이 떠 있는 동안 에디터가 MCP 호출을 받지 않아 자동화로 버튼을 누를 수 없었다(첫 체인에서 막힘, 창은 추가 없이 닫힘).
  사용자 결정 — Python 원격 실행을 켜고 스크립트로 추가. `DefaultEngine.ini` 에 `bRemoteExecution=True`(멀티캐스트 바인드 `127.0.0.1` · TTL 0 이라 이 PC 안에서만 닿는다).
  체인 이름은 Epic 표준(`Spine` · `LeftArm` …). 실제 부모 관계는 `Chest < Spine` 이라(`UpperBody1` 은 스커트 쪽 가지) 허리는 `Spine → Chest`. 어깨(`Left_shoulder` / `Right_shoulder`)는 요청에 없어 뺐다.
- 한 일: `IKRigController.add_retarget_chain` 으로 17개, Goal 은 전부 `None` (Goal 0개 유지), 저장.
  `Spine`(`Spine → Chest`) · `Neck` · `Head` · `LeftArm` / `RightArm`(`*_arm → *_wrist`) · `LeftLeg` / `RightLeg`(`*_leg → *_toe`) ·
  손가락 좌우 5개씩 — `Thumb`(`Thumb0 → Thumb2`) · `Index` · `Middle` · `Ring` · `Pinky`(`LittleFinger`), 각 `1 → 3`.
- 대기: Pelvis(Retarget Root) 지정, 어깨 체인 여부. Python 원격 실행은 켜 둔 상태.

## 2026-12-13

> [!summary] **원본 · FBX 관리 규칙 + 원본 루트 폴더** `#fbx` `#folder` `#convention`
- 요청: FBX 도 언리얼 폴더 구조와 같은 구조(`E:\011_Project_JUN_Src`)로 관리하려 함 — 방식 평가 · 개선점. 이어서 "개선안을 4장에 반영하고 원본 경로를 계획대로 만들어".
- 판단: 1:1 미러는 좋음. 개선 — 폴더 대소문자 일치(`RIg` → `Rig`), FBX 이름 = 덮어쓸 에셋 이름(`v###` 은 스켈레톤 호환이 깨질 때만, 이력은 마야 씬 `w###`), 미러는 임포트 에셋(`SK_` · `AS_` · `T_`)만, 재임포트 절대 경로를 PC 마다 같게(정션 권장, 미적용), 원본 백업 미정.
- 한 일: [경로 규칙](conventions/A000020_unreal_folder_structure.md) 4장을 4.1 ~ 4.6 으로 다시 씀. 원본 루트에 `000010_Vivian\Texture` · `Animation\{Locomotion, Jump, Combat}` 생성. `Rig` 는 이미 바른 이름이었음(작업 시점 확인).
- 대기: 원본 백업 방법, 재임포트 경로 고정(PC 셋업).

> [!summary] **템플릿 애님 블푸 P3-4 1차본 평가** `#abp` `#template` `#state-machine` `#review`
- 요청: 다른 PC 에서 P3-3 까지 진행했고, 이 PC 에는 `ABP_Template_Humanoid.uasset` 만 동기화됨. 이 에셋으로 P3-4 AnimGraph 를 어느 정도 진행했으니 진행 상태를 파악하고 틀린 점과 이유를 평가. 이어서 "평가를 기록해".
- 판단: 이 PC 에서는 에디터를 열지 않고 `.uasset` 을 직접 분석했다(익스포트 표 · Find-in-Blueprints 색인 · 저장된 컴파일 경고, 커밋된 P3-3 본과 비교, 2026-12-12 에디터 로그).
  맞음 — AnimGraph 순서(`SM → Slot → Inertialization → Output`), 상태 5개, Alias `Grounded`(Idle + Move, Aliased States 등록), Idle ↔ Move 규칙, `Grounded → FallLoop`.
  틀림 — `Grounded → JumpStart` 가 `GroundSpeed > 0`(수평 속도)이라 점프 / 낙하를 못 가름 → `Velocity.Z > 0`. JumpStart · FallLoop 전이가 같은 순간 둘 다 참(계획서 그림에 우선순위가 빠짐) → 조건을 겹치지 않게.
  비어 있음 — 규칙 없는 전이 4개(특히 `FallLoop → Land`), 상태 안 재생 노드 없음, P3-3 Property Access 3개 여전히 없음(실행하면 항상 Idle).
- 한 일: [A000010-plan](plan/A000010_template_anim_blueprint_plan.md) P3-4 를 ◐ 로 바꾸고 평가 · 권장 순서 기록.
- 대기: 사용자 에디터 수정, 나머지 P3 에셋 동기화.
- 푸시: 위 평가 기록 `b98b322` → `origin/main` (문서 2개만).

> [!summary] **docs 잔여 파일 푸시** `#docs` `#push`
- 요청: "doc 의 파일 푸시해".
- 한 일: 작업 트리에 남아 있던 `docs` 변경 — [경로 규칙](conventions/A000020_unreal_folder_structure.md) 표 정렬(내용 변화 없음), 미추적이던 `docs/ChatGPT/G000010_Unreal_AnimationBlueprint_State_Alias_Notes.md`(State Alias 등록 방법 노트) — 과 이 일지를 커밋 · 푸시.
  에셋(`ABP_Template_Humanoid.uasset` 등) · `Project_JUN.uproject` · `Plugins/` · `_Claude_Session.cmd` 는 제외.

## 2026-12-11

> [!summary] **템플릿 애님 블푸 P3-1 ~ P3-3 (unreal-mcp)** `#abp` `#template` `#thread-safe` `#mcp`
- 요청: 에디터를 열었으니 A000010-plan 의 P3-1 ~ P3-3 을 `ABP_Template_Humanoid` 에 작업. P3-4 는 나중에.
- 판단: P3-1 은 이미 만족(`bIsTemplate`, 부모 `AnimInstance`, Root Motion from Montages Only). Thread Safe 함수 안에서 `MovementComponent` 를 직접 Get 하면 컴파일 오류 *"Accessing an object reference is not thread-safe"* → Property Access 가 필수.
  MCP 는 Property Access 노드는 만들 수 있지만 경로(`Path`)를 쓸 수 없음 → 그 3개만 에디터 수작업으로 남김.
- 한 일: 변수 11개(AnimSet 5 · State 4 · Refs 2, 범주 · AnimSet Instance Editable). Event Graph `Initialize Animation` → `Try Get Pawn Owner` → `Cast To Character` → `Character` · `MovementComponent` 저장.
  `BlueprintThreadSafeUpdateAnimation` — `GroundSpeed = VectorLengthXY(Velocity)`, `bShouldMove = GroundSpeed > 3 AND |Accel|² > 0`, `bIsFalling`. 컴파일 · 저장 OK. 계획서 P3-0 ~ P3-3 에 결과 · 수작업 순서 기록.
  문서 `3818b20`. 이어서 요청대로 에셋 `ABP_Template_Humanoid.uasset` 만 따로 커밋(LFS) `162ee87` — 같은 폴더의 `ALI_Humanoid_Layers` 등 나머지는 미추적 그대로.
  푸시는 `origin/main` 기반 임시 브랜치로 문서 · 이 에셋만 올림(미푸시 에셋 커밋 `e4d7c16` 은 제외).
- 대기: Property Access 3개(`Velocity` · `CurrentAcceleration` · `IsFalling`) 에디터 연결, P3-4.

> [!summary] **발 IK · Warping 비교 계획서 2편 + 구조 재점검** `#plan` `#control-rig` `#foot-ik` `#distance-matching` `#warping` `#review`
- 요청: `IA_Attack_Default_0010` · `_0020` 은 콤보의 각 타 → `IA_Attack_Combo` 로 고쳤으니 확인, 오타 · 에셋 이름 수정 확인. 계획: ① ik end bone 으로 발과 바닥 정렬(계단 높이에 실시간으로 맞춤) Control Rig ② Distance Matching · Orientation/Stride Warping 을 쓴 상태 · 안 쓴 상태를 눈으로 비교하는 에셋 — A000010 갱신 또는 새 문서.
- 판단: `IA_Attack_Combo` 하나(각 타는 몽타주 섹션) · `IA_Attack_Empower` 는 다른 버튼 → 좋음. 머티리얼 17개 `MI_Vivian_*` 로 바뀌고 `SK_Vivian_v001` 참조 정상, `lambert1` 삭제 확인.
  **문제** — `Blueprint/` 의 BP 3개와 `Input/` 의 IA 4개 · IMC 는 파일 안 경로가 `Bluprint` · `input` 그대로(수정 시각 · 에디터 저장 로그로 탐색기에서 이름을 바꾼 것으로 판단). `BP_Vivian` 이 `…/Bluprint/BP_JUN_CharacterBase` 를 부모로 참조 → 열면 부모를 못 찾을 가능성. 고치는 순서를 검토 문서 7.3 에 기록.
  계획 — 발 IK 는 템플릿이 아니라 아바타 레이어(`ALI_Humanoid_Layers` 의 `LL_SkeletalControls` → `ABP_Vivian_Layers`)에서 `CR_Vivian_FootIK` 실행. 트레이스 → 발 높이 `dZ` → 골반 `P = min(dZ_L, dZ_R, 0)` → 보간 → Two-Bone IK. IK 목표 본 `ik_foot_*` 는 가상 본(A안) 또는 메시 `_v002`(B안, 루트 본 추가와 묶음).
  비교는 **에셋 하나 + 기능별 스위치(`F_JUN_AnimFeatures`) + 같은 입력을 받는 쌍둥이 OFF/ON**. 순서 SW(새 애니 없음) → DM(스타트 · 스톱 4개, 루트모션 · 거리 커브 · Uniform Indexable 압축) → OW(스트레이프 모드 + 방향 사이클, OFF 판은 2D 블렌드스페이스). 레이어 순서 OW → SW → Foot IK.
- 한 일: 새 계획서 [A000020-plan](plan/A000020_foot_ik_control_rig_plan.md) · [A000030-plan](plan/A000030_locomotion_warping_compare_plan.md). A000010-plan — IA 이름 · 6자리 폴더 · P1 폴더/IA ✅ · 6장에 두 계획서 연결. 경로 규칙 — 폴더 번호 6자리, **"폴더 · 에셋 이름은 에디터에서만 바꾼다"** 규칙, 트리에 `CR_Vivian_FootIK` · `ABP_Vivian_Layers`. 이름 규칙 — "IA 하나 = 버튼 하나", `Atk` Action 에 `Empower`. 검토 문서 7장(재점검), README 트리.
  기능 이름 · 요구 조건은 Epic *Distance Matching* · *Pose Warping* 문서로 확인, 5.8 에디터 직접 확인이 안 된 것은 각 계획서 P0 에 "미확인" 으로 표시.
- 대기: 폴더 대역표, `Blueprint` 폴더 참조 복구(사용자 에디터 작업), 강화 공격 키(오른쪽 클릭 제안).

> [!summary] **애님 시퀀스 접두사 `A_` → `AS_`** `#naming`
- 요청: 이름 규칙 1장에서 Animation Sequence 접두사를 `A_` 대신 `AS_` 로.
- 한 일: 다른 애니메이션 접두사(`BS_` · `AM_` · `AO_` · `AC_`)와 두 글자로 맞고, 검색 때 넓게 걸리지 않아 찬성. 이름 규칙 · 경로 규칙 · 계획서의 `A_` 20줄을 `AS_` 로, 접두사 표 비고에 외부 가이드(Allar)와 다른 이유. `0bb47c9`

> [!summary] **문서 번호 체계 — `<글자><6자리>_제목.md` + frontmatter** `#docs` `#rag`
- 요청: 계획서를 `A000010_` 으로 시작하게(앞으로 문서가 늘고 RAG 를 쓸 수 있어 숫자를 여유 있게). `A` 는 문서 성격에 따른 분류 글자로 `B` · `C` 로 확장. 규칙 문서에도 번호, frontmatter 추가.
  이어서 "규칙 문서도 `A000010` 으로, 폴더마다 A · B 분류" → id 에 폴더 이름을 붙여 구분.
- 한 일: 처음엔 docs 전체 고유(계획서 A · 규칙 B)로 `9266baa`. 폴더별 번호는 ID 가 겹치는 문제(RAG · 링크)를 짚고, 구분자 `-` + `type` 값을 붙이는 안을 제안 → 채택.
  최종: `plan/A000010` · `conventions/A000010` · `A000020`, id = `A000010-plan` · `A000010-convention` · `A000020-convention`. 링크 · README 번호 규칙 갱신. `f923965`
- 참고: README 의 폴더별 글자 뜻(plan A = 애니메이션 · 캐릭터 작업, conventions A = 언리얼 규칙)은 임시로 채운 값 — 사용자 확인 대기.

> [!summary] **`ABPT_` 접두사 — 비추천, 보류** `#naming`
- 요청: 템플릿 애님 블푸 접두사를 `ABPT_` 로 바꾸면 어떨지.
- 판단: 에셋 종류가 같은 Animation Blueprint 라 접두사는 `ABP_` 하나, 템플릿 여부는 `ABP_Template_<Body>` 이름 틀로 구분하는 쪽을 추천. 바꾸지 않음.

> [!summary] **언리얼 프로젝트 공유 범위 — `.gitignore` · `.gitattributes`** `#git` `#gitignore`
- 요청: 프로젝트 전체를 GitHub 로 풀 · 푸시할 계획인데, DerivedDataCache · Saved · ThirdPerson 등 기본 제공 에셋까지 올리는 건 낭비 — 공유 대상을 판단. `.mcp.json` · `_Claude_Session.bat` 은 제외.
- 판단: 직접 만든 것만 — `.uproject` · `Config/` · `Content/JUN/` (~27MB / 전체 ~320MB). 제외 — `DerivedDataCache` · `Intermediate` · `Saved` · `.tmp` 와 템플릿 팩(`Characters`(126MB) · `ThirdPerson` · `LevelPrototyping` · `Input` · `CubeColors` · `Materials` · `__External*`) · `Developers` · `Collections` · `.obsidian/`.
  `Content/JUN` 에셋 25개 모두 `/Game/JUN` 밖을 참조하지 않음을 확인. 단 `DefaultEngine.ini` 의 기본 맵 · 게임모드가 템플릿을 가리키므로 다른 PC 는 Third Person 팩을 설치해야 함.
- 한 일: `.gitignore` (Content 는 `JUN/` 만 허용하는 화이트리스트) + LFS 규칙을 주석으로 꺼 둔 `.gitattributes`. `6ab233e`

> [!summary] **Git LFS 도입** `#git` `#lfs`
- 요청: LFS 가 뭔지 → 사용한도 · 요금제 → "LFS 를 사용하자, 예산 일단 $0".
- 한 일: LFS 설명(포인터 파일 · clean/smudge · 지난 버전은 clone 때 안 받음). 요금은 GitHub Docs 로 확인 — Free 저장 10 GiB · 다운로드 월 10 GiB, 초과는 사용량 과금($0.07/GiB·월, $0.0875/GiB), 다운로드는 저장소 주인에게 청구, 예산 $0 이면 초과 시 그 달 LFS 만 막힘.
  `git lfs install --local`, `.gitattributes` 의 `*.uasset` · `*.umap` 활성화, `.uproject` · `Config` · 에셋 25개 로컬 커밋 — `SK_Vivian_v001`(16MB)이 130바이트 포인터로 들어간 것 확인. `e4d7c16`
- 예산 $0 은 GitHub 웹(Settings → Billing and licensing → Budgets and alerts)에서 사용자가 직접 설정.
- 공부 문서는 `JUN_Study/Graphics/008200_git_lfs_large_binary_assets.md` (JUN_Study `b1811be`, 푸시함).

> [!summary] **언리얼 에셋은 따로 요청할 때까지 푸시 안 함** `#git` `#lfs` `#push`
- 요청: 에셋 이름 · 위치를 당분간 자주 바꿀 수 있어 LFS 대상은 나중에. 에셋 외 파일만 푸시 가능한지 확인 → B 방식으로 푸시. "푸시해" 라고 해도 에셋은 빼고, "언리얼 에셋 푸시해" 일 때만 에셋 푸시.
- 판단: Git 에서 이름만 바꾸면 내용이 같아 재업로드가 없지만, 언리얼에서 rename/move 하면 `.uasset` 안의 경로가 바뀌어 LFS 에 새로 쌓인다 → 나중에 올리는 판단이 맞음.
- 한 일: 기존 커밋을 고치지 않고 — 임시 worktree 브랜치(첫 커밋 기반)에 `.gitattributes` · `.uproject` · `Config` 만 담아 푸시(LFS 대상 0개 확인) → 로컬 `main` 에 병합. `9f2e552`
  규칙은 프로젝트 메모리 `feedback-no-unreal-asset-push` 에 기록.

> [!summary] **텍스처 접두사 `T_` → `TX_`** `#naming`
- 요청: 텍스처 접두사로 `TX_` 를 붙이면 어떨지 → 고쳐.
- 한 일: `AS_` 와 같은 이유(`T_` 는 `Left_` · `Start_` 와 검색이 겹침) + 기존 Vivian 텍스처가 이미 `TX_` 라 찬성. 접두사 표 · 4장(기존 에셋은 접두사 그대로, Owner · 용도 접미사만 추가). `7b35db4` → 푸시 `d58ae0a`

> [!summary] **레벨 폴더 `Map` → `Level`, 접두사 `Lvl_` → `LVL_`** `#folder` `#naming`
- 요청: 검증용 레벨 경로를 `Map` 대신 `Level` 로(Map 은 매핑 에셋 같은 인상). 이어서 레벨 접두사도 다른 에셋처럼 모두 대문자 `LVL_` 로. Allar 가 뭔지 설명.
- 한 일: `Level` 은 `Lvl_` 접두사 · 에디터 용어와 맞고 Normal Map · Input Mapping · Size Map 과 안 겹쳐 찬성 → 경로 규칙 · 계획서. `bb69897` → 푸시 `96b402b`
  `LVL_` 은 대소문자 섞인 유일한 접두사였고, 템플릿과 맞추던 이유가 약해져 찬성 → 3문서 5곳, 템플릿 실제 이름 `Lvl_ThirdPerson` 은 예외로 유지. `f8e01a4` → 푸시 `591c5b7`
  Allar = Michael Allar 의 커뮤니티 스타일 가이드(`Allar/ue5-style-guide`), 이 프로젝트가 출발점으로 삼고 `AS_` · `TX_` · `Level/` 에서 다르게 정한 것을 표로 설명.

> [!summary] **Content 경로 구조 검토 — 검토 문서 `review/A000010`** `#review` `#folder` `#input`
- 요청: 경로 규칙대로 프로젝트를 구성했는데 ① 폴더 번호를 6자리로(에셋 종류 확장 대비) ② `IA_Attack` 을 기본 · 강화 공격으로 종류와 번호를 나눔 — 목적대로 잘 만들었는지, 문서대로 경로 · 에셋을 잘 만들었는지 확인. 이어서 질문과 피드백을 문서로.
- 판단: 6자리는 괜찮지만 앞자리 **대역표**를 정해야 목적이 산다. IA 는 "버튼" 이라 `Default` / `Empower` 분리는 좋고 `_0010` · `_0020` 번호 분리는 비추천(콤보는 몽타주 섹션, 키가 모자람) → `IA_Attack_Light` · `IA_Attack_Heavy` 제안.
  점검: 에셋 파일의 참조 문자열로 Common → Vivian 참조 0개 · 템플릿 참조 없음 · 옛 경로 참조 없음 확인. 고칠 것 — `Bluprint` · `Animaion` 오타, `input` 소문자. 확인할 것 — `LVL_JUN_AnimTest` 가 `Lvl_ThirdPerson` 참조, `IMC_JUN_Default` 에 IA 없음, 머티리얼 Owner 누락 · 실제 MI 여부 · `lambert1`, 기본 맵 · 게임모드, 빈 `Plugins/JUN`.
- 한 일: `docs/review/` 신설(`type: review`, id `A000010-review`), 질문 원문 · 판단 · 점검표 · 답변 대기 항목 기록, README 트리 · 글자 표 · frontmatter 양식에 review 추가. `260102b` → 푸시 `b56517b`
- 답변 대기: `IA_Attack_Default_0010` · `_0020` 의 뜻, 폴더 대역표를 어떻게 나눌지.

> [!summary] **작업 일지 신설 · 갱신 규칙 기억** `#worklog` `#memory`
- 요청: 작업 일지를 만들어 요청 · 작업 사항을 정리(규칙은 Maya_Python 을 따름). 이후 규칙상 갱신이 필요할 때 갱신하도록 메모리에 기억.
- 한 일: `docs/WORKLOG.md` 신설(frontmatter · `## YYYY-MM-DD` · `> [!summary]` · 월 롤링), README 에 고정 경로 문서로 등록. 프로젝트 메모리 `feedback-worklog-update` — 작업을 커밋할 때 요청을 기다리지 않고 일지를 함께 갱신.

> [!summary] **푸시 기록** `#push`
- `origin/main` (`elom1213/JUN_UE_Project`): `0bb47c9` · `9266baa` · `f923965` → `6ab233e` · `9f2e552` → `d58ae0a` · `96b402b` → `591c5b7` → `b56517b` → 작업 일지(이 문서 신설 · 푸시 기록) → 발 IK · Warping 비교 계획서 + 구조 재점검. 모두 LFS 업로드 대상 0개 확인 후 푸시.
- 미푸시: 에셋 커밋 `e4d7c16` (옛 경로 `0010_Vivian` 기준 25개). 작업 폴더의 새 에셋 폴더(`000000_Common` · `000010_Vivian`)와 `Plugins/` 는 사용자 작업이라 커밋하지 않음.

## 2026-12-10

> [!summary] **이름 · 경로 규칙과 템플릿 애님 블푸 계획서 첫 작성** `#docs` `#naming` `#folder` `#plan`
- 언리얼 에셋 이름 규칙 · Content 경로 구조 규칙 · 템플릿 애님 블푸 + Vivian 자식 애님 블푸 작업 계획서, `docs/README.md` 색인. `f866efb`
- 요청 원문은 이 일지에 남아 있지 않다 (커밋 기록 기준).
