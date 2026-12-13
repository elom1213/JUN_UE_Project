# Unreal Engine Animation Blueprint --- State Alias 정리

> 주제: Animation Blueprint의 State Machine에서 사용하는 State Alias\
> 정리 범위: 오늘 나눈 State Alias 관련 질문과 답변

------------------------------------------------------------------------

## 1. 질문: State Alias의 사용 방법과 예시는?

### 답변

언리얼 애니메이션 블루프린트의 State Machine에서 사용하는 **State
Alias(상태 별칭)** 노드는 여러 상태(State)가 공통으로 사용하는
Transition 경로를 정리하는 기능이다.

쉽게 말하면, 여러 상태를 하나의 공통 출발점처럼 취급해 동일한 목적지로
향하는 전이 경로를 공유하도록 구성할 수 있다.

### 1.1 기본 개념

예를 들어 Idle과 Walk 상태에서 모두 Jump 상태로 전환할 수 있다고
가정한다.

Alias를 사용하지 않으면 각 상태에서 Jump로 향하는 Transition을 각각
구성해야 한다.

``` text
Idle ──> Jump
Walk ──> Jump
Run  ──> Jump
```

이처럼 여러 상태에서 동일한 전이 조건을 사용한다면 State Alias로 전이
구성을 정리할 수 있다.

``` text
Idle ──┐
Walk ──┼──> [Jump Sources] ──> Jump
Run  ──┘
```

위 도식의 상태에서 Alias로 향하는 화살표는 실제로 State 노드와 Alias
노드를 연결한 Transition 선을 뜻하지 않는다. 해당 상태들을 Alias의
`Aliased States` 설정에 등록했다는 개념을 설명하기 위한 표현이다.

### 1.2 State Alias 생성 방법

1.  Animation Blueprint의 AnimGraph에서 State Machine을 연다.
2.  State Machine 내부 빈 공간에서 마우스 우클릭한다.
3.  `Add State Alias`를 선택한다.
4.  생성된 Alias 노드의 이름을 지정한다.
5.  Alias 노드를 선택하고 Details 패널에서 설정한다.

### 1.3 Aliased States

`Aliased States`는 Alias에 포함할 State를 지정하는 설정이다.

예를 들어 Jump 진입을 공통으로 처리하고 싶다면 다음과 같이 등록할 수
있다.

  State       등록
  ----------- ---------------
  Idle        선택
  Walk        선택
  Run         선택
  Jump        선택하지 않음
  Fall Loop   선택하지 않음
  Land        선택하지 않음

등록된 상태들은 Alias에서 나가는 공통 Transition을 공유하는 출발 상태로
취급된다.

### 1.4 Global Alias

Global Alias를 활성화하면 현재 State Machine의 모든 State를 Alias에
포함하는 방식으로 사용할 수 있다. 앞선 설명에서는 새로 추가되는 State도
포함되는 것으로 소개했다.

모든 상태에서 공통으로 사용할 전이 경로를 만들 때 유용할 수 있지만,
원하지 않는 상태에서도 해당 전이가 가능해지지 않는지 주의해야 한다.

### 1.5 활용 예시: Locomotion에서 Jump로 전환

Idle, Walk, Run 상태에서 동일한 조건으로 Jump에 진입한다고 가정한다.

``` text
Idle ──┐
Walk ──┼──> [Jump Sources] ──> Jump
Run  ──┘
```

`Jump Sources`의 `Aliased States`에 Idle, Walk, Run을 등록하고 Alias에서
Jump로 향하는 Transition을 구성한다.

예시 Transition Rule:

``` text
bIsJumping == true
```

이렇게 하면 각 이동 상태에서 같은 Jump 진입 조건을 중복 구성하지 않고
공통 전이 경로로 관리할 수 있다.

### 1.6 활용 예시: Stop 상태 관리

Locomotion에서 이동 상태에 따라 Stop 애니메이션으로 전환하는 상황을
가정한다.

-   Idle
-   Walk
-   Run
-   Sprint
-   Stop_L
-   Stop_R

Walk, Run, Sprint에서 Stop으로 향하는 공통 전이를 구성하고 싶다면
`Stop Sources` Alias에 Walk, Run, Sprint를 등록할 수 있다.

``` text
Walk ──┐
Run  ──┼──> [Stop Sources] ──> Stop_L
Sprint ┘                    └─> Stop_R
```

예시 Stop_L 진입 조건:

``` text
bIsMoving == false
AND
bLastFootLeft == true
```

예시 Stop_R 진입 조건:

``` text
bIsMoving == false
AND
bLastFootLeft == false
```

이 예시는 Alias를 이용해 여러 이동 상태에서 공통 Stop 전이를 관리하는
개념을 보여준다.

### 1.7 State Alias 사용 시 기억할 점

  -----------------------------------------------------------------------
  항목                                설명
  ----------------------------------- -----------------------------------
  Transition 통합                     여러 State의 공통 전이 경로를
                                      정리한다.

  Transition Rule 공유                Alias에서 나가는 공통 전이 규칙을
                                      공유하도록 구성할 수 있다.

  개별 전이                           상태마다 조건이나 Blend 설정이
                                      달라야 한다면 개별 Transition을
                                      고려한다.

  Pose 생성                           Alias 자체가 애니메이션 Pose를
                                      생성하거나 재생하는 것은 아니다.
  -----------------------------------------------------------------------

State Alias는 State를 대체하거나 여러 State의 애니메이션을 합치는 기능이
아니다. State Machine의 전이 구성을 정리하는 기능이다.

------------------------------------------------------------------------

## 2. 질문: Alias에 상태를 등록한다는 것은 실제 연결선이 아니라 Details에서 체크한다는 의미인가?

### 답변

그렇다. 앞서 제시한 도식의 화살표는 실제로 State 노드와 State Alias
노드를 연결하는 Transition 선이 아니다.

Alias 노드의 Details 패널에서 `Aliased States` 항목을 통해 해당 상태들을
등록했다는 의미다.

예를 들어 `Stop Sources`에 Walk, Run, Sprint를 등록했다면 다음과 같이
이해하면 된다.

1.  `Stop Sources`의 Details에서 Walk, Run, Sprint를 선택한다.
2.  이 상태들이 Alias의 출발 상태로 취급된다.
3.  Alias에서 `Stop_L`, `Stop_R`로 향하는 Transition을 구성한다.
4.  각 Transition Rule을 설정한다.

개념적으로 표현하면 다음과 같다.

``` text
[Stop Sources]
Aliased States:
    - Walk
    - Run
    - Sprint

        ├──> Stop_L
        └──> Stop_R
```

즉, Walk, Run, Sprint에서 Alias로 향하는 실제 Transition을 각각 연결하는
방식이 아니다.

**중요:** Alias에 상태를 등록했다고 해서 그 상태들에서 Alias 노드로
향하는 실제 Transition 선이 생성되는 것은 아니다. Alias는 등록된
상태들을 출발 상태로 삼아 공통 Transition을 정의하는 기능이다.

------------------------------------------------------------------------

## 3. Stop Sources 예시를 다시 정리

사용자가 확인한 도식:

``` text
Idle ────┐
Walk ────┤
Run ─────┼──> [Stop Sources] ──> Stop_L
Sprint ──┘                   └──> Stop_R
```

이 도식의 정확한 의미는 다음과 같다.

-   `Stop Sources`의 `Aliased States`에 어떤 상태를 포함할지 설정한다.
-   예시에서 Stop 진입을 허용할 상태는 Walk, Run, Sprint다.
-   Idle은 Stop 전이가 필요하지 않다면 등록하지 않는다.
-   Alias에서 Stop_L 및 Stop_R로 향하는 Transition을 구성한다.
-   왼발/오른발 등 조건에 따라 각 Transition Rule을 작성한다.

도식은 개념 설명용이며, 실제 에디터에서 각 State와 Alias 사이에 선을
직접 연결하라는 뜻은 아니다.

------------------------------------------------------------------------

## 4. 핵심 요약

1.  State Alias는 여러 State에서 공통으로 사용하는 Transition 구성을
    정리하는 기능이다.
2.  Alias에 포함할 State는 Alias 노드의 Details 패널에 있는
    `Aliased States`에서 지정한다.
3.  State에서 Alias로 향하는 Transition 선을 각각 연결하는 방식이
    아니다.
4.  Alias에서 목적지 State로 향하는 Transition과 Rule을 구성한다.
5.  조건이나 Blend 설정이 상태마다 다르면 공통 Alias로 무리하게 묶지
    말고 개별 Transition을 유지하는 것이 좋다.

> 참고: 이 문서는 오늘 대화에서 설명한 개념과 예시를 정리한 학습 노트다.
> 실제 프로젝트에 적용할 때는 사용하는 Unreal Engine 버전의 State Alias
> Details 및 Transition 동작을 에디터에서 확인하는 것이 좋다.
