---
id: B000260-review
title: A000080-plan N4 피드백 2회차 — B000250 전부 반영 확인, 남은 것은 커브 압축 (N2)
type: review
status: 완료
created: 2026-12-27
updated: 2026-12-27
target: A000080-plan
phase: [N4, N2]
round: 2
tags: [unreal, animation-blueprint, start-transition, distance-matching, curve-compression, review, vivian]
---

# B000260 — A000080-plan N4 피드백 2회차 (B000250 반영 확인)

> **상태** 완료 (① 반영 확인 — 2026-12-27)
> **대상** [A000080-plan](../plan/A000080_neutral_start_stop_turn_plan.md) N4 · N2 · **작업** 사용자, 에디터 · **피드백** 2026-12-27
> **이전 회차** [B000250-review](B000250_neutral_start_n4_r1.md) — 전부 반영, 완료

---

## 0. 요청

> B000250_neutral_start_n4_r1 대로 작업을 진행했어. 확인하고 빼먹은게 있는지 확인해

## 1. 진단

**B000250 의 ① ~ ⑥ 은 빠짐없이 들어갔고, 뛰기 출발 클립이 제대로 나온다.**
대신 B000250 에서 내가 짚지 못한 것이 하나 있다. N2 의 **커브 압축 설정**이 빠져 있다. 에디터에서는 티가 안 나고, **패키징한 게임에서** 출발 · 멈춤의 거리 맞추기가 깨진다.

### 1.1 PIE 기록

| 해 본 것 | 결과 |
|----------|------|
| 뛰기 출발 (505) 4회 | `Start` 에 약 **0.70초**. `bStartIsRun` true. 나갈 때 몸 298cm · 클립 291cm |
| 걷기 출발 (202) 2회 | 약 0.90초. 나갈 때 몸 175cm · 클립 171cm (고치기 전에는 81cm 차이) |
| 출발 도중 점프 | `Start` 의 클립이 끊기고 점프로 넘어간다 (③) |
| 걷기로 출발하고 0.3초 뒤 `Shift` | 바로 `Move` 로 간다. 의도한 동작이다 |
| 뛰기로 톡 치듯 누르고 뗌 | `Stop` 으로 넘어간다 (④) |
| 떼고 0.25초 뒤 다시 누름 | 속도가 300 남아 있어 `Move` 로 바로 간다. 의도한 동작이다 |

`missing a distance curve` 경고는 고친 뒤로 한 번도 나오지 않았다.

### 1.2 커브 압축 — 왜 문제인가

**커브 압축 설정** 은 클립 안의 커브를 어떤 형식으로 줄여 담을지 정하는 에셋이다. 출발 · 멈춤 클립 6개가 모두 엔진 기본값인 `ACLAnimCurveCompressionSettings` 를 쓴다. Distance Matching 이 읽을 수 있는 형식은 **`Uniform Indexable`** 하나뿐이다.

그래서 Output Log 에 매 프레임 이 경고가 나온다.

```
LogAnimation: Warning: Trying to use FAnimCurveBufferAccess on an animation that is not compressed with UniformIndexable, this is not supported and will not work in cooked builds.
```

| | 커브를 읽는 곳 | 결과 |
|---|----------------|------|
| 에디터 · PIE | 압축하기 전의 원본 커브로 대신 읽는다 | 정상으로 보인다 |
| 패키징한 게임 | 대신 읽는 길이 지원되지 않는다 (엔진 경고문) | 커브가 없는 것과 같아진다. 출발은 B000250 의 1.3 처럼 0.75배로 느려질 것이다 |

`Stop` 클립도 같은 함수를 쓰므로 함께 깨진다.

### 1.3 근거와 확인 못 한 것

**근거** — 그래프 · 전이 · 별칭은 에디터 Python(텍스트 내보내기, 읽기만), 동작은 `Vivian_Play` 로 PIE(30fps, 스크립트 입력), 압축은 6개 클립의 `Curve Compression Settings` 값과 UE 5.8 소스(`AnimCurveCompressionCodec_UniformIndexable.cpp`). 에셋은 고치지 않았다.

**확인 못 한 것**

- 패키징해서 돌려 보지는 않았다. 1.2 의 "패키징한 게임" 은 엔진 경고문과 소스로 판단한 것이다.
- 화면에서 자세가 자연스러운지는 보지 못했다. 값으로만 쟀다.

## 2. 피드백

### 2.1 맞게 한 것

- B000250 의 ① ~ ⑥ 전부. `MaxSpeed ` 끝의 공백도 지웠고, 쓰는 곳이 모두 따라 바뀌었다.
- `Play Rate Clamp` Y 를 2.0 으로 넣었다. 문서의 1.5 와 다르지만 **지금 가속에는 2.0 이 맞다.** 아래 2.3 참고.

### 2.2 고칠 것

**① 출발 · 멈춤 클립 6개의 커브 압축을 `Uniform Indexable` 로** (계획 N2 · N5 전에)

이 설정이 무엇이고 왜 필요한지는 [A000080-plan N2 의 설명](../plan/A000080_neutral_start_stop_turn_plan.md#커브-압축-설정--curve-compression-settings)에 있다. 여기는 순서만 적는다.

먼저 설정 에셋을 하나 만든다.

1. `000000_Common/Animation/` 에서 우클릭 → `Animation` → `Advanced` → `Curve Compression Settings` 를 만든다.
2. 이름은 `ACS_UniformIndexable` 로 한다 (내가 붙인 이름이다. 바꿔도 된다).
3. 열어서 `Codec` : `Uniform Indexable` 로 바꾸고 저장한다.

그다음 클립에 넣는다.

1. Content Browser 에서 아래 6개를 함께 고른다.
   - `AS_Vivian_Loco_Neutral_Walk_Start_Fwd_R`
   - `AS_Vivian_Loco_Neutral_Run_Start_Fwd_L`
   - `AS_Vivian_Loco_Neutral_Walk_Stop_Fwd_L`
   - `AS_Vivian_Loco_Neutral_Walk_Stop_Fwd_R`
   - `AS_Vivian_Loco_Neutral_Run_Stop_Fwd_L`
   - `AS_Vivian_Loco_Neutral_Run_Stop_Fwd_R`
2. 우클릭 → Asset Actions → 여러 에셋의 속성을 한꺼번에 고치는 `Property Matrix` 를 연다. 하나씩 열어 Asset Details 에서 바꿔도 된다.
3. `Compression` 분류의 `Curve Compression Settings` 에 방금 만든 에셋을 넣고 저장한다.

> `Bone Compression Settings` 는 **건드리지 않는다.** 뼈 움직임의 압축이라 이 문제와 상관없다.
> 프로젝트에 이미 `Characters/Heroes/Mannequin/Animations/UniformIndexableCurveCompressionSettings` 가 있지만, 샘플 폴더의 에셋이라 새로 만들어 쓰는 편이 안전하다.

**확인** — PIE 에서 출발하고 멈춘 뒤 Output Log 에서 `UniformIndexable` 을 검색한다. 새 경고가 없으면 된다.

### 2.3 참고 — 가속이 2000 이다

B000250 때 700 이던 `Max Acceleration` 이 지금 **2000** 이다. `Play Rate Clamp` Y 도 2.0 이라 일부러 바꾼 것으로 보고 고칠 것에 넣지 않았다. 동작에는 문제가 없고, 느낌만 다르다.

| | 가속 2000 (지금, 잰 값) | 가속 700 (B000250 의 계산값) |
|---|--------------------------|-------------------------------|
| 505 까지 걸리는 시간 | 약 0.25초 | 약 0.72초 |
| 뛰기 출발에 머무는 시간 | 약 0.70초 | 약 0.93초 |
| 느낌 | 조작이 빠르다. 출발 동작이 평균 약 1.4배로 빨리 지나간다 | 묵직하다. 출발 동작이 제 속도로 보인다 |

출발 동작이 너무 급해 보이면 가속을 1000 쯤으로 내려 본다. 다른 값은 그대로 두어도 된다.

## 3. 다음 작업 순서

1. ① 커브 압축 → 저장 → Output Log 확인
2. PIE 에서 뛰기 출발의 느낌을 보고 가속을 정한다
3. N5 급회전

## 4. 반영 결과

| 항목 | 상태 | 확인 |
|------|------|------|
| ① 출발 · 멈춤 클립 6개의 커브 압축을 `Uniform Indexable` 로 | ✅ | [B000280-review](B000280_neutral_turn_n5_r1.md) 때 확인. 6개 모두 `ACS_UniformIndexable` (`000010_Vivian/Animation/`) |
