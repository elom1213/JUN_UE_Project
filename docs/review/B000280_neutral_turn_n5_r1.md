---
id: B000280-review
title: A000080-plan N5 피드백 1회차 — 급회전이 카메라 방향에 따라 안 나오고, 한 번 돌면 다음 회전까지 이어진다
type: review
status: 완료
created: 2026-12-27
updated: 2026-12-28
target: A000080-plan
phase: [N5]
round: 1
tags: [unreal, blueprint, montage, montage-section, root-motion, turn-180, review, vivian]
---

# B000280 — A000080-plan N5 피드백 1회차 (급회전 1) ~ 6))

> **상태** 완료 (② 는 2회차, ① · ③ · ④ 는 2026-12-28 에 반영 확인 — [B000290-review](B000290_neutral_turn_n5_r2.md))
> **대상** [A000080-plan](../plan/A000080_neutral_start_stop_turn_plan.md) N5 의 1) ~ 6) · **작업** 사용자, 에디터 · **피드백** 2026-12-27
> **이전 회차** 없음 (N5 의 첫 피드백). 앞 단계의 [B000260-review](B000260_neutral_start_n4_r2.md) 는 이번에 반영을 확인해서 완료로 바꿨다

---

## 0. 요청

> "N5. 급회전 — 몽타주" 의 "7) 끊고 나오기" 전까지 작업을 했어. 리뷰문서 작성해

## 1. 진단

**뼈대는 다 맞다. 고칠 것은 두 군데가 급하다.**

- **카메라가 어느 쪽을 보느냐에 따라 급회전이 아예 안 나온다.** 누른 방향을 만드는 곱하기 노드의 핀 타입이 다르다 (①).
- **한 번 돌기 시작하면 다음 섹션의 회전까지 이어진다.** 섹션끼리의 연결이 안 끊겼다 (②).

### 1.1 PIE 기록

`IA_Move` 에 스크립트로 입력을 넣어 `W` 를 누르다가 `S` 로 바꿨다.

| 카메라 방향 (월드 Yaw) | 속도 | 결과 |
|------------------------|------|------|
| **0도** (+X 를 봄) | 뛰기 505 | **급회전 없음.** `bIsTurning` 이 한 번도 켜지지 않고 그냥 방향만 바뀐다 → ① |
| 90도 (+Y 를 봄) | 걷기 202 | `Walk_Left_L` 로 바로 돈다. 끝나자 `Walk_Left_R` · `Walk_Right_L` 로 이어진다 → ② |
| 90도 | 뛰기 505 | `Run_Left_R` 로 시작해 남은 섹션 7개를 **약 7.5초 동안** 이어서 재생한다. 그동안 `S` 를 누르고 있어도 앞뒤로 왔다 갔다 한다 → ② |

- 급회전이 나온 두 번 모두 걷기 · 뛰기 섹션을 맞게 골랐고, 거울 캐릭터도 같은 섹션을 재생했다.
- 몽타주가 끝난 뒤 `bIsTurning` 은 false 로 돌아왔다.

### 1.2 근거와 확인 못 한 것

**근거** — 그래프 · 몽타주 · 클래스 기본값은 에디터 Python(텍스트 내보내기, 읽기만), 동작은 `Vivian_Play` 로 PIE. 에셋은 고치지 않았다.

**확인 못 한 것**

- 자세가 자연스러운지는 보지 못했다. 값으로만 쟀다.
- `Right_` 가 맞게 나오는지(`S` + `D`)는 재지 못했다. ② 때문에 앞의 회전이 남아 있어 시험이 겹쳤다. 연결은 맞다.
- ① 의 "약 절반" 은 계산한 것이다. 실제로 돌려 본 것은 0도와 90도뿐이다.

## 2. 피드백

### 2.1 맞게 한 것

- **몽타주** — 클립 8개의 순서, `Start Time` · `End Time`, 섹션 8개의 이름과 시각이 모두 표와 같다. `Blend In` 0.1.
- **변수** — 5개의 타입 · 값 · 카테고리. `BP_Vivian` 의 `TurnMontage` 도 지정했다. `bIsTurning` · `TurnSection` 을 `Transient` 로 둔 것도 좋다. 저장할 필요가 없는 값이다.
- **`GetTurnSection`** — 세 조각과 `Append`. 글자(`Run_` · `Walk_` · `Right_` · `Left_`)와 커브 이름이 정확하다.
- **`CanTurn`** — 조건 여섯 개가 모두 `AND` 에 들어갔다.
- **`Act_Turn`** — `On Blend Out` · `On Interrupted` 둘 다 `bIsTurning` 을 끈다.
- **`IA_Move` 의 실행 선** — `Branch` → 급회전 → 거울 → 첫 `Act_Move` 순서가 맞다. False 쪽도 이어졌다.
- 두 함수의 `Normalize` 가 계획의 `Normalize 2D` 대신 3D 인 곳이 있다. 평지에서는 결과가 같으니 그대로 둬도 된다.

### 2.2 고칠 것

**① 누른 방향 — `Multiply` 의 아래 핀을 `Float` 으로** (6) 누른 방향 만들기)

지금은 `Multiply` 두 개가 **벡터 × 벡터**다. 아래 핀이 `X` · `Y` · `Z` 로 나뉘어 있고, 그중 한 칸에만 입력값이 들어간다.

| | 지금 | 맞는 것 |
|---|------|---------|
| 앞 방향 | `Get Forward Vector` × (0, `Action Value Y`, 0) | `Get Forward Vector` × `Action Value Y` |
| 오른쪽 방향 | `Get Right Vector` × (`Action Value X`, 0, 0) | `Get Right Vector` × `Action Value X` |

벡터끼리 곱하면 `X` 는 `X` 끼리, `Y` 는 `Y` 끼리 곱한다. 그래서 0 을 넣은 칸의 값이 사라진다.

| 카메라 | `Get Forward Vector` | `S` 를 눌렀을 때 지금 | 맞는 값 |
|--------|----------------------|------------------------|---------|
| 0도 | (1, 0, 0) | **(0, 0, 0)** — 방향이 없어진다 | (−1, 0, 0) |
| 90도 | (0, 1, 0) | (0, −1, 0) | (0, −1, 0) |

방향이 (0, 0, 0) 이면 `CanTurn` 의 내적이 0 이라 "반대 방향" 조건에 걸리지 않는다. 계산하면 카메라가 월드 ±Y 에서 약 45도 안쪽을 볼 때만, 곧 **전체 방향의 절반쯤에서만** 급회전이 나온다.

**계획의 빈틈이다.** 6) 에 "다른 핀 : Action Value Y" 라고만 적고 그 핀이 `Float` 이어야 한다는 말을 빠뜨렸다. 계획서도 고쳤다.

**고치는 방법** — `Multiply` 두 개 모두에 한다.

1. 아래 핀(`X` · `Y` · `Z` 로 나뉜 것)에 이어진 선을 끊는다.
2. 그 핀을 우클릭 → `Pin Conversions` 의 `To Float …` 를 고른다. 핀이 초록색 하나로 바뀐다.
3. 다시 잇는다.

```
값 선   :  Get Forward Vector ─► Multiply (첫째) 의 위 핀        (노란 핀, Vector)
값 선   :  IA_Move 의 Action Value Y ─► Multiply (첫째) 의 아래 핀   (초록 핀, Float)
값 선   :  Get Right Vector ─► Multiply (둘째) 의 위 핀          (노란 핀, Vector)
값 선   :  IA_Move 의 Action Value X ─► Multiply (둘째) 의 아래 핀   (초록 핀, Float)
```

**② 섹션끼리의 연결을 끊는다** (1-2) 의 4번)

지금 `Run_Left_L` → `Run_Left_R` → … → `Walk_Right_R` 로 8개가 모두 이어져 있다. 그래서 한 섹션이 끝나면 다음 회전이 나온다.
`bIsTurning` 도 몽타주가 완전히 끝날 때까지 true 라서, 그동안 새 급회전도 막힌다.

- **고치는 방법** — 몽타주를 열고 `Window` → `Montage Sections` → **`Clear`** → 저장.
- **확인** — 그 패널에 한 줄에 하나씩 **8줄**이 보인다.

**③ `Act_Turn` 두 개의 `SectionName` 을 `Get TurnSection` 에서 받는다** (6) 섹션을 고르고 재생하기)

지금은 `GetTurnSection` 의 출력이 `Set TurnSection` 과 `Act_Turn` 두 개, 모두 세 곳에 직접 꽂혀 있다. 담아 둔 `TurnSection` 을 아무도 읽지 않는다.
[Pure 함수는 쓰는 노드마다 다시 계산한다](../plan/A000080_neutral_start_stop_turn_plan.md#3-1-pure-체크박스--무엇이고-왜-켜나). 이번 PIE 에서는 셋이 같은 값이었지만, 같다는 보장이 없고 같은 계산을 세 번 한다.

`Act_Turn` 두 개에 꽂힌 선을 끊고 이렇게 잇는다.

```
값 선   :  GetTurnSection 의 SectionName ─► Set TurnSection       (이 선 하나만 남긴다)
값 선   :  Get TurnSection ─► Act_Turn (자기) 의 SectionName
값 선   :  Get TurnSection ─► Act_Turn (거울) 의 SectionName
```

**④ 몽타주의 `Blend Out` 이 0.25 다** (1-2) 의 6번)

- `Blend Out` : 0.2

급하지 않다. 0.05초 차이라 눈에 잘 띄지 않지만, `End Time` 을 0.2 에 맞춰 잡았다.

### 2.3 개선 제안 — 안 쓰는 노드 지우기

아무 데도 이어지지 않은 노드들이다. 동작에는 영향이 없고, 그래프가 읽기 쉬워진다.

| 그래프 | 지울 것 |
|--------|---------|
| `GetTurnSection` | `Set TurnMontage` · `Append` 하나 · `Get Character Movement` · `Get WorldDirection` |
| `CanTurn` | `Random Bool` · `Normalize` 하나 · `Is Valid` 매크로(물음표 아이콘) |
| Event Graph | `GetTurnSection` 두 개 · `Get bIsTurning` · `IA_Move` 의 값을 읽는 노드 두 개 |

마지막의 `IA_Move` 두 개 중 하나는 우리 것이 아니라 **샘플 폴더(`/Game/Input/Actions/`)의 `IA_Move`** 를 가리킨다. 남겨 두면 블루프린트가 샘플 에셋을 계속 참조하므로 이것은 지우는 것이 좋다.

## 3. 다음 작업 순서

1. ② `Clear` 와 ④ `Blend Out` → 몽타주 저장
2. ① `Multiply` 두 개 → ③ `Get TurnSection` → 컴파일 · 저장
3. PIE 확인
   - 카메라를 **네 방향으로 돌려 가며** `W → S` : 매번 한 번만 돈다
   - `W → S` + `D` 는 오른쪽, `W → S` + `A` 는 왼쪽으로 돈다
   - 걷기 · 뛰기(`Shift`) 둘 다
4. N5 의 7) 끊고 나오기

## 4. 반영 결과

| 항목 | 상태 | 확인 |
|------|------|------|
| ① `Multiply` 두 개의 아래 핀을 `Float` 으로 | ✅ | 2회차에는 벡터 × 벡터였고 그 뒤에 반영. [B000290-review](B000290_neutral_turn_n5_r2.md) 의 ① |
| ② 섹션 연결 끊기 (`Clear`) | ✅ | 8개 모두 다음 섹션이 없음 (몽타주 내보내기로 확인) |
| ③ `Act_Turn` 두 개가 `Get TurnSection` 을 읽기 | ✅ | 2회차 뒤에 반영. [B000290-review](B000290_neutral_turn_n5_r2.md) 의 ② |
| ④ `Blend Out` 0.2 | ✅ | 2회차 뒤에 반영. [B000290-review](B000290_neutral_turn_n5_r2.md) 의 ③ |
