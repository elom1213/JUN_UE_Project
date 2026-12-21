---
name: feedback-no-unreal-asset-push
description: "언리얼 에셋(.uasset/.umap, LFS 대상)은 \"언리얼 에셋 푸시해\" 같은 명시 요청 전까지 푸시 금지 — 그냥 \"푸시해\" 로는 안 됨"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 1a1203b0-889d-4c60-ae4a-6fbb03813d69
  modified: 2026-12-21T00:08:23.443Z
---

**2026-12-21 부터 `Project_JUN/Content/` 전체가 `.gitignore` 대상**이다 — 에셋은 압축 파일로 PC 사이를 옮긴다.
다시 git 으로 공유하기로 하면(`.gitignore` 의 주석 참고) 아래 규칙이 다시 쓰인다.

`JUN_UE_Project` 저장소에서 언리얼 에셋(`Project_JUN/Content/**` 의 `.uasset` · `.umap`, Git LFS 대상)은
사용자가 **"언리얼 에셋 푸시해"** 처럼 에셋을 콕 집어 말하기 전까지 원격에 올리지 않는다.
단순한 "푸시해" 는 에셋을 뺀 나머지(docs · Config · .uproject · .gitignore 등)만 푸시하라는 뜻이다. (2026-12-11 지정)

**Why:** 에셋 이름 · 위치를 당분간 자주 바꿀 예정이다. 언리얼에서 rename/move 하면 .uasset 내용이 바뀌어 LFS 에 새 객체로 쌓이고,
GitHub LFS 저장 용량은 지워도 그 달 안에 줄지 않는다 (무료 10 GiB, 예산 $0).

**How to apply:**
- 푸시 전에 `git lfs push --dry-run origin <ref> | wc -l` 이 0 인지 확인한다. 0 이 아니면 그 ref 는 그대로 푸시하지 않는다.
- 로컬 브랜치에 에셋 커밋이 섞여 있으면 `git push origin main` 이 에셋까지 올린다.
  에셋 없는 변경은 origin/main 기반 임시 worktree 브랜치에 담아 `<branch>:main` 으로 푸시 → 로컬 main 에 origin/main merge (히스토리 재작성 없이).
- 기록: 2026-12-11 원본 PC 에서는 에셋 커밋 `e4d7c16`(25개)이 미푸시였다. 2026-12-16 작업 PC 에서 보면 `e4d7c16` 은 이미 `origin/main` 에 있다.
  어느 커밋이 미푸시인지는 PC 마다 다르니 매번 위 dry-run 으로 확인한다.
- 이 저장소는 PC 사이에 커밋이 갈라지기 쉽다 (2026-12-16: 원본 PC ahead 34, 작업 PC ahead 12 · behind 45). pull · merge 때 에셋 충돌에 주의한다.
- `JUN_Claude` 의 `CLAUDE.md` 의 "푸시는 그 턴 요청이 있을 때만" 과 별개로 겹쳐 적용된다 — [[project-template-abp-structure]]
