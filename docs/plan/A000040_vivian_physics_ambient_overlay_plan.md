---
id: A000040-plan
title: Vivian 피직스 세팅 + 앰비언트 오버레이(대기 중 바람 루프) 작업 계획서
type: plan
status: 계획
created: 2026-12-15
updated: 2026-12-22
engine: UE 5.8.4
tags: [unreal, physics, kawaii-physics, physics-asset, post-process-anim-blueprint, additive, ambient, wind, vivian]
---

# A000040 — Vivian 피직스 세팅 + 앰비언트 오버레이(대기 중 바람 루프) 작업 계획서

> **상태** 계획 · **생성** 2026-12-15 · **최종 갱신** 2026-12-22 (피직스 보완 6가지 — 0장 끝 · F2.5 부착 단계 추가) · **엔진** UE 5.8.4
> **규칙** [이름 A000010-convention](../conventions/A000010_unreal_naming_convention.md) · [경로 A000020-convention](../conventions/A000020_unreal_folder_structure.md)
> **선행** [A000010-plan](A000010_template_anim_blueprint_plan.md) (템플릿 · `ABP_Vivian` · 조작 가능한 Vivian) · **함께 보는 문서** [A000020-plan](A000020_foot_ik_control_rig_plan.md) (Foot IK — 같은 프레임에서 피직스보다 먼저 돈다) · [B000010-plan](B000010_windows_packaging_build_plan.md) (플러그인을 더하면 빌드를 다시 확인)
> **근거 문서** `JUN_Study/Graphics/` — 006000 · 006012 · 006025 · 006050 · 006075 (본 피직스) · 005050 (additive 누적) · 005087 (Slot) · 005206 (Inertialization)

---

## 0. 요청 · 목표 · 결론 먼저

**요청 (2026-12-15)**

> 이제 움직이는 아바타 vivian 에 대한 피직스 세팅을 할거야. "피직스 세팅" 이란 건 카와이 피직스, 또 피직스 에셋, 혹은 다른 세팅을 통해 이동 할 때의 찰랑임에 대한 표현을 하려고 해.
> … 캐릭터가 가만히 있을 때 idle 애니메이션이 루프로 재생 되지. 나는 추가로 vivian 이 기본 레퍼런스포즈로 a 자로 서있고 대신 헤어, 의상에 찰랑이는 치마, 액세서리등의 부위를 잔잔한 바람에 날려 조금씩 찰랑이게 하는 루프 애니메이션을 만들거야. 앰비언트 피직스 애니라고 표현하고 싶은데 더 좋은 용어가 있으면 말해줘
> 이 앰비언트 애니는 idle 모션과 길이가 다른 루프 모션일거야. 이 모션을 additive 애니를 준 것 처럼 idle 일때 몸은 idle 애니가 재생되고 그 애니 위에 추가로 앰비언트 애니가 재생이 되어 헤어가 내 의도대로 찰랑이도록 할거야. … 앰비언트 애니는 idle 모션의 바디와 관련된 본은 건들이지 않고 내가 의도한 헤어, 액세서리 부위만 찰랑이도록 할 거라는 기대를 해.
> 내가 혼자서 한다면 Default 슬롯이 아닌 새로운 슬롯인 ambient 를 하나 만들고 앰비언트 애니가 ambient 슬롯이도록 세팅을 해서 idle 일때만 이 애니가 루프로 재생이 되도록 할 거 같아.
> 위 목적을 위해 더 좋은 방법이 있다면 알려주고 계획서에 기록해.

**목표 — 두 가지를 한 프레임 안에서 겹친다.**

1. **반응하는 흔들림(피직스)** — 걷기 · 뛰기 · 점프 · 급정지 · 공격에서 헤어 · 치마 · 소매 · 리본이 **몸의 움직임에 늦게 따라온다.** 런타임 계산, 베이크 없음.
2. **의도한 흔들림(앰비언트 오버레이)** — 가만히 서 있을 때(Idle) 손으로 만든 **바람 루프**가 Idle 위에 **더해져서** 머리 · 치마 끝이 잔잔하게 날린다. 몸 본은 Idle 그대로.

**결론**

| # | 결정 | 이유 |
|---|------|------|
| ① | 피직스는 **Post Process 애님 블푸 `ABP_Vivian_PostProcess`** 에 둔다 (`SK_Vivian_v001` 의 Post Process Anim Blueprint) | 메인 애님 블푸(상태기계 · 몽타주 · Foot IK)가 끝난 **최종 포즈**를 받아 흔든다. 상태가 몇 개든 셋업은 한 벌이고, 템플릿은 스켈레톤을 계속 모른다. Persona 미리보기 · 시퀀서에서도 똑같이 돈다 (006075 5.1) |
| ② | 주 솔버는 **Kawaii Physics** — **그룹마다 노드 하나**(모두 7개), **치마는 Bone Constraint 로 가로 연결**. `Rigid Body` 노드는 F5 에서 필요할 때만 | 셋업 · 튜닝 경험이 이미 있고(`A00080_KWI_creator_V03` 가 노드 · Constraints 를 만들어 준다), 치마는 15줄 × 11본의 원형이라 세로 체인만으로는 줄끼리 벌어진다 (006012 위상 이야기) |
| ③ | Physics Asset `PHY_Vivian_v001` 은 **몸 몸체만 남기고**, Kawaii 의 충돌체는 그룹별 **`DA_Vivian_KawaiiLimits_*`** 로 따로 만든다 | 임포트 때 자동 생성되어 `dyn_*` 본 15개에 몸체가 아무렇게나 붙어 있다. Kawaii 에 Physics Asset 을 넣으면 **몸체를 전부** 가져와 머리카락이 정강이까지 검사하므로, 그룹에 필요한 충돌체만 Data Asset 에 담는다 |
| ④ | 앰비언트는 **Slot · 몽타주가 아니라 `Apply Additive` 노드**로, **템플릿 상태기계의 `Idle` 상태 안에서** 더한다 | 4장. 한 줄 요약 — Idle 에 들어가고 나갈 때의 블렌드를 상태기계가 공짜로 해 주고, 몽타주 시작 · 정지 이벤트를 짤 필요가 없고, 공격 몽타주와 서로 끊지 않는다 |
| ⑤ | 앰비언트 에셋은 **Additive (Local Space, 기준 = 스켈레톤 레퍼런스 포즈)** 로 임포트한다 | A 포즈(= 레퍼런스 포즈)인 몸 본은 차이가 0 이라 **Idle 을 건드리지 않는다.** additive 가 아닌 채로 겹치면 몸 전체가 A 포즈로 덮인다 (4.2) |
| ⑥ | 순서는 **앰비언트 → 피직스** (앰비언트가 피직스의 입력이 된다) | Kawaii 는 들어온 포즈를 "쉬는 자세" 로 보고 그 주위로 흔든다. 앰비언트가 만든 모양을 따라가되, 몸이 움직이면 관성이 그 위에 얹힌다. 반대 순서는 F8 비교 과제 |

> **질문 기록** — [A000020-review](../review/A000020_physics_post_process_vs_alternatives_review.md) — 2026-12-16, Post Process 없이 하는 길(Linked Anim Layer) · 메인 → Post Process 평가 순서(엔진 소스 확인). 결정 ① 유지

> **2026-12-22 보완** — 사용자가 "`Input Pose` → Kawaii Physics → Rigid Body → `Output Pose`" 구성을 물어, UE 5.8 과 Kawaii Physics 1.22.1 소스를 읽고 고쳤다. 에디터에서 실행해 보지는 않았다.
>
> 1. `Rigid Body` 노드는 전용 Physics Asset 이 있어야 흔든다 → F5
> 2. 본 하나는 노드 하나만 맡는다 → 6장
> 3. 치마 15줄은 Kawaii 노드 **하나**에 넣는다 → 6장 · F4
> 4. 충돌체는 그룹별 `Limits` Data Asset → F1
> 5. `Teleport Rotation Threshold` 를 올린다 → F3
> 6. 세부 튜닝은 정지 거리를 정한 뒤에 → F3
>
> 에셋 이름 · 경로는 [A000010-convention](../conventions/A000010_unreal_naming_convention.md) 2.6 을 따른다.

> **언제 하나** — [A000010-plan](A000010_template_anim_blueprint_plan.md) P5-8 · P6 와 [B000010-plan](B000010_windows_packaging_build_plan.md) 첫 빌드(K0 ~ K4)가 끝난 뒤.
> [A000020-plan](A000020_foot_ik_control_rig_plan.md)(Foot IK)과는 **서로 독립**이다 — Foot IK 는 메인 애님 블푸의 레이어, 피직스는 그 뒤의 Post Process 라서 어느 쪽을 먼저 해도 다른 쪽을 고치지 않는다.
> 단 **KawaiiPhysics 를 설치한 뒤에는 빌드를 한 번 다시** 확인한다(5장 위험 1).

---

## 1. 용어 — "앰비언트 피직스 애니" 보다 나은 이름

**추천: 앰비언트 오버레이 (Ambient Overlay)**, 줄여서 **앰비언트**. 에셋 · 변수 이름에는 `Ambient` 를 쓴다.

| 후보 | 판단 |
|------|------|
| 앰비언트 **피직스** 애니 | **피하는 것을 권한다.** 손으로 키를 잡은 애니메이션이지 물리 계산이 아니다. 이 계획에서는 진짜 피직스(Kawaii)가 바로 옆에서 같이 돌기 때문에, 둘을 말로 구분해야 대화 · 문서가 헷갈리지 않는다 |
| **앰비언트 오버레이** | 추천. *Ambient* = 주변(바람 · 공기)에서 오는 상시 움직임, *Overlay* = 기본 포즈 **위에 얹는** 층. ALS 가 "기본 포즈 위에 얹는 층" 을 Overlay 라고 부른다(`JUN_Study` 005100) |
| Idle Additive / Additive Idle | 업계에서 실제로 쓰는 말. "어떻게 섞나" 를 말하지만 "무엇인가(바람)" 는 말하지 않는다 |
| Wind Sway (Loop) | 내용은 정확하다. 나중에 바람이 아닌 상시 움직임(숨쉬기 때 리본 들썩임 등)을 넣으면 이름이 좁아진다 |
| Secondary (Motion) | 2차 모션 전체를 가리키는 넓은 말 — 피직스까지 포함해 버린다 |

**이 문서의 용어**

| 말 | 뜻 |
|----|----|
| **피직스** | 런타임에 계산되는 흔들림 — Kawaii Physics · AnimDynamics · Rigid Body(Physics Asset) |
| **앰비언트 (오버레이)** | 손으로 만든 바람 루프 애니메이션. Additive 로 Idle 위에 더한다 |
| **Post Process 애님 블푸** | 스켈레탈 메시 에셋에 붙는 애님 블푸. 메인 애님 블푸 다음, 물리 엔진 이전에 실행된다 |
| **dyn 본** | Vivian 의 `dyn_*` 본 340개 — 헤어 · 치마 · 소매 · 리본 등 흔들림 전용 본 |

---

## 2. 출발점 — 참고한 수준과 이 계획의 초점

허브의 `A000010_MayaTool` · `A000020_JUN_Study` 를 보고 정리했다.

| 영역 | 이미 있는 것 (근거) | 이 계획에서는 |
|------|---------------------|---------------|
| 솔버 원리 | Kawaii(Verlet + 거리 구속) · AnimDynamics · Physics Asset 의 5축 비교(006000), SPCR 의 위상 · 역질량(006012), 양 끝 고정 체인(006025) | **원리 설명을 반복하지 않는다.** 어느 그룹에 무엇을 쓰는지의 결정만 적는다 |
| 파이프라인 설계 | 라이브 vs 베이크, Post Process 애님 블푸, 커브로 Alpha 넘기기, Reset Dynamics, LOD (006075) | 결정 ① · ⑥ 의 근거로 쓰고, **이 프로젝트의 템플릿 구조에 어떻게 끼우는지**를 구체화 |
| 언리얼 실무 | KawaiiPhysics · Physics Asset CFX, splineIK 체인을 런타임 물리로 옮긴 작업(포트폴리오 2-4) | 튜닝 값의 기본기는 생략하고 **그룹 나누기 · 공유 세팅 · 충돌체 정리**만 표로 |
| 마야 툴 | `A00080_KWI_creator_V03`(Kawaii 노드 · Bone Constraints 텍스트 생성), `A00390_WindTool_V03`(Sine · Chain Wave Lite, `windPeriod` · `windEnvelope`), `A00410_SecondaryMotion`(Kawaii 와 같은 파라미터 이름) | 노드는 **KWI creator 로 생성**, 앰비언트는 **WindTool 로 제작** — 새 툴을 만들지 않는다 |
| additive | 시퀀서에서 additive 3개 이상이 **평균**되는 문제를 엔진 소스로 진단(005050), 시퀀서가 `DefaultSlot` 으로 들어오는 원리(005087) | 애님 그래프의 `Apply Additive` 는 **순차 합성**이라 그 문제가 없다는 점만 짚는다(4.3) |
| 이 프로젝트의 애님 블푸 조립 | 템플릿 · 자식 구조를 막 완성했다. 최근 피드백(B000050 · B000060)에서 걸린 것은 **빈 핀 · 변수 칸 vs Asset Override** 같은 블루프린트 배선 | **배선 단계는 클릭 수준으로 자세히** 쓰고, 각 단계에 "저장 · 값 확인" 줄을 둔다 |

**정리** — 피직스 자체는 상급이다. 이 계획의 어려운 부분은 피직스가 아니라 **(a) 템플릿 구조를 깨지 않고 끼우기**, **(b) additive 가 몸을 건드리지 않는다는 조건을 실제로 성립시키기**, **(c) 앰비언트와 피직스가 서로 싸우지 않게 순서 정하기** 다.

---

## 3. 지금 상태 (2026-12-15, 파일 · 로그로 확인)

이 PC 에서 읽은 것이다. 플러그인 설치 여부처럼 **PC 마다 다를 수 있는 항목**은 F0 에서 다시 본다.

| 항목 | 상태 | 영향 |
|------|------|------|
| KawaiiPhysics 플러그인 | (이 PC) **에디터 로그에 로드 기록 없음** — 엔진 · 프로젝트 어디에도 없다 | F0 에서 설치. 5장 위험 1 |
| 같이 로드된 관련 엔진 플러그인 | `ControlRigPhysics` · `PhysicsControl` · `ChaosCloth` · `HairStrands` · `ControlRigSpline` | 비교 과제(F8)에 쓸 수 있다. 추가 설치 없음 |
| `PHY_Vivian_v001` | 임포트 때 자동 생성된 것으로 보임 — 몸 본(`Hips` · `Chest` · `Head` · 팔다리) + **`dyn_*` 본 22곳**(뒷머리 6 · 옆머리 1 · 치마 15)에 몸체 | F1 에서 `dyn_*` 몸체를 지운다 |
| `SK_Vivian_v001` 의 Post Process Anim Blueprint | 지정 안 됨 | F2 |
| `dyn_*` 본 | **340개**. 그룹은 아래 표 | 6장 그룹표의 근거 |
| 기존 애니메이션 10개 (`AS_Vivian_*`) | 모두 `dyn_*` 트랙 이름 325개를 담고 있다 | 트랙에 **움직이는 키**가 있는지는 확인 못 함 — F0. 움직이면 피직스의 "쉬는 자세" 가 출렁인다 |
| 템플릿 AnimGraph | `LocomotionSM → Slot(DefaultSlot) → Inertialization → Output`, `Idle` 상태 = Sequence Player(`Anim_Idle`) | F6 에서 `Idle` 상태 안에 `Apply Additive` 를 더한다 |
| `ALI_Humanoid_Layers` | (이 PC) 에셋 파일이 생겼고 아직 커밋 전 | 이 계획은 레이어를 쓰지 않는다. A000020 과 충돌 없음 |

**`dyn_*` 본 그룹** (스켈레톤 에셋의 본 이름에서 셈. 괄호 = 체인 하나의 본 수)

| 그룹 | 체인 (루트 이름 · 본 수) | 체인 수 | 본 수 |
|------|--------------------------|---------|-------|
| 앞머리 | `Hair_fnt_01`(8) · `Hair_fnt_02`(2) · `Hair_fnt_03`(3) | 3 | 13 |
| 옆머리 | `Hair_l_01`(4) · `Hair_r_01`(8) — 좌우 길이가 다름(비대칭 헤어로 보임) | 2 | 12 |
| 뒷머리 | `Hair_bckL_01`(9) · `Hair_bckR_01`(9) | 2 | 18 |
| 머리끈 · 리본 | `HairTie_bckL_01~03` · `HairTie_bckR_01~03` · `HairTie_l_01~03`(2~3) · `BowTieA_l/r_01`(2) · `BowTieB_l/r_01`(2) | 13 | 30 |
| 치마 | `skirt_n_01` ~ `skirt_n_15`(각 11) — **15줄 원형** | 15 | 165 (+ 루트 쪽 본) |
| 소매 | `Sleeve_l_01~06` · `Sleeve_r_01~06`(각 4) | 12 | 48 |
| 스카프 | `Scarf_n_01~04`(각 2) | 4 | 8 |
| 끈 · 테이프 | `strap_c/l/r_01`(3) · `chestTape_l/r_01`(3) | 5 | 15 |
| 힐 | `heel_l/r_root` · `heel_*_01~03` | — | 16 |

> - 이름이 `dyn_` 이라도 **흔들 대상인지는 F0 에서 판단**한다. 특히 `heel_*` 은 구두 굽 · 발목 장식일 수 있고, `strap_*` · `chestTape_*` 은 **양 끝이 붙은 끈**일 수 있다(그러면 006025 의 문제 — 한쪽 끝만 고정하는 Kawaii 로는 끝이 떨어진다).
> - 본 수는 바이너리 문자열로 센 것이다. 정확한 계층은 F0 에서 스켈레톤 트리로 확인한다.

---

## 4. 앰비언트 설계 — Slot 안 vs 더 나은 방법

### 4.1 후보 넷

| 안 | 방법 | 판단 |
|----|------|------|
| **A. 제안안** — 새 슬롯 `Ambient` + 루프 몽타주 | 캐릭터 BP 가 Idle 에 들어갈 때 몽타주를 재생, 나갈 때 정지. 몽타주 섹션을 자기 자신으로 루프 | **동작은 하지만 조건이 셋 붙고 부품이 많다** (4.2) |
| **B. 추천** — `Idle` 상태 안에 `Apply Additive` | `Idle` 상태 그래프: `Sequence Player(Anim_Idle)` → `Apply Additive` ← `Sequence Player(Anim_IdleAmbient)` | 들어오고 나갈 때의 블렌드 = 상태기계 전이 블렌드. 이벤트 · 몽타주 · BP 배선 0개 |
| C. 상태기계 뒤에 `Apply Additive` + Alpha 변수 | `LocomotionSM → Apply Additive(Alpha = AmbientAlpha) → Slot …`, `AmbientAlpha` 를 Thread Safe Update 에서 `NOT bShouldMove AND NOT bIsFalling` 로 0 ↔ 1 보간 | B 보다 손이 더 가지만 **걷는 중에도 약하게** 남기고 싶을 때(예: 걷기 0.3) 유리. B 로 시작하고 필요하면 C 로 옮긴다 |
| D. 애니메이션 없이 절차적 바람 | 레벨에 `Wind Directional Source` + Kawaii 의 바람 옵션 | "내 의도대로" 의 모양을 잡을 수 없다. **F8 비교용**으로 남긴다 |

### 4.2 A 안(Slot · 몽타주)에 붙는 조건 — 기대와 어긋나는 지점

1. **앰비언트가 additive 가 아니면 몸이 A 포즈로 덮인다.**
   Slot 은 기본적으로 들어온 포즈를 몽타주 포즈로 **바꿔치기**한다. 앰비언트 애니메이션 안의 몸 본은 A 포즈이므로, 슬롯이 켜지는 순간 Idle 의 몸이 A 포즈가 된다.
   "몸 본은 건드리지 않는다" 는 기대는 **additive 일 때만** 성립한다. (additive 몽타주는 Slot 에서 더해진다 — 이 경로를 쓰더라도 ⑤ 결정은 그대로 필요하다.)
2. **슬롯 그룹을 따로 만들어야 한다.**
   같은 그룹(`DefaultGroup`) 안의 몽타주는 **서로를 멈춘다.** `DefaultGroup.Ambient` 로 두면 공격 몽타주(`DefaultGroup.DefaultSlot`)가 재생될 때 앰비언트가 끊기고, 반대로 앰비언트를 다시 켜면 공격이 끊긴다. → `AmbientGroup.Ambient` 처럼 **그룹부터 새로** 만들어야 한다.
3. **켜고 끄는 배선을 직접 짜야 한다.**
   "Idle 일 때만" 을 캐릭터 BP 나 상태 진입 · 이탈 이벤트에서 `Montage Play` / `Montage Stop` 으로 관리해야 한다. 점프 → 착지 → Idle, 공격 → Idle 같은 모든 경로에서 짝이 맞아야 하고, 한 군데 빠지면 "걷는데 바람이 분다" 가 생긴다.
   B 안은 이 판단을 **상태기계가 이미 하고 있다** — Idle 상태가 활성일 때만 그 안의 노드가 평가된다.

**A 안이 맞는 자리** — **한 번 불고 끝나는 돌풍(gust)** 처럼 *이벤트로 시작하는* 앰비언트. 상시 루프가 아니라 "트리거" 이므로 몽타주의 성격과 맞는다. 9장 확장 과제로 남긴다.

### 4.3 B 안 — 그래프와 규칙

```
LocomotionSM
  [Idle] 상태 그래프
     Sequence Player (Anim_Idle, Loop)            ──▶ Base
     Sequence Player (Anim_IdleAmbient, Loop)     ──▶ Additive ─┐
                                                                 ▼
                                                     Apply Additive (Alpha = IdleAmbientAlpha,
                                                                     켜짐 = bHasIdleAmbient)
                                                                 ▼
                                                            Output Animation Pose
  [Move] [JumpStart] [FallLoop] [Land]  ← 변경 없음

AnimGraph  (변경 없음)
  [LocomotionSM] → [Slot: DefaultGroup.DefaultSlot] → [Inertialization] → Output Pose
```

| 규칙 | 이유 |
|------|------|
| 두 Sequence Player 를 **어느 Sync Group 에도 넣지 않는다** | 각자 자기 길이로 루프한다 — "Idle 과 길이가 다른 루프" 가 그대로 된다. 같은 그룹에 넣으면 리더 길이에 맞춰 늘어나거나 줄어든다 |
| 앰비언트 길이는 Idle 길이의 **정수배 · 약수로 두지 않는다** (예 Idle 4.0초, 앰비언트 6.7초) | 두 루프의 이음매가 같은 순간에 겹치지 않아 반복이 덜 보인다. 겹침 주기 = 두 길이의 최소공배수 |
| `Apply Additive` 는 **Idle 상태 안**에 둔다 | Idle → Move 전이 0.2초 동안 앰비언트가 Idle 과 **같이** 줄어든다. 점프 · 착지 · 이동 중에는 평가조차 하지 않는다(비용 0) |
| `Anim_IdleAmbient` 는 **`AnimSet` 범주 변수** (Anim Sequence, 기본값 없음) | 다른 칸과 같은 "로직은 템플릿, 데이터는 자식" 규칙. 템플릿의 구체 에셋 0개 조건이 유지된다 |
| 칸이 비어 있으면 **끈다** — `bHasIdleAmbient` (Bool) 를 `Event Blueprint Initialize Animation` 에서 `Is Valid(Anim_IdleAmbient)` 로 한 번 계산, `Apply Additive` 의 **Alpha Input Type = Bool** 로 연결 | 앰비언트가 없는 아바타도 같은 템플릿을 쓴다. 빈 Sequence Player 는 레퍼런스 포즈를 내놓는데, **그것을 additive 로 더하면 몸이 두 배로 꺾일 수 있다**(엔진 동작 추론 — F6 에서 확인) |
| `IdleAmbientAlpha` (Float, 기본 1.0, `AnimSet` 범주) | 아바타마다 앰비언트 세기를 자식 애님 블푸에서 조절 |
| 상태 진입 때 처음부터 다시 재생되어도 **괜찮다** | 전이 블렌드가 0 에서 시작하므로 첫 프레임의 튐이 보이지 않는다. 신경 쓰이면 C 안(상태기계 밖, 계속 재생)으로 |

**additive 가 여러 개가 되어도 약해지지 않는다.** 005050 의 "60° 가 30° 가 된다" 는 **시퀀서의 additive 풀이 평균을 내기 때문**이었다. 애님 그래프의 `Apply Additive` 는 노드 하나가 하나씩 **순서대로** 더하므로, 나중에 앰비언트 위에 숨쉬기 additive 를 하나 더 얹어도 각자 제 크기로 들어간다.

### 4.4 몸 본이 정말 0 이 되는 조건

additive 의 값 = **앰비언트 포즈 − 기준 포즈**. 몸 본이 A 포즈 그대로이면 0 이고, 0 을 더하면 Idle 그대로다. 이것이 성립하려면:

| 조건 | 깨지는 경우 | 대응 |
|------|-------------|------|
| 앰비언트의 몸 본 = **언리얼의 레퍼런스 포즈와 정확히 같다** | 마야 씬의 A 포즈가 메시를 익스포트할 때의 바인드 포즈와 미세하게 다름(조인트 오리엔트 · 회전 순서 · 스케일 잔여) | **몸 본에는 키를 넣지 않고** 익스포트한다 — 키가 없는 본은 임포트 때 레퍼런스 포즈로 채워지므로 차이가 정확히 0 이 된다 |
| Additive Settings 가 `Local Space` + `Skeleton Reference Pose` | `Mesh Space` 로 두면 회전이 부모를 따라 다르게 누적된다 | 임포트 직후 F6 체크 |
| 루트 · `Hips` 에 이동 키가 없다 | 앰비언트에 루트가 움직이면 Idle 이 미끄러진다 | 위와 같음 — 몸 본 키 없음 |

**대안 (차이가 남을 때)** — Base Pose Type 을 `Selected Animation Frame`, 기준 애니메이션 = **자기 자신의 0 프레임**으로 바꾼다. 몸 본은 모든 프레임이 같으므로 차이가 무조건 0 이 된다.
대신 0 프레임이 "바람 0" 자세여야 한다 — 0 프레임이 흔들린 자세면 루프 전체가 그만큼 반대로 치우친다.

---

## 5. 위험 · 미확인 사항

| # | 위험 | 영향 | 대응 |
|---|------|------|------|
| 1 | **KawaiiPhysics 는 C++ 플러그인**이다. 프로젝트는 블루프린트 전용 | Fab(엔진 설치)이면 엔진 플러그인으로 들어가 영향이 작다. 프로젝트 `Plugins/` 에 소스로 넣으면 **패키징 때 프로젝트를 C++ 로 컴파일**해야 할 수 있다 — [B000010-plan](B000010_windows_packaging_build_plan.md) 4장 위험 1 과 같은 종류 | GitHub 배포본에는 에디터용 DLL 과 소스가 들어 있다(게임용 라이브러리는 없음). F0 에서 설치 형태를 고르고, 설치 후 B000010 K3 ~ K4 를 한 번 다시 |
| 2 | ~~UE 5.8 용 KawaiiPhysics 배포본이 아직 없을 수 있다~~ → **있다** (2026-12-22 확인, GitHub 릴리스 1.22.1 의 `KawaiiPhysics_5.8_1.22.1.zip`) | 해소 | 설치가 안 될 때의 대안 순서: **AnimDynamics**(엔진 내장, 노드 하나에 체인 하나) → `ControlRigPhysics`(5.8 Experimental, 로드됨). 그룹표(6장)는 그대로 쓴다 |
| 3 | 기존 애니메이션의 `dyn_*` 트랙에 **움직이는 키**가 있음 | 피직스의 쉬는 자세가 출렁이고, 앰비언트 additive 와 겹쳐 의도가 흐려진다 | F0 에서 확인. 있으면 마야에서 dyn 키를 지우고 재익스포트(규칙: [A000010-plan](A000010_template_anim_blueprint_plan.md) P0 "1단계는 키 없음 권장") |
| 4 | 앰비언트 → 피직스 순서에서 **Kawaii 가 앰비언트를 깎는다** | 강성 · 감쇠가 크면 의도한 진폭이 줄고 늦어진다 | Kawaii 의 Stiffness 를 높이면 입력 포즈를 더 따른다. 그래도 부족하면 F8 "피직스 뒤에 더하기" 비교 |
| 5 | 빈 `Anim_IdleAmbient` 의 Sequence Player 출력 | 4.3 표의 추론. 몸이 꺾일 수 있다 | `bHasIdleAmbient` 가드. F6 에서 일부러 비워 보고 확인 |
| 6 | 순간이동 · 스폰 · 리스폰 첫 프레임 | 체인이 월드 원점에서 끌려와 튄다 | Kawaii 의 텔레포트 거리 임계값 + 필요 시 `Reset Dynamics`. 레벨 시작 · 낙사 리스폰에서 F7 확인 |
| 7 | 치마가 다리를 뚫는다 | 걷기 · 뛰기에서 가장 눈에 띄는 결함 | 허벅지 · 정강이 캡슐(F1)을 Kawaii 충돌로. 뚫림을 0 으로 만드는 것이 아니라 **정면 · 측면 카메라에서 안 보이게** 를 기준으로 |
| 8 | Post Process 애님 블푸는 **그 메시를 쓰는 모든 곳**에서 돈다 | 애니메이션 에디터 미리보기에서도 흔들려서, 애니메이션 자체의 키를 볼 때 헷갈린다 | 미리보기에서 끄는 스위치: `ABP_Vivian_PostProcess` 에 `bEnablePhysics`(Bool, 기본 true) → 모든 Kawaii 노드 Alpha |
| 9 | 이 계획의 메뉴 · 노드 · 옵션 이름 | UE 5.x · Kawaii 최근 버전 기준으로 적었고 **5.8 에디터에서 하나씩 눌러 확인하지 않았다** | 이름이 다르면 그 줄에 적어 둔다. `unreal-mcp` 가 연결된 세션에서 F2 · F6 결과를 읽어 피드백 문서로 확인 |

---

## 6. 그룹별 솔버 · 충돌 · 세팅 공유

**성질이 같은 체인은 한 그룹으로 묶어 Kawaii 노드 하나에 넣는다** — 첫 체인이 `Root Bone`, 나머지가 `Additional Root Bones`. 노드마다 `KawaiiPhysicsSettings` 변수(`KPS_<Group>`) 하나를 쓴다.

- **본 하나는 노드 하나만 맡는다.** 두 노드가 같은 본을 흔들면 뒤 노드가 앞 결과를 덮어쓴다.
- **치마는 반드시 노드 하나다.** Bone Constraints 는 같은 노드 안의 본끼리만 걸리고, 다른 노드에 있는 본은 경고 없이 무시된다.

| 그룹 | 솔버 | 세팅 변수 | 충돌 (F1 의 몸체 / Kawaii Limits) | 메모 |
|------|------|-----------|-----------------------------------|------|
| 앞머리 | Kawaii, 노드 하나 (3 체인) | `KPS_Hair_Front` | 머리 구 1 | 짧고 뻣뻣하게. 얼굴을 덮지 않도록 각도 제한 |
| 옆머리 | Kawaii, 노드 하나 (2 체인) | `KPS_Hair_Side` | 머리 · 목 · 어깨 | 좌우 길이가 달라 세팅은 같게, 결과는 다르게 보이는 것이 정상 |
| 뒷머리 | Kawaii, 노드 하나 (2 체인) | `KPS_Hair_Back` | 머리 · 목 · 가슴 · 등 캡슐 | 가장 긴 체인(9). 뛰기에서 과하게 날리면 중력 ↑ |
| 머리끈 · 리본 | Kawaii, 노드 하나 (13 체인) | `KPS_Ribbon` | 머리 | 가볍고 빠르게. 체인이 짧아(2~3) 노드를 묶어도 된다 |
| 치마 | Kawaii, **노드 하나 (15 체인)** + **Bone Constraints**(가로 이웃 줄 연결, 마지막 줄 ↔ 첫 줄 닫기) | `KPS_Skirt` | `Hips` · 허벅지 · 정강이 캡슐 | 15줄 원형. 가로 구속이 없으면 다리 사이로 줄이 갈라진다. Constraints 데이터는 KWI creator Tab 2 |
| 소매 | Kawaii, 노드 하나 (12 체인) | `KPS_Sleeve` | 팔 · 몸통 | 팔이 빨리 도는 공격에서 늘어짐 확인 |
| 스카프 · 끈 · 테이프 | Kawaii, 노드 하나 (한쪽 끝 고정일 때만) | `KPS_Accessory` | 가슴 | **양 끝 고정이면** Kawaii 로는 끝이 떨어진다 → F5 의 `Rigid Body` 노드, 또는 006025 방식(splineIK 리그)으로 따로 |
| 힐 | 없음 (F0 결과에 따라) | — | — | 굽 · 장식이면 흔들지 않는다 |

**노드 순서** (`ABP_Vivian_PostProcess` AnimGraph)

```
Input Pose
  → Control Rig (CR_Vivian_Attach)    ← 부착 본을 먼저 붙인다 (F2.5). 항상 켜 둔다
  → Kawaii (치마)                     ← 다리 충돌이 가장 중요한 것부터
  → Kawaii (뒷머리) → Kawaii (옆머리) → Kawaii (앞머리)
  → Kawaii (머리끈 · 리본)
  → Kawaii (소매) → Kawaii (스카프 · 끈)
  → (필요할 때만) Rigid Body (양 끝 고정 끈)
  → Output Pose
```

- `CR_Vivian_Attach` 는 반드시 맨 앞이다. Kawaii 노드끼리는 서로 겹치는 본이 없으므로 순서가 결과를 바꾸지 않는다. **켜고 끄며 확인할 때 찾기 쉬운 순서**로 둔 것이다. 단, 흔들리는 본 **아래에** 다른 그룹이 매달려 있으면 부모 쪽 노드를 먼저 둔다.
- 노드는 7개다. KWI creator 에서 **그룹마다 `Create type` 을 `Single Node` 로** 두고 한 번씩 만들어 붙여 넣는다 — 이 프로젝트에서 그 툴을 실제로 쓰는 첫 사례가 된다(포트폴리오 화면 거리).
  `One node per setting node` 는 쓰지 않는다. 본을 목록 순서대로 번갈아 나눠 담아서, 체인 수가 다른 그룹이 섞인다.

---

## 7. 단계 (Phase)

각 단계는 **완료 조건**을 만족해야 다음으로 넘어간다. ☐ 는 진행표. 단계 기호는 **F**(피직스).

### F0. 사전 확인 (반나절) ☐

| ☐ | 확인 | 왜 | 실패 시 |
|---|------|----|---------|
| ☐ | **KawaiiPhysics 설치** — Fab 에 5.8 용이 있으면 엔진에 설치, 없으면 GitHub 릴리스 **1.22.1 의 5.8 용**. Edit → Plugins 에서 켜고 재시작 | 3장: 이 PC 에는 없다 | 5장 위험 2 의 대안 순서 |
| ☐ | 설치 형태 기록 — 엔진(`Engine/Plugins/Marketplace`)인가, 프로젝트(`Project_JUN/Plugins`)인가 | `.uproject` 의 플러그인 항목은 git 으로 가지만 `Project_JUN/Plugins/` 는 git 에서 제외된다 → 프로젝트 쪽에 두면 **PC 마다 따로 설치**해야 한다 | 5장 위험 1 |
| ☐ | **기존 애니메이션의 dyn 트랙** — `AS_Vivian_Loco_Idle` 을 열고 `dyn_Hair_bckL_01_05` · `dyn_skirt_n_01_08` 을 선택해 재생 중 움직이는지 | 5장 위험 3 | 움직이면 마야에서 dyn 키 삭제 → 재익스포트 → 재임포트 (전 애니메이션) |
| ☐ | 스켈레톤 트리에서 **그룹표(3장)의 체인 계층** 확인 — 특히 `skirt_n` 의 루트 쪽 본 구성, `Hair_r_01`(8) vs `Hair_l_01`(4) | 노드의 Root Bone · Constraints 의 이웃 관계가 여기서 정해진다 | 3장 표를 고친다 |
| ☐ | `strap_*` · `chestTape_*` · `Scarf_*` · `heel_*` — **한쪽 끝만 붙었나, 양 끝이 붙었나, 흔들 대상인가** | 6장 표 마지막 두 줄 | 6장 표를 고친다 |
| ☐ | 메시에서 각 그룹이 **실제로 웨이트를 받는지** (본 선택 → 웨이트 표시) | 웨이트 없는 dyn 본을 흔들면 비용만 든다 | 웨이트 없는 체인은 6장에서 뺀다 |

**완료 조건** — Kawaii 노드를 AnimGraph 에서 만들 수 있고, 6장 그룹표의 "솔버" 열이 확정됐다.

### F1. 충돌체 — Physics Asset 정리 + Kawaii `Limits` (반나절) ☐

`PHY_Vivian_v001` 을 연다.

| ☐ | 작업 | 메모 |
|---|------|------|
| ☐ | `dyn_*` 본에 붙은 몸체 **22개 삭제** | 흔들림은 Kawaii 가 한다. 여기 몸체가 남아 있으면 래그돌 · 충돌 쿼리에서 엉뚱하게 잡힌다 |
| ☐ | 남길 몸체 — `Hips` · `Spine`/`Chest` · `Neck` · `Head` · 허벅지 · 정강이 · 위팔 · 아래팔 | 이름은 F0 의 스켈레톤 트리 기준. 웨이트 있는 다리 체인(A000020 P0 와 같은 확인) |
| ☐ | 모양 — 머리 구, 나머지 캡슐. **실루엣보다 약간 크게** | 치마 · 머리카락은 메시 두께가 있다. 딱 맞추면 겉에서 뚫려 보인다 |
| ☐ | 모든 몸체 **Physics Type = Kinematic** | 애니메이션을 따르기만 한다. 시뮬하지 않는다 |
| ☐ | 저장 → `SK_Vivian_v001` 의 Physics Asset 칸이 이 에셋인지 확인 | |

**Kawaii 의 충돌체는 `Limits` Data Asset 으로 따로 만든다** — 콘텐츠 브라우저 `000010_Vivian/Physics/` 우클릭 → Miscellaneous → Data Asset → `KawaiiPhysicsLimitsDataAsset`.

| ☐ | 에셋 | 쓰는 노드 | 충돌체 |
|---|------|-----------|--------|
| ☐ | `DA_Vivian_KawaiiLimits_Hair` | 앞 · 옆 · 뒷머리, 리본 | 머리 구, 목 · 가슴 · 등 · 어깨 캡슐 |
| ☐ | `DA_Vivian_KawaiiLimits_Skirt` | 치마 | `Hips` · 허벅지 · 정강이 캡슐 |
| ☐ | `DA_Vivian_KawaiiLimits_Sleeve` | 소매, 스카프 · 끈 | 팔 · 몸통 캡슐 |

- `Skeleton` 칸에 `SKEL_Vivian_v001` 을 먼저 넣어야 본을 고를 수 있다. 위치 · 크기는 정리한 `PHY_Vivian_v001` 의 값을 보고 맞춘다.
- Kawaii 노드에는 `Physics Asset For Limits` 칸도 있다. 지정하면 그 에셋의 **몸체를 모두** 가져오고 고를 수 없어서 쓰지 않는다. 처음에 빨리 확인하는 용도로는 괜찮다.

**완료 조건** — Physics Asset 에디터에서 dyn 몸체 0개, 몸 몸체 전부 Kinematic. `Limits` 3개가 저장됨.

### F2. Post Process 애님 블푸 연결 — 빈 상태로 먼저 (1시간) ☐

| ☐ | 작업 | 메모 |
|---|------|------|
| ☐ | 생성 — 콘텐츠 브라우저 `000010_Vivian/Blueprint/` 우클릭 → Animation → Animation Blueprint, 스켈레톤 `SKEL_Vivian_v001`, 이름 **`ABP_Vivian_PostProcess`** | 경로 규칙 트리에 이 줄을 더한다 |
| ☐ | AnimGraph: **`Input Pose` → `Output Pose`** 만 연결 (아직 아무것도 안 함) | Post Process 애님 블푸는 `Input Pose` 로 메인 애님 블푸의 결과를 받는다 (005087 3.1 — "나를 부른 쪽이 준 포즈") |
| ☐ | 변수 `bEnablePhysics` (Bool, 기본 true) | 5장 위험 8 |
| ☐ | 컴파일 · 저장 | |
| ☐ | `SK_Vivian_v001` 열기 → Asset Details → **Post Process Anim Blueprint** = `ABP_Vivian_PostProcess` → 저장 | `BP_Vivian` 이 아니라 **메시 에셋**에 지정한다 |
| ☐ | `LVL_JUN_AnimTest` 에서 Play — 걷기 · 뛰기 · 점프 · 공격이 **연결 전과 똑같은지** | 빈 블푸가 포즈를 그대로 통과시키는지 확인. 여기서 A 포즈가 나오면 `Input Pose` 연결이 빠진 것 |

**완료 조건** — 연결 전과 화면이 같다. 이 상태를 기준으로 F2.5 부터 하나씩 더한다.

### F2.5. 부착 — Control Rig 컨스트레인트 (반나절) ☐

몸의 정해진 자리에 붙어 있어야 하는 본을 Control Rig 의 Constraint 노드로 붙인다. 마야에서 확인한 컨스트레인트를 `A00260_ConstraintConverter` 로 옮긴다.

```
Input Pose → Control Rig (CR_Vivian_Attach) → Output Pose      ← F3 부터 Kawaii 는 이 노드 뒤에 붙인다
```

**자리를 이렇게 정한 이유**

| 질문 | 답 |
|------|----|
| 왜 피직스보다 앞인가 | Kawaii 는 체인의 뿌리 본 위치를 **들어온 포즈에서** 가져온다. 뿌리가 먼저 붙어야 그 자리에서 흔들린다. `Rigid Body` 노드의 `Kinematic` 몸체도 들어온 포즈를 따른다 |
| 왜 `ABP_Vivian_Layers` 가 아닌가 | 지금은 레이어 뒤에 `Inertialization` 이 있어 전이할 때 붙여 둔 본이 다시 밀릴 수 있다. 레이어는 플레이할 때만 돌아서 미리보기 · 시퀀서에서는 부착물이 떨어져 보인다 |
| 왜 `CR_Vivian_FootIK` 에 넣지 않나 | 발 IK 는 메인 그래프에서 돌고 껐다 켤 수 있다. 부착은 항상 켜져 있어야 한다 |

| ☐ | 작업 | 메모 |
|---|------|------|
| ☐ | 붙일 본 목록을 정한다 — **여러 본을 비율로 따라야 하는 것만** | 본 하나만 따라가면 스켈레톤에서 그 본의 자식인 것으로 충분하다. 체인이면 **뿌리 본에만** 건다. 중간 본은 뒤의 Kawaii 가 덮어쓴다 |
| ☐ | 마야 — **바인드 포즈에서** 컨스트레인트를 걸고 몸을 돌려 확인 | 언리얼의 `Maintain Offset` 은 레퍼런스 포즈에서의 상대 위치로 계산한다. 다른 자세에서 걸면 붙는 자리가 달라진다 |
| ☐ | `000010_Vivian/Rig/CR_Vivian_Attach` 생성, `SK_Vivian_v001` 의 본 계층을 가져온다 | |
| ☐ | ConstraintConverter — `Constraint Type` : `Parent`<br>`Filter` : Translate X · Y · Z 와 **Rotate X · Y · Z**<br>`Maintain Offset` : ✅<br>`Interpolation Type` : `Shortest` | `Filter` 의 기본값은 Translate 뿐이다. 위치만 따라야 하는 부착물은 나눠서 따로 변환한다 |
| ☐ | **하나만 먼저** Control Rig 그래프에 붙여 넣고 `Forwards Solve` 에 잇는다 → 본 이름 · 웨이트가 맞는지 확인한 뒤 나머지 | 이 툴의 문서에는 붙여넣기를 확인한 언리얼 버전이 없다. **5.8 에서 되는지부터** 본다. 안 되면 노드를 손으로 만든다 |
| ☐ | `ABP_Vivian_PostProcess` 의 `Input Pose` 바로 뒤에 Control Rig 노드 → `Control Rig Class` : `CR_Vivian_Attach` | **`bEnablePhysics` 에 연결하지 않는다.** 피직스를 꺼도 부착물은 붙어 있어야 한다 |

**피직스 뒤에도 필요한 경우**

- **흔들리는 본에 매달린 부착물** — 붙을 대상이 피직스 뒤에 정해진다. 그 부착물용 Control Rig 만 피직스 뒤에 하나 더 둔다.
- **양 끝이 붙은 끈을 Kawaii 로 흔들 때** — 흔들린 뒤 끝이 떨어진다. 끝 본만 다시 붙이면 마지막 마디가 늘어나므로, F5 의 `Rigid Body` 를 쓰거나 피직스 뒤에서 Full Body IK 로 맞춘다 (`JUN_Study` 006025 의 4.6).

**완료 조건** — 걷기 · 뛰기 · 공격과 애니메이션 에디터 미리보기에서 부착 본이 몸의 제자리에 붙어 있다. 붙일 본이 없으면 이 단계를 건너뛴다.

> 노드 순서와 `Maintain Offset` 은 UE 5.8 의 `RigUnit_TransformConstraint` 와 Kawaii Physics 1.22.1 소스로 확인했다. 에디터에서 실행해 보지는 않았다 (2026-12-22).

### F3. 헤어 · 리본 (1일) ☐

| ☐ | 작업 |
|---|------|
| ☐ | KWI creator Tab 1, `Single Node` — 앞머리(3) · 옆머리(2) · 뒷머리(2) · 머리끈 · 리본(13)을 **그룹마다 한 번씩** 넣어 노드 4개의 텍스트 생성 → `ABP_Vivian_PostProcess` AnimGraph 에 붙여 넣기 |
| ☐ | 세팅 변수 `KPS_Hair_Front` · `KPS_Hair_Side` · `KPS_Hair_Back` · `KPS_Ribbon` 생성, 노드에 연결 |
| ☐ | 충돌 — 네 노드의 `Limits Data Asset` 에 `DA_Vivian_KawaiiLimits_Hair` |
| ☐ | `Teleport Rotation Threshold` 를 10 → **30** (모든 Kawaii 노드. F4 · F5 도 같다) — 아래 설명 |
| ☐ | 모든 노드 Alpha ← `bEnablePhysics` (Bool → Float 변환 또는 노드의 Bool Alpha 모드) |
| ☐ | 튜닝 순서: **Idle → 걷기 → 뛰기 → 급정지 → 점프 · 착지 → 공격 1타** (뒤로 갈수록 입력이 거칠다) |

**`Teleport Rotation Threshold` 를 올리는 이유** — 한 프레임에 이 각도보다 많이 돌면 순간이동으로 보고 그 회전을 흔들림에 넣지 않는다. `BP_Vivian` 은 초당 500도로 도므로 기본값 10 은 **50fps 아래**에서 넘고, 그러면 방향을 틀 때 머리 · 치마가 안 쏠린다. 30 이면 약 17fps 까지 괜찮다.

**튜닝 시점** — 여기서는 뚫림과 튐만 잡고, 급정지의 쏠림은 [A000070-plan](A000070_stop_transition_foot_lock_plan.md) **P1(정지 거리)을 정한 뒤** 맞춘다. 지금은 뛰다가 0.11초 만에 서서 쏠림이 과하게 나온다. 감속이 바뀌면 다시 해야 한다.

**완료 조건** — 6가지 동작에서 머리카락이 머리 · 얼굴을 뚫지 않고, 급정지에서 앞으로 쏠렸다 돌아온다. 화면 녹화 1개(전 · 후 비교의 "후").

### F4. 치마 (1~2일) ☐

| ☐ | 작업 |
|---|------|
| ☐ | **노드 하나에 15줄** — KWI creator `Single Node`. `Root Bone` 1개 + `Additional Root Bones` 14개, 세팅 `KPS_Skirt`. 줄마다 노드를 나누면 다음 줄의 구속이 걸리지 않는다 |
| ☐ | **Bone Constraints** — KWI creator Tab 2 로 같은 높이의 이웃 본끼리(줄 k ↔ 줄 k+1) 거리 구속 데이터 생성, **줄 15 ↔ 줄 1 도 연결**(원형을 닫는다). `000010_Vivian/Physics/DA_Vivian_KawaiiConstraints_Skirt` 에 붙여 넣고 노드의 `Bone Constraints Data Asset` 에 지정 |
| ☐ | 다리 충돌 — `Limits Data Asset` 에 `DA_Vivian_KawaiiLimits_Skirt` |
| ☐ | 확인: 걷기 · 뛰기에서 앞 줄이 허벅지를 넘어가지 않는가, 줄 사이가 벌어지지 않는가, 점프 상승 중 치마가 뒤집히지 않는가 |
| ☐ | (비교) Constraints 끄고 같은 동작 녹화 — 가로 구속의 값어치를 그림으로 남긴다 |

**완료 조건** — 정면 · 측면 카메라에서 걷기 · 뛰기 때 다리 관통이 보이지 않는다. Constraints 켬 / 끔 녹화 2개.

### F5. 소매 · 스카프 · 끈 (반나절) ☐

| ☐ | 작업 |
|---|------|
| ☐ | 소매 12 체인을 노드 하나로 — `KPS_Sleeve`, `DA_Vivian_KawaiiLimits_Sleeve` |
| ☐ | 스카프 · 끈 · 테이프 — F0 에서 "한쪽 끝 고정" 으로 판정된 것만 `KPS_Accessory` |
| ☐ | 공격 1타에서 소매가 늘어나 보이지 않는가 |

**(필요할 때만) 양 끝이 붙은 끈 — `Rigid Body` 노드**

F0 에서 양 끝 고정으로 나온 `strap_*` · `chestTape_*` 이 있고, 흔들림이 꼭 필요할 때만 한다. 없으면 이 노드는 넣지 않는다.

| ☐ | 작업 | 이유 |
|---|------|------|
| ☐ | `000010_Vivian/Physics/PHY_Vivian_RigidBody` 생성 — 끈의 **양 끝 몸체는 `Kinematic`**, 가운데는 `Simulated`. 끝 몸체와 이웃 사이의 구속을 직접 만든다 | 이 노드는 `Simulated` 몸체만 흔든다. F1 뒤의 `PHY_Vivian_v001` 에는 흔들 몸체가 없다 |
| ☐ | 노드의 `Override Physics Asset` 에 지정 | 비워 두면 메시의 `PHY_Vivian_v001` 을 쓴다 |
| ☐ | `Sim Space Settings` → `World Alpha` 를 0.3 쯤에서 시작해 올린다 | 기본값 0 이면 컴포넌트 공간에서 돌아 **캐릭터가 이동해도 관성이 전달되지 않는다.** 0.3 은 시험할 시작값 |
| ☐ | Alpha ← `bEnablePhysics` | Kawaii 와 같은 스위치 |

**완료 조건** — 6장 그룹표에서 "제외" 가 아닌 체인이 전부 흔들린다.

### F6. 앰비언트 오버레이 (1~2일) ☐

**F6-1. 마야 제작 — `AS_Vivian_Ambient_Idle_Add`**

| ☐ | 규칙 | 이유 |
|---|------|------|
| ☐ | 시작 자세 = 바인드 포즈(A 포즈). **dyn 본에만 키**, 몸 본 · 루트 · `Hips` 에는 키 없음 | 4.4 — 차이 0 을 구조로 보장 |
| ☐ | 제작 도구 = `A00390_WindTool_V03` — 헤어는 Chain Wave Lite, 치마 · 리본은 Sine (그룹마다 위상을 밀어서) | 이미 있는 툴. 결과를 키로 굽는다 |
| ☐ | **이음매 없는 루프** — 클립 길이를 모든 드라이버 `windPeriod` 의 **공배수**로 잡는다 (예 30 fps, 주기 60 · 90 프레임 → 클립 180 프레임 = 6초) | 주기가 클립 길이를 나누지 못하면 마지막 프레임 → 첫 프레임에서 위상이 끊긴다. `windSpeed` 에 키를 걸지 않는다(상수 속도) |
| ☐ | 길이는 Idle 의 정수배 · 약수가 아니게 (4.3) | |
| ☐ | 진폭은 **작게** — 이후 피직스가 그 위에 반응을 더한다 | 앰비언트가 크면 피직스의 관성이 묻힌다 |
| ☐ | 30 fps, 0 프레임 시작, FBX 이름 = 에셋 이름 (A000010-plan P2 공통 규칙) | |

**F6-2. 임포트 · 설정**

| ☐ | 작업 |
|---|------|
| ☐ | 임포트 위치 `000010_Vivian/Animation/Ambient/` (새 폴더 — 경로 규칙 트리에 더한다), 스켈레톤 `SKEL_Vivian_v001` |
| ☐ | 애셋 디테일 → **Additive Settings** — Additive Anim Type = `Local Space`, Base Pose Type = `Skeleton Reference Pose` |
| ☐ | 시퀀스 에디터에서 재생 — **몸이 A 포즈에서 한 치도 움직이지 않고** dyn 본만 움직이는지 (additive 미리보기는 레퍼런스 포즈 위에 더해 보여 준다) |

**F6-3. 템플릿 `ABP_Template_Humanoid`** (4.3 그래프)

| ☐ | 작업 | 메모 |
|---|------|------|
| ☐ | 변수 `Anim_IdleAmbient` (Anim Sequence, 범주 `AnimSet`, 기본값 없음) | **구체 에셋을 넣지 않는다** — 템플릿 완료 조건 유지 |
| ☐ | 변수 `IdleAmbientAlpha` (Float, 기본 1.0, 범주 `AnimSet`) · `bHasIdleAmbient` (Bool, 범주 `State`) | |
| ☐ | Event Graph: `Event Blueprint Initialize Animation` → `Is Valid(Anim_IdleAmbient)` → `Set bHasIdleAmbient` | 한 번만 계산 (게임 스레드) |
| ☐ | `LocomotionSM` → `Idle` 상태 열기 → Sequence Player 하나 더(`Anim_IdleAmbient` 바인딩, Loop ✅) → `Apply Additive` 의 Additive 핀 | 기존 Idle 플레이어는 Base 핀 |
| ☐ | `Apply Additive` 디테일: Alpha Input Type = **Bool** → `bAlphaBoolEnabled` 를 `bHasIdleAmbient` 에 바인딩. 세기는 `IdleAmbientAlpha` (Bool 모드에서 세기 조절이 안 되면 Float 모드로 두고 Alpha = `bHasIdleAmbient ? IdleAmbientAlpha : 0` 을 Thread Safe Update 에서 계산) | 이 칸은 5.8 에서 눌러 보고 어느 쪽인지 적는다 |
| ☐ | 컴파일 경고 0 · **Reference Viewer 에 `Vivian` 0개** · 저장 | A000010-plan P3-4 완료 조건 그대로 |
| ☐ | (확인) `ABP_Vivian` 에 아무것도 안 넣은 상태로 Play — Idle 이 **전과 똑같은지** | 5장 위험 5. 빈 칸 가드가 동작하는지 |

**F6-4. 자식 `ABP_Vivian`**

| ☐ | 작업 |
|---|------|
| ☐ | Class Defaults → `AnimSet` 범주 → **`Anim_IdleAmbient` 변수 칸**에 `AS_Vivian_Ambient_Idle_Add` (Asset Override Editor 가 아니라 변수 칸 — B000060-review 교훈) · 저장 |
| ☐ | 값 확인 — Class Defaults 에 이름이 보이는지 한 번 더 본다 |

**완료 조건** — Idle 에서 몸은 Idle 애니메이션 그대로, 머리 · 치마 끝만 바람에 날린다. Idle ↔ Move 전환에서 앰비언트가 부드럽게 들어오고 나간다. 앰비언트 칸을 비우면 Idle 이 원래대로.

### F7. 안정성 · 최종 확인 (반나절) ☐

| ☐ | 상황 | 볼 것 |
|---|------|-------|
| ☐ | 레벨 시작 첫 프레임 | 체인이 튀지 않는다 (5장 위험 6) |
| ☐ | 뛰기 → 급정지 · 급회전 | 머리 · 치마가 쏠렸다 돌아온다. 늘어나 보이지 않는다 |
| ☐ | 점프 → 낙하 → 착지 | 착지 순간 치마가 다리를 뚫지 않는다 |
| ☐ | Idle 에서 공격 1타 | 공격 몽타주(전신 Slot)가 Idle 상태를 덮는 동안 앰비언트가 사라지고 피직스만 남는다 — **정상 동작** (몽타주가 dyn 본까지 덮으므로) |
| ☐ | Idle 10초 이상 | 앰비언트 이음매가 보이지 않는다. 피직스가 앰비언트를 과하게 깎지 않는다 (5장 위험 4) |
| ☐ | `bEnablePhysics` = false | 애니메이션 미리보기용 스위치 동작 |
| ☐ | `stat anim` 으로 프레임 비용 | 피직스 노드 7개의 비용을 기록만 해 둔다 (지금은 캐릭터 1명) |
| ☐ | **빌드** — [B000010-plan](B000010_windows_packaging_build_plan.md) K3 ~ K4 다시 | 플러그인 · Post Process 애님 블푸가 빌드에 들어가는지 |

**완료 조건** — 위 표 전부 통과, 전 · 후 비교 녹화(F2 직후의 "피직스 없음" vs 지금).

### F8. (선택) 비교 과제 ☐

공부 노트의 결론을 이 아바타에서 눈으로 확인하는 실험이다. 각 실험은 **녹화 2개 + 한 줄 결론**으로 끝낸다.

| 실험 | 비교 | 확인할 공부 노트 |
|------|------|------------------|
| 앰비언트 **앞 vs 뒤** | 지금(앰비언트 → 피직스) vs 피직스 뒤에 앰비언트 더하기(앰비언트 alpha 를 메인 블푸에서 애님 커브로 넘겨 Post Process 에서 `Apply Additive`) | 006075 4.4 "상태는 파라미터로 넘긴다" |
| 앰비언트 vs 절차적 바람 | 손으로 만든 루프 vs `Wind Directional Source` + Kawaii 바람 옵션 | — (4.1 D 안) |
| 뒷머리 Kawaii vs Rigid Body(Physics Asset) | 같은 동작에서 진자감 · 비용 | 006000 5장 5축 |
| 치마 Kawaii + Constraints vs `ControlRigPhysics` | 5.8 Experimental 경량 솔버 | 006075 5.3 |

---

## 8. 다음 아바타

- 템플릿 변경(`Anim_IdleAmbient` · `IdleAmbientAlpha` · `bHasIdleAmbient`)은 **모든 아바타에 공통**이다. 앰비언트가 없는 아바타는 칸을 비워 두면 꺼진다.
- 피직스는 **아바타마다 `ABP_<Avatar>_PostProcess`** — 본 이름이 다르므로 공유하지 않는다. 세팅 변수(`KPS_*`)의 값은 시작점으로 복사해 갈 수 있다.
- 체크리스트: 3장 그룹표 → F1 → F2 → 그룹별 노드 → F6 앰비언트.

---

## 9. 이후 확장 (이 계획서 범위 밖)

1. **돌풍(gust) 몽타주** — 사용자 제안의 Slot 이 제자리를 찾는 곳. `AmbientGroup.Ambient` 슬롯(그룹을 따로)을 템플릿의 Slot 뒤에 두고, additive 몽타주로 "한 번 세게 불고 끝" 을 이벤트에서 재생한다. 상시 루프(F6)와 겹쳐도 된다.
2. **상태별 피직스 세기** — 애니메이션에 애님 커브(예 `Phys_Hair_Alpha`)를 심고 Post Process 쪽 노드 Alpha 에 연결 (006075 4.4 표). 공격 중에만 머리카락을 더 크게 등.
3. **걷는 중 앰비언트** — 4.1 C 안으로 옮겨 Move 에서 약하게 유지.
4. **치마를 천 시뮬로** — Chaos Cloth(메시 기반). 본 기반 치마로 부족할 때만.
5. **LOD** — 노드의 LOD Threshold, 하위 LOD 에서 dyn 본 제거 (006075 5.2). 캐릭터가 여럿이 될 때.
6. **계약 검증에 추가** — 자식 애님 블푸 칸 검사([A000010-plan](A000010_template_anim_blueprint_plan.md) 6장 5번)에 "`Anim_IdleAmbient` 가 additive 인가" 를 넣는다.

---

## 10. 참고 문서

| 문서 | 이 계획에서 쓴 곳 |
|------|------------------|
| `JUN_Study/Graphics/006000` 본 피직스 3종 원리 | 6장 솔버 선택, F8 |
| `006012` SPCR Joint Dynamics | 결정 ② 치마의 가로 연결 |
| `006025` 양 끝 고정 체인 | 3장 · 6장 끈 · 스트랩 판정 |
| `006050` Kawaii 프로덕션 사례 | 라이브 + 하이브리드 근거 |
| `JUN_Study/PortFolio/Intro/001325` ConstraintConverter 소개 | F2.5 마야 컨스트레인트 → Control Rig 노드 |
| `006075` 라이브 vs 베이크 파이프라인 | 결정 ① · ⑥, 9장 |
| `005050` 시퀀서 additive 누적 | 4.3 "애님 그래프에서는 평균되지 않는다" |
| `005087` Input Pose vs Slot | F2 `Input Pose`, 4.2 Slot 동작 |
| `005100` ALS | 1장 "Overlay" 용어 |
| `Maya_Python/JUN_All/docs/A00080_KWI_creator_V03.md` | F3 ~ F5 노드 · Constraints 생성 |
| `Maya_Python/JUN_All/docs/A00390_WindTool_V03.md` (· `_V02`) | F6-1 앰비언트 제작, `windPeriod` |
| `Maya_Python/JUN_All/docs/A00410_SecondaryMotion.md` | (참고) Kawaii 와 같은 파라미터 이름 — 마야 미리보기용 |
