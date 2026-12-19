---
id: B000160-review
title: A000030-plan 1.3 피드백 1회차 — GetMirrors 함수를 만드는 자리와 방법
type: review
status: 완료
created: 2026-12-19
updated: 2026-12-19
target: A000030-plan
phase: ["1.3"]
round: 1
tags: [unreal, blueprint, function, cast, player-controller, mirror, review]
---

# B000160 — A000030-plan 1.3 피드백 1회차 (`GetMirrors` 함수)

> **상태** 완료 (2회차에서 전부 반영 확인)
> **대상** [A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 1)-(b) · **작업** 사용자, 에디터 · **피드백** 2026-12-19
> **이전 회차** 없음 · **다음 회차** [B000170-review](B000170_warping_compare_p1-3_r2.md)

---

## 0. 요청

> A000030_locomotion_warping_compare_plan 문서대로 작업을 진행중인데 "Get Controller → Cast To BP_JUN_PlayerController → MirrorPawns   (Cast 실패 = 내가 거울이다 → 빈 배열)" 이라는 전달함수를 만드는 법이 이해가 안가. 나는 BP_JUN_CharacterBase 에 해당함수를 만들어야 하는 걸로 이해해서  GetMirrors 함수를 여기에 만들고 있어. 내가 잘 하고있는지 진단하고 이 함수를 만드는 것에 대한 부연 설명을 해줘

## 1. 진단

**자리는 맞다.** `GetMirrors` 는 `BP_JUN_CharacterBase` 에 만드는 함수다. 막힌 이유는 **`BP_JUN_PlayerController` 에 `MirrorPawns` 변수가 아직 없어서** 마지막 노드를 꺼낼 수 없기 때문으로 보인다.
계획서가 이 변수를 뒤쪽 2) 에서 만들게 적어 둔 것이 원인이다(**계획서의 순서 빈틈** — 고쳤다).

### 1.1 근거

`unreal-mcp` 로 에디터에 열려 있는 블루프린트를 읽었다(2026-12-19).

| 항목 | 지금 | |
|------|------|---|
| 함수의 자리 | `BP_JUN_CharacterBase` 의 `GetMirrors` | ✅ |
| `Get Controller` → `Cast To BP_JUN_PlayerController` 의 `Object` | 이어져 있다 | ✅ |
| 출력 핀 | 이름 `NewParam`, 타입 **Boolean** | ❌ `Mirrors`, `BP_JUN_CharacterBase` **배열** |
| 실행 선 | 함수 입구 → `Return Node` 로 바로 감. `Cast` 는 실행 선이 없다 | ❌ `Cast` 를 거쳐야 한다 |
| `BP_JUN_PlayerController` 의 변수 | 하나도 없다 | ❌ `MirrorPawns` 필요 |
| `Act_*` 커스텀 이벤트 5개 | 이름 · 입력 핀이 계획대로 있다. 뒤는 아직 비었고 입력 이벤트가 예전 노드에 그대로 이어져 있다 | ◐ 진행 중. 게임은 예전대로 동작할 상태다 |

### 1.2 확인하지 못한 것

- 함수의 `Pure` 체크 여부(툴로 읽지 못했다). PIE 도 돌리지 않았다.

## 2. 피드백

### 2.1 맞게 한 것

- 함수를 캐릭터 쪽에 만든 것, `Get Controller` 를 `Cast` 의 `Object` 에 이은 것.
- `Act_Move` 의 입력 타입(Vector · Float), `Act_SetSprint` 의 Bool.

### 2.2 고칠 것 (이 순서로)

1. **`BP_JUN_PlayerController` 에 `MirrorPawns` 변수** — 타입 `BP_JUN_CharacterBase` → Object Reference, 컨테이너 **Array**. 컴파일한다.
   이유: `Cast` 뒤에서 꺼낼 대상이다. 없으면 검색해도 나오지 않는다.
2. **`GetMirrors` 의 출력** — `NewParam` 을 `Mirrors` 로, 타입을 `BP_JUN_CharacterBase` Object Reference **Array** 로.
   이유: Boolean 에는 배열을 이을 수 없다.
3. **실행 선** — 입구 → `Cast` → `Return Node`. 노드별 순서는 계획서 1.3 풀이 1)-(b).

### 2.3 질문과 답 — 이 함수가 하는 일

**"나를 조종하는 컨트롤러에게 거울 목록을 물어본다"** 는 함수다. 목록은 컨트롤러가 들고, 캐릭터는 묻기만 한다.

| 부르는 쪽 | `Get Controller` | `Cast` | 돌려주는 값 |
|-----------|------------------|--------|-------------|
| 조작 중인 캐릭터 | `BP_JUN_PlayerController` | 성공 | `MirrorPawns` (거울 1명) |
| 거울 캐릭터 | AI Controller | 실패 | 빈 배열 → `For Each` 가 0번 돈다 |

- **왜 `Cast` 인가** — `Get Controller` 의 출력 타입은 부모 타입인 `Controller` 다. `MirrorPawns` 는 `BP_JUN_PlayerController` 에만 있으므로, "정말 그 컨트롤러인가" 를 확인해야 꺼낼 수 있다.
- **이 함수는 전달을 하지 않는다.** 목록만 준다. 실제 전달은 (c) 의 `For Each Loop` → `Act_*` 가 한다.

## 3. 다음 작업 순서

1. 2.2 의 1 → 2 → 3, 두 블루프린트 컴파일.
2. (a) 의 남은 일 — 입력 이벤트 뒤의 노드를 `Act_*` 뒤로 옮긴다.
3. (c) — 입력 이벤트에서 `Act_*`(self) 와 `For Each Loop(GetMirrors)` 를 부른다.
4. 2) — 컨트롤러 `BeginPlay` 에서 `MirrorPawns` 를 채운다. **이것을 하기 전에는 조작 캐릭터도 빈 배열을 받는다** — 거울이 안 움직여도 정상이다.

## 4. 반영 결과

| 항목 | 상태 | 확인 회차 |
|------|------|-----------|
| 2.2 의 1 — `MirrorPawns` 변수 | ✅ | 2회차 (B000170) |
| 2.2 의 2 — 출력 `Mirrors` 배열 | ✅ | 2회차 (B000170) |
| 2.2 의 3 — 실행 선 | ✅ | 2회차 (B000170) |
