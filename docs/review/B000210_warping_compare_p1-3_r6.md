---
id: B000210-review
title: A000030-plan 1.3 피드백 6회차 — 캐릭터가 셋 = 조작 캐릭터의 Auto Possess Player 가 Disabled
type: review
status: 완료
created: 2026-12-19
updated: 2026-12-19
target: A000030-plan
phase: ["1.3"]
round: 6
tags: [unreal, auto-possess, player-start, game-mode, level-setup, review]
---

# B000210 — A000030-plan 1.3 피드백 6회차 (새 Vivian 이 등장한다)

> **상태** 완료 (2026-12-19, 사용자가 PIE 에서 둘이 같이 움직이는 것을 확인)
> **대상** [A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 3) · **작업** 사용자, 에디터 · **피드백** 2026-12-19
> **이전 회차** [B000200-review](B000200_warping_compare_p1-3_r5.md) (5회차)

---

## 0. 요청

> LVL_JUN_AnimTest 레벨을 보고 상황을 진단해줘. BP_Vivian 을 두개두고 시작을 하면 두개는 움직이지 않아. 오히려 새로운 vivian  이 등장해서 플레이가 돼

## 1. 진단

**`Vivian_Play` 의 `Auto Possess Player` 가 `Disabled` 다.** "플레이어가 이 캐릭터를 조작한다" 는 지정이 없어서 게임 모드가 조작용 캐릭터를 새로 만들었다.

| 레벨의 액터 | 위치 | Auto Possess Player | `MirrorPawns` | |
|-------------|------|---------------------|---------------|---|
| `Vivian_Play` | (0, 0, 302) | **`Disabled`** | `Vivian_Mirror` 1개 | ❌ `Player 0` 이어야 한다 |
| `Vivian_Mirror` | (0, 136, 302) | `Disabled` | 비어 있음 | ✅ |
| `PlayerStart` | (0, 0, 302) | — | — | `Vivian_Play` 와 같은 자리 |

```
지금:    플레이어 → 조작할 폰이 없다 → 게임 모드가 PlayerStart 에 새 BP_Vivian 을 만든다
          새 Vivian     : 입력을 받는다. MirrorPawns 가 비어 있어 아무에게도 전달하지 않는다
          Vivian_Play   : AI Controller 가 빙의. 입력이 오지 않는다 → MirrorPawns 를 쓸 일이 없다
          Vivian_Mirror : 전달받는 것이 없다
고친 뒤:  플레이어 → Vivian_Play → MirrorPawns → Vivian_Mirror
```

**블루프린트와 `MirrorPawns` 지정은 맞다.** 고칠 것은 값 하나다.

**근거와 확인하지 못한 것** — `unreal-mcp` 로 레벨 액터의 값을, 5.8 소스(`Pawn.cpp` · `GameModeBase.cpp`)로 빙의 규칙을 읽었다(2026-12-19). 레벨은 고치지 않았고 PIE 도 돌리지 않았다.

## 2. 피드백

### 2.1 고칠 것

| 순서 | 할 일 |
|------|-------|
| 1 | 아웃라이너에서 **`Vivian_Play`** 를 선택한다 |
| 2 | Details 검색창에 `possess` → `Pawn` 범주의 **Auto Possess Player** 를 **`Player 0`** 으로 |
| 3 | 레벨 저장 → PIE |

- **레벨에 놓은 캐릭터에서 바꾼다.** `BP_Vivian` 블루프린트의 기본값을 바꾸면 거울까지 `Player 0` 이 된다.
- 이름이 비슷한 셋을 구별한다 — `Auto Possess Player`(이것) · `Auto Possess AI`(그대로) · `Auto Receive Input`(관계없음).
- `Vivian_Mirror` 는 손대지 않는다.

### 2.2 하지 말 것

- 게임 모드의 `Default Pawn Class` 를 `None` 으로 바꾸지 않는다. 새 캐릭터는 사라지지만 **조작할 캐릭터도 없어진다.** (계획서에 그렇게 적혀 있던 것을 고쳤다.)
- `PlayerStart` 를 지우는 것도 해결이 아니다. 없으면 게임 모드가 원점 쪽에 만든다.

### 2.3 선택 — 위치

지금 둘은 주로의 패드가 아니라 방 가운데 원판 위에 있다. 같이 움직이는 것을 보는 데는 문제없다.
주로에서 비교할 때 `Vivian_Play` (−1140, 1425, 83), `Vivian_Mirror` (−1140, 1225, 83) 로 옮긴다.

## 3. 다음 작업 순서

1. 2.1 → 캐릭터가 **둘**이고 같이 움직이는지 본다.
2. [B000200-review](B000200_warping_compare_p1-3_r5.md) 2.3 — 발 IK 스위치 연결.

## 4. 반영 결과

| 항목 | 상태 | 확인 회차 |
|------|------|-----------|
| 2.1 — `Vivian_Play` 의 Auto Possess Player = `Player 0` | ✅ 레벨 값 확인 · 사용자 PIE 확인 | 2026-12-19 |
