---
id: B000010-review
title: A000010-plan P3-4 피드백 1회차 — 템플릿 애님 블푸 AnimGraph 1차본
type: review
status: 완료
created: 2026-12-13
updated: 2026-12-14
target: A000010-plan
phase: [P3-4]
round: 1
tags: [unreal, animation-blueprint, template, state-machine, review]
---

# B000010 — A000010-plan P3-4 피드백 1회차 (템플릿 애님 블푸 AnimGraph 1차본)

> **상태** 완료 (지적 사항 전부 [B000020-review](B000020_abp_template_p3-4_r2.md) · [B000030-review](B000030_abp_template_p3-4_p4_r3.md) 에서 반영 확인)
> **대상** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P3-4 (P3-3 일부 포함) · **작업** 2026-12-12 (사용자, 에디터) · **피드백** 2026-12-13
> **다음 회차** [B000020-review](B000020_abp_template_p3-4_r2.md)

---

## 0. 요청

> 원문은 남아 있지 않다 — 2026-12-13 WORKLOG 요약.

다른 PC 에서 P3-3 까지 진행했고, 이 PC 에는 `ABP_Template_Humanoid.uasset` 만 동기화됨.
이 에셋으로 P3-4 AnimGraph 를 어느 정도 진행했으니 진행 상태를 파악하고 틀린 점과 이유를 평가. 이어서 "평가를 기록해".

## 1. 진단

**어떤 상황인가** — P3-4 의 뼈대(AnimGraph 순서 · 상태 5개 · Alias)는 계획대로 섰지만, 전이 규칙 절반과 상태 안 재생 노드가 비어 있고
P3-3 의 Property Access 가 연결되지 않아 **실행하면 항상 Idle** 인 단계.

**근거** — 에디터를 열지 않고 `.uasset` 을 직접 분석(익스포트 표 · Find-in-Blueprints 색인 · 저장된 컴파일 경고) + 커밋된 P3-3 본과 비교 + 2026-12-12 에디터 로그.

**확인하지 못한 것** — 핀 기본값 일부와 전이 Priority Order 는 파일만으로 확정하지 못했다 — 에디터에서 확인.

## 2. 피드백

### 2.1 맞게 한 것

- AnimGraph `LocomotionSM → Slot 'DefaultSlot' → Inertialization → Output Pose` — 계획 그림과 같은 순서.
- 상태 5개(`Idle` · `Move` · `JumpStart` · `FallLoop` · `Land`), `Entry → Idle`.
- Alias `Grounded` = Idle + Move 를 **Aliased States 목록에 등록**(상태와 선으로 잇지 않음), Global Alias 꺼짐.
- `Idle → Move` = `bShouldMove`, `Move → Idle` = `NOT bShouldMove`, `Grounded → FallLoop` = `bIsFalling`. 전이 블렌드 기본 크로스페이드 0.2초.

### 2.2 틀린 것

1. `Grounded → JumpStart` 규칙이 `bIsFalling AND GroundSpeed > 0.0` — 계획은 `bIsFalling AND Velocity.Z > 0`.
   `GroundSpeed` 는 **수평 속도**(`VectorLengthXY`)라 점프와 낙하를 가르지 못한다. 가르는 기준은 **세로 속도의 부호**다.
   결과: 제자리 점프는 JumpStart 로 가지 않고, 걷다가 턱에서 떨어지면 JumpStart 로 갈 수 있다(P6 "턱에서 떨어짐" 검증과 반대).
   → `Velocity` → `Break Vector` → `Z > 0`.
2. **(계획서의 빈틈)** `Grounded → JumpStart` 와 `Grounded → FallLoop` 가 둘 다 `bIsFalling` 을 써서 점프 순간 **동시에 참**이 된다.
   Priority Order 가 둘 다 기본값으로 보여 어느 쪽이 이길지 정해져 있지 않다. 계획 그림에 우선순위가 빠져 있었다.
   → FallLoop 쪽을 `bIsFalling AND Velocity.Z <= 0` 으로 바꿔 조건이 겹치지 않게 한다(추천). 또는 JumpStart 전이의 Priority Order 를 더 작게(작은 값이 먼저 평가).

### 2.3 비어 있는 것

3. 규칙이 빈 전이 4개 — `JumpStart → FallLoop` · `FallLoop → Land` · `Land → Idle` · `Land → Move` (*"… will never be taken"* 경고).
   가장 급한 것은 `FallLoop → Land` — 지금은 한 번 떨어지면 FallLoop 에서 나오지 못한다. `NOT bIsFalling` 만으로 바로 만들 수 있다.
   (마지막 저장본의 경고 목록에는 이 전이가 빠져 있지만 규칙 노드가 없다 — 에디터에서 확인.)
   나머지 셋은 "남은 시간" 조건이라 4번이 먼저다. 계획 그림의 Land 줄은 이렇게 읽는다 — `Land → Move` = `bShouldMove`, `Land → Idle` = 남은 시간 비율 < 0.1 (또는 *Automatic Rule Based on Sequence Player in State*).
4. 상태 5개가 전부 비어 있다(`Output Animation Pose` 만). 상태마다 Sequence Player / Blend Space Player 를 넣고 `AnimSet` 변수를 연결한다.
   이것이 P3-0 의 미확인 항목(템플릿에서 변수를 플레이어에 바인딩 가능한가)의 실제 확인이다 — 결과를 P3-0 표에 적는다.
5. **(P3-3)** Property Access 3개가 아직 없다 — `Set Velocity` 입력이 고정값 `0,0,0`, `Set bIsFalling` 이 `false`. 이대로면 P3-4 를 다 만들어도 실행 중에는 **항상 Idle** 이다.

### 2.4 동작에 영향 없는 것

JumpStart 상태의 알림 칸 수정 흔적, 지운 전이 번호(3 · 6), 엔트리 노드에 남은 옛 이름 `New State Machine`.

## 3. 다음 작업 순서

⑤ Property Access → ①·② JumpStart / FallLoop 규칙 → `FallLoop → Land` → ④ 상태 재생 노드 → 남은 시간 규칙 3개 → 컴파일 경고 0 확인.

## 4. 반영 결과

| 항목 | 결과 | 확인 회차 |
|------|------|-----------|
| 1. JumpStart 규칙 `Velocity.Z > 0` | ✅ | B000020 |
| 2. JumpStart · FallLoop 조건 겹침 | ✅ (2회차에 `Velocity.Y` 로 잘못 들어가 3회차에 `Z` 로) | B000030 |
| 3. 빈 전이 4개 | ✅ | B000020 |
| 4. 상태 재생 노드 + `AnimSet` 연결 | ✅ (2회차에 에셋 직접 참조 → 같은 날 변수로 교체) | B000020 |
| 5. Property Access 3개 | ✅ | B000030 |
