---
name: reference-graph-dsl-drops-added-pins
description: "unreal-mcp read_graph_dsl 은 핀을 더한 AND/OR 등의 노드를 두 핀만 보여 준다 — \"연결이 빠졌다\" 고 진단하기 전에 get_node_infos 로 핀을 확인"
metadata:
  node_type: memory
  type: reference
  originSessionId: 1a1203b0-889d-4c60-ae4a-6fbb03813d69
  modified: 2026-12-21T02:14:14.760Z
---

`BlueprintTools.read_graph_dsl` 출력은 **핀을 더한 노드(`AND Boolean` 핀 4개 등)를 A · B 두 입력만 있는 것처럼** 보여 준다.
2026-12-21 `ABP_Template_Humanoid` 의 `Blueprint Thread Safe Update Animation` 에서 AND 의 C(NOT `bIsFalling`) · D(NOT `Is Slot Active`) 가
DSL 에 안 보여서 "조건 2개가 빠졌다" 고 리뷰(B000220)에 잘못 적었다. 사용자가 지적해 정정했다.

**How to apply:**
- DSL 은 그래프 개요를 보는 데만 쓴다. **"없다 · 빠졌다 · 안 이어졌다"** 는 결론은 `get_node_infos` 로 그 노드의 `input_pins` · `connected_pins` 를 보고 낸다.
- "어떤 Set 노드가 없다" 는 `find_nodes`(title 비움) 로 그래프의 노드를 전부 받아 Set 노드를 하나씩 확인하고, 실행 선(`then` → `execute`)을 따라간다.
- AnimGraph · 상태(state) 그래프는 DSL 이 빈 문자열을 돌려준다 — 처음부터 `find_nodes` + `get_node_infos` 로 읽는다.
- 노드의 설정값(Details)은 `ObjectTools.get_properties(instance=노드, properties=["Node"])`. 핀으로 꺼낸 값은 `Node` 속성이 아니라 핀의 `value` 가 쓰인다.
- Control Rig 은 따로 — [[reference-controlrig-mcp-unreadable]]
