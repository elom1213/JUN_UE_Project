---
name: reference-controlrig-mcp-unreadable
description: UE 5.8 의 새 Control Rig 에셋(ControlRigRuntimeAsset)은 unreal-mcp ControlRigTools 로 못 읽는다 — 차선책과 한계
metadata:
  node_type: memory
  type: reference
  originSessionId: 62d495ee-c0b0-40ae-b3d3-8f56b9f9506f
  modified: 2026-12-18T05:48:23.987Z
---

UE 5.8 에서 새로 만든 Control Rig (예: `CR_Vivian_FootIK`) 는 에셋 클래스가 `ControlRigRuntimeAsset` 이다.
`unreal-mcp` 의 `animation_toolset…ControlRigTools` 는 `ControlRigBlueprint` 만 받아서 변수 · 노드 · 핀을 **읽지 못한다**
(오류: "is not valid ControlRigBlueprint"). 2026-12-17 확인.

**How to apply:**
- Control Rig 작업 피드백 요청이 오면 MCP 를 다시 시도하느라 시간을 쓰지 말고, 아래 방법으로 `.uasset` 을 읽는다. 그래도 모자라면 그래프 스크린샷을 요청한다.
- 차선책: **저장된** `.uasset` 을 직접 읽으면 그래프 대부분이 나온다 (2026-12-18 `CR_Vivian_FootIK` 로 확인 — 스크린샷 없이 리뷰 가능).
  - **선 연결** — 파일 뒤쪽에 FString(int32 길이 + 문자열) 쌍 `원본 핀 경로 → 대상 핀 경로` 가 연달아 있다 (예: `If.Result` → `Add.B.Z`).
  - **핀 값** — 노드 이름 FString 뒤에 핀 표시 이름과 기본값 문자열이 순서대로 나온다 (예: `TwoBoneIKSimplePerItem` 뒤 `Pole Vector Kind` → `Direction`).
  - **변수 노드가 어느 변수인지** — 파일 끝쪽에 `FName` + 변수 이름이 노드 이름의 사전순(`VariableNode`, `_1`, `_10`, `_11` …)으로 나온다. 연결과 대조해 확인한다.
  - **변수 기본값** — 변수 이름의 FName 인덱스 뒤 49바이트 블록의 마지막 8바이트(double).
  - 저장하지 않은 변경은 보이지 않는다. 읽은 저장 시각을 리뷰에 적는다.
- 애니메이션 본 위치가 필요하면 `UnrealEditor-Cmd <uproject> -run=pythonscript -script=…` 로 `AnimPoseExtensions` 를 쓴다 (에디터가 켜져 있어도 된다. 루트 모션은 루트 본을 빼야 실제 재생과 같다).
- 노드 이름 · 핀 · 좌표계는 엔진 소스 `<UE_5.8>\Engine\Plugins\Animation\ControlRig\Source` 와 `…\Plugins\Runtime\RigVM\Source` 에서 확인한다.
  설치 경로는 PC 마다 다르다 — `C:\ProgramData\Epic\UnrealEngineLauncher\LauncherInstalled.dat` 에서 찾는다.
- 애님 블푸 · 캐릭터 블푸는 `BlueprintTools` 로 정상적으로 읽힌다. 관련: [[project-template-abp-structure]]
