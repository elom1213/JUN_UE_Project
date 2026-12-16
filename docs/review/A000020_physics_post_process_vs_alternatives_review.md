---
id: A000020-review
title: 피직스를 Post Process 애님 블푸 없이 할 수 있나 · ABP_Vivian 출력을 Post Process 가 받는가
type: review
status: 완료
created: 2026-12-16
updated: 2026-12-16
tags: [unreal, physics, post-process-anim-blueprint, linked-anim-layer, kawaii-physics, evaluation-order, review]
---

# A000020 — 피직스를 Post Process 애님 블푸 없이 할 수 있나 · `ABP_Vivian` 출력을 Post Process 가 받는가

> **상태** 완료 (질문 2개 답변) · **생성** 2026-12-16 · **엔진** UE 5.8.4
> **대상 계획서** [A000040-plan](../plan/A000040_vivian_physics_ambient_overlay_plan.md) 결정 ① (피직스는 Post Process 애님 블푸에) · F2
> **관련 계획서** [A000010-plan](../plan/A000010_template_anim_blueprint_plan.md) (템플릿 · 자식 구조) · [A000020-plan](../plan/A000020_foot_ik_control_rig_plan.md) (`ALI_Humanoid_Layers` · `LL_SkeletalControls`)

---

## 0. 질문 (원문)

> A000040_vivian_physics_ambient_overlay_plan 를 읽어. 너는 Post Process 를 통해 피직스 세팅을 하라고 제안을 했는데 궁금한 점이 생겼어.
> 만약에 Post Process 를 안쓰고 같은 피직스 세팅을 할 수 있는지 알려줘.
> 또 플레이시 ABP_Vivian.uasset 이 작동한 뒤에 해당 애님블푸가 출력하는 애니를 Post Process 가 받아서 처리하는 건지 궁금해.
> 내 질문과 네 피드백을 문서로 정리해

## 1. 결론

| 질문 | 답 |
|------|----|
| **Post Process 없이 같은 피직스를 할 수 있나** | **할 수 있다.** 플레이 화면에서 같은 결과를 내는 길은 **Linked Anim Layer**(`ALI_Humanoid_Layers` 에 피직스 레이어를 더하고 `ABP_Vivian_Layers` 가 구현)다. 다만 **`ABP_Vivian` 에 직접 넣는 길은 없다** — 자식 애님 블푸는 그래프를 편집할 수 없고, 템플릿은 스켈레톤이 없어 Kawaii 노드에 본을 지정할 수 없다. Post Process 를 권한 이유는 "그것만 된다" 가 아니라 **템플릿을 건드리지 않고, 게임 밖(미리보기 · 시퀀서)에서도 똑같이 돈다**는 점이다(3장) |
| **`ABP_Vivian` 이 끝난 뒤 그 출력을 Post Process 가 받나** | **그렇다.** 매 프레임 메인 애님 인스턴스(= `ABP_Vivian`, 실제로 도는 그래프는 상속받은 템플릿 그래프)를 먼저 평가하고, 그 결과 포즈 · 커브 · 어트리뷰트를 Post Process 인스턴스의 `Input Pose` 노드에 복사한 뒤 Post Process 를 평가한다. 그 결과가 최종 포즈다. 엔진 소스로 확인했다(2장) |

**계획서는 바꾸지 않는다.** 결정 ① 은 그대로 두고, 레이어 방식은 "이런 조건이면 그쪽" 으로 3.3 에 적었다.

---

## 2. 질문 2 — 한 프레임의 순서 (먼저 답한다. 질문 1 의 판단이 이 순서에 기대므로)

### 2.1 흐름

```
BP_Vivian 의 Mesh (SkeletalMeshComponent, 메시 = SK_Vivian_v001)
│
│  ① Update — 변수 계산 (게임 스레드 → 워커 스레드)
│     메인 인스턴스 ABP_Vivian  : Event Graph · Thread Safe Update (GroundSpeed, bShouldMove …)
│        └ (있으면) 링크된 레이어 인스턴스 ABP_Vivian_Layers
│     Post Process 인스턴스 ABP_Vivian_PostProcess : 자기 Update
│
│  ② Evaluate — 포즈 계산 (워커 스레드)
│     메인 ABP_Vivian 의 AnimGraph
│        LocomotionSM(Idle + 앰비언트) → Slot(공격 몽타주) → [LL_SkeletalControls: Foot IK] → Inertialization → Output Pose
│                                                                                                     │
│                                       포즈 · 커브 · 어트리뷰트를 그대로 복사 ◀─────────────────────────┘
│                                                         ▼
│     Post Process ABP_Vivian_PostProcess 의 AnimGraph
│        Input Pose → Kawaii(치마) → Kawaii(머리) → … → Output Pose
│                                                         │
│  ③ 마무리 — 로컬 → 컴포넌트 공간 변환 ◀───────────────────┘   ← 이게 화면에 쓰이는 최종 포즈
│
▼  ④ 그다음에 물리(Physics Asset 몸체 갱신 · 래그돌 · Chaos Cloth) → 스키닝 → 렌더
```

- **`ABP_Vivian` 이 "작동한다" 는 말의 정확한 뜻** — `ABP_Vivian` 은 그래프가 0개인 자식이다. 플레이 때 도는 것은 **`ABP_Template_Humanoid` 의 그래프**이고, 칸(`AnimSet` 변수)에 Vivian 의 애니메이션이 들어 있을 뿐이다. 그래서 Post Process 가 받는 것은 "템플릿 그래프가 Vivian 데이터로 만든 포즈" 다.
- **Foot IK(A000020) 다음에 피직스** — Foot IK 는 메인 그래프 안의 레이어라 ②의 앞쪽에서 끝난다. 피직스는 발 · 골반이 바닥에 맞춰진 뒤의 포즈를 흔든다. 두 계획서가 서로를 고치지 않는다는 A000040-plan 0장의 말이 여기서 나온다.
- **"물리 이전"** — Epic 문서의 *"run before Physics, but after the Main Anim Instance"* 가 ③ 과 ④ 사이를 말한다. Post Process 애님 블푸 안의 Kawaii 는 애님 그래프 노드라 ② 안에서 돈다. Physics Asset 을 컴포넌트 수준에서 시뮬(래그돌)하는 물리는 ④ 이고, 그쪽이 더 나중이다.

### 2.2 근거 — 엔진 소스 (`SkeletalMeshComponent.cpp`)

이 PC 에 설치된 **UE 5.7** 소스를 읽었다(5.8 설치본 경로는 레지스트리에 없어 열지 못했다. 이 경로는 여러 버전 동안 구조가 같았던 부분이라 5.8 도 같다고 보지만, 직접 확인한 것은 5.7 이다).

| 소스 | 하는 일 |
|------|---------|
| `PerformAnimationProcessing` | `InAnimInstance->ParallelUpdateAnimation()` (메인) → `PostProcessAnimInstance->ParallelUpdateAnimation()` 순서로 Update. 이어서 `EvaluateAnimation(…, InAnimInstance, …, EvaluatedPose, …)` 로 **메인을 평가**하고, 바로 다음 줄에서 `EvaluatePostProcessMeshInstance(…, EvaluatedPose, …)` 를 부른다 |
| `EvaluatePostProcessMeshInstance` | Post Process 인스턴스의 `Input Pose` 노드(`FAnimNode_LinkedInputPose`)에 `CachedInputPose.CopyBonesFrom(InOutPose)` · `CachedInputCurve.CopyFrom(OutCurve)` · `CachedAttributes.CopyFrom(OutAttributes)` — **메인의 결과를 통째로 복사**한 뒤 Post Process 를 평가. 메인 결과가 없으면 레퍼런스 포즈를 넣는다 |
| `TickAnimInstances` | 게임 스레드 Update 도 같은 순서 — 링크된 레이어 → `AnimScriptInstance->UpdateAnimation` → `PostProcessAnimInstance->UpdateAnimation` |
| 커브 마무리 | `PostProcessAnimInstance->CopyCurveValues(*AnimScriptInstance)` — 메인의 커브 값을 Post Process 에도 복사한다. **Post Process 안에서 `Get Curve Value` 로 메인이 낸 커브를 읽을 수 있다**(A000040-plan F8 "커브로 넘기기" 의 근거) |
| 인스턴스 생성 | Post Process 클래스의 스켈레톤이 메시의 스켈레톤과 **다르면 인스턴스를 만들지 않는다** → `ABP_Vivian_PostProcess` 는 반드시 `SKEL_Vivian_v001` 로 만든다 |
| 끄는 조건 | 메시 에셋의 `Post Process Anim BP LOD Threshold`, 컴포넌트의 `Disable Post Process Blueprint`, 컴포넌트 단위 `Override Post Process Anim BP` 가 있다 |

### 2.3 이 순서에서 나오는 실무 결과

| 결과 | 왜 |
|------|----|
| 메인에서 무엇을 바꿔도(상태 추가 · 몽타주 · Foot IK) **피직스 셋업은 그대로** | Post Process 는 "마지막에 나온 포즈" 만 본다 |
| Post Process 는 메인의 **변수를 직접 못 읽는다** | 서로 다른 인스턴스다. 넘기는 길은 **커브**(위 표, 스레드 안전) 또는 게임 스레드에서 `Get Owning Component → Get Anim Instance → Cast` |
| 레퍼런스 포즈(A 포즈)로 나오면 **`Input Pose` 연결부터** 본다 | `Input Pose` 를 연결하지 않은 Post Process 는 메인 결과를 버리고 자기 그래프만 낸다 — A000040-plan F2 의 확인 줄 |
| `Reset Dynamics` 는 **양쪽에 다 전달된다** | 컴포넌트의 `ResetAnimInstanceDynamics` 가 메인 · 링크된 레이어 · Post Process 를 모두 부른다(소스 확인). 텔레포트 대응을 어디에 둬도 된다 |

---

## 3. 질문 1 — Post Process 없이 할 수 있는 길

### 3.1 후보

| 길 | 가능? | 어떻게 | 판단 |
|----|-------|--------|------|
| **a. `ABP_Vivian` 에 Kawaii 노드를 직접** | ✗ | — | `ABP_Vivian` 은 템플릿의 **자식**이다. 자식 애님 블푸는 그래프를 상속만 하고 편집할 수 없다(A000010-plan P4 "그래프는 편집하지 않는다") |
| **b. 템플릿 `ABP_Template_Humanoid` 에** | ✗ (사실상) | — | 템플릿은 스켈레톤이 없다. Kawaii 노드의 Root Bone · 충돌 본을 고를 목록이 없다. 되더라도 Vivian 의 본 이름이 템플릿에 들어가 **"Common 에서 아바타로 가는 참조 0개"** 규칙(경로 규칙 2장)이 깨진다 |
| **c. Linked Anim Layer** | ✅ **추천 대안** | `ALI_Humanoid_Layers` 에 `LL_Physics`(입력 포즈 1개 → 포즈 1개) 추가 → 템플릿이 기본 구현(그대로 통과)을 갖고 AnimGraph 끝에 노드 하나 → `ABP_Vivian_Layers`(스켈레톤 있음)의 `LL_Physics` 안에 Kawaii 노드들 | 플레이 화면에서는 Post Process 와 **같은 결과**. 구조도 이미 A000020-plan 이 같은 방식으로 Foot IK 를 넣는다 |
| d. Physics Asset 을 컴포넌트에서 직접 시뮬 | △ | `PHY_` 의 dyn 몸체를 Simulated 로 → BP 에서 `Set All Bodies Below Simulate Physics` + Physics Blend Weight | 애님 그래프 노드가 하나도 없다. 대신 월드 물리라 비싸고 튀기 쉽고 아트 컨트롤이 약하다(006000 7장). 치마 15줄 × 11본에 쓰기는 무겁다. 계획서 F1 은 dyn 몸체를 **지운다** — 이 길과 반대 방향 |
| e. 메시를 나눈다 (헤어 · 치마를 별도 스켈레탈 메시로) | △ | 자식 메시마다 자기 애님 블푸(Copy Pose From Mesh + Kawaii) | 모듈형 아바타의 표준 방식(`JUN_Study` 005087 의 사례). Vivian 은 **메시가 하나**라 해당하지 않는다. 의상 교체를 시작하면 다시 볼 길 |

### 3.2 c(레이어) vs Post Process — 같은 노드, 다른 자리

| 축 | Post Process (`ABP_Vivian_PostProcess`) | Linked Anim Layer (`LL_Physics` in `ABP_Vivian_Layers`) |
|----|------------------------------------------|---------------------------------------------------------|
| 어디에 붙나 | **메시 에셋** (`SK_Vivian_v001`) | **캐릭터 BP** — `BP_Vivian` BeginPlay 에서 `Link Anim Class Layers` |
| 어디서 도나 | 그 메시가 쓰이는 **모든 곳** — 플레이, 애니메이션 에디터 미리보기, 시퀀서, 레벨에 그냥 놓은 메시 | 레이어를 **링크한 곳에서만** — 플레이(링크 후). 애니메이션 에디터 미리보기 · 시퀀서에서는 기본 구현(그대로 통과)이 돌아 흔들리지 않는다 |
| 템플릿 변경 | **없음** | ALI 에 레이어 1개, 템플릿 AnimGraph 에 노드 1개 (A000020 의 `LL_SkeletalControls` 와 같은 작업을 한 번 더) |
| 그래프 안의 위치 | 항상 **맨 끝** (메인이 다 끝난 뒤) | 템플릿이 노드를 둔 곳 — 원하면 Slot 앞에도 둘 수 있다(쓸 일은 드물다) |
| 메인 값 받기 | 커브 또는 게임 스레드 캐스트 (2.3) | 레이어 **입력 핀**으로 바로 (예 `PhysicsAlpha` · `bIsAttacking`) — 상태별 세기 조절이 더 쉽다 |
| 끄기 · 예산 | 메시 에셋 LOD 임계값 하나로 통째로 | 레이어 입력 Alpha · 노드별 LOD Threshold |
| 비용 | 애님 인스턴스 1개 추가 | 레이어 인스턴스 1개 추가 — 사실상 같다. 비용은 Kawaii 노드 수가 정한다 |
| 화면 결과 (플레이) | 같다 | 같다 |

### 3.3 그래서 어떤 조건이면 레이어를 고르나

Post Process 를 유지하는 이유(A000040-plan 결정 ①)는 셋이다.

1. **템플릿을 건드리지 않는다** — 템플릿은 P3 완료 조건을 막 통과했다. 바꿀 곳이 적을수록 다른 아바타에 영향이 없다.
2. **미리보기에서도 흔들린다** — 앰비언트 오버레이 · Kawaii 튜닝을 애니메이션 에디터에서 바로 본다. 레이어는 플레이를 눌러야만 보인다.
3. **피직스는 "마지막 후처리" 라는 성격과 자리가 맞는다** — 상태가 늘어도 셋업은 한 벌 (006075 5.1).

**레이어가 나은 경우**

| 조건 | 왜 |
|------|----|
| 상태별 세기 조절이 많아진다 (공격 중 머리카락 크게, 달리기에서 치마 약하게 …) | 입력 핀으로 바로 넘긴다. Post Process 에선 커브를 애니메이션마다 심어야 한다 |
| 피직스를 **몽타주보다 앞에** 두어야 하는 연출이 생긴다 | Post Process 는 항상 맨 끝이다 |
| 미리보기에서 흔들리는 것이 **오히려 방해**다 (애니메이터가 키만 보고 싶다) | 레이어는 플레이에서만 돈다. 다만 Post Process 도 A000040-plan 의 `bEnablePhysics` 스위치로 끌 수 있다 |

**바꿀 때의 비용** — Kawaii 노드들은 **같은 노드를 다른 그래프로 옮기는 것**이라 KWI creator 로 만든 노드 텍스트를 그대로 다시 붙여 넣으면 된다. 세팅 변수(`KPS_*`)도 그대로다. 처음 결정이 틀려도 되돌리기 싸다.

---

## 4. 계획서에 반영한 것

| 항목 | 반영 |
|------|------|
| [A000040-plan](../plan/A000040_vivian_physics_ambient_overlay_plan.md) 결정 ① | 바꾸지 않음. 결정 표 아래에 이 문서 링크 한 줄 |
| F2 의 "A 포즈가 나오면 `Input Pose` 연결이 빠진 것" | 2.2 의 소스 근거로 확인된 설명 — 그대로 |
| F8 "앰비언트 앞 vs 뒤" 의 커브 전달 | 2.2 의 `CopyCurveValues` 로 길이 있음을 확인 — 그대로 |

## 5. 확인하지 못한 것

- **UE 5.8 소스** — 5.7 소스로 확인했다(2.2).
- **자식 애님 블푸가 부모의 애님 레이어를 덮어쓸 수 있는지** — 된다면 c 안에서 `BP_Vivian` 의 `Link Anim Class Layers` 없이 `ABP_Vivian` 이 바로 레이어를 구현하는 더 짧은 길이 생긴다. 5.8 에디터에서 확인 전이라 3.1 에 넣지 않았다.
- 레이어 방식에서 애니메이션 에디터 미리보기가 **정말로** 흔들리지 않는지 — 기본 구현이 통과이므로 그렇게 동작할 것으로 보지만 눌러 보지 않았다.
