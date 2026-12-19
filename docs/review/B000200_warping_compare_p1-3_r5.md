---
id: B000200-review
title: A000030-plan 1.3 피드백 5회차 — B000190 반영 확인 · 쌍둥이를 움직이게 하는 다음 작업
type: review
status: 진행
created: 2026-12-19
updated: 2026-12-19
target: A000030-plan
phase: ["1.3"]
round: 5
tags: [unreal, blueprint, mirror-pawns, auto-possess, level-setup, review]
---

# B000200 — A000030-plan 1.3 피드백 5회차 (이제 레벨에 놓으면 된다)

> **상태** 진행 (레벨 작업 대기)
> **대상** [A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 1) · 2) · 3) · **작업** 사용자, 에디터 · **피드백** 2026-12-19
> **이전 회차** [B000190-review](B000190_warping_compare_p1-3_r4.md) (4회차) · **다음 회차** [B000210-review](B000210_warping_compare_p1-3_r6.md) (6회차)

---

## 0. 요청

> B000190_warping_compare_p1-3_r4 대로 에셋을 수정했으니 잘 수정했는지 확인해. 이후 A000020_foot_ik_control_rig_plan 의 어떤 작업을 진행하면 좋을지 설명해줘. 일단 디버그용 캐릭터가 플레이시 같이 움직이는 모습을 보는게 당장의 목적이야

## 1. 진단

**`BP_JUN_CharacterBase` 는 잘 고쳐졌다.** 거울이 같이 움직이는 것을 보려면 남은 일은 **레벨에 캐릭터 둘을 놓는 것**뿐이다.
그 작업은 A000020-plan(발 IK)이 아니라 **[A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이의 "3) 레벨"** 이다. 지금 목적에 A000020-plan 에서 할 일은 없다.

| 항목 | 결과 | |
|------|------|---|
| 캐릭터의 `MirrorPawns` 변수 | 있다. `BeginPlay` 의 `For Each Loop` 가 내 변수를 읽는다 | ✅ |
| 두 번째 `Ignore Actor when Moving` | `Actor` ← `Self` | ✅ |
| `GetMirrors` | 함수를 **통째로 지우고** 부르던 곳을 전부 `Get MirrorPawns` 로 바꿨다 | ✅ 안내보다 더 간단한 방법이고, 빠진 곳이 없다 |
| 이동 · 점프 · 스프린트 · 공격의 전달 | `For Each Loop` 6개 모두 내 `MirrorPawns` → `Target` ← `Array Element` | ✅ |
| `Branch` 의 `False` → `UpdateFeatureLabel` | 이어졌다(개선 제안 반영) | ✅ |
| 컴파일 | 16:42 이후 로그에 오류 없음 | ✅ |
| 컨트롤러의 `MirrorPawns` 변수 | 아직 남아 있다. 읽는 곳이 없어 해는 없다 | ☐ 지우면 끝 |
| 레벨 `LVL_JUN_AnimTest` | 폰이 **하나도 없다**. `PlayerStart` 만 있어 지금 플레이하면 조작 캐릭터 혼자 나온다 | ☐ **다음 작업** |

**근거와 확인하지 못한 것** — `unreal-mcp` 로 변수 · 핀 연결 · 레벨의 액터를, 로그로 컴파일 결과를, 5.8 소스로 빙의 규칙을 확인했다(2026-12-19).
PIE 는 돌리지 않았다. `MirrorPawns` 의 Instance Editable 여부는 읽지 못했다(2.1 의 4 에서 칸이 안 보이면 이것이다).

## 2. 피드백

### 2.1 다음에 할 것 — 레벨에 둘을 놓는다

| 순서 | 할 일 |
|------|-------|
| 1 | `LVL_JUN_AnimTest` 에 `BP_Vivian` 을 **두 개** 끌어다 놓고 이름을 `Vivian_Play` · `Vivian_Mirror` 로 바꾼다 |
| 2 | `Vivian_Play` — Location (−1140, **1425**, 83), Yaw 0. **Auto Possess Player = `Player 0`** |
| 3 | `Vivian_Mirror` — Location (−1140, **1225**, 83), Yaw 0. Auto Possess Player = `Disabled`, **Auto Possess AI = `Placed in World`** (둘 다 기본값 그대로) |
| 4 | `Vivian_Play` 선택 → Details → `MirrorPawns` → `+` → 스포이트로 `Vivian_Mirror` 를 찍는다. 칸이 안 보이면 블루프린트에서 변수의 **Instance Editable** 을 켠다 |
| 5 | **`Vivian_Mirror` 의 `MirrorPawns` 는 비워 둔다** — 서로 지정하면 무한 반복이 된다 |
| 6 | 레벨 저장 → PIE |

- Z 83 = 캡슐 반높이 82 + 여유. 두 패드의 바닥은 높이 0.25cm 로 쟀다.
- **캐릭터는 셋이 아니라 둘이 나온다** (5.8 소스) — `Player 0` 으로 빙의한 폰이 있으면 게임 모드가 새로 만들지 않는다
  (`GameModeBase.cpp` `RestartPlayerAtPlayerStart` — `GetPawn() != nullptr`). `PlayerStart` 와 게임 모드는 건드리지 않아도 된다.
- 레벨의 캐릭터가 직접 빙의하므로 시작 위치는 원판 위 `PlayerStart` 가 아니라 **주로의 패드**다.

### 2.2 볼 것

| ☐ | 확인 | 기대 | 다르면 |
|---|------|------|--------|
| ☐ | 시작 | 캐릭터 둘, 둘 다 머리 위 `OFF` | 하나뿐 → 1 · 하나는 원판 위 → 2 의 `Player 0` |
| ☐ | W · 점프 · 스프린트 · 공격 | 둘이 나란히 같은 동작 | 거울이 가만히 → 4, 그 다음 3 의 Auto Possess AI |
| ☐ | A · D 로 겹치기 | 막히지 않고 통과 | `BeginPlay` 의 `Ignore Actor when Moving` |

**지금은 둘이 완전히 똑같아 보이는 것이 정상이다.** 기능 차이는 아직 만들지 않았다.

### 2.3 그 다음 — 여기서 A000020-plan 이 나온다

둘이 같이 움직이면 **발 IK 가 첫 비교 대상으로 가장 빠르다.** Control Rig 를 이미 만들어 두어서 스위치만 이으면 된다.

| 순서 | 문서 | 할 일 |
|------|------|-------|
| 1 | [A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) P2 풀이 "스위치 값은 어디서 오나" | 템플릿의 Thread Safe Update 맨 앞에서 `bUseFootIK` ← Property Access `Character.AnimFeatures.bFootIK` |
| 2 | 레벨 | `Vivian_Play` 의 `AnimFeatures.bFootIK` ✅, 거울은 ✗ → 라벨이 `IK` · `OFF` 로 갈린다 |
| 3 | A000020-plan **P5** | 계단 · 경사에서 두 캐릭터의 발을 나란히 비교한다 |
| 4 | A000030-plan P3 | Stride Warping |

- **1 을 하면 발 IK 가 기본으로 꺼진다** — `AnimFeatures` 의 기본값이 전부 ✗ 이기 때문이다. 고장이 아니라 2 를 안 한 것이다.

## 3. 다음 작업 순서

1. 2.1 → 2.2.
2. 컨트롤러의 `MirrorPawns` 변수 삭제(선택, 정리).
3. 2.3.

## 4. 반영 결과

| 항목 | 상태 | 확인 회차 |
|------|------|-----------|
| 2.1 — 레벨에 조작 · 거울 배치, `MirrorPawns` 지정 | ◐ 배치 · 지정은 됨. `Vivian_Play` 의 Auto Possess Player 가 `Disabled` | 6회차 (B000210) |
| 2.2 — PIE 에서 둘이 같이 움직임 | ☐ 새 캐릭터가 생겨 셋이 됨 | 6회차 (B000210) |
| 컨트롤러의 `MirrorPawns` 변수 삭제 | ☐ | |
