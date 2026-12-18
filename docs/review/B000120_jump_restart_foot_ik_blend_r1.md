---
id: B000120-review
title: 점프 피드백 1회차 — 착지 직후 재점프에서 JumpStart 가 안 나옴 (Land 에서 나가는 점프 전이 없음) · 점프 때 발 IK 가 늦게 풀림 (0.125초)
type: review
status: 진행
created: 2026-12-18
updated: 2026-12-18
target: A000010-plan
phase: [P3-4, A000020-plan P2]
round: 1
tags: [unreal, animation-blueprint, state-machine, jump, foot-ik, review, mcp]
---

# B000120 — 점프 피드백 1회차 (착지 직후 재점프 · 발 IK 가 풀리는 시간)

> **상태** 진행 (고칠 것 2개 반영 대기)
> **대상** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P3-4 (`LocomotionSM`) · [A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) P2 (`FootIKAlpha`) · **작업** 사용자, 에디터 · **피드백** 2026-12-18
> **이전 회차** 없음 (같은 상태기계의 지난 피드백은 [B000030-review](B000030_abp_template_p3-4_p4_r3.md), 같은 `FootIKAlpha` 의 지난 피드백은 [B000080-review](B000080_foot_ik_p2_r1.md))

---

## 0. 요청

> vivan 캐릭터를 플레이 하면서 스페이스바를 눌러 점프를 하면 다음과 같은 현상이 생겨.
> 1. 일단 ABP_Vivian_Layers 를 BP_Vivian 이 쓰지 않도록 세팅하고 점프를 하면 처음에는  AS_Vivian_Jump_Start 이 재생이 되었다가 착지후 바로 다시 점프를 하면 AS_Vivian_Jump_Start  이 재생이 되지 않아. 하지만 착지후 좀 시간이 지난 후 다시 점프를 하면 그제서야 AS_Vivian_Jump_Start  이 재생이 돼. 이 현상이 사실인지 확인하고 개선법을 제안해줘
> 2. ABP_Vivian_Layers 를 세팅하고 점프를 했을 때 발이 ik 에 영향을 받지 않도록 전환되는 시간이 더 빨랐으면 좋겠어. 즉 지금은 전환이 느리게 되는 것 같아서 점프를 하면 어느정도의 프레임동안은  발 끝이 땅에 계속 ik 의 영향을 받아서 붙어있어.
> 위 현상을 개선하기 위한 방법을 정리해서 리뷰 문서를 작성해

## 1. 진단

**두 현상 모두 사실이다. PIE 에서 재현했고, 둘 다 템플릿 `ABP_Template_Humanoid` 에서 고친다.**

| # | 현상 | 원인 | 고칠 곳 |
|---|------|------|---------|
| 1 | 착지 직후 다시 점프하면 `JumpStart` 가 안 나온다 | **`Land` 상태에서 점프로 나가는 전이가 없다.** `Land` 는 클립이 거의 끝나야(0.78초) 풀리는데, 그때는 이미 점프의 정점을 지났다 | 상태 별칭(State Alias)에 `Land` 를 넣는다 — 체크 한 개 |
| 2 | 점프하면 발이 몇 프레임 땅에 붙어 있다 | `FootIKAlpha` 가 1 → 0 으로 가는 데 **0.125초**(60fps 에서 7.5프레임) 걸리고, 그동안 트레이스는 계속 바닥을 잡고 있다 | 꺼지는 속도를 켜지는 속도와 따로 둔다 (8 → 30) |

### 1.1 현상 1 — 착지 직후 재점프에서 `JumpStart` 가 안 나온다

**무슨 일이 벌어지나**

```
        착지                                          Land 가 풀리는 때
          │◀──────────── Land 상태 0.78초 ─────────────▶│
──────────┼──────────────────────────────────────────────┼────────────▶ 시간
          │   ▲ 여기서 Space                             │
          │   캡슐은 바로 뜬다 (점프 자체는 된다)         │
          │   상태기계는 Land 에 그대로 있다              ▼
          │                                    그제서야 Idle → 점프/낙하 판단
          │                                    이때 Velocity.Z 가 이미 ≤ 0 이면 → FallLoop  (JumpStart 건너뜀)
```

- `Land` 에서 나가는 전이는 둘뿐이다 — `Land → Idle`(남은 시간 비율 ≤ 0.1) 과 `Land → Move`(`bShouldMove`).
  **"`bIsFalling` 이면 나간다" 가 없다.** 점프 · 낙하 전이는 별칭에서만 나가고, 그 별칭에 `Land` 가 들어 있지 않다.
- `AS_Vivian_Jump_Land` 는 **0.867초**다. 남은 비율 0.1 이 되는 때는 착지 후 **0.78초**.
- 점프(`Jump Z Velocity` 500 · 중력 980)는 **0.51초**에 정점을 지난다. `JumpStart` 로 가는 조건은 `bIsFalling AND Velocity.Z > 0` 이라 정점 뒤에는 `FallLoop` 로 간다.

착지 후 Space 를 누르기까지의 시간을 τ 라고 하면 (제자리 착지 기준, 계산값):

| τ (착지 → Space) | 일어나는 일 |
|------------------|-------------|
| 0 ~ 약 0.27초 | `Land` 가 풀릴 때 이미 정점을 지났다 → **`JumpStart` 가 아예 안 나온다** (`Land` 포즈로 떠올랐다가 `FallLoop`) |
| 약 0.27 ~ 0.78초 | `Land` 가 풀린 뒤 아직 상승 중 → `JumpStart` 가 나오긴 하지만 **공중에서 뒤늦게** 시작한다 |
| 0.78초 이후 | `Idle` 에 있다가 점프 → 정상 |

"착지 후 바로 = 안 나옴, 시간이 지난 뒤 = 나옴" 이라는 관찰과 맞는다.
**착지할 때 이동 입력을 넣고 있으면 생기지 않는다** — `Land → Move` 가 바로 끊어 주고, `Move` 는 별칭 안에 있다. (이 경우는 계산이고 실험하지 않았다.)

**`ABP_Vivian_Layers` 와는 관계없다.** 상태기계는 템플릿에 있어서 레이어를 쓰든 안 쓰든 같다 — 아래 실험은 레이어를 쓰는 상태로 했고 그대로 재현됐다.

### 1.2 현상 2 — 점프할 때 발 IK 가 늦게 풀린다

**무슨 일이 벌어지나** — `FootIKAlpha` 는 점프한 프레임부터 1초에 8 씩(`FootIKBlendSpeed`) 줄어 0.125초 뒤에 0 이 된다.
그런데 리그의 트레이스는 발 아래 60cm(`TraceDown`)까지 훑으므로, 캡슐이 60cm 올라갈 때까지(0.139초) **계속 바닥을 맞힌다.**
0.125초 내내 "발을 바닥에 두라" 는 목표가 살아 있고, `FootIKAlpha` 만큼 그쪽으로 끌려간다.

`끌려 내려가는 양 ≈ FootIKAlpha × 캡슐이 올라간 높이` (평지, 60fps 기준 계산):

| 점프 후 | 캡슐 높이 | 지금 (속도 8) `FootIKAlpha` → 끌림 | 제안 (꺼질 때 30) `FootIKAlpha` → 끌림 |
|---------|-----------|-------------------------------------|------------------------------------------|
| 1프레임 (0.017초) | 8cm | 0.87 → **7cm** | 0.50 → 4cm |
| 2프레임 (0.033초) | 16cm | 0.73 → **12cm** | 0 → 0 |
| 3프레임 (0.050초) | 24cm | 0.60 → **14cm** | 0 |
| 4프레임 (0.067초) | 31cm | 0.47 → **15cm** | 0 |
| 5프레임 (0.083초) | 38cm | 0.33 → **13cm** | 0 |
| 6프레임 (0.100초) | 45cm | 0.20 → **9cm** | 0 |
| 7프레임 (0.117초) | 52cm | 0.07 → 3cm | 0 |
| 8프레임 (0.125초) | 55cm | 0 | 0 |

- 지금은 **7프레임 동안 발이 애니메이션보다 7 ~ 15cm 아래에** 있다. 몸은 올라가는데 발이 남으니 "발끝이 땅에 붙어 있다" 로 보인다.
- 지금은 왼발만 IK 가 있어서 **왼발만** 그렇다. 풀이 D 로 오른발이 들어가면 양발이 다 그렇게 되어 더 눈에 띈다 — 그 전에 고쳐 두는 것이 좋다.
- 계획서의 값(8 = 0.125초)은 **착지할 때 튀지 않게** 하려고 고른 것이다. 켜질 때는 그 값이 맞고, 꺼질 때까지 같은 값을 쓴 것이 문제다.
  [A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) P2 "튜닝 · 바꿔 볼 것" 에 *"켜질 때와 꺼질 때의 속도를 다르게"* 를 선택 사항으로만 적어 두었다 — **계획의 빈틈**이다.

### 1.3 근거

1. **상태기계 읽기 (`unreal-mcp`, 에디터에 열려 있는 `ABP_Template_Humanoid`)** — 전이 8개의 규칙 그래프와 블렌드 시간.

   | 전이 (규칙으로 판단) | 규칙 | 블렌드 |
   |----------------------|------|--------|
   | 별칭 → `JumpStart` | `bIsFalling AND Velocity.Z > 0` | 0.05초 |
   | 별칭 → `FallLoop` | `bIsFalling AND Velocity.Z <= 0` | 0.2초 |
   | `JumpStart → FallLoop` | `남은 시간 비율(JumpStart) <= 0.1 OR Velocity.Z <= 0.1` | 0.2초 |
   | `FallLoop → Land` | `NOT bIsFalling` | 0.2초 |
   | `Land → Idle` | `남은 시간 비율(Land) <= 0.1` | 0.2초 |
   | `Land → Move` · `Idle → Move` | `bShouldMove` | 0.2초 |
   | `Move → Idle` | `NOT bShouldMove` | 0.2초 |

   `bIsFalling` 을 읽는 전이는 위의 넷뿐이고, **`Land` 에서 나가는 것 중에는 없다.** 별칭 노드는 하나(`AnimStateAliasNode_0`, `bGlobalAlias` = false).
2. **클립 길이** — `AS_Vivian_Jump_Start` · `AS_Vivian_Jump_Land` 둘 다 0.8667초(27키), `AS_Vivian_Jump_FallLoop` 3.0초.
3. **`FootIKAlpha` 계산** — Thread Safe Update 는 계획대로다: `FInterpTo_Constant(FootIKAlpha, Select(NOT bIsFalling AND bUseFootIK → 1 / 0), DeltaTime, FootIKBlendSpeed)`.
   기본값 `bUseFootIK` true · `FootIKBlendSpeed` **8**. 켜질 때와 꺼질 때 같은 속도를 쓴다.
4. **PIE 실험** — 에디터에서 직접 실행. 시간을 `slomo 0.01` 로 늦추고, 캐릭터의 `bPressedJump` 를 켜서 점프시킨 뒤 값과 화면을 읽었다.
   카메라는 옆에서 보게 돌렸다(PIE 인스턴스만). **에셋 · 레벨은 고치지 않았다.**

   **현상 1** — 같은 상승 구간(점프 후 약 0.35초)의 포즈 비교

   | # | 점프한 때 | 읽은 값 | 화면에서 본 포즈 |
   |---|-----------|---------|------------------|
   | A | 서 있다가 (`Land` 가 끝난 뒤) | `Velocity.Z` 158 (점프 후 0.35초) | **무릎을 접고 팔을 앞으로 뻗은 점프 포즈** = `JumpStart` ✅ |
   | B | **착지 0.05초 뒤** | `Velocity.Z` 169 (점프 후 0.34초) | **다리를 편 선 자세 그대로 공중에 떠 있다** = `Land` 에 머무름 ❌ |
   | B′ | (B 의 같은 점프) | `Velocity.Z` 약 −320 (점프 후 0.84초) | 낙하 포즈로 바뀌는 중 = `Land` 가 풀리고 `FallLoop` 로 |

   A 와 B 는 캡슐 속도가 거의 같은 순간이고, 다른 것은 "착지 후 얼마 만에 눌렀나" 하나다.

   **현상 2** — 서 있다가 점프

   | 점프 후 | `FootIKAlpha` | `Velocity.Z` | 화면에서 본 것 |
   |---------|---------------|--------------|----------------|
   | 0.001초 | 0.995 | 499.3 | |
   | 0.006초 | 0.950 | 493.9 | (0.0056초에 0.045 감소 = 1초에 8) |
   | 0.037초 | 0.70 | 463 | 캡슐은 약 18cm 올라갔는데 **왼발이 오른발보다 낮게, 바닥 가까이** 남아 있다 |
   | 0.113초 | 0.10 | 390 | 양발 높이가 거의 같아졌다 |
   | 0.35초 | 0 | 158 | |

**확인하지 못한 것**

- **별칭에 어떤 상태가 체크돼 있는지는 직접 읽지 못했다** (MCP 가 그 목록을 돌려주지 않는다). 전이의 출발 · 도착 상태도 핀이 아니라 **규칙 내용으로** 짝지었다.
  "별칭에 `Land` 가 없다" 는 실험 B 의 결과와 [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P3-4 의 그림(`Grounded = Idle + Move`)으로 판단한 것이다.
  → 2.2 의 1번을 할 때 별칭 노드의 체크 목록을 눈으로 확인한다. 이미 `Land` 가 체크돼 있다면 이 진단이 틀린 것이니 알려 준다.
- **어느 상태가 재생 중인지 이름으로 보지는 못했다** (`ShowDebug ANIMATION` 글자가 화면에 나오지 않았다). 포즈로 판단했다.
- **Space 키 입력이 아니다.** `bPressedJump` 를 직접 켰다 — 캐릭터 무브먼트부터는 같은 길이다. `IA_Jump` 쪽은 보지 않았다.
- **`ABP_Vivian_Layers` 를 뺀 상태**(요청 1번의 조건)로는 돌리지 않았다. 지금 `BP_Vivian` 의 `AnimLayerClass` 는 `ABP_Vivian_Layers` 다.
- τ 표의 0.27초 · 0.78초, 끌림 표의 cm 값은 **계산값**이다. 실험으로 본 것은 τ = 0.05초 한 번과 위 표의 시점들이다.
- 이동 중 착지 · 경사 · 계단에서의 점프는 보지 않았다.

## 2. 피드백

### 2.1 맞게 한 것

| 항목 | 확인 | |
|------|------|---|
| `Land → Idle` 규칙의 끊어진 노드 정리 ([B000030-review](B000030_abp_template_p3-4_p4_r3.md) 다듬을 것 1) | 규칙 그래프에 `남은 시간 비율 <= 0.1` → Result 세 노드만 남음 | ✅ |
| `JumpStart → FallLoop` 에 `OR Velocity.Z <= …` 추가 (B000030 다듬을 것 3 의 둘째 방법) | 규칙에 `OR` 와 비교 노드가 있음 (값 0.1) | ✅ |
| `FootIKAlpha` 계산 · 값의 흐름 | 그래프가 계획대로이고, PIE 에서 1초에 8 씩 줄어든다 | ✅ |

### 2.2 고칠 것

**1. 상태 별칭에 `Land` 를 넣는다** (현상 1 — 1분)

- **문제** — `Land` 중에 점프하면 상태기계가 최대 0.78초 동안 `Land` 에 갇혀 `JumpStart` 를 건너뛴다.
- **이유** — 점프 · 낙하로 가는 전이가 별칭(`Idle` + `Move`)에서만 나간다.
- **고칠 방법** — `ABP_Template_Humanoid` → `LocomotionSM` → 별칭 노드(`JumpStart` · `FallLoop` 로 선이 나가는 노드) 선택 →
  Details 의 **State Alias** 목록에서 **`Land` 체크** → Compile · Save.
  - 이것으로 `Land → JumpStart`(0.05초 블렌드) 와 `Land → FallLoop` 가 한꺼번에 생긴다. 새 전이 선을 그릴 필요가 없다.
  - `Land` 에 들어온 프레임에는 `bIsFalling` 이 거짓이라 되돌아 나가지 않는다(핑퐁 없음).
  - 별칭 이름이 `Grounded` 라면 뜻도 그대로 맞는다 — 착지 중도 땅 위다.
- **확인** — 제자리에서 Space 를 **연타**한다. 매 점프마다 무릎을 접는 `JumpStart` 가 나오면 된다. 3장 2번.

**2. `FootIKAlpha` 가 꺼지는 속도를 따로 둔다** (현상 2 — 5분)

- **문제** — 점프 후 0.125초 동안 발이 바닥 쪽으로 7 ~ 15cm 끌려 있다.
- **이유** — 켜질 때(착지, 튀지 않게 천천히)와 꺼질 때(점프, 바로 놓아야 함)에 같은 `FootIKBlendSpeed` 8 을 쓴다.
- **고칠 방법** — `ABP_Template_Humanoid` 의 `Blueprint Thread Safe Update Animation`.

  | 순서 | 할 일 |
  |------|-------|
  | ① | 변수 추가 — 범주 `Features`, 이름 **`FootIKBlendOutSpeed`**, Float, 기본값 **30** (Compile 뒤 Default Value 입력) |
  | ② | `FInterp To Constant` 의 `Interp Speed` 에 꽂힌 `Get FootIKBlendSpeed` 선을 뗀다 |
  | ③ | **Select Float** 를 하나 더 둔다 — `A` ← `Get FootIKBlendOutSpeed`, `B` ← `Get FootIKBlendSpeed`, `Pick A` ← **`bIsFalling`** (`Set bIsFalling` 의 출력 핀, 지금 `NOT` 으로 가는 그 선에서 하나 더 뽑는다) |
  | ④ | ③ 의 결과 → `FInterp To Constant` 의 `Interp Speed` |

  ```
  bIsFalling ──┬─ NOT ─┐
               │       AND ─► Select(1 / 0) ─► Target ─┐
  bUseFootIK ──┼───────┘                               FInterp To Constant ─► Set FootIKAlpha
               │                                        ▲ Interp Speed
               └─ Pick A ─► Select Float ───────────────┘
                              A = FootIKBlendOutSpeed (30)   ← 공중: 빨리 끈다
                              B = FootIKBlendSpeed    (8)    ← 땅: 지금처럼 천천히 켠다
  ```

  - `Pick A` 를 `bIsFalling` 으로 잡는 이유 — `bUseFootIK` 를 땅 위에서 끌 때([A000030-plan](../plan/A000030_locomotion_warping_compare_plan.md) 의 ON / OFF 비교)는 지금처럼 천천히 꺼져야 경사 · 계단에서 튀지 않는다. 빨라야 하는 것은 공중에 뜰 때뿐이다.
  - **30 = 0.033초(60fps 에서 2프레임).** 위 표처럼 끌림이 첫 프레임 4cm 로 끝난다. `Select Float` 는 `KismetMathLibrary` 라 Thread Safe 경고가 없다.
- **값 고르기** — 30 으로 시작한다. 그래도 붙어 보이면 60(1프레임), 경사 · 계단 위에서 점프할 때 발이 툭 튀면 20 으로.
  평지에서는 점프하는 순간의 보정량이 0 에 가까워서 아무리 빨리 꺼도 튀지 않는다. 튈 수 있는 곳은 보정량이 큰 경사 · 계단뿐이다.

### 2.3 개선 제안 (하지 않아도 된다)

- **`Land` 클립이 길다 (0.87초).** 1번을 고치면 점프는 풀리지만, 제자리 착지 뒤 `Idle` 로 돌아오는 데는 여전히 0.78초가 걸린다.
  P2 사양은 "짧게" 였다 ([A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) P2 표). 거슬리면 `Land → Idle` 규칙의 0.1 을 0.4 쯤으로 올리거나(뒤쪽 40% 를 블렌드로 넘김) 클립을 줄인다.
- **리그 쪽 안전장치 (풀이 D 를 만들 때 함께)** — `dZ` 를 아래쪽으로 제한한다(예 −25cm 보다 더 내려가지 않게). `FootIKAlpha` 가 남아 있어도 발이 바닥을 쫓아 길게 늘어나는 일이 없어진다. 2번을 고치면 급하지 않다.
- **하지 않는 것**
  - `TraceDown`(60)을 줄여서 해결하지 않는다 — 계단을 내려갈 때 아래 칸을 못 찾게 된다.
  - 착지 쪽 속도(8)는 올리지 않는다 — 착지하는 프레임에 발 · 골반이 튄다. 지금 값이 그 용도로는 맞다.
  - `JumpStart` 의 `Always Reset on Entry` 는 켤 필요가 없다 — 다시 들어올 때는 이미 가중치가 0 이 된 뒤라 처음부터 재생된다.

### 2.4 질문과 답

**1. 캡슐은 바로 뜨는데 왜 애니메이션만 늦나**

점프는 캐릭터 무브먼트가 한다(Space → `Jump` → 캡슐에 위쪽 속도 500). 애님 블푸는 그 결과(`bIsFalling` · `Velocity`)를 **읽어서** 상태를 고를 뿐이다.
읽은 값이 "지금 상승 중" 이어도, 현재 상태(`Land`)에서 나가는 전이 중에 그 값을 보는 것이 없으면 상태는 바뀌지 않는다.

**2. 왜 발만 붙고 몸은 올라가나**

Control Rig 의 `Alpha` 는 "IK 를 건 포즈" 와 "원래 포즈" 를 섞는 비율이다. IK 가 건 것은 왼다리뿐이라 몸통은 캡슐을 그대로 따라 올라가고,
왼발만 `Alpha` 만큼 "바닥에 둔 위치" 쪽으로 남는다. 트레이스가 바닥을 놓치는 높이(60cm)보다 `Alpha` 가 0 이 되는 때(55cm)가 먼저라, 꺼지는 내내 바닥이 목표다.

## 3. 다음 작업 순서

1. 2.2 의 1번 — 별칭에 `Land` 체크. 그 자리에서 체크 목록이 `Idle` · `Move` 뿐이었는지 본다.
2. PIE — 제자리 Space 연타(착지 직후 · 0.5초 뒤 · 1초 뒤). 셋 다 `JumpStart` 가 나오는지.
3. 2.2 의 2번 — `FootIKBlendOutSpeed` · `Select Float`.
4. PIE — 평지 점프에서 왼발이 몸과 함께 뜨는지, 착지할 때는 전처럼 부드럽게 붙는지. 경사로 위에서도 한 번.
5. 그 뒤 [B000110-review](B000110_foot_ik_p3_r3.md) 의 다음 순서(풀이 D)로 돌아간다.

## 4. 반영 결과

| # | 항목 | 결과 | 확인 회차 |
|---|------|------|-----------|
| 1 | 별칭에 `Land` 추가 → 착지 직후 재점프에서 `JumpStart` | ☐ | |
| 2 | `FootIKBlendOutSpeed`(30) · `Select Float` → 점프 때 발이 바로 풀림 | ☐ | |
