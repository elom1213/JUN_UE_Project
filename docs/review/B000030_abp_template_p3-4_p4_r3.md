---
id: B000030-review
title: A000010-plan P3-4 · P4 피드백 3회차 — P3 마무리 + 자식 애님 블푸 확인
type: review
status: 진행
created: 2026-12-14
updated: 2026-12-18
target: A000010-plan
phase: [P3-3, P3-4, P4]
round: 3
tags: [unreal, animation-blueprint, template, state-machine, review, mcp]
---

# B000030 — A000010-plan P3-4 · P4 피드백 3회차 (P3 마무리 + 자식 애님 블푸)

> **상태** 진행 (다듬을 것 2번 반영 대기 — 1 · 3번은 2026-12-18 확인)
> **대상** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P3-3 · P3-4 · P4 · **작업** 사용자가 2회차 피드백 반영 후 P4 까지 · **피드백** 2026-12-14
> **이전 회차** [B000020-review](B000020_abp_template_p3-4_r2.md)

---

## 0. 요청

> 원문은 남아 있지 않다 — 2026-12-14 WORKLOG 요약.

P4 까지 했고 고칠 부분도 고쳤다 — 계획대로 됐는지 보고 피드백.
(같은 요청의 "P5 각 작업의 구체적인 방법" 은 피드백이 아니라 계획이라 [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) "P5 상세 절차" 에 들어갔다.)

## 1. 진단

**어떤 상황인가** — **P3-4 완료 조건 충족, P4 완료.** 템플릿은 Vivian 에 묶이지 않고, 자식 애님 블푸는 데이터만 채웠다.
남은 것은 구조 문제가 아니라 **에셋 데이터 쪽**(블렌드스페이스 축 · 점프 클립 길이)과 그래프 청소 — P5 · P6 에서 실제로 움직여 봐야 드러날 것들.

**근거** — `unreal-mcp` 로 그래프 재확인, 저장된 `.uasset` 의 참조 경로, 에디터 로그.

**확인하지 못한 것**
- Property Access 의 경로 문자열은 MCP 로 읽히지 않는다 — PIE 에서 값이 움직이는지로 최종 확인.
- MCP 의 CDO 읽기는 `ABP_Vivian` 의 `AnimSet` 5칸을 `None` 으로 돌려준다 — 툴 쪽 한계로 보고 파일 참조를 근거로 삼았다. 에디터 Class Defaults 에서 눈으로 한 번 확인.

## 2. 피드백

### 2.1 계획대로 된 것

- ✅ Property Access 3개가 `Set Velocity` · `VectorLengthSquared` · `Set bIsFalling` 에 연결됨.
- ✅ `Grounded → FallLoop` = `bIsFalling AND Velocity.Z <= 0`. `Grounded → JumpStart` 크로스페이드 0.05초.
- ✅ `Land → Idle` getter 를 `Get Relevant Anim Time Remaining Fraction (Land)` 로 교체.
- ✅ 템플릿 저장본의 `/Game/` 참조는 자기 자신뿐 — `Vivian` 문자열 0개. 15:34 이후 컴파일 경고 없음. **P3-4 완료 조건 충족.**
- ✅ **P4** — `ABP_Vivian` 저장본이 `AS_Vivian_Loco_Idle` · `BS_Vivian_Loco_WalkRun` · `AS_Vivian_Jump_Start` · `_FallLoop` · `_Land` · `SKEL_Vivian_v001` 을 참조, 그래프는 `EventGraph` 뿐.

### 2.2 다듬을 것

1. ☐ `Land → Idle` 규칙 그래프에 **끊어진 노드**가 남았다 — `<= 0.1` 이 Result 에 직접 연결되고, `NOT bIsFalling` → `AND` 는 출력이 어디에도 안 이어진다. 동작은 맞다(그 조건은 불필요). `Get bIsFalling` · `NOT` · `AND` 세 노드를 지운다.
2. ☐ **`BS_Vivian_Loco_WalkRun` 의 축이 실제 속도가 아니다** — 축 `Speed` 0~100, 샘플 Idle 0 / Walk 50 / Run 100. `GroundSpeed` 는 cm/s(수백)라 조금만 움직여도 Run 으로 붙는다. P2 표대로 축 최대 = 뛰기 속도, 샘플 좌표 = 실제 속도로 고친다 → P5-6.
3. ☐ **`AS_Vivian_Jump_Start` 가 0.87초**(26프레임)로 P2 사양(0.2~0.4초)보다 길다. 기본 점프의 체공이 0.9초 안팎이라 FallLoop 이 거의 안 보이고 JumpStart 가 착지까지 간다.
   → 클립을 줄이거나, `JumpStart → FallLoop` 규칙을 `남은 시간 비율 <= 0.1 OR Velocity.Z <= 0` (정점을 지나면 바로 FallLoop)으로. `AS_Vivian_Jump_Land` 도 0.87초 — 서 있을 때만 끝까지 재생되고 움직이면 `Land → Move` 가 끊으므로 조작은 안 묶인다.
4. 참고 — `AS_Vivian_Loco_Walk_Fwd` / `Run_Fwd` 는 `EnableRootMotion` ✅ + `Force Root Lock` ✅, 공격 3개는 `EnableRootMotion` ✅ + Lock ✗ — P2 규칙대로. 길이: Walk 1.5초 · Run 1.77초 · Atk 1.0 / 1.0 / 1.67초.

## 3. 다음 작업 순서

P5 (계획서 "P5 상세 절차"). 다듬을 것 1번은 아무 때나, 2번은 P5-6, 3번은 P5-8 / P6 의 점프 확인 때 함께.
P4 의 남은 항목 — 애님 블푸 에디터 프리뷰에서 `GroundSpeed` 등을 수동으로 바꿔 각 상태 재생 확인.

## 4. 반영 결과

2026-12-15 [B000040-review](B000040_character_p5-1_p5-2_r1.md) 때 MCP 로 다시 읽음 — 셋 다 P5 진행 중 처리할 항목이라 아직 그대로다.

| 항목 | 결과 | 확인 회차 |
|------|------|-----------|
| 1. `Land → Idle` 끊어진 노드 | ✅ 규칙 그래프에 `<= 0.1` → Result 세 노드만 남음 (2026-12-18) | [B000120](B000120_jump_restart_foot_ik_blend_r1.md) |
| 2. `BS_Vivian_Loco_WalkRun` 축 | ☐ 그대로 — 축 0~100, 샘플 0 / 50 / 100 (P5-6 에서). B000120 때는 보지 않음 | B000040 |
| 3. `AS_Vivian_Jump_Start` 0.87초 | ✅ 클립은 0.87초 그대로, 둘째 방법 반영 — `JumpStart → FallLoop` 규칙에 `OR Velocity.Z <= 0.1` (2026-12-18) | [B000120](B000120_jump_restart_foot_ik_blend_r1.md) |
