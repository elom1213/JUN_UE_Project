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
- Control Rig 작업 피드백 요청이 오면 MCP 를 다시 시도하지 말고, **저장된 `.uasset` 에서 ASCII 문자열(4자 이상)을 순서대로 뽑아 읽는다.**
  2026-12-17 정정 — 이 방법으로 **핀 값과 선 연결까지 나온다** (처음엔 노드 · 변수 이름만 된다고 적었다):
  - 핀 값: `TwoBoneIKSimplePerItem` 같은 노드 이름 뒤에 `표시 이름 → 값` 이 이어진다 (`Pole Vector Kind` → `Direction`).
  - 선: `GetTransform.Transform` / `VariableNode.Value` 처럼 **출발 핀, 도착 핀이 두 줄씩** 나온다.
  - `VariableNode_N` 이 어떤 변수인지: 파일 끝쪽 `FName` 다음 줄에 노드 번호 순서대로 변수 이름이 나온다.
  - 여전히 모르는 것: 리그 변수의 기본값, 저장하지 않은 변경.
- 애니메이션 본 위치가 필요하면 `UnrealEditor-Cmd <uproject> -run=pythonscript -script=…` 로 `AnimPoseExtensions` 를 쓴다 (에디터가 켜져 있어도 된다. 루트 모션은 루트 본을 빼야 실제 재생과 같다).
- 노드 이름 · 핀 · 좌표계는 엔진 소스 `<UE_5.8>\Engine\Plugins\Animation\ControlRig\Source` 와 `…\Plugins\Runtime\RigVM\Source` 에서 확인한다.
  설치 경로는 PC 마다 다르다 — `C:\ProgramData\Epic\UnrealEngineLauncher\LauncherInstalled.dat` 에서 찾는다.
- 애님 블푸 · 캐릭터 블푸는 `BlueprintTools` 로 정상적으로 읽힌다. 관련: [[project-template-abp-structure]]
