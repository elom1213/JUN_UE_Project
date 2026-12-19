---
id: B000190-review
title: A000030-plan 1.3 피드백 4회차 — BeginPlay 의 Get MirrorPawns 컴파일 오류 = 컨트롤러의 변수를 꺼냄
type: review
status: 진행
created: 2026-12-19
updated: 2026-12-19
target: A000030-plan
phase: ["1.3"]
round: 4
tags: [unreal, blueprint, compile-error, variable-target, self-reference, ignore-actor-when-moving, review]
---

# B000190 — A000030-plan 1.3 피드백 4회차 (`Target must have a connection`)

> **상태** 진행 (반영 대기 1개 — 컨트롤러 변수 정리)
> **대상** [A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 1.3 풀이 1)-(b) · 2) · **작업** 사용자, 에디터 · **피드백** 2026-12-19
> **이전 회차** [B000180-review](B000180_warping_compare_p1-3_r3.md) (3회차) · **다음 회차** [B000200-review](B000200_warping_compare_p1-3_r5.md) (5회차)

---

## 0. 요청

> A000030_locomotion_warping_compare_plan  의 "2) 거울 목록은 레벨에서 지정하고, 충돌은 캐릭터가 끈다" 까지 작업했는데 오류가 났어. BP_JUN_CharacterBase 를 분석하고 원인 파악하고 고치는 방법을 알려줘

## 1. 진단

**`BP_JUN_CharacterBase` 에 `MirrorPawns` 변수가 아직 없다.** 그래서 `BeginPlay` 에 놓인 `Get MirrorPawns` 는 **컨트롤러의 변수**를 꺼내는 노드이고, 어느 컨트롤러인지(`Target`) 비어 있어 컴파일이 막혔다.

컴파일 오류 두 줄은 원인이 하나다.

| 로그 (15:54:02) | 뜻 |
|-----------------|----|
| `This blueprint (self) is not a BP_JUN_PlayerController_C, therefore ' Target ' must have a connection.` | 이 변수의 주인은 컨트롤러인데 나는 캐릭터다. 대상을 이어 달라 |
| `Variable node Get MirrorPawns uses an invalid target.` | 위 오류 때문에 뒤따라 나온 것 |

**`Target` 에 컨트롤러를 이어서 해결하지 않는다.** 컴파일은 되지만, 컨트롤러의 목록을 채우던 노드는 이미 지웠으므로 늘 빈 배열이다.

### 1.1 지금 상태

| 항목 | 상태 | |
|------|------|---|
| `BP_JUN_CharacterBase` 의 변수 | `WalkSpeed` · `RunSpeed` · `AttackMontage` · `AnimLayerClass` · `AnimFeatures` — `MirrorPawns` 없음 | ❌ 1)-(b) ① |
| `GetMirrors` | 예전 그대로 `Get Controller` → `Cast` → 컨트롤러의 `MirrorPawns` | ❌ 1)-(b) ② ③ |
| `BeginPlay` 의 `For Each Loop` | `Array` ← 컨트롤러의 `MirrorPawns`, `Target` 비어 있음 | ❌ **컴파일 오류** |
| 두 번째 `Ignore Actor when Moving` | `Actor` 핀이 비어 있다 | ❌ 오류 없이 **동작 안 함** |
| `For Each Loop` 안의 `Is Valid` | 없다 | △ |
| `BP_JUN_PlayerController` | `Get All Actors Of Class` 는 지웠다. 변수 `MirrorPawns` 는 남아 있다 | ✅ 지금은 남아 있는 게 맞다 |

### 1.2 근거와 확인하지 못한 것

- `unreal-mcp` 로 두 블루프린트의 변수 · 핀 연결을, `Saved/Logs/Project_JUN.log` 에서 오류를 읽었다(2026-12-19).
- `Actor` 가 비면 아무 일도 하지 않는 것은 5.8 소스 `PrimitiveComponent.cpp` 의 `IgnoreActorWhenMoving` (`if (Actor)`).
- 블루프린트는 고치지 않았고 PIE 도 돌리지 않았다. 레벨에 놓은 캐릭터의 값은 보지 않았다.

## 2. 피드백

### 2.1 고칠 것 — 이 순서대로

| 순서 | 어디 | 할 일 |
|------|------|-------|
| 1 | `BP_JUN_CharacterBase` · My Blueprint | Variables `+` → `MirrorPawns`. 타입 `BP JUN Character Base` → **Object Reference**, 컨테이너 **Array**, **Instance Editable ✅**, 범주 `Debug` |
| 2 | Event Graph · `BeginPlay` | 지금 있는 `Get MirrorPawns`(`Target` 핀이 **있는** 것)를 **지운다** |
| 3 | 〃 | My Blueprint 의 `MirrorPawns` 를 그래프로 끌어 **Get** → `For Each Loop` 의 `Array` |
| 4 | 〃 · 두 번째 `Ignore Actor when Moving` | 우클릭 → **`Get a reference to self`** → `Actor` 핀에 잇는다 |
| 5 | `GetMirrors` | `Get Controller` · `Cast` · 컨트롤러의 `Get MirrorPawns` · `Cast Failed` 쪽 `Return Node` 를 지운다. 함수 입구 → 남은 `Return Node`, `Mirrors` ← 내 `MirrorPawns` |
| 6 | — | 컴파일. 오류가 0 이어야 한다 |
| 7 | `BP_JUN_PlayerController` | 변수 `MirrorPawns` 를 지운다 → 두 블루프린트 모두 다시 컴파일 · 저장 |

- **1 을 해도 2 의 노드는 저절로 바뀌지 않는다.** 이름이 같아도 주인이 컨트롤러로 정해진 노드다. 지우고 새로 꺼내야 한다.
- **구별법** — 내 변수의 `Get` 노드에는 `Target` 핀이 **없다.** `Target` 이 보이면 남의 변수다.
- **4 가 필요한 이유** — 함수의 `Target` 핀은 비우면 self 지만, `Actor` 같은 **일반 입력 핀은 비우면 없음(None)** 이다. 이대로면 거울 쪽 캡슐은 조작 캐릭터에 계속 막힌다.

```
Event BeginPlay → … → UpdateFeatureLabel → For Each Loop (Array ← 내 MirrorPawns)
   Loop Body → Ignore Actor when Moving  (Target ← 내 CapsuleComponent,             Actor ← Array Element, ✅)
             → Ignore Actor when Moving  (Target ← Array Element 의 CapsuleComponent, Actor ← Self,          ✅)
```

### 2.2 개선 제안

- **`Is Valid`** — `Loop Body` 바로 뒤에 `Is Valid`(Array Element)를 둔다. 레벨의 배열에 빈 칸이 있으면 `Accessed None` 이 난다.
- `BeginPlay` 의 라벨 · 충돌 묶음이 `Branch`(`AnimLayerClass` 확인)의 **True 쪽에만** 있다. `AnimLayerClass` 가 빈 캐릭터에서는 라벨도 충돌 무시도 실행되지 않는다. `False` → `UpdateFeatureLabel` 도 이으면 된다.
- `IA_Move` 근처에 아무 데도 이어지지 않은 `Get Right Vector`(핀이 쪼개진 것)가 하나 남아 있다. 지워도 된다.

### 2.3 맞게 한 것

- `IA_Move` — 방향 벡터가 통째로 이어졌다. B000180 의 고칠 것이 반영됐다.
- `Act_Jump` · `Act_StopJump` · `Act_SetSprint` · `Act_Attack` — 정의와 호출이 모두 맞다.
- 계획서 (c) 의 `For Each Loop(GetMirrors)` — 이동 · 점프 · 스프린트 · 공격 전부 `Target` ← `Array Element`, 값도 맞다. **고칠 필요가 없다.**

### 2.4 로그의 다른 경고 — 이번 오류와 무관

`Accessed None … GetPlayerCameraManager` 가 15:48:37 부터 16번 나왔다. 플레이한 레벨이 아니라 `/Engine/Transient` 의 임시 월드에서 났고 그때 PIE 기록이 없다 — 플레이어가 없는 **에디터 미리보기**에서 `Event Tick` 의 라벨 회전이 돈 것으로 보인다(추정). 게임에서 같은 경고가 나지 않으면 두어도 된다.

## 3. 다음 작업 순서

1. 2.1 의 1 ~ 7.
2. 계획서 3) — 레벨의 **조작 캐릭터**에만 `MirrorPawns` 로 거울을 지정한다. 거울은 비워 둔다.
3. 계획서 6) 의 확인 표.

## 4. 반영 결과

| 항목 | 상태 | 확인 회차 |
|------|------|-----------|
| 2.1 — 캐릭터에 `MirrorPawns` 변수, `BeginPlay` 의 `Get` 교체 (1 ~ 3) | ✅ | 5회차 (B000200) |
| 2.1 — 두 번째 `Ignore Actor when Moving` 의 `Actor` ← Self (4) | ✅ | 5회차 (B000200) |
| 2.1 — `GetMirrors` 에서 `Cast` 제거 (5) | ✅ 함수를 지우고 변수를 직접 읽음 | 5회차 (B000200) |
| 2.1 — 컨트롤러의 `MirrorPawns` 삭제 (7) | ☐ 남아 있음 (해는 없다) | 5회차 (B000200) |
