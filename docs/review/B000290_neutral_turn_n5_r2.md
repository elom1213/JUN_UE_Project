---
id: B000290-review
title: A000080-plan N5 피드백 2회차 — +X 를 볼 때 급회전이 안 나오는 것은 사실, 원인은 누른 방향의 Multiply
type: review
status: 완료
created: 2026-12-27
updated: 2026-12-28
target: A000080-plan
phase: [N5]
round: 2
tags: [unreal, blueprint, montage, root-motion, turn-180, vector, review, vivian]
---

# B000290 — A000080-plan N5 피드백 2회차 (급회전 1) ~ 8))

> **상태** 완료 (2.2 의 ① ~ ④ 반영 확인 2026-12-28. PIE 확인은 남음 — 4장)
> **대상** [A000080-plan](../plan/A000080_neutral_start_stop_turn_plan.md) N5 전체 (N6 앞까지) · **작업** 사용자, 에디터 · **피드백** 2026-12-27
> **이전 회차** [B000280-review](B000280_neutral_turn_n5_r1.md)

---

## 0. 요청

> a, d 키를 눌러서 이동 중 회전하는 모션에 대한 테스트를 한 결과는 다음과 같아. 월드방향으로 +x 방향을 바라보며 이동을 하면 회전 모션이 재생이 안되지만 +y 을 보면서 이동하면 회전하는 모션이 재생이 돼. 해당 현상이 사실인지 확인하고 사실이라면 해결방법을 포함해서 지금까지 작업에 대한 리뷰문서를 작성해. 지금은 N6. 확인 · 다듬기 ☐ 이전까지 했어

## 1. 진단

**사실이다.** 누른 방향을 만드는 `Multiply` 두 개가 아직 **벡터 × 벡터**라서, 카메라가 +X 를 보면 누른 방향이 (0, 0, 0) 이 된다. [B000280-review 의 ①](B000280_neutral_turn_n5_r1.md) 과 같은 원인이고, 아직 반영되지 않았다.

- `A` · `D` 만의 문제가 아니다. `W` · `S` 도 같은 방향에서 똑같이 안 나온다.
- 클립 · 몽타주 · `CanTurn` 은 정상이다. **`Multiply` 두 개의 아래 핀만 바꾸면 된다** (2.2 의 ①).

### 1.1 왜 +X 에서만 안 나오나

`A` · `D` 는 `Get Right Vector` 와 `Action Value X` 를 곱해 방향이 된다. 지금은 아래 핀이 `X` · `Y` · `Z` 로 나뉘어 있고 `X` 칸에만 값이 들어가므로, `D` 를 누르면 (1, 0, 0) 을 곱한다.
벡터끼리의 곱은 `X` 는 `X` 끼리, `Y` 는 `Y` 끼리 곱한다.

| 카메라가 보는 쪽 | `Get Right Vector` | 지금 : × (1, 0, 0) | 맞는 것 : × 1 | 급회전 |
|------------------|--------------------|--------------------|---------------|--------|
| **+X** | (0, 1, 0) | **(0, 0, 0)** — 방향이 사라짐 | (0, 1, 0) | 안 나옴 |
| **+Y** | (−1, 0, 0) | (−1, 0, 0) — 우연히 맞음 | (−1, 0, 0) | 나옴 |

+X 를 볼 때 오른쪽은 월드 +Y 인데, `Y` 칸에 0 이 들어 있어 지워진다. 방향이 (0, 0, 0) 이면 `CanTurn` 의 `Dot Product` 가 0 이다. −0.7 보다 작지 않으므로 "반대 방향" 조건에 걸리지 않는다.

**이동은 멀쩡한 이유** — `Act_Move` 는 `Get Right Vector` 와 `Action Value X` 를 따로 받는다. 이 `Multiply` 를 거치지 않는다. 그래서 캐릭터는 제대로 움직이고 급회전만 빠진다.

### 1.2 다른 방향에서는

지금 연결 그대로 15도마다 계산한 결과다. `A → D` 와 `W → S` 가 같다.

| 카메라 (월드 Yaw) | 급회전 |
|-------------------|--------|
| 45 ~ 135도 (+Y 쪽) · 225 ~ 315도 (−Y 쪽) | 나온다 |
| 나머지 (+X 쪽 · −X 쪽) | **안 나온다** |

나오는 쪽에서도 방향이 틀어져 있다. 그래서 정확히 반대를 눌러도 카메라가 60도면 `Left_`, 120도면 `Right_` 가 나온다. 좌우를 키가 아니라 카메라가 정하는 셈이다. ① 을 고치면 이것도 함께 없어진다.

### 1.3 근거와 확인 못 한 것

**근거** — 그래프 · 몽타주 · 기본값은 지금 에디터에 열려 있는 상태를 Python 으로 읽었다(읽기만). 저장된 파일이 아니라 저장 전 변경까지 포함한 값이다.

**확인 못 한 것**

- **이번에는 PIE 를 돌리지 않았다.** `BP_JUN_CharacterBase` 와 `LVL_JUN_AnimTest` 에 저장하지 않은 변경이 있어서, 문제가 생기면 잃을 수 있다.
  1회차에 `W → S` 를 PIE 로 쟀을 때 0도(+X)에서는 안 나오고 90도(+Y)에서는 나왔다. `Multiply` 의 연결은 그때와 같다. `A → D` 는 사용자의 테스트와 1.1 · 1.2 의 계산이 근거다.
- ② 의 `Clear` 로 회전이 한 번에 끝나는지, 7) 의 점프가 회전을 끊는지도 연결로만 봤다.

## 2. 피드백

### 2.1 맞게 한 것

- **섹션 연결 끊기** — 8개가 모두 끊겼다. 1회차의 ② 반영.
- **7) 끊고 나오기** — `Act_Jump` → `Branch`(`bIsTurning`) → True 는 `Montage Stop` 을 거쳐 `Jump`, False 는 바로 `Jump`. `Target` · `Montage` 연결도 맞다. 값 하나만 ④ 에서 고친다.
- **8) 틈** — `TurnMinSpeed` 가 60 이다. 키 사이의 틈을 걷기 0.14초, 뛰기 0.22초까지 받아 준다.
- **정리** — 1회차에 적은 안 쓰는 노드가 거의 다 없어졌다. 샘플 폴더의 `IA_Move` 를 가리키던 노드도 없다.
- `CanTurn` 의 여섯 조건, `GetTurnSection` 의 세 조각, `Act_Turn` 은 그대로 맞다.

### 2.2 고칠 것

**① `Multiply` 두 개의 아래 핀을 `Float` 으로** — 급회전이 안 나오는 원인

찾는 곳은 `BP_JUN_CharacterBase` 의 Event Graph, `IA_Move` 옆에서 `Get Forward Vector` · `Get Right Vector` 의 선을 받는 `Multiply` 두 개다. **두 개 모두** 한다.

1. 아래쪽의 `X` · `Y` · `Z` 칸 중 아무 데나 우클릭한다.
2. `Pin Conversions` 에서 **`To Float (double-precision)`** 을 고른다. 세 칸이 **초록색 핀 하나**로 합쳐진다. 이어져 있던 선은 저절로 끊긴다.
3. 끊긴 선을 다시 잇는다.

```
값 선   :  Get Forward Vector ─► Multiply (첫째) 의 위 핀             (노란 핀, Vector)
값 선   :  IA_Move 의 Action Value Y ─► Multiply (첫째) 의 아래 핀      (초록 핀, Float)
값 선   :  Get Right Vector ─► Multiply (둘째) 의 위 핀               (노란 핀, Vector)
값 선   :  IA_Move 의 Action Value X ─► Multiply (둘째) 의 아래 핀      (초록 핀, Float)
```

두 `Multiply` 의 출력이 `Add` 로 가는 선은 그대로 둔다. 끊겼으면 다시 잇는다.

**다 됐는지 보는 법** — 두 `Multiply` 의 아래에 `X` · `Y` · `Z` 칸이 없고, 초록색 핀 하나에 선이 이어져 있다.

**② `Act_Turn` 두 개의 `SectionName` 을 `Get TurnSection` 에서 받는다** — 1회차의 ③, 아직 그대로다

지금은 `GetTurnSection` 의 출력이 `Set TurnSection` 과 `Act_Turn` 두 개에 모두 꽂혀 있다. 담아 둔 값을 아무도 읽지 않는다.
[Pure 함수는 쓰는 노드마다 다시 계산하므로](../plan/A000080_neutral_start_stop_turn_plan.md#3-1-pure-체크박스--무엇이고-왜-켜나) 거울 캐릭터가 다른 발의 섹션을 받을 수 있다.

```
값 선   :  GetTurnSection 의 SectionName ─► Set TurnSection       (이 선 하나만 남긴다)
값 선   :  Get TurnSection ─► Act_Turn (자기) 의 SectionName
값 선   :  Get TurnSection ─► Act_Turn (거울) 의 SectionName
```

**③ 몽타주의 `Blend Out`** — 1회차의 ④, 지금 0.25

- `Blend Out` : 0.2

**④ `Act_Jump` 의 `Montage Stop`** — 지금 0

- `In Blend Out Time` : 0.1

0 이면 도는 자세에서 점프 자세로 한 프레임에 바뀐다. 도는 중에 점프하면 몸이 툭 튀어 보인다.

### 2.3 개선 제안 — 남은 안 쓰는 노드

아무 데도 이어지지 않았다. 동작에는 영향이 없다.

| 그래프 | 지울 것 |
|--------|---------|
| `CanTurn` | `Set NewVar` · `Print String` |
| Event Graph | 이어지지 않은 `GetTurnSection` 하나 · `Stop Anim Montage` · `Montage Stop` (`Override Blend Out Time` 칸이 있는 것) |

`Set NewVar` 는 클래스 변수 목록에 없는 변수를 가리킨다. 먼저 지우는 것이 좋다.

## 3. 다음 작업 순서

1. ① `Multiply` 두 개 → ② `Get TurnSection` → ④ `Montage Stop` → 컴파일 · 저장
2. ③ 몽타주의 `Blend Out` → 저장
3. PIE 확인
   - 카메라를 **+X · +Y · −X · −Y** 로 두고 각각 `A → D` · `W → S` : 네 방향 모두 한 번만 돈다
   - 카메라를 45도 같은 어중간한 방향에 두고 한 번 더
   - 걷기 · 뛰기(`Shift`) 둘 다
   - `W → S` + `D` 는 오른쪽, `W → S` + `A` 는 왼쪽으로 돈다
   - 도는 중 점프 · 공격이 바로 나온다
4. 모두 되면 N6

정확히 반대로 누르면(`A → D`, `W → S`) 고친 뒤에는 대부분 `Left_` 가 나온다. [좌우가 없는 180도라서 그렇고](../plan/A000080_neutral_start_stop_turn_plan.md#3-2-worlddirection-의-정체) 잘못이 아니다.

## 4. 반영 결과

| 항목 | 상태 | 확인 |
|------|------|------|
| ① `Multiply` 두 개의 아래 핀을 `Float` 으로 | ✅ | 두 개 모두 `Float`. 앞 방향에 `Action Value Y`, 오른쪽 방향에 `Action Value X` |
| ② `Act_Turn` 두 개가 `Get TurnSection` 을 읽기 | ✅ | 자기 · 거울 모두. `GetTurnSection` 은 `Set TurnSection` 에만 이어짐 |
| ③ 몽타주 `Blend Out` 0.2 | ✅ | 0.2. 이 값의 뜻은 [A000080-plan](../plan/A000080_neutral_start_stop_turn_plan.md) N5 의 1-3) |
| ④ `Act_Jump` 의 `Montage Stop` `In Blend Out Time` 0.1 | ✅ | 0.1 |
| 2.3 안 쓰는 노드 정리 | ✅ | 표에 적은 노드가 모두 없어짐 |

2026-12-28 에 에디터에 열려 있는 그래프와 몽타주의 값을 읽어 확인했다.

**아직 확인하지 못한 것** — PIE 는 돌리지 않았다. +X 를 볼 때 실제로 도는지를 포함해 [3장](#3-다음-작업-순서) 의 3번이 남아 있고, 모두 되면 N6 으로 간다.
