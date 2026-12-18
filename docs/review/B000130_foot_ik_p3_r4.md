---
id: B000130-review
title: A000020-plan P3 피드백 4회차 — 풀이 D (오른발 · 골반 · 보간). 골반 · 양발은 동작, 보간이 발에 안 걸림 · Clamp 의 Maximum
type: review
status: 완료
created: 2026-12-18
updated: 2026-12-18
target: A000020-plan
phase: [P3, P4]
round: 4
tags: [unreal, foot-ik, control-rig, pelvis, accumulate-lerp, review]
---

# B000130 — A000020-plan P3 피드백 4회차 (풀이 D — 오른발 · 골반 · 보간)

> **상태** 완료 (고칠 것 2개 반영 확인 — 2026-12-18, [B000140-review](B000140_foot_ik_p3_r5.md))
> **대상** [A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) P3 풀이 D (`CR_Vivian_FootIK`) · P4 셋째 줄 · **작업** 사용자, 에디터 · **피드백** 2026-12-18
> **이전 회차** [B000110-review](B000110_foot_ik_p3_r3.md) (P3 3회차, 완료) · **다음 회차** [B000140-review](B000140_foot_ik_p3_r5.md)

---

## 0. 요청

> A000020_foot_ik_control_rig_plan 의 P3 의 D 까지 작업을 해서 vivian 컨트롤릭 에셋을 업데이트 했어. 작업에 대한 리뷰 문서를 작성해

## 1. 진단

**풀이 D 의 뼈대는 맞게 만들어졌고, 턱 · 경사에서 골반이 내려가 양발이 각자의 바닥에 닿는다.**
지난 회차에 "풀이 D 뒤에 보인다" 고 한 장면이 실제로 나온다.

다만 선 두 개가 계획과 다르게 이어져 있다.

| # | 다른 곳 | 지금 | 계획 (풀이 D) | 영향 |
|---|---------|------|----------------|------|
| 1 | 발 보간의 출구 | 보간 결과가 **골반 쪽(`Minimum`)으로만** 간다. 발목 목표(`Add` 의 `B.Z`)는 보간 전 값(`If`)을 그대로 받는다 | 보간 결과 → 발목 목표. `Minimum` 은 보간 전 값 | **발에는 보간이 없고, 골반에는 보간이 두 번** 걸린다 |
| 2 | `Clamp` 의 `Maximum` | `MaxPelvisDrop`(40) | **0** | 골반이 **위로도** 최대 40cm 올라갈 수 있다 |

```
지금                                              계획
If(dZ) ─┬──────────────────► Add.B.Z (발)          If(dZ) ─┬─► Accumulate Lerp ─► Add.B.Z (발)
        └─► Accumulate Lerp ─► Minimum (골반)               └─────────────────────► Minimum (골반)
```

서 있는 자세에서는 둘 다 드러나지 않는다(값이 멈춰 있으면 보간이 있든 없든 결과가 같다). 그래서 아래 PIE 화면은 정상으로 보인다.
**걸어서 턱 · 계단을 넘을 때** 드러난다 — 2.2.

### 1.1 근거

**1) 저장된 리그 (`CR_Vivian_FootIK.uasset`, 2026-12-18 14:38 저장본)** — 연결 목록 81개 · 핀 값 · 변수 기본값을 파일에서 읽었다.
이번에는 변수 노드가 어느 변수인지도 **이름으로** 읽었다(지난 회차에는 못 읽었다).

실행 순서

```
Forwards Solve → Set AnkleAnim_L → Set AnkleAnim_R → Draw Line(L) → Draw Line(R) → Set Translation(Hips) → Basic IK(L) → Basic IK(R)
```

- 계획은 `Draw Line` 을 맨 뒤에 두었지만 순서가 달라도 결과는 같다. **발목 둘을 먼저 담고 → 골반 → IK** 라는 핵심 순서는 지켜졌다.

값 연결 (오른발은 같은 모양이라 다른 점만)

| 받는 핀 | 주는 쪽 | |
|---------|---------|---|
| `Set AnkleAnim_L` · `_R` | `Get Transform`(`Left_ankle` · `Right_ankle`, Global) | ✅ |
| 트레이스 `Start` · `End` 의 X · Y | `AnkleAnim_L` · `_R` 의 `Translation` | ✅ |
| 트레이스 `Start.Z` / `End.Z` / `Radius` | `TraceUp` / `Negate(TraceDown)` / `TraceRadius` | ✅ 좌우 모두 |
| `If` · `If_1` | `Hit` → `Condition`, `Hit Location.Z` → `True`, `False` = 0 | ✅ |
| `Accumulate Lerp` · `_1` 의 `Target Value` | `If` · `If_1` 의 `Result` | ✅ |
| `Accumulate Lerp` · `_1` 의 `Blend` | `FootInterpSpeed` | ✅ |
| **`Add.B.Z` (왼발목 목표)** | **`If.Result`** (경유 노드를 거쳐) | ❌ 보간 결과여야 한다 |
| **`Add_1.B.Z` (오른발목 목표)** | **`If_1.Result`** | ❌ 〃 |
| **`Minimum` 의 `A` · `B`** | **`Accumulate Lerp` · `_1` 의 `Result`** | ❌ 계획은 `If` · `If_1` |
| `Clamp.Value` / `Minimum` | `Minimum.Result` / `Negate(MaxPelvisDrop)` | ✅ |
| **`Clamp.Maximum`** | **`MaxPelvisDrop`** | ❌ 0 이어야 한다 |
| `Accumulate Lerp_2` (골반) | `Target Value` ← `Clamp`, `Blend` ← `PelvisInterpSpeed` | ✅ |
| `Multiply` | 골반 보간 결과 × `Alpha` | ✅ |
| `Add_2` → `Set Translation.Value` | `Get Transform(Hips, Global).Translation` + (0, 0, `Multiply`) | ✅ |
| `Basic IK` · `_1` 의 `Effector` | 위치 ← `Add` · `Add_1`, 회전 · 스케일 ← `AnkleAnim_L` · `_R` | ✅ |
| `Basic IK` · `_1` 의 `Weight` | `Alpha` | ✅ |

핀 값

| 노드 | 값 | |
|------|----|---|
| `Basic IK_1` (오른발) | `Right_leg` · `Right_knee` · `Right_ankle`, `Primary Axis` (1, 0, 0), `Secondary Axis` (0, 0, 1), 폴 (0, 0, 50) · `Location` · `Right_knee`, `Enable Stretch` 끔, `Propagate to Children` 켬 | ✅ 왼쪽과 축이 같고 폴 본만 바뀜 |
| `Set Translation` | Bone `Hips` · Global Space · `Weight` 1 · `Propagate to Children` 켬 | ✅ `Offset Transform` 을 쓰지 않았다 |
| `Accumulate Lerp` 3개 | `Integrate Delta Time` 켬 · `Initial Value` 0 | ✅ |
| 변수 기본값 | `Alpha` 1 · `TraceUp` 50 · `TraceDown` 60 · `TraceRadius` 4 · `FootSoleOffset` 0 · `MaxPelvisDrop` 40 · `MaxFootAngle` 30 · `FootInterpSpeed` 15 · `PelvisInterpSpeed` 8 | ✅ 계획의 시작값 그대로 |

- `FootSoleOffset` · `MaxFootAngle` 은 그래프에서 쓰이지 않는다. 앞의 것은 미세 조정용이라 지금 없어도 되고, 뒤의 것은 풀이 E 에서 쓴다.

**2) PIE (에디터에서 직접 실행 · 캐릭터를 옮겨 놓고 화면을 찍음).** `bUseFootIK` true · `FootIKAlpha` 1 · `AnimLayerClass` = `ABP_Vivian_Layers`.

| # | 놓은 곳 | 캡슐 바닥 Z | 지난 회차 (풀이 C 까지) | 이번 |
|---|---------|-------------|--------------------------|------|
| 가 | 원판(높이 10cm) 가장자리 6cm 밖, 원판을 바라봄 — B000110 의 실험 **나** 와 같은 자리 | 211.5 (지난번과 같다) | 오른발이 아래 바닥에서 약 11cm 떠 있음 | **오른발이 아래 바닥에 닿고, 왼발은 원판 위에 남는다** ✅ |
| 나 | 원판의 다른 쪽 가장자리, 옆에서 봄 | 211.5 | — | 골반이 내려가 있고 **왼무릎이 앞으로 굽어** 왼발이 원판 위에 있다 ✅ |
| 다 | 경사로(26.6°) 중간, 내리막을 바라봄 — B000110 의 실험 **다** 와 같은 조건 | 105.9 (경사면 100) | 다리 모양이 평지와 거의 같음 | 앞으로 나간 왼발이 더 낮은 곳에 닿고 **오른무릎이 굽는다** ✅ 발바닥은 수평 그대로 (풀이 E 전이라 정상) |

- 세 장면 모두 **캡슐 높이는 지난 회차와 같고 메시의 포즈만 바뀌었다** — P4 셋째 줄("캡슐이 아니라 메시가 내려가는지")이 이것으로 확인된다.

### 1.2 확인하지 못한 것

- **걷는 중의 모습.** 실험은 전부 서 있는 자세다. 고칠 것 1번의 영향(발이 튐)은 연결에서 읽어 낸 것이고 화면으로 보지 못했다.
- 골반이 실제로 몇 cm 내려갔는지 숫자로는 재지 못했다(화면으로 판단).
- 계단. 지금 레벨에는 계단이 없다(원판과 경사로뿐).
- 고칠 것 두 개를 **에디터에서 적용해 보지는 않았다.** 에셋은 읽기만 했다. PIE 인스턴스에서 바꾼 것은 캐릭터 위치와 카메라 붐 값뿐이다.

## 2. 피드백

### 2.1 맞게 한 것

| 항목 | 확인 | |
|------|------|---|
| 오른발 블록 — 본 이름 · `AnkleAnim_R` · 폴 본 `Right_knee`, 축 값은 왼쪽 그대로 | 파일 핀 값 + PIE 에서 오른무릎이 앞으로 굽음 | ✅ |
| 실행 순서 — 발목 둘을 변수에 담은 뒤 골반 → IK | 파일 연결 + PIE 에서 골반이 내려가도 높은 쪽 발이 제자리 | ✅ |
| 골반 — `Minimum` → `Clamp` → 보간 → × `Alpha` → `Set Translation`(Global) | 파일 연결 + PIE 가 · 나 · 다 | ✅ (`Clamp` 의 `Maximum` 만 빼고) |
| 보간 노드 3개의 설정 (`Integrate Delta Time` · `Blend`) | 파일 핀 값 | ✅ |
| 변수 기본값 9개 | 파일 | ✅ |

### 2.2 고칠 것

1. ☐ **보간 결과를 발목 목표에 잇는다 — 지금은 발에 보간이 걸리지 않는다.**

   | 핀 | 지금 | 바꿀 연결 |
   |----|------|-----------|
   | `Add.B.Z` (왼발) | `If.Result` (경유 노드) | **`Accumulate Lerp.Result`** (왼발 보간) |
   | `Add_1.B.Z` (오른발) | `If_1.Result` | **`Accumulate Lerp_1.Result`** (오른발 보간) |
   | `Minimum.A` | `Accumulate Lerp.Result` | **`If.Result`** |
   | `Minimum.B` | `Accumulate Lerp_1.Result` | **`If_1.Result`** |

   - **지금 생기는 일 (발)** — 걷다가 발이 턱 · 계단 모서리를 넘는 순간, 그 발 밑의 바닥 높이가 한 프레임에 턱 높이만큼 바뀐다. 보간이 없으니 **발이 한 프레임에 그만큼 튄다.**
   - **지금 생기는 일 (골반)** — 골반 목표가 발 보간(15)을 한 번 거친 뒤 골반 보간(8)을 또 거친다. 목표의 90% 에 닿는 시간이 약 0.29초 → **0.38초**로 늘어난다(계산값).
     그동안 낮은 쪽 발은 다리가 다 펴져도 바닥에 닿지 못한다.
   - 위 두 줄(`Add`)만 바꿔도 발의 튐은 없어진다. 아래 두 줄(`Minimum`)까지 바꾸면 계획과 같아지고 골반이 덜 늦다.
   - 고치는 법 — 받는 핀 쪽 선을 Alt + 클릭으로 끊고 새로 잇는다. 왼발의 경유 노드(Reroute)는 지워도 된다.

2. ☐ **`Clamp` 의 `Maximum` 을 0 으로 — 지금은 `MaxPelvisDrop` 이 이어져 있다.**
   - **지금 생기는 일** — 양발 밑 바닥이 **둘 다** 캡슐 바닥보다 높으면 골반이 그만큼(최대 40cm) **위로** 올라간다. 몸이 캡슐보다 떠오른다.
     흔한 상황은 아니다(양쪽이 솟은 좁은 골, 캡슐은 못 올라가는데 발 위치의 트레이스만 맞는 낮은 물체 앞).
   - 계획 1장 — 골반은 **내리기만** 한다. 높은 쪽 발은 무릎을 굽혀서 푼다.
   - 고치는 법 — `Maximum` 핀의 선을 끊고 값 칸에 **0**. `MaxPelvisDrop` 은 `Negate` → `Minimum` 핀으로만 간다.

### 2.3 개선 제안

- **고친 뒤 확인 (프리뷰)** — 계획 풀이 D 의 가짜 값 확인을 한 번 해 둔다. 왼발 보간 노드의 `Target Value` 선을 잠시 끊고 **−15** 를 넣는다.
  골반이 15cm 내려가고 왼다리는 거의 펴진 채 발이 15cm 아래, 오른다리는 무릎이 굽은 채 발이 제자리면 맞다. 값을 넣는 순간 **미끄러지듯** 움직여야 한다(툭 튀면 1번이 덜 고쳐진 것).
  이어서 양쪽에 **+10** 을 넣어 골반이 **안 올라가는지** 본다(2번).
- **시험 계단** — 1번의 차이는 계단을 걸어서 오르내릴 때 가장 잘 보인다. P5 의 15 · 20 · 30cm 계단을 지금 만들어 두면 고치기 전 · 후를 비교할 수 있다.
- **`Draw Line` 의 위치** — 지금은 골반을 옮기기 전에 그린다. 선은 변수에 담아 둔 발목 위치로 그리므로 어디에 두어도 같다. 옮길 필요 없다.

### 2.4 질문과 답

**1. 서 있을 때는 멀쩡한데 왜 고쳐야 하나**

보간은 **값이 바뀌는 순간**에만 일을 한다. 서 있으면 `dZ` 가 그대로라 보간 전 값과 보간 뒤 값이 같다 — 그래서 PIE 가 · 나 · 다 가 정상으로 보인다.
걷는 중에는 발이 앞으로 나가면서 발 밑 바닥이 계속 바뀌고, 턱 · 계단 모서리에서는 한 프레임에 10 ~ 30cm 가 바뀐다. 그 변화를 0.1초쯤에 걸쳐 펴 주는 것이 발 보간이다.

**2. 골반에 보간이 두 번 걸리면 더 부드러워서 좋은 것 아닌가**

부드러워지는 만큼 **늦어진다.** 골반이 늦으면 그동안 낮은 쪽 발이 닿지 못한다(다리 길이는 정해져 있다). 골반이 따로 `PelvisInterpSpeed`(8)를 갖는 이유가 이미 "발보다 느리게" 이므로 한 번이면 충분하다.

## 3. 다음 작업 순서

1. 고칠 것 1 (선 4개) → Compile → 프리뷰에서 가짜 값 −15 확인.
2. 고칠 것 2 (`Maximum` = 0) → Compile → 양쪽 +10 으로 골반이 안 올라가는지 확인 → 가짜 값 빼고 Save.
3. PIE — 원판을 걸어서 오르내리기 · 경사로 걷기. 발이 툭 튀지 않고, 캡슐이 턱에 올라설 때 몸이 출렁이지 않는지 본다.
4. 풀이 E (발 회전) — 경사에서 발바닥이 아직 수평이다(PIE 다).
5. P5 시험 계단.

## 4. 반영 결과

| # | 항목 | 결과 | 확인 회차 |
|---|------|------|-----------|
| 1 | 보간 결과 → `Add.B.Z` · `Add_1.B.Z`, `Minimum` ← `If` · `If_1` | ✅ 15:17 저장본에서 발목 목표 두 줄 연결 확인. `Minimum` 두 줄은 그대로(없어도 발의 튐은 없어진다고 적은 쪽) — 개선 제안으로 넘김 | [B000140](B000140_foot_ik_p3_r5.md) |
| 2 | `Clamp.Maximum` = 0 | ✅ 선 없음 · 값 0 | [B000140](B000140_foot_ik_p3_r5.md) |
