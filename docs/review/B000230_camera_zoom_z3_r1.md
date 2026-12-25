---
id: B000230-review
title: A000090-plan Z3 피드백 1회차 — BeginPlay 의 Set ZoomTarget (맞음 · ZoomMin 이름 끝에 탭 문자)
type: review
status: 진행
created: 2026-12-26
updated: 2026-12-26
target: A000090-plan
phase: [Z1, Z2, Z3]
round: 1
tags: [unreal, camera, zoom, begin-play, blueprint-variable, review]
---

# B000230 — A000090-plan Z3 피드백 1회차 (`BeginPlay` 의 `Set ZoomTarget`)

> **상태** 진행 (2.2 반영 대기)
> **대상** [A000090-plan](../plan/A000090_camera_wheel_zoom_plan.md) Z3 의 1) · **작업** 사용자, 에디터 · **피드백** 2026-12-26
> **이전 회차** 없음

---

## 0. 요청

> Z3. 그래프 의 1) 만 했는데 맞게 했는지 봐줘. "Set ZoomTarget ← CameraBoom → Target Arm Length" 이 햇갈리는데 맞게했는지 모르겠어

## 1. 진단

**Z3 의 1) 은 맞게 했다.** 자리 · 값 연결 모두 계획대로다. 앞 단계의 변수 하나(`ZoomMin`)는 이름 끝에 보이지 않는 **탭 문자**가 들어가 있어 고쳐야 한다.

**근거** — `unreal-mcp` 의 `get_node_infos` 로 핀 연결을 하나씩 따라갔고, 변수 이름 · 기본값 · 입력 에셋은 에디터 Python 으로 읽었다 (2026-12-26, 읽기만 함).

**확인하지 못한 것** — 변수의 Instance Editable 체크 상태. PIE 로 돌려 보지 않았다(휠 이벤트가 아직 없어 화면 변화도 없다).

## 2. 피드백

### 2.1 맞게 한 것

실제 그래프의 연결이다.

```
실행 선 :  Event BeginPlay ─► Set Max Walk Speed ─► Set ZoomTarget ─► Branch
값 선   :  Get CameraBoom ─► Get Target Arm Length ─► Set ZoomTarget 의 ZoomTarget 핀
```

| 단계 | 확인한 것 |
|------|-----------|
| Z3 의 1) | `Set ZoomTarget` 이 `Set Max Walk Speed` 와 `Branch` 사이에 있다. 값은 `CameraBoom` 의 `Target Arm Length`(400)에서 온다 |
| Z1 | `IA_Zoom` 은 Axis1D, `IMC_JUN_Default` 에 `Mouse Wheel Axis` · Modifiers 없음 |
| Z2 | `ZoomMin` 120 · `ZoomMax` 800 · `ZoomStep` 1.15 · `ZoomTarget` 0 · `ZoomFrom` 0 |

### 2.2 고칠 것 — `ZoomMin` 의 이름 끝에 탭 문자

- **문제** : 변수 이름이 `ZoomMin` 이 아니라 `ZoomMin` + 탭이다. 표에서 이름을 복사해 붙일 때 칸 구분용 탭이 함께 들어온 것으로 보인다. 화면에서는 구별되지 않는다.
- **이유** : 노드로 연결해 쓰는 데는 문제가 없지만, 이름으로 찾는 도구 · 스크립트 · 텍스트 검색에서는 `ZoomMin` 이 없는 변수로 나온다. 아직 쓰는 노드가 없는 지금 고치는 것이 가장 쉽다.
- **고칠 방법** : My Blueprint 에서 `ZoomMin` 선택 → `F2` → 전체 선택해 지우고 **직접 입력** `ZoomMin` → Enter → Compile → Save. 기본값이 120 인지 한 번 본다.

### 2.3 질문과 답 — `Set ZoomTarget ← CameraBoom → Target Arm Length` 읽는 법

화살표 두 개의 뜻이 달라서 헷갈리게 적혀 있었다. **계획서의 표기가 문제였다.**

| 표기 | 뜻 |
|------|-----|
| `CameraBoom → Target Arm Length` | `CameraBoom` **에서** `Target Arm Length` 를 꺼낸다 |
| `Set ZoomTarget ← …` | 꺼낸 값을 `ZoomTarget` 에 **넣는다** |

한 문장으로는 **"지금 카메라 거리(400)를 `ZoomTarget` 에 적어 둔다"** 이다. `CameraBoom` 의 길이를 바꾸는 것이 아니라 **읽기만** 한다.
계획서의 해당 줄은 실행 선과 값 선을 나눈 그림으로 고쳤다.

## 3. 다음 작업 순서

1. `ZoomMin` 이름 고치기 (2.2)
2. Compile → **Save** (확인할 때 `BP_JUN_CharacterBase` 가 저장되지 않은 상태였다)
3. A000090-plan Z3 의 2) `TL_Zoom` 만들기 → 3) `Ease` 놓기 → 4) `IA_Zoom` 이벤트
4. Z4 확인

## 4. 반영 결과

| 항목 | 상태 | 확인 |
|------|------|------|
| 2.2 `ZoomMin` 이름의 탭 문자 | ☐ | — |
