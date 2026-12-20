---
name: selfcol-setup-term
description: "SelfCol 세팅" = 아바타의 팔 · 손이 자기 몸을 뚫지 않게 하는 실시간 보정 세팅 전체의 이름. 절차 문서는 JUN_Study 의 Graphics/005387
metadata:
  type: reference
---

**"SelfCol 세팅"** (셀프콜, Arm Self-Collision Setup) 은 판정용 캡슐 · IK Rig · 자기 리타게터 · Post Process 애님 블푸를 묶어
팔과 손이 자기 몸을 뚫은 만큼 밖으로 밀어내는 세팅이다. 2026-12-20 사용자가 이름을 정해 달라고 해서 정했다.

- 에셋 접미사 `_SelfCol`. 부품 이름: SelfCol 캡슐 · 릭 · 리타게터, 패스(3개), 몸 목록, 오탐, 튐.
- 손으로 하는 절차: `JUN_Study` 의 `Graphics/005387_selfcol_setup_manual_guide.md`. 이유는 `005350`, Manny 결과는 `005375`.
- 도구로 할 때: `JUN_UE` 의 `A00560_retarget_toolset`.

**How to apply:** 캡슐을 새로 만들면 손 바디의 충돌이 켜져 있는지 반드시 본다. 자동 생성한 피직스 에셋은 모든 쌍이 꺼져 있고,
그러면 op 가 손을 경고 없이 건너뛴다. 아래팔은 되므로 놓치기 쉽다. A00560 도구는 이것을 검사하지 않는다 (2026-12-20 기준).
