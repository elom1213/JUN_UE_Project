---
id: B000020-review
title: A000010-plan P3-4 피드백 2회차 — 템플릿 애님 블푸 2차본 + 전이 조건 변수화 질문
type: review
status: 완료
created: 2026-12-14
updated: 2026-12-14
target: A000010-plan
phase: [P3-4]
round: 2
tags: [unreal, animation-blueprint, template, state-machine, review, mcp]
---

# B000020 — A000010-plan P3-4 피드백 2회차 (2차본 + 전이 조건 변수화 질문)

> **상태** 완료 (남은 지적은 [B000030-review](B000030_abp_template_p3-4_p4_r3.md) 에서 반영 확인)
> **대상** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P3-4 (P3-3 · P3-0 포함) · **작업** 사용자가 에디터에서 P3-4 와 1회차 피드백 반영 · **피드백** 2026-12-14
> **이전 회차** [B000010-review](B000010_abp_template_p3-4_r1.md) · **다음 회차** [B000030-review](B000030_abp_template_p3-4_p4_r3.md)

---

## 0. 요청

> 원문은 남아 있지 않다 — 2026-12-14 WORKLOG 요약.

`/Game/JUN` 에셋, 특히 `ABP_Template_Humanoid` 를 관찰 — 계획 P3-4 와 최근 피드백대로 작업했으니 계획서와 비교해 평가하고 고칠 점 · 다음 작업을 안내.
이어서 ① "고칠 것 2번을 했다. `JumpStart → FallLoop` 조건이 `AS_Vivian_Jump_Start` 라는 특정 에셋의 남은 시간이라 다른 아바타가 못 쓰지 않나 — 전이 조건도 변수화가 되나"
② "그 전이 안의 노드를 지우고 다시 만들었다, 옳은 노드인지" ③ "작업 상황 · 피드백 · 질문을 기록해".

## 1. 진단

**어떤 상황인가** — 1회차 지적 대부분(재생 노드 · 빈 전이 · JumpStart 규칙)이 반영돼 그래프 모양은 완성에 가깝다.
남은 문제는 **실행 시 값이 들어오지 않는 것**(Property Access)과 **템플릿이 Vivian 에 묶인 것**(재생 노드의 에셋 직접 참조), 그리고 축 하나를 잘못 고른 전이 규칙.

**근거** — 열려 있는 에디터에 `unreal-mcp` 로 연결해 그래프 노드 · 핀 연결 · 전이 속성을 직접 읽음, 에디터 로그의 컴파일 결과.

**확인하지 못한 것** — Alias 의 Aliased States 목록과 전이의 출발 · 도착 상태는 MCP 로 읽히지 않는다 — 전이 방향은 규칙 내용과 컴파일 메시지로 맞췄다.

## 2. 피드백

### 2.1 맞게 된 것

- AnimGraph 순서, 상태 5개의 재생 노드와 루프 설정(`Idle` · `FallLoop` · `Move` 루프, `JumpStart` · `Land` 루프 ✗), `Move` 의 X = `GroundSpeed`.
- `Grounded → JumpStart` = `bIsFalling AND Velocity.Z > 0` (B000010 의 1번 반영).
- 비어 있던 전이 4개 — `JumpStart → FallLoop` = 남은 시간 비율 ≤ 0.1, `FallLoop → Land` = `NOT bIsFalling`,
  `Land → Move` = `bShouldMove`, `Land → Idle` = `NOT bIsFalling AND` 남은 시간 비율 ≤ 0.1.
- 전이 8개 모두 Standard Blend · 크로스페이드 0.2초 · Priority Order 1. 14:35 저장본 컴파일 경고 0.
- `ABP_Vivian` — 부모 = 템플릿, 그래프는 `EventGraph` 뿐.

### 2.2 고칠 것 (급한 순)

1. **(P3-3) Property Access 3개가 여전히 없다** — `Set Velocity` 입력 `0,0,0`, `Set bIsFalling` 이 `false`, 가속도 입력 `0,0,0`.
   실행하면 `bShouldMove` · `bIsFalling` 이 항상 거짓이라 **항상 Idle**. P3-3 의 수작업 1~4번 그대로.
2. **상태 5개가 Vivian 에셋을 직접 참조** — 재생 노드에 `AS_Vivian_*` · `BS_Vivian_Loco_WalkRun` 이 박혀 있고 `AnimSet` 변수 5개는 쓰이지 않았다(결정 ② · 완료 조건 "구체 에셋 0개" 위반).
   → 같은 날 사용자가 수정: 재생 노드 5개의 Sequence / Blend Space 를 핀으로 노출해 `AnimSet` 변수 Get 을 연결, 노드에 남은 에셋은 전부 `None` (MCP 로 확인).
   이것으로 P3-0 의 "변수를 플레이어에 바인딩 가능" 두 항목이 5.8 에서 확인됐다.
3. **`Grounded → FallLoop` 가 `Velocity.Y` 를 본다** — `bIsFalling AND Velocity.Y <= 0`. Y 는 수평축이다. 제자리 점프(Y = 0)면 JumpStart 와 동시에 참이 되고
   두 전이의 Priority Order 가 같아 어느 쪽이 이길지 정해지지 않는다. → `Velocity.Z <= 0`. 고치면 조건이 겹치지 않아 우선순위는 그대로 둬도 된다.

### 2.3 개선 제안 (급하지 않음)

- `Grounded → JumpStart` 크로스페이드 0.2초 → 0.05~0.1초 (JumpStart 클립이 0.2~0.4초라 블렌드가 클립 대부분을 먹는다).
- `Land → Idle` 의 `NOT bIsFalling` 은 없어도 된다 (Land 중 다시 떨어지면 Idle 로 간 뒤 `Grounded` 가 받는다).
- `000020_Vivian_Tmp/ABP_Vivian_Tmp` 도 템플릿의 자식으로 남아 있다 — `000020` 은 다음 아바타 자리이므로 검증 후 삭제하거나 `Developers/` 로.

### 2.4 질문과 답 — 전이 조건도 변수화해야 하나?

(`JumpStart → FallLoop` 가 `Time Remaining (ratio) (AS_Vivian_Jump_Start)` 라서 다른 아바타가 못 쓰는 것 아닌가)

- 변수화할 필요 없다. 그 getter 는 **에셋이 아니라 상태 안의 재생 노드**를 가리킨다. 제목의 에셋 이름은 노드를 만들 때 재생 노드에 들어 있던 에셋이 라벨로 남은 것.
- 사용자가 getter 를 지우고 `Get Relevant Anim Time Remaining Fraction (JumpStart)` 로 다시 만들었다 — **상태**를 가리키는 getter 라 에셋도 재생 노드도 이름으로 묶이지 않고,
  라벨에서 Vivian 이름이 사라졌다. `<= 0.1 → Can Enter Transition` 연결 확인. 템플릿에는 이쪽이 더 맞다.
- `Land → Idle` 의 getter 는 아직 옛 노드(`Time Remaining (ratio)`, 라벨 `AS_Vivian_Jump_Land`) — 같은 방식으로 바꾸면 통일된다.
  대안은 전이의 `Automatic Rule Based on Sequence Player in State` (규칙 그래프 없이 재생이 끝나갈 때 전이).

## 3. 다음 작업 순서

Property Access 3개 → `Velocity.Y → Z` → `Land → Idle` getter 교체 → 컴파일 경고 0 → 저장 후 Reference Viewer 에서 `000010_Vivian` 참조 0개 확인(P3 완료) → P4.
P2 에셋은 임포트됨(시퀀스 6개 + `BS_Vivian_Loco_WalkRun` + `AS_Vivian_Atk_Combo_01~03`). `AM_Vivian_Atk_Combo` 는 아직 없다(P5).

## 4. 반영 결과

| 항목 | 결과 | 확인 회차 |
|------|------|-----------|
| 1. Property Access 3개 | ✅ | B000030 |
| 2. 재생 노드 → `AnimSet` 변수 | ✅ (같은 날) | B000020 |
| 3. `Velocity.Y → Z` | ✅ | B000030 |
| 개선 — JumpStart 크로스페이드 | ✅ 0.05초 | B000030 |
| 개선 — `Land → Idle` 의 `NOT bIsFalling` | ◐ 연결은 끊었으나 노드가 남음 | B000030 |
| 개선 — `ABP_Vivian_Tmp` 정리 | ☐ 미확인 | — |
| 질문 — `Land → Idle` getter 교체 | ✅ | B000030 |
