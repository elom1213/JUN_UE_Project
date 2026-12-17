---
name: reference-controlrig-mcp-unreadable
description: UE 5.8 의 새 Control Rig 에셋(ControlRigRuntimeAsset)은 unreal-mcp ControlRigTools 로 못 읽는다 — 차선책과 한계
metadata:
  node_type: memory
  type: reference
  originSessionId: 62d495ee-c0b0-40ae-b3d3-8f56b9f9506f
  modified: 2026-12-17T08:01:22.489Z
---

UE 5.8 에서 새로 만든 Control Rig (예: `CR_Vivian_FootIK`) 는 에셋 클래스가 `ControlRigRuntimeAsset` 이다.
`unreal-mcp` 의 `animation_toolset…ControlRigTools` 는 `ControlRigBlueprint` 만 받아서 변수 · 노드 · 핀을 **읽지 못한다**
(오류: "is not valid ControlRigBlueprint"). 2026-12-17 확인.

**How to apply:**
- Control Rig 작업 피드백 요청이 오면 MCP 를 다시 시도하느라 시간을 쓰지 말고, **그래프 스크린샷을 요청**한다.
- 차선책: 저장된 `.uasset` 에서 ASCII 문자열을 뽑으면 노드 종류(`FRigUnit_…::Execute`) · 변수 이름 · 본 이름까지는 보인다.
  **선 연결과 핀 값은 알 수 없다** — 리뷰 문서에 그 한계를 "확인하지 못한 것" 으로 적는다.
- 노드 이름 · 핀 · 좌표계는 엔진 소스 `C:\Program Files\Epic Games\UE_5.8\Engine\Plugins\Animation\ControlRig\Source` 와
  `…\Plugins\Runtime\RigVM\Source` 에서 확인할 수 있다 (이 PC 의 설치 경로 — 다른 PC 에서는 다를 수 있다).
- 애님 블푸 · 캐릭터 블푸는 `BlueprintTools` 로 정상적으로 읽힌다. 관련: [[project-template-abp-structure]]
