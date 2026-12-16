---
name: project-template-abp-structure
description: "Project_JUN 플레이어블 캐릭터 구조 결정 — 템플릿 애님 블푸 + 아바타별 자식, 문서는 docs/conventions · docs/plan"
metadata:
  type: project
---

Project_JUN(UE 5.8.4)에서 SK_Vivian_v001 을 시작으로 여러 아바타를 플레이어블로 만든다. 2026-12-10 결정:
- 공용 템플릿 애님 블푸 `ABP_Template_Humanoid`(스켈레톤 없음, 상태기계 + 애니메이션 칸 변수) → 아바타마다 자식 `ABP_<Avatar>` 가 칸만 채움.
- 애니메이션은 사용자가 직접 마야에서 제작한다.
- 자작 에셋은 `/Game/JUN/` 아래 번호 폴더 — 공용 `000000_Common` + 아바타마다 `000010_Vivian` · `000020_…`
  (2026-12-10 결정 당시엔 4자리 `0000_Common` · `0010_Vivian` 였고 이후 6자리로 바뀜. 기준은 `docs/conventions/A000020_unreal_folder_structure.md`).
  하위 폴더는 단수(Rig · Material · Texture · Animation · Blueprint).
- 규칙 문서 `docs/conventions/`, 작업 계획서 `docs/plan/A0000NN_*.md` (문서 ID 규칙은 docs/README.md) (사용자가 plan 경로를 지정, 내가 conventions 분리를 제안).

**Why:** Vivian 스켈레톤이 마네킹 계열이 아니고(MMD 계열 본 이름) 다음 아바타도 스켈레톤이 다를 수 있어서 템플릿을 택했다.
**How to apply:** 새 에셋 · 아바타 작업 전 docs/conventions 를 따르고, 템플릿이 아바타 에셋을 참조하지 않게 한다. 진행 상태는 docs/plan/A000010 의 ☐ 표.

관련: [[abbrev-anim-blueprint]]
