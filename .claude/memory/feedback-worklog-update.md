---
name: feedback-worklog-update
description: D__2050_Project_JUN 은 작업(커밋)이 생기면 docs/WORKLOG.md 를 Maya_Python 워크로그 규칙대로 갱신한다 — 요청을 기다리지 않음
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3b0477ac-630d-42c4-b163-269bfeb0e823
  modified: 2026-12-11T02:58:03.006Z
---

D__2050_Project_JUN 에서 커밋할 작업을 했으면, 사용자가 따로 말하지 않아도 **`docs/WORKLOG.md` 를 함께 갱신한다** (2026-12-11 지정).
규칙은 Maya_Python 의 워크로그 규칙을 따른다 — 원본은 `Maya_Python/.claude/memory/worklog-maintenance.md` · `Maya_Python/JUN_All/docs/worklog/README.md`.

**Why:** 사용자가 "워크로그 규칙에 따라 갱신을 해야 할 때면 갱신하라" 고 지정했다. 요청 · 판단 · 커밋을 날짜별로 남겨 두려는 것.

**How to apply:**
- 그날 작업을 커밋할 때(또는 턴을 마무리할 때) `## YYYY-MM-DD` 섹션을 prepend/갱신 — 최신이 위, 같은 날짜 헤딩 중복 금지.
- 주제별 `> [!summary] **제목** #태그` + `- 요청:` / `- 판단:` / `- 한 일:` + 커밋 해시. 요약은 한국어, 식별자는 영어. 표준 마크다운 링크(`[[wikilink]]` 금지).
- frontmatter `updated:` 를 그날로. 푸시 기록 항목(무엇을 올렸고 무엇을 남겼나)도 갱신.
- **월이 바뀌면 먼저 롤링** — 지난 달 블록 전부를 `docs/worklog/YYYY-MM.md` 로 본문 그대로 이동, 상대 링크만 `../`, 루트 `## 지난 달 보관` 표 · `worklog/README.md` 에 한 줄. 루트 `docs/WORKLOG.md` 경로는 고정.
- 일지 갱신 커밋도 푸시는 그 턴 요청이 있을 때만, 그리고 [[feedback-no-unreal-asset-push]] 에 따라 에셋 제외.
