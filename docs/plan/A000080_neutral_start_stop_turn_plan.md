---
id: A000080-plan
title: 출발 · 멈춤 · 급회전 연결 작업 계획서 — 리타깃한 Neutral 세트
type: plan
status: 계획
created: 2026-12-25
updated: 2026-12-28
engine: UE 5.8.4
tags: [unreal, locomotion, start-transition, stop-transition, turn, distance-matching, montage, root-motion, vivian]
---

# A000080 — 출발 · 멈춤 · 급회전 연결 작업 계획서 (리타깃한 `Neutral` 세트)

> **상태** 계획 · **생성** 2026-12-25 · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행** [A000010-plan](A000010_template_anim_blueprint_plan.md) (템플릿 상태기계) · [A000030-plan](A000030_locomotion_warping_compare_plan.md) (`AnimFeatures` 스위치 · 거울 캐릭터)
> **넘겨받은 것** [A000070-plan](A000070_stop_transition_foot_lock_plan.md) 의 P2(Stop 클립) · P3(`Stop` 상태), A000030-plan 의 P4(`Start` 상태)
> **넘기지 않은 것** 발 고정(`Foot Placement`)은 A000070-plan 의 P4 · P5 에 그대로 있다. **이 계획을 끝낸 뒤** 이어서 한다

---

## 0. 요청 · 결론 먼저

**요청 (2026-12-25)**

> 급회전 연결 뿐 아니라 리타게팅을 했던 *_Start, *_End 와 같이 걷기, 뛰기를 시작하는 모션, 끝내는 모션 또한 연결되도록 하는 법에 대한 계획서를 작성해

(`*_End` 는 에셋 이름으로는 `*_Stop_*` 이다.)

**결론 — 출발과 멈춤은 상태기계에, 급회전은 몽타주로 넣는다.**

| 동작 | 넣는 곳 | 캡슐을 움직이는 것 | 이유 |
|------|---------|--------------------|------|
| **출발** `Start` | 템플릿 상태기계의 새 상태 | 캐릭터 무브먼트 (클립이 거리로 따라간다) | 조작에 바로 반응해야 한다 |
| **멈춤** `Stop` | 템플릿 상태기계의 새 상태 | 캐릭터 무브먼트 (클립이 남은 거리로 따라간다) | 위와 같다 |
| **급회전** `Turn` | `BP_JUN_CharacterBase` 에서 재생하는 **몽타주** | **클립의 루트모션** | 멈췄다가 180도 돌아 다시 달리는 약 1초를 캡슐이 흉내 내기 어렵다. 콤보 공격이 이미 같은 방식(`DefaultSlot` + 루트모션)이다 |

급회전에 몽타주를 쓰면 **캡슐의 자동 회전과 겹치는 문제가 저절로 풀린다.** 몽타주의 루트모션이 재생되는 동안 엔진은 `Orient Rotation to Movement` 회전을 건너뛴다
(`CharacterMovementComponent.cpp` 의 `PerformMovement`. `BP_Vivian` 의 `Allow Physics Rotation During Anim Root Motion` 은 꺼져 있다 — 그대로 둔다).

```
서 있음 ──WASD──▶ [Start] ──속도가 붙음──▶ [Move] ──키를 뗌──▶ [Stop] ──발 정리──▶ [Idle]
                                            │ ▲
                         걷기 · 뛰기 중 반대 방향 │ │ 끝나면 이동으로
                                            ▼ │
                                  (몽타주) Turn_180
```

**끝난 모습** — 서 있다가 발을 내디디며 출발하고, 키를 떼면 발을 딛고 정리하며 서고, 걷거나 뛰다가 `W → S` 를 누르면 버티고 돌아서 반대로 간다.

---

## 1. 지금 상태와 근거

2026-12-25 에 에디터에서 읽은 값이다 (읽기만 함).

### 1.1 캐릭터 · 애님 블푸

| 항목 | 지금 값 | 이 계획에서 |
|------|---------|-------------|
| `WalkSpeed` · `RunSpeed` | 294 · 578 | **202 · 505** (Neutral 클립의 속도) |
| `WalkBraking` · `RunBraking` | 1000 · 2000 | 그대로 |
| `Braking Friction Factor` | 0 (A000070 의 P1 반영됨) | 그대로 |
| `Max Acceleration` | 2048 | **1000** (N4) |
| `Rotation Rate` | Yaw 500 (180도에 0.36초) | 그대로 |
| `Anim_Idle` · `BS_Locomotion` | `AS_Vivian_Loco_Idle` · `BS_Vivian_Loco_WalkRun` | Neutral 세트로 (N1) |
| 플러그인 `Animation Locomotion Library` | **꺼져 있다** | 켠다 (N0) |

> **고칠 것 하나 — 게임을 시작하고 `Shift` 를 한 번 누르기 전까지는 `WalkBraking` 이 적용되지 않는다.**
> `Set Braking Deceleration Walking` 노드가 `Act_SetSprint` 에만 있고 `Event BeginPlay` 에는 `Set Max Walk Speed` 만 있다. 그동안의 감속은 기본값 2048 이다. N1 에서 고친다.

### 1.2 클립이 실제로 하는 일

**멈춤** — 클립 전체 거리(걷기 약 275cm, 뛰기 425cm)를 쓰는 것이 아니다. **앞부분은 같은 속도로 계속 가는 구간**이고, 실제 감속은 끝의 짧은 구간이다.

| 클립 | 같은 속도로 가는 구간 | 루트가 서는 시각 | 두 발이 자리 잡는 시각 |
|------|------------------------|------------------|--------------------------|
| `Walk_Stop_Fwd_L` | ~ 약 1.3초 | 1.40초 | 1.97초 |
| `Walk_Stop_Fwd_R` | ~ 약 1.3초 | 1.43초 | 2.57초 |
| `Run_Stop_Fwd_L` | ~ 약 0.8초 | 1.00초 | 2.23초 |
| `Run_Stop_Fwd_R` | ~ 약 0.8초 | 1.00초 | 2.20초 |

**그래서 지금 감속 값이 이미 잘 맞는다.** 정지 거리 = 속도² ÷ (2 × 감속).

| | 속도 | 감속 | 정지 거리 · 시간 | 클립에 들어가는 시각 |
|---|------|------|-------------------|------------------------|
| 걷기 | 202 | 1000 | 20cm · 0.20초 | 1.23 ~ 1.30초 (바로 감속 구간) |
| 뛰기 | 505 | 2000 | 64cm · 0.25초 | 0.70초 (감속 직전) |

**출발** — 클립은 걷기 약 0.4초, 뛰기 약 0.8초(203cm)에 걸쳐 속도가 오른다.

**급회전** — 역시 앞뒤에 그냥 달리는 구간이 길다. 감속 → 회전 → 가속만 잘라 쓰면 **약 1초**다.

| 클립 | 감속 시작 | 회전 | 최고 속도로 돌아옴 |
|------|-----------|------|--------------------|
| `Run_Turn_Left_180_L` | 0.73초 | 1.23 ~ 1.80초 | 1.53초 |
| `Run_Turn_Left_180_R` | 0.70초 | 0.73 ~ 1.30초 | 1.50초 |
| `Run_Turn_Right_180_L` | 0.67초 | 1.00 ~ 1.53초 | 1.47초 |
| `Run_Turn_Right_180_R` | 0.67초 | 1.07 ~ 1.63초 | 1.47초 |
| `Walk_Turn_Left_180_L` | 0.83초 | 0.83 ~ 1.33초 | 1.20초 |
| `Walk_Turn_Left_180_R` | 1.20초 | 1.37 ~ 1.90초 | 1.57초 |
| `Walk_Turn_Right_180_L` | 1.23초 | 1.40 ~ 1.93초 | 1.60초 |
| `Walk_Turn_Right_180_R` | 1.03초 | 1.00 ~ 1.63초 | 1.40초 |

걷기 4개는 2026-12-27 에 같은 방법으로 리타깃하고 쟀다. 속도는 200 → 거의 0 → 200 이다.

### 1.3 `_L` · `_R` 을 고르는 규칙 — 하나로 통일된다

클립의 발 위치를 재 보니 **감속이 시작되는 순간 공중에 있는 발이 접미사와 같다.** 뛰기 Stop 2개와 Turn 8개(걷기 · 뛰기)가 모두 그렇고, 걷기 Stop 도 멈추기 약 40cm 전 자세에서 같다.

> **공중에 있는 발(= 더 빠른 발)의 클립을 쓴다.** `FootSpeed_L` > `FootSpeed_R` 이면 `_L`, 아니면 `_R`.

`FootSpeed_L` · `FootSpeed_R` 커브는 원본에서 함께 넘어와 **Neutral 클립에 이미 들어 있다**(딛은 발은 0 ~ 약 50, 공중의 발은 수백 이상). 따로 굽지 않는다.
기존 `AS_Vivian_Loco_Walk_Fwd` · `Run_Fwd` 에는 이 커브가 없어 고를 수 없다 — N1 에서 세트를 통째로 바꾸는 이유 중 하나다.

---

## 2. 결정

| # | 결정 | 이유 · 다른 길 |
|---|------|----------------|
| ① | Idle · 걷기 · 뛰기까지 **Neutral 한 세트로 바꾼다** | Start · Stop · Turn 은 Neutral 의 Idle · 걷기 · 뛰기와 자세와 속도가 이어지게 만들어졌다. 기존 Vivian 걷기(294) · 뛰기(578)와 섞으면 이음매마다 속도와 팔 자세가 튄다.<br>**잃는 것** : Vivian 고유의 걸음 느낌. 값만 바꾸므로 언제든 되돌릴 수 있고, 나중에 같은 구성의 고유 클립을 만들면 칸만 바꿔 끼운다 |
| ② | 출발 · 멈춤은 **Distance Matching** | 캡슐과 클립이 같은 거리를 가므로 발이 덜 미끄러진다. `AnimFeatures.bDistanceMatching` 이 꺼지면 시간으로 재생해 비교한다 (A000030 의 1.1) |
| ③ | 급회전은 **몽타주 하나에 섹션 8개**(걷기 4 · 뛰기 4) | 콤보 공격(`AM_Vivian_Atk_Combo`)과 같은 모양. 캐릭터 변수도 하나면 된다.<br>**다른 길** : `Pivot` 상태 + 루트 회전 보정(Lyra 방식). 조작이 더 자유롭지만 손이 훨씬 많이 간다 |
| ④ | 급회전은 **걷기 · 뛰기 둘 다**, 지금 속도로 가른다 (2026-12-27 바꿈) | 처음에는 뛸 때만 하기로 했다. 걷기용 클립 4개를 리타깃해서 더했다.<br>**잃는 것** : 걷다가 방향을 뒤집으면 약 1초 조작이 묶인다. 걷기에서 답답하면 `TurnMinSpeed` 를 300 으로 올린다. 뛰기에서만 나온다 |
| ⑤ | 급회전 감지는 `Event Tick` 이 아니라 **`IA_Move` 의 `Triggered`** | 방향은 이동 입력이 있을 때만 바뀐다. 이미 그때마다 불리는 이벤트라 새 비용이 거의 없다 |
| ⑥ | 출발 클립은 발마다 고르지 않고 **하나씩** 쓴다 — `Walk_Start_Fwd_R` · `Run_Start_Fwd_L` | 두 판의 첫 자세가 같다. 이 둘이 약 1초 지점에서 걷기 · 뛰기 루프의 **첫 프레임 자세와 가장 잘 맞는다**(걷기 1.00초에 오차 2cm, 뛰기 0.97초에 오차 8cm) |

**비용** — 상태 2개는 한 번에 클립 하나를 재생할 뿐이고, 계산은 Thread Safe 함수에서 한다. 몽타주는 급회전 때만 돈다. 이번 계획에는 매 프레임 바닥 트레이스가 없다.

---

## 3. 단계

단계마다 게임이 돌아가는 상태로 끝난다. **N1 → N2 → N3 → N4 → N5** 순서로 하고, 급회전(N5)은 N1 만 끝나도 먼저 할 수 있다.

### N0. 준비 ☐

| ☐ | 작업 |
|---|------|
| ☐ | **백업** — `Content/` 는 git 에서 빠져 있어 되돌릴 수단이 없다. 에디터를 끄고 `ABP_Template_Humanoid` · `ABP_Vivian` · `ABP_Vivian_Layers` · `BP_JUN_CharacterBase` · `BP_Vivian` 의 `.uasset` 을 `Project_JUN/Saved/JUN_Backup/<날짜>_before_A000080/` 에 복사 |
| ☐ | 플러그인 **Animation Locomotion Library** 켜기 → 에디터 재시작. Distance Matching 노드와 `Distance Curve Modifier` 가 여기 있다 |
| ☐ | 지금 모습을 녹화 — 출발 · 멈춤 · 뛰다가 `W → S`. 옆에서, `slomo 0.2` 로도 한 번 |

### N1. 기본 이동을 Neutral 세트로 ☐

**1) 블렌드스페이스** — `Animation/Locomotion/Neutral/BS_Vivian_Loco_Neutral_WalkRun` (`BS_Vivian_Loco_WalkRun` 을 복제해서 고친다)

| 축 값 | 샘플 |
|-------|------|
| 0 | `AS_Vivian_Loco_Neutral_Idle` |
| 202 | `AS_Vivian_Loco_Neutral_Walk_Fwd` |
| 505 | `AS_Vivian_Loco_Neutral_Run_Fwd` |

축 최댓값도 505 로 고친다. 걷기 · 뛰기 클립은 둘 다 왼발이 앞인 자세로 시작하고 걸음이 네 번씩 들어 있어, 섞을 때 발 순서가 맞는다.

**2) 값**

| 에셋 | 바꿀 값 | 되돌릴 때 |
|------|---------|-----------|
| `ABP_Vivian` | `Anim_Idle` : `AS_Vivian_Loco_Neutral_Idle`<br>`BS_Locomotion` : `BS_Vivian_Loco_Neutral_WalkRun`<br>`WalkAnimSpeed` : 202<br>`RunAnimSpeed` : 505 | `AS_Vivian_Loco_Idle`<br>`BS_Vivian_Loco_WalkRun`<br>294<br>578 |
| `BP_Vivian` | `WalkSpeed` : 202<br>`RunSpeed` : 505 | 294<br>578 |

**3) `BP_JUN_CharacterBase` 의 `Event BeginPlay`** — `Set Max Walk Speed` 바로 뒤에 `Set Braking Deceleration Walking` 을 끼우고, 그 값 핀에 `Get WalkBraking` 을 잇는다 (1.1 의 고칠 것).

> **`Braking Deceleration Walking` 이란** — 이동 입력이 없을 때 1초에 속도를 얼마나 줄일지 정하는 엔진 값(cm/s²)이다. 크면 짧게 서고, 작으면 더 밀려 나간다.
> `WalkBraking` · `RunBraking` 은 여기에 넣을 숫자를 담아 둔 우리 변수다. 자세한 설명은 `JUN_Study` 의 `Graphics/005267_stop_transition_foot_locking_plant_and_settle.md` 4.1.

**4) `Move` 상태** — 상태 안의 Blend Space Player 는 `Start Position` : 0, 상태 Details 의 **`Always Reset on Entry` ✅**. 출발 클립이 루프의 첫 프레임에 맞춰 넘어오기 때문이다(결정 ⑥).

> **`Always Reset on Entry` 란** — 상태에 들어갈 때마다 안의 애니메이션을 무조건 처음부터 시작하게 하는 체크박스다. 상태를 선택 → Details → `Animation State` 에 있고 기본값은 꺼짐이다.
> 꺼져 있어도 상태가 완전히 사라진 뒤에 다시 들어가면 처음부터 시작한다. 차이는 **아직 섞이며 사라지는 중에** 다시 들어갈 때 난다 — 끄면 이어서, 켜면 처음부터. 자세한 설명은 `JUN_Study` 의 `Graphics/005206_unreal_inertialization_node_role_with_vs_without.md` 4.4.

**완료 조건** — 걷기 · 뛰기에서 발이 바닥을 쓸지 않는다. 치마 · 머리카락이 새 자세에서 튀지 않는다. **이 느낌이 마음에 들지 않으면 여기서 멈추고 결정 ① 을 다시 본다.**

### N2. `Distance` 커브 ☐

Animation Modifier **Distance Curve Modifier** 를 아래 6개에 적용한다 (Asset Browser 에서 여러 개 선택 → 우클릭 → Animation Modifiers).

- `Walk_Start_Fwd_R` · `Run_Start_Fwd_L`
- `Walk_Stop_Fwd_L` · `Walk_Stop_Fwd_R` · `Run_Stop_Fwd_L` · `Run_Stop_Fwd_R`

| 항목 | 값 |
|------|-----|
| `Curve Name` | `Distance` |
| `Axis` | XY |
| `Stop Speed Threshold` | 5 |
| `Stop at End` | ✗ (Stop 클립은 끝이 아니라 중간에 선다) |

**적용한 뒤 확인** — 모디파이어는 **가장 느린 순간**을 기준점 0 으로 잡는다.

| 클립 | 맞는 모양 | 틀렸다면 |
|------|-----------|----------|
| Start | 0 에서 시작해 계속 커진다 | 기준점이 첫 프레임이 아니다 |
| Stop | 음수(뛰기는 약 −425)에서 시작해 서는 시각에 0, 그 뒤로 계속 0 | 음수가 아니면 `Stop at End` · 루트모션 설정을 본다 |

- **커브 압축을 `Uniform Indexable` 로 바꾼다.** 빼먹어도 에디터에서는 멀쩡해 보인다. 까닭과 하는 순서는 [아래](#커브-압축-설정--curve-compression-settings).
- Turn 클립에는 필요 없다. 루트모션이 캡슐을 직접 움직인다.
- **클립을 다시 리타깃하면 커브가 사라진다.** 리타깃 뒤에는 이 단계를 다시 한다.

#### 커브 압축 설정 — `Curve Compression Settings`

**무엇인가**

애님 클립에는 뼈 움직임 말고 **커브**(시간에 따라 변하는 숫자)도 들어간다. 위에서 만든 `Distance` 가 그런 커브다. 엔진은 클립을 게임에 담을 때 커브를 압축한다.
**`Curve Compression Settings`** 는 "커브를 어떤 방식으로 압축할까" 를 적어 두는 엔진의 에셋이다. 안에 든 값은 `Codec`(압축 방식) 하나뿐이다. 클립마다 이 에셋을 하나씩 가리키고, 여러 클립이 같은 에셋을 함께 써도 된다.

**왜 바꾸나**

보통의 커브는 "지금 시각의 값은?" 만 물으므로 어떤 방식으로 압축해도 된다. Distance Matching 은 거꾸로 **"값이 이만큼인 시각은?"** 을 묻는다. 그러려면 커브를 앞뒤로 뒤져야 한다. 엔진의 거리 찾기 함수가 그렇게 뒤질 수 있는 방식은 `Uniform Indexable` 하나다.

| `Codec` | 담는 방법 | Distance Matching |
|---------|-----------|-------------------|
| `ACL Curves` (지금 6개 클립이 쓰는 것) | 작게 줄여 담는다 | 못 읽는다 |
| `Compressed Rich Curves` (에셋을 새로 만들면 들어 있는 값) | 키를 줄여 담는다 | 못 읽는다 |
| **`Uniform Indexable`** | 모든 프레임의 값을 줄이지 않고 차례로 늘어놓는다 | **읽는다** |

- **안 바꾸면** : 에디터에서는 압축 전의 원본 커브를 대신 읽어 멀쩡해 보인다. 엔진 경고문은 패키징한 게임에서는 동작하지 않는다고 말한다. PIE 로는 알아챌 수 없고 Output Log 의 경고로만 보인다.
- **바꾸면 드는 것** : 메모리가 조금 는다. 프레임 하나에 커브마다 4바이트라, 커브 1개 · 100프레임이면 약 400바이트다. 그래도 모든 클립에 넣을 까닭은 없으니 **Distance Matching 을 쓰는 클립에만** 넣는다.

**1) 설정 에셋 만들기** (한 번만)

1. Content Browser 에서 `000000_Common/Animation/` 을 연다. 아바타가 바뀌어도 함께 쓰므로 공용 폴더에 둔다.
2. 빈 곳 우클릭 → `Animation` → `Advanced` → **`Curve Compression Settings`**.
3. 이름을 `ACS_UniformIndexable` 로 한다. 이 이름은 내가 붙인 것이라 바꿔도 된다.
4. 더블클릭해서 열고 값을 바꾼 뒤 저장한다.
   - `Codec` : `Uniform Indexable`

**2) 클립 6개에 넣기**

1. 위의 6개 클립을 연다. 하나씩 열어도 되고, 함께 고른 뒤 우클릭 → `Asset Actions` 에서 Property Matrix(여러 에셋의 값을 표로 한꺼번에 고치는 창)를 열어도 된다.
2. `Compression` 분류에서 바꾼다.
   - `Curve Compression Settings` : `ACS_UniformIndexable`
3. 6개 클립을 모두 저장한다.

> 바로 옆의 `Bone Compression Settings` 는 **뼈 움직임**의 압축이다. 이름이 비슷하지만 이 문제와 상관없으니 그대로 둔다.

**3) 확인**

1. Output Log 를 비운다(우클릭 → `Clear Log`).
2. PIE 에서 걷기 · 뛰기로 출발하고 멈춘다. 멈출 때의 발에 따라 클립이 갈리므로 몇 번 되풀이한다.
3. Output Log 에서 `UniformIndexable` 을 찾는다. **경고가 없으면 된다.** 남아 있으면 경고 끝의 `Animation:` 뒤에 적힌 클립이 빠진 것이다.

| 이럴 때 | 할 일 |
|---------|-------|
| 새 출발 · 멈춤 클립을 더했다 | 그 클립에도 2) 를 한다 |
| 클립을 다시 리타깃했다 | `Distance` 커브를 다시 만들 때 이 설정도 남아 있는지 본다 |
| 나중에 설정 에셋의 `Codec` 을 바꿨다 | 그 에셋을 우클릭 → `Compress`. 이 에셋을 쓰는 클립을 모두 다시 압축한다 |

### N3. 멈춤 — `Stop` 상태 ☐

기본 구조는 A000070 의 P3 과 같고, **칸이 발마다 하나씩으로 늘었다.**

> **피드백 기록**
> - [B000240-review](../review/B000240_neutral_stop_n3_r1.md) — 2026-12-26, `Stop` 에 들어가지 않음 = `Move` 에서 나가는 두 전이의 우선순위가 둘 다 1. 함수 · 클립 · 조건은 맞음
> - [B000270-review](../review/B000270_distance_matching_understanding_r1.md) — 2026-12-27, Distance Matching 개념 정리(N2 ~ N4). `Stop` 과 `Start` 의 방법 차이, 1.25 · 0.70 과 1.00 · 0.97 의 뜻

**1) 변수** (`ABP_Template_Humanoid`)

| 범주 | 이름 | 타입 | `ABP_Vivian` 에 넣을 값 |
|------|------|------|--------------------------|
| `AnimSet` | `Anim_WalkStop_L` · `Anim_WalkStop_R` | Anim Sequence Base | `AS_Vivian_Loco_Neutral_Walk_Stop_Fwd_L` · `_R` |
| `AnimSet` | `Anim_RunStop_L` · `Anim_RunStop_R` | Anim Sequence Base | `AS_Vivian_Loco_Neutral_Run_Stop_Fwd_L` · `_R` |
| `Features` | `bUseDistanceMatching` | Bool | — (만들고 채우는 법은 [읽어 오는 단계](#2-1-스위치-읽어-오기--busedistancematching)) |
| `State` | `PredictedStopDistance` | Float | — (뜻과 만드는 법은 [남은 거리 계산하기](#2-남은-거리-계산하기--predictedstopdistance)) |
| `State` | `bHasStopAnim` | Bool | — (네 칸이 모두 채워졌나. [채우는 단계](#2-2-멈춤-클립이-있는지-적어-두기--bhasstopanim)) |
| `State` | `bInTransitionAnim` | Bool | — (출발 · 멈춤 클립 재생 중) |

#### 2) 남은 거리 계산하기 — `PredictedStopDistance`

**`PredictedStopDistance` 는** "지금 키를 떼면 몇 cm 더 가서 서는가" 를 담는 변수다. 엔진에 있는 값이 아니라 **이 단계에서 새로 만든다.** 이름도 이 계획에서 붙였다(예측한 정지 거리).

`Stop` 클립의 어느 프레임을 보여 줄지 고르는 데 쓴다. 남은 거리가 23cm 면 클립에서도 **서기 23cm 전 자세**를 찾아 보여 준다. 찾는 일은 4) 의 `Distance Match to Target` 이 하고, N2 의 `Distance` 커브가 그 눈금이다.

| 뛰다가(505, 감속 2000) 키를 뗀 뒤 | 속도 | `PredictedStopDistance` |
|------|------|------|
| 떼는 순간 | 505 | 약 64 |
| 0.1초 | 305 | 약 23 |
| 0.2초 | 105 | 약 3 |
| 0.25초 | 0 | 0 |

계속 달리는 동안에는 64 근처에 머문다. 이때는 쓰이지 않고, `Stop` 상태에 들어간 뒤부터 쓰인다.

**쓰는 노드** — 둘 다 엔진 노드이고 실행 핀이 없다.

| 노드 | 하는 일 |
|------|---------|
| `Predict Ground Movement Stop Location` | 속도와 감속 값을 받아 설 지점을 계산한다. 이름은 Location 이지만 월드 좌표가 아니라 **지금 자리에서 설 지점까지의 벡터**다. 플러그인 `Animation Locomotion Library`(N0)를 켜고 에디터를 재시작해야 나온다 |
| `Vector Length XY` | 벡터의 가로 길이를 잰다. 위 결과를 cm 숫자 하나로 바꾼다 |

**만들기** — `ABP_Template_Humanoid` 를 연다.

1. My Blueprint 의 Variables 옆 `+` → 이름 `PredictedStopDistance`, 타입 Float, Category `State`.
2. 함수 `Blueprint Thread Safe Update Animation` 을 연다.
3. 빈 곳 우클릭 → `Predict Ground Movement Stop Location` 을 검색해 놓는다.
4. 변수 `Velocity` 를 끌어다 놓고 **Get** 을 고른다. 이 함수의 앞쪽에서 이미 채우는 변수다.
5. **`Property Access`** 노드를 다섯 개 놓고 경로를 아래처럼 고른다. 노드를 놓는 법은 2-1) 의 3 과 같다.
6. `Vector Length XY` 를 놓는다.
7. 변수 `PredictedStopDistance` 를 끌어다 놓고 **Set** 을 고른다.
8. 아래처럼 잇는다. `Set PredictedStopDistance` 는 함수의 **맨 끝**(지금 마지막 노드인 `Set bUseStrideWarping` 뒤)에 붙인다.

`Predict Ground Movement Stop Location` 의 입력 핀 6개:

| 이을 노드 | 들어갈 핀 |
|------|------|
| `Get Velocity` | `Velocity` |
| Property Access : `MovementComponent` → `bUseSeparateBrakingFriction` | `Use Separate Braking Friction` |
| Property Access : `MovementComponent` → `BrakingFriction` | `Braking Friction` |
| Property Access : `MovementComponent` → `GroundFriction` | `Ground Friction` |
| Property Access : `MovementComponent` → `BrakingFrictionFactor` | `Braking Friction Factor` |
| Property Access : `MovementComponent` → `BrakingDecelerationWalking` | `Braking Deceleration Walking` |

```
값 선   :  Predict Ground Movement Stop Location 의 Return Value ─► Vector Length XY 의 입력 핀
값 선   :  Vector Length XY 의 Return Value ─► Set PredictedStopDistance 의 입력 핀
실행 선 :  Set bUseStrideWarping ─► Set PredictedStopDistance
```

캐릭터 무브먼트의 값은 읽기만 하고, 바뀌는 것은 `PredictedStopDistance` 뿐이다. 숫자를 직접 적지 않고 읽어 오므로, `WalkBraking` · `RunBraking` 을 바꾸거나 걷기 · 뛰기를 오가도 저절로 맞는다.

**확인** — 이 단계만으로는 움직임이 달라지지 않는다. PIE 중 위쪽 디버그 대상에서 캐릭터를 고르고 `PredictedStopDistance` 를 본다.

| 상황 (N1 까지 끝났을 때) | 기대 값 |
|------|------|
| 서 있기 | 0 |
| 걷는 중 | 약 20 |
| 뛰는 중 | 약 64 |

걷는 중에 약 10 이 나오면 `WalkBraking` 이 적용되지 않은 것이다 — N1 의 3) 을 본다. 속도가 다르면 속도² ÷ (2 × 감속) 으로 계산해 비교한다.

#### 2-1) 스위치 읽어 오기 — `bUseDistanceMatching`

캐릭터의 `AnimFeatures` 안에 있는 `bDistanceMatching`(이미 있는 스위치)을 템플릿으로 읽어 온다. 이 단계가 없으면 캐릭터에서 스위치를 바꿔도 애님 블푸가 모른다.
`bFootIK` 를 `bUseFootIK` 로 읽어 온 것과 같은 방법이다 ([A000020-plan](A000020_foot_ik_control_rig_plan.md) 의 "스위치 연결").

| 이름 | 어디에 있나 | 뜻 |
|------|-------------|-----|
| `bDistanceMatching` | 캐릭터의 `AnimFeatures` (구조체 `F_JUN_AnimFeatures`) | 사람이 켜고 끄는 **원본** |
| `bUseDistanceMatching` | 템플릿 `ABP_Template_Humanoid` 의 변수 (이 단계에서 새로 만든다. 이름은 `bUseFootIK` 에 맞췄다) | 매 프레임 원본을 베껴 온 **사본**. `Stop` · `Start` 상태는 이것을 본다 |

**만들기** — `ABP_Template_Humanoid` 를 연다.

1. My Blueprint 의 Variables 옆 `+` → 이름 `bUseDistanceMatching`, 타입 Boolean, Category `Features`.
2. 함수 `Blueprint Thread Safe Update Animation` 을 연다.
3. 빈 곳 우클릭 → **`Property Access`**(엔진 노드. 다른 객체의 값을 작업 스레드에서도 안전하게 읽는다) → 노드의 칸을 눌러 경로 `Character` → `AnimFeatures` → `bDistanceMatching` 을 고른다.
4. 변수 `bUseDistanceMatching` 을 그래프로 끌어다 놓고 **Set** 을 고른다.
5. `Set bUseFootIK` 와 `Set FootIKAlpha` 사이의 실행 선을 끊고, 그 사이에 `Set bUseDistanceMatching` 을 넣어 아래처럼 잇는다.

```
실행 선 :  Set bUseFootIK           ─► Set bUseDistanceMatching
실행 선 :  Set bUseDistanceMatching ─► Set FootIKAlpha
값 선   :  Property Access (Character.AnimFeatures.bDistanceMatching) 의 출력 ─► Set bUseDistanceMatching 의 입력 핀
```

원본은 읽기만 하고, 바뀌는 것은 템플릿의 `bUseDistanceMatching` 뿐이다. 기본값은 건드리지 않아도 된다 — 매 프레임 덮어써진다.

**켜기** — `AnimFeatures` 의 스위치는 기본이 전부 꺼짐이다. 레벨 `LVL_JUN_AnimTest` 에 놓은 캐릭터의 Details → `Debug` → `AnimFeatures` 에서 바꾼다.

| 캐릭터 | `bDistanceMatching` |
|--------|---------------------|
| `Vivian_Play` (조작) | ✅ |
| `Vivian_Mirror` (거울) | ✗ |

**확인** — 이 단계만으로는 움직임이 달라지지 않는다. PIE 중 `ABP_Template_Humanoid` 를 열고 위쪽 디버그 대상에서 캐릭터를 골라 `bUseDistanceMatching` 값을 본다. `Vivian_Play` 는 true, `Vivian_Mirror` 는 false 여야 한다. 움직임의 차이는 아래 4) 까지 만든 뒤에 보인다.

#### 2-2) 멈춤 클립이 있는지 적어 두기 — `bHasStopAnim`

**`bHasStopAnim` 은** 멈춤 클립 네 칸이 모두 채워져 있는지를 담는 변수다(이름은 이 계획에서 붙였다). `Move` → `Stop` 전이가 이 값을 본다.
템플릿은 여러 아바타가 함께 쓰므로, 멈춤 클립이 없는 아바타는 `Stop` 을 건너뛰고 지금처럼 `Idle` 로 가게 하려는 것이다.
**채우지 않으면 false 로 남아 `Stop` 상태에 절대 들어가지 않는다.**

클립 칸은 게임 중에 바뀌지 않는다. 그래서 매 프레임이 아니라 **시작할 때 한 번만** 계산한다.

**방법** — 네 칸을 배열 하나로 묶고, 루프로 하나씩 검사한다. **"모두 있다(true)" 로 시작해서, 빈 칸을 만나면 false 로 바꾼다.** 빈 칸이 하나도 없으면 true 가 그대로 남는다.

**쓰는 노드** — 모두 엔진 노드다.

| 노드 | 하는 일 |
|------|---------|
| `Make Array` | 값 여러 개를 배열 하나로 묶는다. `Add pin` 으로 입력을 4개로 늘린다 |
| `For Each Loop` | 배열의 값을 하나씩 꺼내며 `Loop Body` 를 그 수만큼 실행한다. **다 돌면 `Completed` 를 한 번** 실행한다. 꺼낸 값은 `Array Element`, 몇 번째인지는 `Array Index`(0부터) |
| `Is Valid` | 칸이 채워져 있으면 true. 검색하면 같은 이름이 둘 나온다 — **실행 핀이 없고 Bool 을 내보내는 것**을 고른다 |
| `Branch` | `Condition` 이 true 면 `True`, false 면 `False` 쪽 실행 선으로 간다 |

**만들기** — `ABP_Template_Humanoid` 의 **Event Graph** 에서 한다 (위 2) · 2-1) 의 함수가 아니다).

1. 변수 `bHasStopAnim` 이 없으면 만든다 — 타입 Boolean, Category `State`.
2. `Anim_WalkStop_L` · `Anim_WalkStop_R` · `Anim_RunStop_L` · `Anim_RunStop_R` 을 끌어다 놓고 각각 **Get** 을 고른다.
3. `Make Array` · `For Each Loop` · `Is Valid` · `Branch` 를 하나씩 놓는다.
4. 변수 `bHasStopAnim` 을 끌어다 놓고 **Set** 을 고른다. 이것을 **두 개** 만든다.
   - `Set ①` 의 체크박스 : 켬 (true)
   - `Set ②` 의 체크박스 : 끔 (false)
5. `Event Blueprint Initialize Animation` 의 `Set MovementComponent` 뒤에 아래처럼 잇는다. `Set MovementComponent` 가 이미 `For Each Loop` 에 바로 이어져 있으면, 그 사이에 `Set ①` 을 끼운다.

```
값 선   :  Get Anim_WalkStop_L ─► Make Array 의 [0]
값 선   :  Get Anim_WalkStop_R ─► Make Array 의 [1]
값 선   :  Get Anim_RunStop_L  ─► Make Array 의 [2]
값 선   :  Get Anim_RunStop_R  ─► Make Array 의 [3]
값 선   :  Make Array 의 Array ─► For Each Loop 의 Array
값 선   :  For Each Loop 의 Array Element ─► Is Valid 의 Object
값 선   :  Is Valid 의 Return Value ─► Branch 의 Condition

실행 선 :  Set MovementComponent ─► Set ① bHasStopAnim (true)
실행 선 :  Set ① ─► For Each Loop 의 Exec
실행 선 :  For Each Loop 의 Loop Body ─► Branch
실행 선 :  Branch 의 False ─► Set ② bHasStopAnim (false)
```

- `Branch` 의 `True` 와 `Set ②` 의 뒤는 **비워 둔다.** 루프가 알아서 다음 칸으로 넘어간다.
- `For Each Loop` 의 `Completed` 도 지금은 비워 둔다. N4 의 [`bHasStartAnim`](#2-1-출발-클립이-있는지-적어-두기--bhasstartanim) 이 여기에 이어진다.
- 클립 칸은 읽기만 하고, 바뀌는 것은 `bHasStopAnim` 뿐이다.

**자주 하는 실수**

| 이렇게 하면 | 결과 |
|-------------|------|
| `Loop Body` 에서 `Is Valid` 의 결과를 `Set bHasStopAnim` 에 바로 넣는다 | 돌 때마다 덮어써서 **마지막 칸(`Anim_RunStop_R`)의 결과만 남는다.** 앞의 세 칸이 비어도 true 가 된다 |
| `Set ①` 을 빼먹는다 | true 로 바꾸는 곳이 없어 늘 false 다 |
| `Set ①` 을 `Loop Body` 안에 둔다 | 칸마다 true 로 되돌아가, 역시 마지막 칸의 결과만 남는다 |

> **루프 대신 `AND Boolean`** — `Is Valid` 네 개의 결과를 입력 4개짜리 `AND Boolean` 하나에 모아 `Set bHasStopAnim` 에 넣어도 결과는 같다. 시작할 때 한 번만 도는 일이라 성능 차이는 따질 것이 없다.
> 루프는 칸이 늘어도 `Make Array` 에 핀만 더하면 되고, 빈 칸이 몇 번째인지 `Array Index` 로 알 수 있다.

6. `ABP_Vivian` 을 열어 클립 네 칸에 위 1) 표의 클립을 넣는다. 템플릿의 칸은 비워 둔다.
   - **이름이 `Stop` 인지 확인한다.** `…_Walk_Start_Fwd_L` 처럼 `Start` 클립을 넣어도 칸은 채워진 것이라 `Is Valid` 는 true 다. 이 검사는 **빈 칸만** 찾는다.

**확인** — PIE 중 디버그 대상에서 캐릭터를 골라 `bHasStopAnim` 이 true 인지 본다. false 면 `ABP_Vivian` 의 네 칸 중 빈 곳이 있다. 어느 칸인지 보려면 `Set ②` 뒤에 `Print String` 을 잠깐 잇고 `Array Index` 를 `In String` 에 넣는다(0 = `WalkStop_L`, 1 = `WalkStop_R`, 2 = `RunStop_L`, 3 = `RunStop_R`). 확인한 뒤에는 지운다. 애님 블푸 편집 창의 미리보기에서는 `Cast` 가 실패해 false 로 보이는 것이 정상이다.

**3) 전이**

| 전이 | 조건 | 블렌드 |
|------|------|--------|
| `Move` → `Stop` (우선순위 1) | NOT `bShouldMove` AND `bHasStopAnim` AND `GroundSpeed` > 50 | Inertialization 0.2초 |
| `Move` → `Idle` (우선순위 2) | NOT `bShouldMove` | 지금 그대로 |
| `Stop` → `Idle` | 클립의 남은 시간 < 0.2초 | Inertialization 0.2초 |
| `Stop` → `Move` | `bShouldMove` | Inertialization 0.2초 |

- **우선순위는 직접 넣는다.** 전이 아이콘을 고르고 Details 의 `Priority Order` 에 적는다. 작은 숫자가 먼저이고, **새 전이의 기본값은 1** 이다. 그래서 **`Move` → `Idle` 을 2 로 바꿔야 한다.** 둘 다 1 이면 키를 뗀 순간 두 조건이 함께 참이라 `Idle` 로 가 버릴 수 있다 ([B000240-review](../review/B000240_neutral_stop_n3_r1.md)).
- `bShouldMove` 는 속도와 입력을 함께 보므로 **키를 떼는 순간** 거짓이 된다. 속도가 아직 남은 그때가 들어갈 때다.
- `GroundSpeed` > 50 은 살짝 톡 친 이동에서 큰 정지 동작이 나오는 것을 막는다.
- 별칭 **`Grounded` 에 `Stop` 을 넣는다.** 빠뜨리면 멈추는 중에 뛸 때 점프 동작이 나오지 않는다 — 뜻과 하는 법은 [3-2)](#3-2-별칭-grounded-에-stop-넣기).
- `Stop` 의 끝 자세는 `Neutral_Idle` 의 첫 자세와 1cm 안에서 같아서, 끝까지 재생해도 티가 나지 않는다.

#### 3-1) 나가는 전이는 모두 `Inertialization`

`Stop` 과 N4 의 `Start` 에서 **나가는** 전이는 모두 `Inertialization` 으로 둔다. 전이 선을 선택 → Details → 전이의 `Logic` 항목을 `Inertialization` 으로 바꾸고 `Duration` 에 표의 시간을 넣는다.

- 두 상태는 `On Become Relevant` 에서 클립을 고르고 플래그를 되돌린다. 이 함수는 상태가 **완전히 사라졌다가** 다시 나타날 때만 불린다.
- 보통 블렌드(`Standard Blend`)로 나가면 0.2초 동안 상태가 남아 있다. 그 사이 다시 들어오면 함수가 불리지 않아 **이전에 고른 발의 클립**이 나오고, `Start` 는 `bStartFinished` 가 true 로 남아 바로 빠져나간다. `Always Reset on Entry` 를 켜도 막지 못한다.
- `Inertialization` 은 이전 상태를 바로 끄고 자세 차이만 시간에 걸쳐 메운다. 그래서 다시 들어올 때마다 함수가 불린다.
- 별칭 `Grounded` 를 거쳐 점프로 나가는 전이는 그대로 둔다. 착지해야 돌아오므로 섞이는 도중에 다시 들어올 일이 없다.
- 자세 차이를 메우는 일은 AnimGraph 의 `Inertialization` 노드가 한다. 이미 있으므로 아래 6) 에서 자리만 옮긴다.

#### 3-2) 별칭 `Grounded` 에 `Stop` 넣기

**별칭(State Alias)은** 상태가 아니라 **"이 상태들 중 어디에 있든" 이라는 묶음 이름표**다. 포즈를 만들지 않고, 여러 상태가 함께 쓰는 전이 선을 한 번만 긋게 해 준다.
`Grounded` 는 `LocomotionSM` 에 이미 있는 별칭이고(이름은 [A000010-plan](A000010_template_anim_blueprint_plan.md) P3-4 에서 붙였다), 점프 · 낙하로 가는 선이 여기서 나간다.

```
전이 선 :  Grounded (= Idle · Move · Land) ─► JumpStart   (공중이고 올라가는 중)
전이 선 :  Grounded (= Idle · Move · Land) ─► FallLoop    (공중이고 내려가는 중)
```

새로 만든 `Stop` 은 이 묶음에 **저절로 들어가지 않는다.** 그래서 `Stop` 에 있는 동안에는 점프로 가는 길이 없다.

| `Stop` 중에 Space 를 누르면 | 캐릭터(캡슐) | 화면의 동작 |
|------------------------------|--------------|-------------|
| `Grounded` 에 `Stop` 이 **없다** | 뛰어오른다 | **멈춤 동작을 한 채로 떠오른다.** `Stop` 이 끝나 `Idle` 로 간 뒤에야 점프 · 낙하 동작이 나온다 |
| `Grounded` 에 `Stop` 이 **있다** | 뛰어오른다 | 바로 `JumpStart` 가 나온다 |

점프 자체는 캐릭터 무브먼트가 하는 일이라 언제나 된다. **안 나오는 것은 점프 애니메이션**이다. `Land` 가 빠져 있어서 착지 직후 재점프에 `JumpStart` 가 안 나왔던 일([B000120-review](../review/B000120_jump_restart_foot_ik_blend_r1.md))과 같은 원인이다.

**만들기**

1. `ABP_Template_Humanoid` → `LocomotionSM` 에서 별칭 노드 `Grounded` 를 고른다. `JumpStart` · `FallLoop` 로 선이 나가는 노드다.
2. Details 의 상태 목록에서 **`Stop` 을 체크**한다. `Idle` · `Move` · `Land` 의 체크는 그대로 둔다. `Stop` 과 `Grounded` 사이에 선을 긋지 않는다.
3. Compile · Save.

**확인** — PIE 에서 달리다가 키를 떼고, 멈추는 동작 중에 Space 를 누른다. 바로 `JumpStart` 가 나오면 된다.

**4) 상태 안** — `Stop` 상태를 더블클릭해 들어가 **Sequence Evaluator** 하나를 놓고, `Pose` 를 `Output Animation Pose` 에 잇는다. 설정을 먼저 하고(4-1), 함수를 붙인다(4-2).

#### 4-1) Sequence Evaluator 설정 — `Dynamic Value`

**Sequence Evaluator 는** 클립에서 **지정한 시각의 포즈 한 장**을 꺼내는 엔진 노드다. Sequence Player 와 달리 시간이 저절로 흐르지 않는다. 그 시각이 `Explicit Time` 이고, 4-2) 의 함수가 매 프레임 바꿔 준다.

**`Dynamic Value` 는** "이 값은 실행 중에 함수가 바꿀 수 있다" 는 표시다. 꺼져 있으면 컴파일할 때 **고정 값**으로 굳어, 함수가 바꾸려 해도 바뀌지 않고 Output Log 에 `value is not dynamic. Set it as Always Dynamic` 경고가 난다. 경고 문구의 `Always Dynamic` 이 메뉴의 `Dynamic Value` 와 같은 것이다.

**노드 설정** — Sequence Evaluator 를 고르고 Details 의 `Settings` 에서 한다. `Dynamic Value` 는 값 **오른쪽 끝의 드롭다운**(`Bind` 나 `Exposed As Pin` 이라고 적힌 버튼)을 열면 있다.

| 항목 | 설정 | 이유 |
|------|------|------|
| `Explicit Time` | `Dynamic Value` ✅<br>`Expose As Pin` 끔 | `Distance Match to Target` · `Advance Time` 이 바꾼다 |
| `Sequence` | `Dynamic Value` ✅<br>`Expose As Pin` 끔 | `Set Sequence` 가 네 클립 중 하나를 넣는다 |
| `Should Loop` | 끔 (기본값은 켬) | 켜 두면 `Advance Time` 이 클립 끝에서 처음으로 되돌아간다 |

핀에 변수를 잇거나 `Bind` 로 묶지 않는다. 그 값이 매 프레임 다시 들어와 함수가 넣은 값을 덮는다.

**상태 설정** — `LocomotionSM` 으로 나와 **`Stop` 상태 노드**를 고르고 Details 에서 `Always Reset on Entry` ✅. 위의 노드 설정과는 **다른 곳**에 있는 체크박스다.

#### 4-2) 함수 — 클립 고르기와 시간 넘기기

Sequence Evaluator 는 스스로 클립을 고르지도, 시간을 흘리지도 않는다. 그 두 가지를 이 노드에 붙이는 함수 두 개가 한다.

| 함수 | 엔진이 부르는 때 | 할 일 |
|------|------------------|-------|
| `On Become Relevant` | `Stop` 에 **들어올 때 한 번** | 네 클립 중 **하나를 고르고** 시작 시각을 넣는다 |
| `On Update` | `Stop` 에 있는 동안 **매 프레임** | 클립의 **시각을 앞으로 옮긴다** |

들어온 프레임에는 `On Become Relevant` → `On Update` 순서로 둘 다 불린다.

**함수 만들기**

1. `Stop` 상태 안의 Sequence Evaluator 를 고르고 Details 의 `Functions` 를 편다.
2. `On Become Relevant` 오른쪽 드롭다운 → **`Create Binding`**. 새 함수가 만들어지고 그 그래프가 열린다. 아래의 노드는 **이 함수 그래프 안에** 놓는다.
3. My Blueprint 의 `Functions` 에서 이름을 `Stop_OnBecomeRelevant` 로 바꾼다 (이름은 이 계획에서 붙였다).
4. `On Update` 도 같은 방법으로 만들고 `Stop_OnUpdate` 로 바꾼다.

`Create Binding` 으로 만든 함수는 `Thread Safe` 가 처음부터 켜져 있고, 입력 핀 두 개가 있다.

| 입력 핀 | 뜻 |
|---------|-----|
| `Context` | 이번 업데이트의 정보. 지난 시간(Delta Time)이 들어 있다 |
| `Node` | 이 함수를 붙인 노드, 곧 Sequence Evaluator |

**함수 안에서 쓰는 노드** — 모두 엔진 노드다.

| 노드 | 하는 일 |
|------|---------|
| `Convert to Sequence Evaluator` | `Node` 는 "아무 애님 노드" 라서, Sequence Evaluator 로 바꿔야 아래 노드에 꽂힌다. 실행 핀이 **없는** 것을 고른다 |
| `Get Curve Value` | 지금 자세에 섞여 있는 커브의 값을 읽는다 |
| `Select` | 조건에 따라 값 하나를 고른다. `Index` 에 Bool 을 꽂으면 칸 이름이 `False` · `True` 로 바뀐다 |
| `Set Sequence` | Sequence Evaluator 의 클립을 바꾼다 |
| `Set Explicit Time` | Sequence Evaluator 의 시각을 정한 값으로 바꾼다 |
| `Distance Match to Target` | 커브에서 **남은 거리가 같은 시각**을 찾아 `Explicit Time` 에 넣는다. 멈춤 커브는 음수지만 노드가 안에서 부호를 뒤집으므로 **양수를 그대로 꽂는다** |
| `Advance Time` | `Explicit Time` 에 지난 시간을 더한다. 보통 재생과 같다 |

##### ① `Stop_OnBecomeRelevant` — 클립 고르기

두 가지를 물어 네 칸 중 하나를 고른다.

- **뛰고 있었나?** `GroundSpeed` > 350. 걷기 202 와 뛰기 505 의 가운데 값이다.
- **왼발이 공중에 있나?** `FootSpeed_L` > `FootSpeed_R`. 공중에 있는 발이 더 빠르다. 공중에 있는 발의 클립을 쓴다([1.3](#13-_l--_r-을-고르는-규칙--하나로-통일된다)). 두 커브는 걷기 · 뛰기 클립에 이미 들어 있다.

| | 왼발이 공중 (True) | 오른발이 공중 (False) |
|---|---|---|
| **걷기** (False) | `Anim_WalkStop_L` | `Anim_WalkStop_R` |
| **뛰기** (True) | `Anim_RunStop_L` | `Anim_RunStop_R` |

`Select` 를 세 개 쓴다. A 는 걷기의 발, B 는 뛰기의 발, C 는 걷기와 뛰기를 고른다.

```
값 선   :  Get GroundSpeed ─► Greater ① 의 위 핀          (아래 핀 : 350)      → "뛰기인가"
값 선   :  Get Curve Value (Curve Name : FootSpeed_L) ─► Greater ② 의 위 핀
값 선   :  Get Curve Value (Curve Name : FootSpeed_R) ─► Greater ② 의 아래 핀   → "왼발인가"

값 선   :  Greater ② 의 출력 ─► Select A 의 Index
값 선   :  Get Anim_WalkStop_R ─► Select A 의 False
값 선   :  Get Anim_WalkStop_L ─► Select A 의 True

값 선   :  Greater ② 의 출력 ─► Select B 의 Index
값 선   :  Get Anim_RunStop_R ─► Select B 의 False
값 선   :  Get Anim_RunStop_L ─► Select B 의 True

값 선   :  Greater ① 의 출력 ─► Select C 의 Index
값 선   :  Select A 의 Return Value ─► Select C 의 False
값 선   :  Select B 의 Return Value ─► Select C 의 True
```

고른 클립과 시작 시각을 넣는다. 시작 시각도 `Select` 하나(D)로 고른다.

```
값 선   :  함수 입력 Node ─► Convert to Sequence Evaluator 의 Node
값 선   :  Convert 의 Sequence Evaluator ─► Set Sequence 의 Sequence Evaluator
값 선   :  Convert 의 Sequence Evaluator ─► Set Explicit Time 의 Sequence Evaluator
값 선   :  Select C 의 Return Value ─► Set Sequence 의 Sequence
값 선   :  Greater ① 의 출력 ─► Select D 의 Index          (False : 1.25초 / True : 0.70초 — 시작 시각)
값 선   :  Select D 의 Return Value ─► Set Explicit Time 의 Time

실행 선 :  함수 시작 ─► Set bInTransitionAnim (true)
실행 선 :  Set bInTransitionAnim ─► Set Sequence
실행 선 :  Set Sequence ─► Set Explicit Time
```

- `Select D` 의 칸이 숫자로 바뀌지 않으면 `Return Value` 를 `Time` 에 먼저 잇는다.
- **시작 시각을 0 으로 두지 않는 이유** — 멈춤 클립의 앞부분은 아직 달리는 구간이다. 0 부터 틀면 캡슐이 선 뒤에도 달린다. 뛰기 0.70초 · 걷기 1.25초가 멈추기 시작하는 곳이다.
- **0.70 과 1.25 는 재생 속도(배율)가 아니라 클립 안의 위치(초)다.** 재생 속도는 ② 의 `Advance Time` 에 있는 `Play Rate` 이고 1.0 이다. 캡슐이 멈추기까지 갈 거리와 클립에 남은 거리(`Distance` 커브)가 비슷한 시각을 골랐다.

| | 캡슐이 멈출 때까지 가는 거리 | 시작 시각 | 그 시각에 클립에 남은 거리 |
|---|---|---|---|
| 걷기 | 20cm | 1.25초 | `_L` : 22cm<br>`_R` : 32cm |
| 뛰기 | 64cm | 0.70초 | `_L` · `_R` : 71cm |

- Distance Matching 이 켜져 있으면 바로 뒤의 `On Update` 가 남은 거리에 맞는 시각으로 다시 옮긴다. 그래서 켜짐 · 꺼짐을 나누지 않고 늘 넣는다.
- `bInTransitionAnim` 은 "출발 · 멈춤 클립이 나오는 중" 이라는 표시다. 아래 5) 가 이 값을 보고 보폭 보정을 끈다.

##### ② `Stop_OnUpdate` — 시각 옮기기

캡슐이 아직 미끄러지고 있으면 **남은 거리에 맞는 포즈**를 고르고, 다 섰으면 **보통 속도로 끝까지 재생**한다.

| 상황 | `Branch` | 쓰는 노드 | 화면에 보이는 것 |
|------|----------|-----------|-------------------|
| 스위치가 켜져 있고, 남은 거리가 1cm 보다 크다 | True | `Distance Match to Target` | 발이 땅에 붙은 채 감속한다 |
| 캡슐이 거의 섰다 | False | `Advance Time` | 발을 정리하고 Idle 자세로 간다 |
| 스위치(`bUseDistanceMatching`)가 꺼져 있다 | False | `Advance Time` | 처음부터 보통 재생. 발이 조금 미끄러질 수 있다 |

```
값 선   :  Get PredictedStopDistance ─► Greater 의 위 핀      (아래 핀 : 1.0)
값 선   :  Get bUseDistanceMatching ─► AND Boolean 의 첫째 핀
값 선   :  Greater 의 출력 ─► AND Boolean 의 둘째 핀
값 선   :  AND Boolean 의 출력 ─► Branch 의 Condition

값 선   :  함수 입력 Node ─► Convert to Sequence Evaluator 의 Node
값 선   :  Convert 의 Sequence Evaluator ─► Distance Match to Target 의 Sequence Evaluator
값 선   :  Get PredictedStopDistance ─► Distance Match to Target 의 Distance to Target
값 선   :  Convert 의 Sequence Evaluator ─► Advance Time 의 Sequence Evaluator
값 선   :  함수 입력 Context ─► Advance Time 의 Update Context

실행 선 :  함수 시작 ─► Branch
실행 선 :  Branch 의 True ─► Distance Match to Target
실행 선 :  Branch 의 False ─► Advance Time
```

직접 적는 값:

- `Distance Match to Target` 의 `Distance Curve Name` : `Distance` (N2 에서 구운 커브의 이름)
- `Advance Time` 의 `Play Rate` : 1.0

`AND Boolean` 은 들어온 값이 모두 true 일 때만 true 를 내보내는 엔진 노드다. 처음 불릴 때 `Distance Match to Target` 이 시각을 뛰기 0.7초 · 걷기 1.23초 근처로 바로 옮겨 준다. 앞의 달리는 구간은 저절로 건너뛰므로 클립을 자르지 않는다.

##### ③ `bInTransitionAnim` 되돌리기

`Stop` 을 나가면 false 로 돌아가야 한다. 되돌리지 않으면 한 번 멈춘 뒤로 보폭 보정이 계속 꺼져 있다.

1. `Move` 상태 안의 Blend Space Player 를 고르고 `On Become Relevant` → `Create Binding`. 이름은 `Loco_OnBecomeRelevant` 로 바꾼다 (이 계획에서 붙인 이름).
2. 함수 안에는 `Set bInTransitionAnim` (체크 끔) 하나만 둔다.
3. `Idle` 상태 안의 재생 노드도 `On Become Relevant` 에서 **같은 함수** `Loco_OnBecomeRelevant` 를 목록에서 고른다. 새로 만들지 않는다.

```
실행 선 :  함수 시작 ─► Set bInTransitionAnim (false)
```

**확인** — PIE 에서 걷다가, 그리고 뛰다가 키를 뗀다.

| 보이는 것 | 볼 곳 |
|-----------|-------|
| 한 자세로 굳어 있다 | 4-1) 의 `Dynamic Value`. Output Log 에 `value is not dynamic` 경고가 있는지 본다 |
| 기본 자세(T 포즈 등)가 나온다 | `Set Sequence` 에 클립이 안 들어갔다. `ABP_Vivian` 의 네 칸과 `Select` 의 연결 |
| 선 뒤에도 달린다 | `Set Explicit Time` 의 시작 시각 |
| `Stop` 에 들어가지 않는다 | 2-2) 의 `bHasStopAnim` 과 3) 의 전이 |

**5) 보폭 보정 끄기** — `bUseStrideWarping` 의 AND 에 **NOT `bInTransitionAnim`** 을 더한다. 속도가 변하는 동안 보폭을 줄이면 출발 · 멈춤 걸음이 종종걸음이 된다.

**6) `Inertialization` 노드 자리** — A000070 P3 의 5) 대로 `LL_SkeletalControls` **앞**으로 옮긴다.

**완료 조건** — 걷기 · 뛰기에서 키를 떼면 발을 딛고 섰다가 Idle 자세로 정리한다. 왼발 · 오른발 어느 순간에 떼도 발이 엇갈려 섞이지 않는다. 멈추는 중 다시 이동 · 점프가 바로 된다.

### N4. 출발 — `Start` 상태 ☐

> **피드백 기록**
> - [B000250-review](../review/B000250_neutral_start_n4_r1.md) — 2026-12-27, 뛰기 출발이 1 ~ 2프레임 만에 `Move` 로 넘어감 = `Start_OnBecomeRelevant` 가 `MaxSpeed` 대신 `GroundSpeed` 를 봄. `Distance Curve Name` 도 비어 있음
> - [B000260-review](../review/B000260_neutral_start_n4_r2.md) — 2026-12-27, B000250 전부 반영 확인. 남은 것은 N2 의 커브 압축

**1) 가속을 낮춘다** — `BP_Vivian` 의 Character Movement `Max Acceleration`

| 값 | 505 까지 | 그동안 가는 거리 | 느낌 |
|----|----------|------------------|------|
| 2048 (지금) | 0.25초 | 62cm | 즉각적. 출발 동작이 거의 안 보인다 |
| **1000 (시작값)** | 0.51초 | 128cm | 중간. 클립은 약 1.3배 빠르게 재생된다 |
| 700 | 0.72초 | 182cm | 클립(0.8초 · 203cm)에 가깝다. 묵직하다 |

이 값은 뛰는 중 방향을 살짝 바꿀 때와 공중에서 움직일 때의 반응에도 쓰인다. **조작감 결정**이니 세 값을 다 해 보고 고른다.

**2) 변수** (`ABP_Template_Humanoid`)

| 범주 | 이름 | 타입 | `ABP_Vivian` 에 넣을 값 |
|------|------|------|--------------------------|
| `AnimSet` | `Anim_WalkStart` | Anim Sequence Base | `AS_Vivian_Loco_Neutral_Walk_Start_Fwd_R` |
| `AnimSet` | `Anim_RunStart` | Anim Sequence Base | `AS_Vivian_Loco_Neutral_Run_Start_Fwd_L` |
| `AnimSet` | `WalkStartExitTime` · `RunStartExitTime` | Float | 1.00 · 0.97 |
| `State` | `MaxSpeed` | Float | — ([읽어 오는 단계](#2-2-최고-속도-읽어-오기--maxspeed)) |
| `State` | `bStartIsRun` · `bStartFinished` | Bool | — |
| `State` | `bHasStartAnim` | Bool | — (두 칸이 모두 채워졌나. [채우는 단계](#2-1-출발-클립이-있는지-적어-두기--bhasstartanim)) |

#### 2-1) 출발 클립이 있는지 적어 두기 — `bHasStartAnim`

`bHasStartAnim` 은 출발 클립 두 칸이 모두 채워져 있는지를 담는다. N3 의 [`bHasStopAnim`](#2-2-멈춤-클립이-있는지-적어-두기--bhasstopanim) 과 뜻이 같다.
채우지 않으면 false 로 남아 `Start` 상태에 들어가지 않는다.

만드는 방법은 둘이고 **결과는 같다. 하나만 만든다.** 시작할 때 한 번만 도는 일이라 성능 차이는 따질 것이 없다.

| 방법 | 언제 |
|------|------|
| **A. 루프** (지금 `ABP_Template_Humanoid` 에 만든 것) | N3 과 같은 모양이라 읽기 쉽다. 출발 클립 칸이 늘어도 `Make Array` 에 핀만 더하면 된다 |
| **B. `AND Boolean`** | 칸이 두 개뿐이면 노드가 더 적다 |

두 방법 모두 N3 에서 비워 둔 **멈춤 루프의 `Completed`** 에 잇는다. 멈춤 루프의 `Loop Body` 쪽에 이으면 멈춤 칸 수만큼 되풀이된다.

**방법 A — 루프**

노드와 원리는 N3 의 [2-2)](#2-2-멈춤-클립이-있는지-적어-두기--bhasstopanim) 와 같다. **"모두 있다(true)" 로 시작해서 빈 칸을 만나면 false 로 바꾼다.**

1. Event Graph 에 `Get Anim_WalkStart` · `Get Anim_RunStart` · `Make Array`(입력 2개) · `For Each Loop` · `Is Valid` · `Branch` 를 놓는다.
2. `Set bHasStartAnim` 을 **두 개** 놓는다.
   - `Set ①` 의 체크박스 : 켬 (true)
   - `Set ②` 의 체크박스 : 끔 (false)
3. 아래처럼 잇는다. `For Each Loop` 가 둘이 되므로 N3 의 것을 **멈춤 루프**, 새로 놓은 것을 **출발 루프**라고 적는다.

```
값 선   :  Get Anim_WalkStart ─► Make Array 의 [0]
값 선   :  Get Anim_RunStart  ─► Make Array 의 [1]
값 선   :  Make Array 의 Array ─► 출발 루프의 Array
값 선   :  출발 루프의 Array Element ─► Is Valid 의 Object
값 선   :  Is Valid 의 Return Value ─► Branch 의 Condition

실행 선 :  멈춤 루프의 Completed ─► Set ① bHasStartAnim (true)
실행 선 :  Set ① ─► 출발 루프의 Exec
실행 선 :  출발 루프의 Loop Body ─► Branch
실행 선 :  Branch 의 False ─► Set ② bHasStartAnim (false)
```

- `Branch` 의 `True` · `Set ②` 의 뒤 · 출발 루프의 `Completed` 는 비워 둔다.
- 클립 칸은 읽기만 하고, 바뀌는 것은 `bHasStartAnim` 뿐이다.
- N3 의 노드를 복사해서 만들면 **`Set` 두 개가 `bHasStopAnim` 그대로인지** 꼭 본다. 안 바꾸면 출발 클립이 비었을 때 멈춤까지 꺼지고, `bHasStartAnim` 은 늘 false 다.

> **확인함 (2026-12-27, PIE)** — `ABP_Vivian` 의 인스턴스에서 칸을 비우며 `bHasStartAnim` 을 읽었다. 두 칸 모두 있음 → true, 걷기만 비움 · 뛰기만 비움 · 둘 다 비움 → false. 그동안 `bHasStopAnim` 은 true 그대로였다.

**방법 B — `AND Boolean`**

`AND Boolean` 은 들어온 값이 **모두 true 일 때만** true 를 내보내는 엔진 노드다.

1. `ABP_Template_Humanoid` 의 Event Graph 에 `Get Anim_WalkStart` · `Get Anim_RunStart` · `Is Valid` 두 개 · `AND Boolean` 하나 · `Set bHasStartAnim` 을 놓는다.
2. 아래처럼 잇는다.

```
값 선   :  Get Anim_WalkStart ─► Is Valid ① 의 Object
값 선   :  Get Anim_RunStart  ─► Is Valid ② 의 Object
값 선   :  Is Valid ① · ② 의 Return Value ─► AND Boolean 의 입력 핀 2개 (하나씩)
값 선   :  AND Boolean 의 출력 ─► Set bHasStartAnim 의 입력 핀
실행 선 :  멈춤 루프의 Completed ─► Set bHasStartAnim
```

**클립 넣기** (두 방법 공통) — `ABP_Vivian` 의 두 칸에 위 2) 표의 클립을 넣는다. 템플릿의 칸은 비워 둔다.

**확인** — PIE 중 `bHasStartAnim` 이 true 인지 본다.

#### 2-2) 최고 속도 읽어 오기 — `MaxSpeed`

`MaxSpeed` 는 지금 낼 수 있는 최고 속도다. `Shift` 를 누르면 505, 떼면 202 가 된다. 아래 3) 의 전이와 4) 의 함수가 "걷기인가 뛰기인가" 를 이 값으로 가른다.
**변수만 만들고 채우지 않으면 늘 0 이다.** 그러면 뛰기로 출발해도 걷기 출발이 나온다.

만드는 법은 N3 의 [2-1)](#2-1-스위치-읽어-오기--busedistancematching) 과 같다.

1. `Blueprint Thread Safe Update Animation` 함수를 연다.
2. `Property Access` 를 놓고 경로 `MovementComponent` → `Max Walk Speed` 를 고른다.
3. 변수 `MaxSpeed` 를 끌어다 놓고 **Set** 을 고른다.
4. 맨 끝의 `Set PredictedStopDistance` 뒤에 잇는다.

```
값 선   :  Property Access (MovementComponent.MaxWalkSpeed) 의 출력 ─► Set MaxSpeed 의 입력 핀
실행 선 :  Set PredictedStopDistance ─► Set MaxSpeed
```

`MaxWalkSpeed` 는 읽기만 하고, 바뀌는 것은 템플릿의 `MaxSpeed` 뿐이다.

**확인** — PIE 중 디버그 대상에서 캐릭터를 골라 `MaxSpeed` 를 본다. `Shift` 를 누르고 뗄 때 값이 바뀐다.

**3) 전이**

| 전이 | 조건 | 블렌드 |
|------|------|--------|
| `Idle` → `Start` (우선순위 1) | `bShouldMove` AND `bHasStartAnim` AND `GroundSpeed` < 150 | Inertialization 0.15초 |
| `Idle` → `Move` (우선순위 2) | `bShouldMove` | 지금 그대로 |
| `Start` → `Move` ([풀이](#3-1-start--move-조건-풀이)) | `Current State Time` > 0 AND (`bStartFinished` OR (`bStartIsRun` ≠ (`MaxSpeed` > 350))) | Inertialization 0.2초 |
| `Start` → `Stop` (우선순위 1) | NOT `bShouldMove` AND `bHasStopAnim` AND `GroundSpeed` > 50 | Inertialization 0.2초 |
| `Start` → `Idle` (우선순위 2) | NOT `bShouldMove` | Inertialization 0.2초 |
| `Stop` → `Start` (우선순위 1) | `bShouldMove` AND `bHasStartAnim` AND `GroundSpeed` < 150 | Inertialization 0.15초 |
| `Stop` → `Move` (**우선순위 2 로 바꾼다**) | `bShouldMove` (N3 에서 만든 그대로) | Inertialization 0.2초 |

- 나가는 전이가 모두 `Inertialization` 인 이유는 N3 의 [나가는 전이는 모두 `Inertialization`](#3-1-나가는-전이는-모두-inertialization).
- **우선순위가 적힌 전이는 모두 직접 넣는다.** 새 전이의 기본값은 1 이라, 바꾸지 않으면 조건이 겹치는 두 전이가 함께 1 이 된다. N3 에서 `Stop` 에 들어가지 않던 것과 같은 문제다 ([B000240-review](../review/B000240_neutral_stop_n3_r1.md)).
- `Start` → `Stop` 은 **멈춤** 클립이 필요하므로 `bHasStopAnim` 이고, 속도가 50 보다 **클 때**다. `Idle` → `Start` 를 복사해서 만들었으면 `bHasStartAnim` 과 `<` 가 남아 있지 않은지 본다.
- **`GroundSpeed` < 150 은 꼭 넣는다.** 몽타주가 화면을 다 덮는 동안 상태기계는 멈춰 있다가, 끝나면 **`Idle` 부터 다시 시작한다**(엔진 기본값, 4장). 이 조건이 없으면 급회전이 끝나 505 로 달리는 중에 출발 동작이 튀어나온다.
- `Start` → `Move` 의 `bStartIsRun` ≠ (`MaxSpeed` > 350) 은 **출발하는 도중에 `Shift` 를 누르거나 뗀 경우**를 잡는다. 이유와 연결은 아래 [3-1)](#3-1-start--move-조건-풀이).
- 별칭 **`Grounded` 에 `Start` 도 넣는다.** 이유와 방법은 N3 의 [3-2)](#3-2-별칭-grounded-에-stop-넣기) 와 같다.

#### 3-1) `Start` → `Move` 조건 풀이

`Start` 를 떠나 `Move`(걷기 · 뛰기 루프)로 가는 때는 둘이다.

| 조건 | 뜻 |
|------|-----|
| `bStartFinished` | 출발 클립을 **다 봤다.** 보통은 이쪽으로 나간다 |
| `bStartIsRun` ≠ (`MaxSpeed` > 350) | 출발 클립이 **지금 속도와 맞지 않게 됐다.** 끝까지 보지 않고 바로 나간다 |

**둘째 조건이 필요한 이유** — 걷기 출발 클립과 뛰기 출발 클립 중 무엇을 틀지는 `Start` 에 **들어갈 때 한 번만** 정한다. 그런데 `Shift` 는 그 뒤에도 바뀔 수 있다. 식의 양쪽은 **같은 질문을 다른 때에 한 것**이다.

| 식의 부분 | 언제 정해지나 | 뜻 |
|-----------|----------------|-----|
| `bStartIsRun` | `Start` 에 들어갈 때 한 번 (아래 4) 의 `On Become Relevant`) | **지금 틀고 있는 클립**이 뛰기 출발인가 |
| `MaxSpeed` > 350 | 매 프레임 | **지금 `Shift` 상태**가 뛰기인가 |

`≠` 는 두 값이 **다를 때** true 다. 다르다는 것은 들어간 뒤에 `Shift` 가 바뀌었다는 뜻이다.

| 들어갈 때 | 지금 | `bStartIsRun` | `MaxSpeed` > 350 | `≠` | 결과 |
|-----------|------|----------------|--------------------|-----|------|
| 걷기 | 걷기 | false | false | false | 걷기 출발을 계속 본다 |
| 뛰기 | 뛰기 | true | true | false | 뛰기 출발을 계속 본다 |
| 걷기 | **뛰기** (`Shift` 누름) | false | true | **true** | `Move` 로 |
| 뛰기 | **걷기** (`Shift` 뗌) | true | false | **true** | `Move` 로 |

**이 조건이 없으면** 맞지 않는 클립을 끝까지 튼다. 재생 속도를 이동 거리에 맞춰도 `Play Rate Clamp`(0.75 ~ 1.5배, 아래 4)) 때문에 따라잡지 못한다.

- 걷다가 `Shift` 를 누름 : 몸은 505 까지 빨라지는데, 걷기 클립은 1.5배로 틀어도 약 300 이다 → **발이 미끄러진다**
- 뛰다가 `Shift` 를 뗌 : 몸은 202 로 느려지는데, 뛰기 클립은 0.75배로 틀어도 약 380 이다 → **발만 빨리 구른다**

`Move` 의 블렌드 스페이스는 매 프레임 실제 속도에 맞추므로, 바로 넘기면 해결된다.

- **350** 은 걷기 202 와 뛰기 505 의 가운데쯤 값이다. `On Become Relevant` 에서 쓰는 숫자와 **반드시 같아야 한다.** 다르면 들어가자마자 두 값이 어긋날 수 있다.
- `GroundSpeed` 가 아니라 `MaxSpeed` 를 보는 이유 : 출발할 때는 실제 속도가 0 에 가까워 뛰기도 걷기로 보인다. `MaxSpeed` 는 낼 수 있는 최고 속도라 `Shift` 상태를 바로 알려 준다.

**`Current State Time` > 0 을 함께 묶는 이유** — `Current State Time` 은 지금 상태에 들어온 뒤 흐른 시간(초)을 주는 엔진 노드다. **들어온 그 프레임에는 0** 이다.
엔진은 `Start` 에 들어온 바로 그 프레임에 나가는 전이까지 검사하고, `On Become Relevant` 는 **그 뒤에** 부른다. 그 순간 `bStartFinished` 와 `bStartIsRun` 에는 **지난번 출발 때의 값**이 남아 있다.
지난 출발을 끝까지 봤다면 `bStartFinished` 가 true 라서, **두 번째 출발부터 `Start` 를 건너뛰고** `Move` 로 가 버린다. 첫 프레임만 막으면 다음 프레임에는 새 값이 들어 있다.

**연결** — `Start` → `Move` 전이의 그래프 안. 모두 엔진 노드이고, 변수는 읽기만 한다. `Current State Time` 은 전이 그래프에서 검색하면 상태기계 이름이 붙어 나온다.

```
값 선   :  Get MaxSpeed ─► Greater ① 의 위 핀                (아래 핀 : 350)   → "지금 뛰기인가"
값 선   :  Get bStartIsRun ─► Not Equal (Boolean) 의 위 핀
값 선   :  Greater ① 의 출력 ─► Not Equal (Boolean) 의 아래 핀                 → "Shift 가 바뀌었나"
값 선   :  Get bStartFinished ─► OR Boolean 의 위 핀
값 선   :  Not Equal (Boolean) 의 출력 ─► OR Boolean 의 아래 핀                → "나갈 이유가 있나"
값 선   :  Current State Time ─► Greater ② 의 위 핀          (아래 핀 : 0)     → "첫 프레임이 아닌가"
값 선   :  Greater ② 의 출력 ─► AND Boolean 의 위 핀
값 선   :  OR Boolean 의 출력 ─► AND Boolean 의 아래 핀
값 선   :  AND Boolean 의 출력 ─► Result 의 Can Enter Transition
```

**확인** — 걷기로 출발하자마자 `Shift` 를 누르면 바로 뛰기 루프로 넘어간다. 섰다가 출발하기를 **두 번 이상** 되풀이해도 매번 출발 동작이 나온다.

> 검사 순서는 UE 5.8 소스(`AnimNode_StateMachine.cpp` 의 `Update_AnyThread`)에서 읽었다. `Start` 를 만들기 전이라 PIE 로는 아직 확인하지 않았다 (2026-12-27).

**4) 상태 안** — `Start` 상태를 더블클릭해 들어가 **Sequence Evaluator** 하나를 놓고, `Pose` 를 `Output Animation Pose` 에 잇는다. 설정을 먼저 하고(4-1), 함수를 붙인다(4-2).

#### 4-1) `Start` 의 노드 · 상태 설정

뜻과 자리는 N3 의 [4-1)](#4-1-sequence-evaluator-설정--dynamic-value) 과 같다. 값만 다시 적는다.

| 어디서 | 항목 | 설정 |
|--------|------|------|
| Sequence Evaluator | `Explicit Time` | `Dynamic Value` ✅<br>`Expose As Pin` 끔 |
| Sequence Evaluator | `Sequence` | `Dynamic Value` ✅<br>`Expose As Pin` 끔 |
| Sequence Evaluator | `Should Loop` | 끔 (기본값은 켬) |
| `LocomotionSM` 의 `Start` 상태 노드 | `Always Reset on Entry` | ✅ |

#### 4-2) `Start` 의 함수 — 클립 고르기와 시간 넘기기

`Stop` 처럼 Sequence Evaluator 에 함수 두 개를 붙인다. 만드는 법(`Create Binding`)과 입력 핀 `Context` · `Node` 는 N3 의 [4-2)](#4-2-함수--클립-고르기와-시간-넘기기) 와 같다. 이름은 이 계획에서 붙였다.

| 함수 | 엔진이 부르는 때 | 할 일 |
|------|------------------|-------|
| `Start_OnBecomeRelevant` (`On Become Relevant`) | `Start` 에 **들어올 때 한 번** | 걷기 · 뛰기 클립 중 **하나를 고르고** 시각을 0 으로 둔다 |
| `Start_OnUpdate` (`On Update`) | `Start` 에 있는 동안 **매 프레임** | 시각을 앞으로 옮기고, **다 봤는지** 적는다 |

**`Stop` 과 다른 점**

| | `Stop` | `Start` |
|---|---|---|
| 클립 고르기 | 네 칸 (걷기 · 뛰기 × 왼발 · 오른발) | 두 칸 (걷기 · 뛰기). 서 있다가 출발하므로 발을 따질 필요가 없다 |
| 걷기 · 뛰기를 가르는 값 | `GroundSpeed` (지금 속도) | `MaxSpeed` (낼 수 있는 최고 속도). 출발할 때 지금 속도는 0 에 가깝다 |
| 시작 시각 | 0.70 · 1.25초 | 0초 |
| 시각을 옮기는 기준 | 멈출 때까지 **남은** 거리 | 이번 프레임에 **움직인** 거리 |
| 나가는 때 | 전이가 클립의 남은 시간을 본다 | 함수가 `bStartFinished` 를 켠다 |

**새로 나오는 노드** — 모두 엔진 노드다. 나머지(`Convert to Sequence Evaluator` · `Select` · `Set Sequence` · `Set Explicit Time` · `Advance Time`)는 N3 의 4-2) 표에 있다.

| 노드 | 하는 일 |
|------|---------|
| `Get Delta Time` | `Context` 에서 지난 프레임부터 흐른 시간(초)을 꺼낸다 |
| `Advance Time by Distance Matching` | 캐릭터가 움직인 거리만큼 **클립도 움직인 시각까지** `Explicit Time` 을 옮긴다. 클립의 `Distance` 커브를 읽는다 |
| `Get Accumulated Time` | Sequence Evaluator 의 지금 시각(`Explicit Time`)을 읽는다 |

##### ① `Start_OnBecomeRelevant` — 클립 고르기

"지금 뛰기인가" 하나만 묻는다. `MaxSpeed` > 350 이면 뛰기다. 이 답을 세 곳에 쓴다 — `bStartIsRun` 에 적어 두고([3-1)](#3-1-start--move-조건-풀이) 의 전이가 본다), 클립을 고르고, ② 에서 나갈 시각을 고른다.

```
값 선   :  Get MaxSpeed ─► Greater 의 위 핀               (아래 핀 : 350)      → "뛰기인가"
값 선   :  Greater 의 출력 ─► Set bStartIsRun 의 입력 핀

값 선   :  Greater 의 출력 ─► Select 의 Index
값 선   :  Get Anim_WalkStart ─► Select 의 False
값 선   :  Get Anim_RunStart  ─► Select 의 True

값 선   :  함수 입력 Node ─► Convert to Sequence Evaluator 의 Node
값 선   :  Convert 의 Sequence Evaluator ─► Set Sequence 의 Sequence Evaluator
값 선   :  Convert 의 Sequence Evaluator ─► Set Explicit Time 의 Sequence Evaluator
값 선   :  Select 의 Return Value ─► Set Sequence 의 Sequence

실행 선 :  함수 시작 ─► Set bStartIsRun
실행 선 :  Set bStartIsRun ─► Set bStartFinished (false)
실행 선 :  Set bStartFinished ─► Set bInTransitionAnim (true)
실행 선 :  Set bInTransitionAnim ─► Set Sequence
실행 선 :  Set Sequence ─► Set Explicit Time
```

직접 적는 값:

- `Set Explicit Time` 의 `Time` : 0.0
- `Set bStartFinished` 의 체크박스 : 끔 (false)
- `Set bInTransitionAnim` 의 체크박스 : 켬 (true)

읽기만 하는 것은 `MaxSpeed` 와 클립 두 칸이고, 바뀌는 것은 변수 세 개와 Sequence Evaluator 의 클립 · 시각이다.

##### ② `Start_OnUpdate` — 시각 옮기고, 다 봤는지 적기

**하는 일은 둘이고, 순서대로 한다.**

**첫째, 시각을 옮긴다.** 스위치에 따라 노드가 갈린다.

| 스위치 `bUseDistanceMatching` | `Branch` | 쓰는 노드 | 화면에 보이는 것 |
|------|----------|-----------|-------------------|
| 켜짐 | True | `Advance Time by Distance Matching` | 몸이 나아간 만큼만 클립이 나아간다. 발이 땅에 붙는다 |
| 꺼짐 | False | `Advance Time` | 보통 속도로 재생. 발이 조금 미끄러질 수 있다 |

**둘째, 다 봤는지 적는다.** 클립의 지금 시각이 나갈 시각에 닿았으면 `bStartFinished` 가 true 가 된다. 나갈 시각은 2) 의 변수다 — 걷기 `WalkStartExitTime` 1.00초, 뛰기 `RunStartExitTime` 0.97초. 이때 클립의 발이 `Move` 루프의 시작과 맞는다.

```
값 선   :  Get bUseDistanceMatching ─► Branch 의 Condition

값 선   :  함수 입력 Node ─► Convert to Sequence Evaluator 의 Node
값 선   :  Convert 의 Sequence Evaluator ─► Advance Time by Distance Matching 의 Sequence Evaluator
값 선   :  함수 입력 Context ─► Advance Time by Distance Matching 의 Update Context
값 선   :  함수 입력 Context ─► Get Delta Time 의 Context
값 선   :  Get GroundSpeed ─► Multiply 의 위 핀
값 선   :  Get Delta Time 의 Return Value ─► Multiply 의 아래 핀                → "이번 프레임에 움직인 거리"
값 선   :  Multiply 의 출력 ─► Advance Time by Distance Matching 의 Distance Traveled

값 선   :  Convert 의 Sequence Evaluator ─► Advance Time 의 Sequence Evaluator
값 선   :  함수 입력 Context ─► Advance Time 의 Update Context

값 선   :  Get bStartIsRun ─► Select 의 Index
값 선   :  Get WalkStartExitTime ─► Select 의 False
값 선   :  Get RunStartExitTime  ─► Select 의 True                              → "나갈 시각"
값 선   :  Convert 의 Sequence Evaluator ─► Get Accumulated Time 의 Sequence Evaluator
값 선   :  Get Accumulated Time 의 Return Value ─► Greater Equal 의 위 핀
값 선   :  Select 의 Return Value ─► Greater Equal 의 아래 핀                   → "다 봤나"
값 선   :  Greater Equal 의 출력 ─► Set bStartFinished 의 입력 핀

실행 선 :  함수 시작 ─► Branch
실행 선 :  Branch 의 True ─► Advance Time by Distance Matching
실행 선 :  Branch 의 False ─► Advance Time
실행 선 :  Advance Time by Distance Matching ─► Set bStartFinished
실행 선 :  Advance Time ─► Set bStartFinished
```

직접 적는 값:

- `Advance Time by Distance Matching` 의 `Distance Curve Name` : `Distance`
- `Advance Time by Distance Matching` 의 `Play Rate Clamp` X : 0.75
- `Advance Time by Distance Matching` 의 `Play Rate Clamp` Y : 1.5
- `Advance Time` 의 `Play Rate` : 1.0

- **`Set bStartFinished` 는 하나만 두고 두 실행 선을 함께 꽂는다.** 시각을 옮긴 **뒤에** 검사해야 이번 프레임의 시각을 본다.
- 여기서는 `Greater` 가 아니라 `Greater Equal`(`>=`)을 쓴다. 매 프레임 결과를 그대로 적으므로 `Branch` 로 나눌 필요가 없다.
- **`Play Rate Clamp`** 는 클립이 빨라지고 느려지는 한계다. 기본값 1.25 로는 가속 1000 에서 클립이 캡슐보다 뒤처진다. 그래서 1.5 로 넓힌다.

##### ③ `bInTransitionAnim` 되돌리기

새로 만들 것이 없다. `Start` 를 나가면 `Move` · `Idle` 로 갈 때는 N3 의 [4-2)](#4-2-함수--클립-고르기와-시간-넘기기) ③ 에서 붙인 `Loco_OnBecomeRelevant` 가 false 로 되돌리고, `Stop` 으로 갈 때는 멈춤 클립이 나오므로 true 인 채가 맞다.

**확인** — PIE 에서 서 있다가 걷기로, 그리고 `Shift` 를 누른 채 뛰기로 출발한다.

| 보이는 것 | 볼 곳 |
|-----------|-------|
| 한 자세로 굳어 있다 | 4-1) 의 `Dynamic Value`. Output Log 의 `value is not dynamic` 경고 |
| 뛰기로 출발해도 걷기 출발이 나온다 | [2-2)](#2-2-최고-속도-읽어-오기--maxspeed) 의 `MaxSpeed` 가 0 인지 본다 |
| **뛰기로 출발할 때만** 한두 프레임 만에 `Move` 로 간다 | ① 의 `Greater` 에 `GroundSpeed` 가 꽂혀 있지 않은지. `MaxSpeed` 여야 한다. `Stop` 의 함수를 복사해 만들면 이렇게 되기 쉽다 |
| 출발 동작이 느리고 발이 미끄러진다 | ② 의 `Distance Curve Name` 이 `None` 인지. Output Log 의 `missing a distance curve` 경고 |
| 출발 동작이 끝나도 `Move` 로 넘어가지 않는다 | `WalkStartExitTime` · `RunStartExitTime` 과 `Set bStartFinished` 의 실행 선 |
| `Move` 로 너무 일찍 넘어간다 | `ABP_Vivian` 의 나갈 시각이 0 인지, [3-1)](#3-1-start--move-조건-풀이) 의 `Current State Time` > 0 이 있는지 |
| `Start` 에 들어가지 않는다 | 2-1) 의 `bHasStartAnim` 과 3) 의 전이 · 우선순위 |

**완료 조건** — 서 있다가 걷기 · 뛰기로 출발할 때 발을 내딛는 동작이 보이고, 루프로 넘어갈 때 발이 바뀌지 않는다. 톡 치듯 짧게 눌러도 이상한 자세로 멈추지 않는다.

> **뒤 · 옆으로 출발하면** 캡슐이 0.36초 동안 도는 사이 앞 출발 클립이 나온다. 눈에 거슬리면 `M_Neutral_Run_Reface_Start_F_L_180` 같은 "돌면서 출발" 클립을 더한다 (이 계획 범위 밖).

### N5. 급회전 — 몽타주 ☐

걷다가, 또는 뛰다가 반대 방향을 누르면 버티고 돌아서 반대로 간다. 걷기와 뛰기는 **몽타주 하나를 함께 쓰고 섹션만 다르다.** 상태기계는 건드리지 않는다.

```
IA_Move ─► 급회전할 때인가? (CanTurn) ─► 어느 섹션? (GetTurnSection) ─► 재생 (Act_Turn)
```

`CanTurn` · `GetTurnSection` · `Act_Turn` 은 이 단계에서 새로 만든다. 이름은 내가 붙인 것이다.

> **피드백 기록**
> - [B000280-review](../review/B000280_neutral_turn_n5_r1.md) — 2026-12-27, 1) ~ 6). 카메라 방향에 따라 급회전이 안 나옴 = 누른 방향의 `Multiply` 가 벡터 × 벡터. 섹션 연결이 안 끊겨 회전이 이어짐
> - [B000290-review](../review/B000290_neutral_turn_n5_r2.md) — 2026-12-27, 1) ~ 8). 카메라가 +X 를 보면 `A → D` 가 안 나옴 = 같은 `Multiply` 가 아직 벡터 × 벡터. 섹션 연결은 끊김. 2026-12-28 전부 반영 확인 (PIE 는 남음)

#### 1) 몽타주 — 섹션 8개

`Animation/Locomotion/Neutral/AM_Vivian_Loco_Neutral_Turn_180` 을 새로 만든다. 슬롯은 `DefaultGroup.DefaultSlot`.
클립 8개를 차례로 놓고, 세그먼트마다 **`Start Time` · `End Time`** 으로 앞뒤의 그냥 걷는(뛰는) 구간을 잘라낸다. 그다음 클립마다 이름표(섹션)를 붙인다. 섹션이 무엇이고 어떻게 붙이는지는 표 아래에 있다.

> **세그먼트** 는 몽타주에 끌어다 놓은 클립 한 칸이다. 클립 8개를 놓으면 세그먼트가 8개다.

클립 이름은 모두 `AS_Vivian_Loco_Neutral_` 로 시작한다.

| 섹션 | 클립 | `Start Time` | `End Time` | 섹션을 둘 시각 | 조작이 묶이는 시간 |
|------|------|--------------|------------|----------------|---------------------|
| `Run_Left_L` | `…Run_Turn_Left_180_L` | 0.67 | 2.00 | **0.00** | 약 1.1초 |
| `Run_Left_R` | `…Run_Turn_Left_180_R` | 0.63 | 1.70 | **1.33** | 약 0.9초 |
| `Run_Right_L` | `…Run_Turn_Right_180_L` | 0.60 | 1.73 | **2.40** | 약 0.9초 |
| `Run_Right_R` | `…Run_Turn_Right_180_R` | 0.60 | 1.83 | **3.53** | 약 1.0초 |
| `Walk_Left_L` | `…Walk_Turn_Left_180_L` | 0.73 | 1.63 | **4.76** | 약 0.7초 |
| `Walk_Left_R` | `…Walk_Turn_Left_180_R` | 1.10 | 2.17 | **5.66** | 약 0.9초 |
| `Walk_Right_L` | `…Walk_Turn_Right_180_L` | 1.13 | 2.20 | **6.73** | 약 0.9초 |
| `Walk_Right_R` | `…Walk_Turn_Right_180_R` | 0.80 | 2.10 | **7.80** | 약 1.1초 |

`Start Time` · `End Time` 은 **클립 안의** 시각이고, "섹션을 둘 시각" 은 **몽타주 안의** 시각이다. 앞 클립들의 길이(`End Time` − `Start Time`)를 더한 값이다.

#### 1-1) 섹션이란

섹션은 몽타주의 시간 위에 붙이는 **이름표**다. "0.00초부터는 `Run_Left_L`, 1.33초부터는 `Run_Left_R`" 처럼 시작하는 자리에 이름을 붙인다. 한 섹션은 다음 섹션이 시작하는 곳까지다.

```
몽타주 시각  0.00          1.33          2.40           3.53    …   7.80          9.10
섹션         |Run_Left_L   |Run_Left_R   |Run_Right_L   |…          |Walk_Right_R |
세그먼트     [  클립 1    ][  클립 2    ][  클립 3     ][ …        ][  클립 8    ]
```

이 이름이 있어야 블루프린트가 여덟 중 하나만 골라 틀 수 있다. 5) 의 `Play Montage` 의 `Starting Section` 에 `Run_Right_L` 을 넣으면 2.40초부터 재생한다.
클립을 놓는 것만으로는 섹션이 생기지 않는다. 새 몽타주에는 0초에 `Default` 라는 섹션 하나만 있다.

#### 1-2) 섹션 두기 — 할 일

몽타주를 연다. 타임라인에서 `Default` 라고 적힌 이름표가 있는 가로줄이 **섹션 줄**이다.

1. **첫 섹션은 `Default` 의 이름을 바꾼다.** 이름표 `Default` 클릭 → Details 의 `Section Name` : `Run_Left_L`. 이미 0.00초에 있으므로 옮기지 않는다.
2. **나머지 7개를 만든다.** 섹션 줄의 빈 곳을 우클릭 → `New Montage Section` → 이름을 적고 `Enter`. 다른 곳을 클릭해서 닫으면 만들어지지 않는다. 자리는 다음에 맞추므로 대충 찍어도 된다.
3. **자리를 숫자로 맞춘다.** 이름표를 우클릭 → `Section Time` 에 표의 "섹션을 둘 시각" 을 적고 `Enter`. 7개를 하나씩 한다.
4. **섹션끼리의 연결을 끊는다.** `Window` 메뉴 → `Montage Sections` 패널 → **`Clear`**.
   섹션을 새로 만들면 앞 섹션 뒤에 이어서 재생되도록 연결될 수 있다. 안 끊으면 하나만 고른 회전 뒤에 다음 회전이 연달아 나온다. 옆의 `Create Default` 는 거꾸로 전부 잇는 버튼이니 누르지 않는다.
5. **확인한다.** `Montage Sections` 패널에 **한 줄에 섹션 하나씩 8줄**이 보이면 끊긴 것이다. 한 줄에 여러 개가 화살표로 이어져 있으면 아직 연결된 것이다. 줄마다 있는 `Preview` 를 눌러 이름과 동작이 맞는지 본다.
6. 몽타주의 Asset Details 에서 블렌드 시간을 넣고 저장한다.
   - `Blend In` : 0.1
   - `Blend Out` : 0.2

   두 값의 뜻은 1-3) 에 있다.

- **섹션 이름은 표와 글자까지 같아야 한다.** 3) 의 함수가 이 이름을 글자로 조립한다. 그 이름의 섹션이 없으면 몽타주의 맨 앞(`Run_Left_L`)부터 재생된다.
- 나중에 어떤 세그먼트의 `Start Time` · `End Time` 을 바꾸면 그 뒤 클립들의 자리가 밀린다. 섹션 시각도 다시 맞춘다.

#### 1-3) `Blend In` · `Blend Out` 의 `Blend Time` 이 하는 일

몽타주 자세와 원래 자세(상태기계의 걷기 · 뛰기)를 **섞는 데 걸리는 시간**(초)이다.

- **`Blend In`** — 재생을 시작한 순간부터 이 시간 동안 걷기 · 뛰기 → 몽타주로 섞는다.
- **`Blend Out`** — 섹션이 끝나기 이 시간 전부터 끝까지 몽타주 → 걷기 · 뛰기로 섞는다.

**둘 다 몽타주의 앞뒤에 시간을 덧붙이지 않는다.** 섞는 동안에도 클립은 재생되고 있다. 그래서 값을 키우면 몽타주만 온전히 보이는 구간이 줄어든다.

섹션 길이가 1.0초일 때 (`Blend In` 0.1 · `Blend Out` 0.2) :

| 구간 | 보이는 자세 |
|------|-------------|
| 0 ~ 0.1초 | 걷기 · 뛰기 → 몽타주로 섞임 |
| 0.1 ~ 0.8초 | 몽타주만 |
| 0.8 ~ 1.0초 | 몽타주 → 걷기 · 뛰기로 섞임 |

| | 너무 크면 | 너무 작으면 |
|---|-----------|-------------|
| `Blend In` | 발을 딛고 몸을 트는 첫 동작이 흐려진다 | 도는 자세로 툭 바뀐다 |
| `Blend Out` | 덜 돌았는데 걷기 · 뛰기가 섞인다. `bIsTurning` 도 일찍 꺼진다 | 걷기 · 뛰기로 툭 바뀐다 |

`bIsTurning` 이 일찍 꺼지는 것은, 5) 에서 쓰는 `On Blend Out` 이 섞기가 끝날 때가 아니라 **시작할 때** 불리기 때문이다.

**`End Time` 과 함께 정한다.** 끝나기 0.2초 전부터 섞이기 시작하므로, 그 시점이 **회전도 끝나고 속도도 돌아온 뒤**가 되도록 `End Time` 을 잡았다. `Blend Out` 을 키우려면 `End Time` 도 같은 만큼 늘리고, 뒤 섹션의 시각을 다시 맞춘다.

**알아 둘 것** (UE 5.8 `AnimMontage.cpp` 로 확인)

- `Blend Out` 이 끝부분을 쓰는 것은 몽타주의 `Blend Out Trigger Time` 이 기본값 −1 이라서다. "섞기가 섹션 끝과 함께 끝나도록 먼저 시작하라" 는 뜻이다. 0 으로 두면 섹션 끝에서야 섞기 시작하는데, 이어서 재생할 동작이 없어 마지막 자세로 멈춘 채 섞인다. 이동 중 회전에는 −1 이 맞다.
- `Blend In` 은 재생을 시작할 때 한 번뿐이다. 이어진 섹션으로 넘어갈 때는 다시 섞지 않는다. 우리는 4번에서 연결을 끊었으므로 섹션마다 한 번씩 섞인다.
- `Blend In` 은 클립 안의 시간이 아니라 실제 시간이다. `Play Rate` 가 2 면 0.1초 섞는 동안 클립은 0.2초만큼 지나간다.

#### 2) 변수 — `BP_JUN_CharacterBase`

| 이름 | 타입 | 값 | 하는 일 |
|------|------|-----|---------|
| `TurnMontage` | Anim Montage (Object Reference) | 비움. `BP_Vivian` 에서 1) 의 몽타주 지정 | 비어 있으면 급회전을 하지 않는다 |
| `TurnMinSpeed` | Float | 100 | 이보다 느리면 급회전하지 않는다. 서 있다가 출발하는 것과 가른다 |
| `RunTurnMinSpeed` | Float | 300 | 이보다 빠르면 뛰기 섹션, 아니면 걷기 섹션 |
| `bIsTurning` | Bool | false | 지금 돌고 있는가. 도는 중에 또 시작하지 않게 막는다 |
| `TurnSection` | Name | None | 고른 섹션 이름을 잠깐 담아 둔다. 6) 에서 쓴다 |

**카테고리는 다섯 개 모두 `Movement|Turn`** 이다. 변수를 골라 Details 의 `Category` 에 그대로 적는다. `|` 는 하위 카테고리를 만드는 기호라서, `WalkSpeed` · `RunSpeed` 가 있는 `Movement` 안에 `Turn` 칸이 생긴다.

| 변수 | `Instance Editable` (눈 아이콘) | 왜 |
|------|-------------------------------|-----|
| `TurnMontage` · `TurnMinSpeed` · `RunTurnMinSpeed` | 켬 | 사람이 정하는 값. `WalkSpeed` · `AttackMontage` 와 같게 둔다 |
| `bIsTurning` · `TurnSection` | 끔 | 게임 중에 그래프가 쓰는 값. 손으로 바꿀 일이 없다 |

- **한 기능의 변수를 한곳에 모은다.** 줌이 정하는 값(`ZoomMin`)과 게임 중에 바뀌는 값(`ZoomTarget`)을 모두 `Camera` 에 둔 것과 같은 방식이다.
- `TurnMontage` 를 `AttackMontage` 처럼 `Combat` 에 두지 않는다. 카테고리는 타입이 아니라 **쓰는 기능**으로 나눈다. 급회전은 이동이다.

> **걷기 · 뛰기를 `Shift` 가 아니라 지금 속도로 가른다.** 급회전 클립은 정해진 속도(걷기 200 · 뛰기 500)로 시작한다. `Shift` 를 누르고 있어도 아직 200 으로 움직이고 있으면 걷기 클립이 맞다.
> 출발(N4)이 `MaxSpeed` 를 보는 것과 반대다. 출발은 "얼마나 빨라질 것인가" 를, 급회전은 "지금 얼마나 빠른가" 를 묻는다.

#### 3) 어느 섹션인가 — 함수 `GetTurnSection`

`+ Function` 으로 만들고 Details 에서 `Pure` ✅ ([왜 켜나](#3-1-pure-체크박스--무엇이고-왜-켜나)), `Category` : `Movement|Turn` ([카테고리 기준](../conventions/A000010_unreal_naming_convention.md#27-bp_jun_characterbase-의-카테고리-2026-12-27)).

- 입력 : `WorldDirection` (Vector) — 누른 방향. 상수가 아니라 부를 때마다 새로 받는 값이다 ([정체](#3-2-worlddirection-의-정체))
- 출력 : `SectionName` (Name)

섹션 이름 `Run_Left_L` 은 세 조각이다. 조각마다 `Select String` 으로 하나씩 고르고 `Append` 로 붙인다.

> **`Select String`** 은 엔진 노드다. `Pick A` 가 true 면 `A` 의 글자를, false 면 `B` 의 글자를 내보낸다.

**조각 ① 걷기인가 뛰기인가**

```
값 선   :  Get Velocity ─► Vector Length XY ─► Greater 의 위 핀       (아래 핀 : Get RunTurnMinSpeed)
값 선   :  Greater ─► Select String 의 Pick A                          (A : Run_   B : Walk_)
```

**조각 ② 어느 쪽으로 도는가** — 가던 방향과 누른 방향을 `Cross Product`(외적)하면, 누른 방향이 오른쪽일 때 결과의 Z 가 양수다. 누른 방향이 왜 필요한지는 [3-2)](#3-2-worlddirection-의-정체).

```
값 선   :  Get Velocity ─► Normalize 2D (첫째) ─► Cross Product 의 A
값 선   :  WorldDirection ─► Normalize 2D (둘째) ─► Cross Product 의 B
값 선   :  Cross Product ─► Break Vector 의 Z ─► Greater 의 위 핀       (아래 핀 : 0)
값 선   :  Greater ─► Select String 의 Pick A                          (A : Right_   B : Left_)
```

**조각 ③ 어느 발인가** — 공중에 있는(더 빠른) 발을 고른다([1.3](#13-_l--_r-을-고르는-규칙--하나로-통일된다)).

```
값 선   :  Get Mesh ─► Get Anim Instance ─► Get Curve Value 두 개의 Target
값 선   :  Get Curve Value (Curve Name : FootSpeed_L) ─► Greater 의 위 핀
값 선   :  Get Curve Value (Curve Name : FootSpeed_R) ─► Greater 의 아래 핀
값 선   :  Greater ─► Select String 의 Pick A                          (A : L   B : R)
```

**붙이기**

```
값 선   :  Select String ① ─► Append 의 A
값 선   :  Select String ② ─► Append 의 B
값 선   :  Select String ③ ─► Append 의 C                              (C 는 Add pin 으로 늘린다)
값 선   :  Append ─► String To Name ─► Return Node 의 SectionName
```

이 함수는 읽기만 한다. 바꾸는 값이 없다.

#### 3-1) `Pure` 체크박스 — 무엇이고 왜 켜나

`Pure` 는 "이 함수는 **값을 계산해서 돌려주기만 한다**" 는 표시다. 켜면 함수 노드에서 **실행 핀(흰 화살표)이 없어진다.**

| | `Pure` 끔 | `Pure` 켬 |
|---|-----------|-----------|
| 노드 모양 | 실행 핀이 있다 | 실행 핀이 없고 값 핀만 있다 |
| 언제 계산하나 | 실행 선이 지나갈 때 한 번 | 결과를 쓰는 노드가 실행되기 직전에 |
| 결과를 여러 노드가 쓰면 | 한 번 계산한 결과를 같이 쓴다 | **쓰는 노드마다 다시 계산한다** |
| 비슷한 엔진 노드 | `Play Montage` · `Set …` | `Get Velocity` · `Greater` · `Select String` |

**`GetTurnSection` 에 켠 이유**

- **하는 일이 "어느 섹션인가" 를 답하는 것뿐이다.** 변수를 바꾸거나 무엇을 재생하지 않으므로 실행 순서에 끼울 필요가 없다.
- **연결이 짧아진다.** 6) 에서 `Set TurnSection` 에 값 선 하나로 꽂으면 끝난다.
- **필요할 때만 계산된다.** `Set TurnSection` 은 `Branch` 가 True 일 때만 실행되므로, 급회전하지 않는 프레임에는 이 함수도 돌지 않는다.

4) 의 `CanTurn` 도 "돌아도 되는가" 를 답하기만 하므로 같은 이유로 켠다. 5) 의 `Act_Turn` 은 `bIsTurning` 을 바꾸고 몽타주를 재생하는 **행동**이라 Pure 가 될 수 없다.

**조심할 것** — 쓰는 노드마다 다시 계산하므로, 그 사이에 속도나 발이 바뀌면 답이 달라질 수 있다. 그래서 6) 에서는 결과를 `TurnSection` 변수에 한 번 담고, 그 뒤로는 변수를 읽는다.

> **꼭 켜야 돌아가는 것은 아니다.** 끄면 실행 핀이 생기므로 6) 의 실행 선이 `Branch 의 True ─► GetTurnSection ─► Set TurnSection` 으로 하나 늘 뿐, 결과는 같다.
> 값을 바꾸는 함수, 계산이 무거운데 여러 노드가 결과를 쓰는 함수, 부를 때마다 답이 달라지는 함수(무작위)는 끄는 것이 낫다.

#### 3-2) `WorldDirection` 의 정체

`WorldDirection` 은 이 함수의 **입력 핀**이고 이름은 내가 붙인 것이다. 담기는 값은 **플레이어가 지금 가려는 방향을 월드 기준 화살표(벡터)로 나타낸 것**이다. 6) 의 `Add` 가 만들어서 넣어 준다.

```
WorldDirection = 카메라의 앞 방향 × Action Value Y (W : +1, S : −1)
               + 카메라의 오른쪽 방향 × Action Value X (D : +1, A : −1)
```

**상수가 아니다.** `IA_Move` 가 실행될 때마다(키를 누르고 있는 동안 매 프레임) 다시 계산된다. 누른 키가 바뀌거나 카메라가 돌면 값도 바뀐다.

| 카메라가 보는 쪽 | 누른 키 | `WorldDirection` |
|------------------|---------|------------------|
| 월드 +X | `W` | (1, 0, 0) |
| 월드 +X | `S` | (−1, 0, 0) |
| 월드 +X | `D` | (0, 1, 0) |
| 월드 +Y | `W` | (0, 1, 0) — 같은 키인데 값이 다르다 |

이름에 World 가 붙은 것은 "앞 키 · 뒤 키" 가 아니라 월드의 어느 쪽인지로 바꾼 값이기 때문이다. `Get Velocity` 도 월드 기준이라 둘을 바로 비교할 수 있다.

**`Left_` · `Right_` 를 고를 때 왜 쓰나** — 도는 쪽은 **지금 가는 방향**과 **가려는 방향** 두 개를 알아야 정해진다. `Get Velocity` 는 앞의 것만 알려 준다. 키를 막 누른 순간에는 몸이 아직 원래 방향으로 움직이고 있어서, 가려는 방향은 누른 키에서만 알 수 있다.

| 가던 방향 | 누른 방향 | 외적의 Z | 고르는 글자 |
|-----------|-----------|----------|-------------|
| 앞 | 뒤 + 오른쪽 (`S` + `D`) | 양수 | `Right_` |
| 앞 | 뒤 + 왼쪽 (`S` + `A`) | 음수 | `Left_` |
| 앞 | 정확히 뒤 (`S`) | 0 근처 | 거의 `Left_`. 아래 참고 |

> **정확히 180도면 좌우가 정해지지 않는다.** 어느 쪽으로 돌아도 똑같이 멀기 때문이다. 외적의 Z 가 0 이면 `Greater`(0 보다 큰가)가 false 라 `Left_` 가 나오고, 아주 작은 오차로 양수가 되면 `Right_` 가 나온다. `W → S` 에서 한쪽만 자주 나오거나 가끔 바뀌어도 고장이 아니다. 좌우가 맞는지는 `S` + `D` 와 `S` + `A` 로 확인한다.

#### 4) 급회전할 때인가 — 함수 `CanTurn`

`Pure` ✅ ([3-1)](#3-1-pure-체크박스--무엇이고-왜-켜나)), `Category` : `Movement|Turn`. 입력은 `WorldDirection` (Vector), 출력은 `bCanTurn` (Bool). 아래 여섯 개를 `AND` 하나에 모아(`Add pin`) `Return Node` 의 `bCanTurn` 에 잇는다.

| `AND` 에 넣을 것 | 왜 |
|------------------|-----|
| `Get TurnMontage` ─► `Is Valid` (Pure, 값을 내는 것) | 몽타주가 없는 아바타 |
| `Get bIsTurning` ─► `NOT` | 이미 도는 중 |
| `Get Character Movement` ─► `Is Moving on Ground` | 공중에서는 돌지 않는다 |
| `Get Mesh` ─► `Get Anim Instance` ─► `Is Any Montage Playing` ─► `NOT` | 공격 중 |
| `Get Velocity` ─► `Vector Length XY` ─► `Greater` (아래 핀 : `Get TurnMinSpeed`) | 거의 서 있을 때 |
| 아래의 `Dot Product` ─► `Less` (아래 핀 : −0.7) | 반대 방향일 때만 |

```
값 선   :  Get Velocity ─► Normalize 2D (첫째) ─► Dot Product 의 A
값 선   :  WorldDirection ─► Normalize 2D (둘째) ─► Dot Product 의 B
값 선   :  Dot Product ─► Less 의 위 핀                                 (아래 핀 : -0.7)
```

`Dot Product`(내적)는 두 방향이 같으면 1, 직각이면 0, 반대면 −1 이다. −0.7 은 약 135도보다 크게 꺾을 때다. `W → S` 는 −1 이라 걸리고, 90도로 꺾는 `W → D` 는 걸리지 않는다.

#### 5) 재생 — 이벤트 `Act_Turn`

`Act_Attack` 처럼 Custom Event 로 만든다. 입력은 `SectionName` (Name).

```
실행 선 :  Act_Turn ─► Set bIsTurning (true) ─► Play Montage
실행 선 :  Play Montage 의 On Blend Out   ─► Set bIsTurning (false)
실행 선 :  Play Montage 의 On Interrupted ─► Set bIsTurning (false)
```

```
값 선   :  Get Mesh ─► Play Montage 의 In Skeletal Mesh Component
값 선   :  Get TurnMontage ─► Play Montage 의 Montage to Play
값 선   :  Act_Turn 의 SectionName ─► Play Montage 의 Starting Section
```

마지막 `Set bIsTurning (false)` 는 노드 하나를 두 실행 선이 함께 써도 된다.

#### 6) `IA_Move` 에 끼우기

지금은 `IA_Move` 의 `Triggered` 가 첫 `Act_Move`(앞뒤)로 바로 간다. 그 **사이**에 넣는다. `Act_Move` 네 개와 `MirrorPawns` 의 `For Each Loop` 는 그대로 둔다.

**누른 방향 만들기** — 이미 있는 `Get Forward Vector` · `Get Right Vector` 에서 선을 하나씩 더 뽑는다.

```
값 선   :  Get Forward Vector ─► Multiply (첫째) 의 위 핀               (아래 핀, Float : IA_Move 의 Action Value Y)
값 선   :  Get Right Vector ─► Multiply (둘째) 의 위 핀                 (아래 핀, Float : IA_Move 의 Action Value X)
값 선   :  Multiply 두 개 ─► Add                                       = 누른 방향
값 선   :  Add ─► CanTurn 의 WorldDirection
값 선   :  Add ─► GetTurnSection 의 WorldDirection
값 선   :  CanTurn 의 bCanTurn ─► Branch 의 Condition
```

> **`Multiply` 의 아래 핀은 초록색 `Float` 하나여야 한다.** 벡터에서 선을 끌어 만들면 아래 핀도 노란색 Vector 로 나온다. 그 핀을 우클릭 → `Pin Conversions` 의 `To Float …` 로 바꾼다.
> `X` · `Y` · `Z` 로 나눠 한 칸에만 넣으면 안 된다. 나머지 칸이 0 으로 곱해져, 카메라 방향에 따라 급회전이 나오지 않는다.

`Act_Move` 는 앞뒤와 좌우를 따로 두 번 부르므로 그 안에서는 전체 방향을 모른다. 그래서 여기서 합친다.

**섹션을 고르고 재생하기** — 고른 섹션을 2) 의 `TurnSection` 에 한 번 담아 두고 쓴다.

```
실행 선 :  IA_Move 의 Triggered ─► Branch
실행 선 :  Branch 의 True ─► Set TurnSection ─► Act_Turn (자기) ─► For Each Loop (새로 하나)
실행 선 :  For Each Loop 의 Loop Body ─► Act_Turn (거울)
실행 선 :  For Each Loop 의 Completed ─► 첫 Act_Move
실행 선 :  Branch 의 False ─► 첫 Act_Move
```

```
값 선   :  GetTurnSection 의 SectionName ─► Set TurnSection
값 선   :  Get TurnSection ─► Act_Turn 두 개의 SectionName
값 선   :  Get MirrorPawns ─► For Each Loop 의 Array
값 선   :  For Each Loop 의 Array Element ─► Act_Turn (거울) 의 Target
```

- **변수에 담는 이유** : `GetTurnSection` 은 Pure 함수라 선을 쓰는 노드마다 다시 계산한다. 거울 차례에 다시 계산하면 다른 발이 나와 둘이 어긋날 수 있다. `Get TurnSection` 은 담아 둔 값을 읽기만 한다.
- 도는 중에도 `Act_Move` 는 계속 부른다. 몽타주의 루트모션이 캡슐을 움직이므로 이동에는 영향이 없고, 끝난 순간 입력이 살아 있어야 `Move` 로 바로 이어진다.

#### 7) 끊고 나오기

| 상황 | 할 일 |
|------|------|
| 도는 중 점프 | `Act_Jump` 와 `Jump` 사이에 `Branch` 를 넣는다 (아래) |
| 도는 중 공격 | 할 일 없음. 같은 슬롯 그룹이라 공격 몽타주가 회전을 끊고, `On Interrupted` 가 `bIsTurning` 을 되돌린다 |
| 도는 중 키를 뗌 | 할 일 없음. 끝까지 돈다(1초 안팎). 끝나면 `Move` 를 거쳐 `Stop` 으로 선다 |

```
실행 선 :  Act_Jump ─► Branch
실행 선 :  Branch 의 True ─► Montage Stop ─► Jump
실행 선 :  Branch 의 False ─► Jump
값 선   :  Get bIsTurning ─► Branch 의 Condition
값 선   :  Get Mesh ─► Get Anim Instance ─► Montage Stop 의 Target
값 선   :  Get TurnMontage ─► Montage Stop 의 Montage                   (In Blend Out Time : 0.1)
```

#### 8) `W` 를 떼고 `S` 를 누르는 사이의 틈

키 사이에 틈이 있으면 그동안 감속한다. `TurnMinSpeed` 아래로 떨어지면 급회전이 나오지 않는다.

| `TurnMinSpeed` | 걷기에서 허용되는 틈 (감속 1000) | 뛰기에서 허용되는 틈 (감속 2000) |
|----------------|----------------------------------|----------------------------------|
| 150 | 0.05초 | 0.18초 |
| **100 (시작값)** | 0.10초 | 0.20초 |
| 60 | 0.14초 | 0.22초 |

- 걷다가 급회전이 자주 빠지면 낮춘다. 출발하자마자 반대로 눌렀을 때 급회전이 끼어드는 것이 거슬리면 높인다.
- 뛰다가 틈이 0.10초를 넘으면 속도가 300 아래라 **걷기 섹션**이 나온다. 그 속도에 맞는 클립이므로 정상이다. 돈 뒤 다시 뛰는 속도로 붙는다.

**확인** — PIE 에서 걷다가, 그리고 `Shift` 를 누른 채 뛰다가 `W → S` · `A → D` 를 누른다.

| 보이는 것 | 볼 곳 |
|-----------|-------|
| 전혀 돌지 않는다 | `BP_Vivian` 의 `TurnMontage`, `CanTurn` 의 여섯 조건 |
| 카메라 방향에 따라 돌 때도 있고 안 돌 때도 있다 | 6) 의 `Multiply` 두 개의 아래 핀이 `Float` 인지 |
| 뛸 때만 되고 걸을 때는 안 된다 | `TurnMinSpeed` 가 200 보다 큰지, `Event BeginPlay` 의 감속(N1 의 3)) |
| 걷는데 달리는 회전이 나온다 | `RunTurnMinSpeed`, 조각 ① 의 `A` · `B` 가 바뀌지 않았는지 |
| 언제나 같은 방향 · 같은 발로 돈다 | 섹션 이름의 글자. `Run_` 처럼 밑줄까지 맞는지. 방향만 같으면 `S` + `D` 로도 확인한다 ([3-2)](#3-2-worlddirection-의-정체)) |
| 여러 번 연달아 돈다 | Montage Sections 의 `Clear` |
| 한 번 돌고 다시는 안 돈다 | `On Blend Out` · `On Interrupted` ─► `Set bIsTurning (false)` |

**완료 조건** — 걷기 · 뛰기 둘 다 `W → S` · `A → D` 에서 버티고 돌아 반대로 간다. 회전이 두 번 겹쳐 보이지 않는다. 끝난 뒤 출발 동작이 튀어나오지 않는다. 서 있다가 출발할 때는 발동하지 않는다.

### N6. 확인 · 다듬기 ☐

| ☐ | 확인 | 기대 | 다르면 |
|---|------|------|--------|
| ☐ | 걷기 · 뛰기 각각 출발 → 멈춤 (`slomo 0.2`, 옆에서) | 딛은 발이 바닥에서 크게 밀리지 않는다 | 커브 모양(N2) → 속도 값(N1) 순서로 본다. 남는 미끄러짐은 A000070 P4 |
| ☐ | `p.VisualizeMovement 1` 로 급회전 | 속도 화살표가 0 까지 줄었다가 반대로 자란다 | 줄지 않으면 루트모션이 적용되지 않은 것 — 클립의 `Enable Root Motion` |
| ☐ | `ShowDebug Animation` | 상태가 `Idle → Start → Move → Stop → Idle` 로 바뀐다 | 건너뛰면 그 전이의 조건 · 우선순위 |
| ☐ | 톡톡 짧게 누르기 · 빠르게 `W S W S` | 상태가 꼬이지 않고 조작이 돌아온다 | `bIsTurning` 이 true 로 남았는지 본다. 다른 발의 멈춤 클립이 나오거나 출발 동작이 빠지면 N3 의 [나가는 전이는 모두 `Inertialization`](#3-1-나가는-전이는-모두-inertialization) |
| ☐ | 출발 · 멈춤 · 회전 중 각각 점프와 공격 | 바로 나온다 | `Grounded` 별칭 · N5 의 7) |
| ☐ | 벽 앞에서 급회전 · 경사에서 급회전 | 벽에 끼지 않는다 | 루트모션도 캡슐 충돌을 받는다. 심하면 회전 전에 앞을 한 번 검사 |
| ☐ | 거울 캐릭터와 나란히 `bDistanceMatching` 켬 / 끔 | 켠 쪽의 발이 덜 미끄러진다 | 둘이 똑같으면 N3 의 [읽어 오는 단계](#2-1-스위치-읽어-오기--busedistancematching) |

**급회전 뒤 발이 엇갈려 섞이면** — 상태기계가 다시 시작되어 걷기 · 뛰기 루프는 **첫 프레임부터** 재생된다. 클립에서 그 자세와 맞는 시각에 섞이도록 `End Time` 을 늘린다. 그만큼 조작이 더 묶이므로 비교해 보고 정한다.

| 섹션 | 자세가 맞는 시각 (오차) | `End Time` 을 바꿀 값 |
|------|--------------------------|------------------------|
| `Run_Left_L` | 1.90초 (14cm) | 2.10 |
| `Run_Left_R` | 1.70초 (14cm) | 1.90 |
| `Run_Right_L` | 2.00초 (5cm) | 2.20 |
| `Run_Right_R` | 2.10초 (10cm) | 2.30 |
| `Walk_Left_R` | 2.47초 (8cm) | 2.67 |

걷기의 나머지 셋(`Walk_Left_L` 14cm · `Walk_Right_L` 3cm · `Walk_Right_R` 4cm)은 N5 의 `End Time` 이 이미 맞는 시각이다.

더 빠른 회전을 원하면 `Play Montage` 의 `Play Rate` 를 1.2 로 올린다. 루트모션도 같이 빨라지므로 회전 중 속도가 `RunSpeed` 보다 커지는 구간이 생긴다.

**그다음** — [A000070-plan](A000070_stop_transition_foot_lock_plan.md) 의 P4 발 고정. Neutral 클립은 `ik_foot_*` 이 발목에 붙어 있고 `FootSpeed_*` 커브도 있어서, 거기 적힌 **Copy Bone 과 커브 굽기를 건너뛸 수 있다.** 단, 점프 · 공격처럼 Neutral 이 아닌 클립은 따로 확인한다.

---

## 4. 확인한 것 · 확인하지 못한 것

**엔진 소스(UE 5.8)로 확인**

| 사실 | 파일 | 쓰인 곳 |
|------|------|---------|
| 몽타주 루트모션 중에는 캡슐 자동 회전을 건너뛴다 | `CharacterMovementComponent.cpp` | 0장 · N5 |
| 슬롯이 몽타주로 다 덮이면 아래 상태기계를 갱신하지 않는다 (`Always Update Source Pose` 가 꺼진 기본값) | `AnimNode_Slot.cpp` | N4 의 150 조건 |
| 상태기계는 갱신이 끊겼다가 돌아오면 처음 상태부터 시작한다 (`bReinitializeOnBecomingRelevant` 기본 true) | `AnimNode_StateMachine.cpp` · `.h` | 〃 |
| 거리 커브는 가장 느린 순간이 0, 그 앞은 음수, 뒤는 양수 | `DistanceCurveModifier.cpp` | N2 |
| `Advance Time by Distance Matching` 의 재생 속도 제한 기본값 0.75 ~ 1.25 | `AnimDistanceMatchingLibrary.h` | N4 |
| `Get Curve Value` 는 Thread Safe | `AnimInstance.h` | N3 |

**에셋에서 잰 것** — 1장의 값과 시각 전부 (에디터 Python 으로 읽기만 함).

**확인하지 못한 것**

| 항목 | 영향 | 대응 |
|------|------|------|
| **이 계획대로 만들어 PIE 로 돌려 보지 않았다** | 블렌드 시간 · 문턱값은 계산으로 잡은 시작값 | 단계마다 결과를 보고 `review/` 에 피드백 |
| 템플릿 상태기계의 현재 전이 시간 · 우선순위 | 표의 "지금 그대로" 가 가리키는 값 | MCP 로 애님 그래프가 읽히지 않는다. N3 전에 에디터에서 본다 |
| `Start` 가 끝나는 순간 캡슐이 이미 최고 속도인지 | 넘어갈 때 보폭이 튈 수 있다 | N4 에서 `Max Acceleration` 과 함께 본다 |
| 발 접미사 규칙이 걷기 Stop 에서 늘 맞는지 | 걷기 `_R` 은 정지 20cm 앞에서 두 발 높이가 거의 같다 | N3 에서 걷기를 따로 본다. 틀리면 걷기만 `_L` 로 고정 |
| 리타깃한 클립에서 치마 · 머리카락 피직스의 반응 | 급회전에서 튈 수 있다 | N5 에서 본다. 값은 [A000040-plan](A000040_vivian_physics_ambient_overlay_plan.md) |

---

## 5. 만들고 고칠 에셋

| 에셋 | 새로 / 고침 | 단계 |
|------|-------------|------|
| `000010_Vivian/Animation/Locomotion/Neutral/BS_Vivian_Loco_Neutral_WalkRun` | 새로 | N1 |
| `000010_Vivian/Animation/Locomotion/Neutral/AM_Vivian_Loco_Neutral_Turn_180` | 새로 | N5 |
| `AS_Vivian_Loco_Neutral_Walk_Turn_{Left,Right}_180_{L,R}` 4개 | 새로 (리타깃 끝남) | N5 |
| `AS_Vivian_Loco_Neutral_*_Start_*` 2개 · `*_Stop_*` 4개 | 고침 (커브 추가) | N2 |
| `000000_Common/Animation/ABP_Template_Humanoid` | 고침 (변수 · 상태 2개) | N1 · N3 · N4 |
| `000000_Common/Blueprint/BP_JUN_CharacterBase` | 고침 (`BeginPlay` · 급회전) | N1 · N5 |
| `000010_Vivian/Blueprint/ABP_Vivian` · `BP_Vivian` | 고침 (값만) | N1 · N3 · N4 · N5 |

템플릿에는 Vivian 에셋을 직접 넣지 않는다. 클립은 전부 `ABP_Vivian` 의 `AnimSet` 칸에, 몽타주는 `BP_Vivian` 에 넣는다.
쓰지 않는 클립(`Walk_Start_Fwd_L` · `Run_Start_Fwd_R`)은 지우지 않는다 — 나중에 발을 골라 출발하게 할 때 쓴다.

---

## 6. 참고

- `JUN_Study` 의 `Graphics/005267_stop_transition_foot_locking_plant_and_settle.md` — `Braking Deceleration Walking` 뜻 · 정지 거리 식 · Stop 전이의 원리
- `JUN_Study` 의 `Graphics/005206_unreal_inertialization_node_role_with_vs_without.md` — `Inertialization` 의 원리 · `Always Reset on Entry`(4.4)
- `JUN_Study` 의 `Graphics/005250_unreal_root_motion_vs_capsule_speed.md` · `005275_unreal_enable_root_motion_when_to_use.md` — 출발 · 멈춤은 캡슐이, 급회전은 루트모션이 움직이는 이유
- `JUN_Study` 의 `Graphics/005225_unreal_game_thread_vs_worker_thread_animation.md` — Thread Safe Update · Property Access
- Epic — [Distance Matching in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/distance-matching-in-unreal-engine)
