# D__2050_Project_JUN — 문서 색인

> **생성** 2026-12-10 · 언리얼 프로젝트 `Project_JUN` (UE **5.8.4**, `Saved/Logs` 기준) 의 설계 · 규칙 · 작업 계획 문서.
> 공부 노트(원리)는 `JUN_Study/Graphics/0052xx` 에 있고, 이 폴더는 **이 프로젝트에서 실제로 무엇을 어떻게 만드는지**만 다룬다.

## 폴더 구조

```
docs/
├── README.md                  ← 이 문서 (색인)
├── WORKLOG.md                 ← 작업 일지 (현재 월, 최신 날짜가 위). 지난 달은 worklog/YYYY-MM.md 로
├── conventions/               ← 오래 유지되는 "규칙". 바뀌면 갱신일을 남긴다
│   ├── A000010_unreal_naming_convention.md   에셋 이름 규칙
│   └── A000020_unreal_folder_structure.md    Content 경로 구조 규칙
├── plan/                      ← 한 번 실행하고 끝나는 "작업 계획서". 번호 = 실행 순서
│   ├── A000010_template_anim_blueprint_plan.md   템플릿 애님 블푸 + Vivian 자식 애님 블푸
│   ├── A000020_foot_ik_control_rig_plan.md       발 · 지면 정렬 Control Rig (Foot IK)
│   └── A000030_locomotion_warping_compare_plan.md   Distance Matching · Warping ON/OFF 비교 장치
└── review/                    ← 만든 결과물에 대한 질문 · 검토 기록. 번호 = 검토 순서
    └── A000010_content_structure_review.md       Content 경로 구조 검토 (6자리 폴더 번호 · 공격 IA)
```

**왜 둘로 나누나** — 규칙은 모든 계획서가 참조하는 *기준*이고, 계획서는 *일회성 작업 기록*이다.
한 파일에 섞으면 계획서가 끝난 뒤에도 규칙을 찾으러 지난 계획서를 뒤져야 한다.

- **문서 번호 = 분류 글자 1개 + 6자리 숫자** (예 `A000010`). 파일 이름은 `<번호>_<snake_case_제목>.md`.
  번호는 **폴더마다 따로** 매긴다 — 폴더가 문서 종류를, 글자가 그 폴더 안의 분류를, 숫자가 분류 안의 순서를 맡는다.

  | 폴더 | `type` | 글자 | 분류 |
  |------|--------|------|------|
  | `plan/` | `plan` | `A` | 애니메이션 · 캐릭터 작업 |
  | `conventions/` | `convention` | `A` | 언리얼 규칙 |
  | `review/` | `review` | `A` | 언리얼 프로젝트 검토 |

  새 분류가 생기면 그 폴더 안에서 `B` · `C` … 로 넓히고 이 표에 한 줄 더한다.
- **문서 ID = `<번호>-<type>`** (예 `A000010-plan` · `A000010-convention`). 번호는 폴더끼리 겹치므로
  본문에서 다른 문서를 가리킬 때는 번호만 쓰지 말고 **항상 ID 전체**를 쓴다. 문서 제목(H1)에는 번호만 써도 된다.
- 번호는 `000010` 부터 10 단위로 붙인다 (사이에 끼울 자리를 남긴다). 6자리라 RAG 등으로 문서가 많아져도 자릿수가 모자라지 않는다.
  Content 폴더 번호(`000010_Vivian`, 6자리 · 글자 없음)와는 **앞 글자**로 구분한다.
- `README.md` · `WORKLOG.md` 는 번호 없는 **고정 경로** 문서다 (다른 문서 · 메모리가 이 경로를 가리킨다).
- 모든 문서 맨 위에 frontmatter 를 둔다 — `id` 는 `<파일 이름 앞 번호>-<type>` 이어야 한다 (docs 전체에서 고유. 파일 이름이 바뀌어도 RAG 인덱스는 `id` 로 같은 문서를 찾는다).

  ```yaml
  ---
  id: A000010-plan       # <번호>-<type>
  title: 문서 제목
  type: plan            # plan | convention | review | …
  status: 계획          # plan · review 만 — 계획 | 진행 | 완료
  created: 2026-12-10
  updated: 2026-12-11
  tags: [unreal, ...]
  ---
  ```
- 계획서가 끝나면 frontmatter `status` 와 문서 맨 위 상태를 `완료` 로 바꾸고 지우지 않는다 (무엇을 왜 그렇게 정했는지의 근거).

## 용어

| 줄임말 | 뜻 |
|--------|----|
| **애님 블푸** | Animation Blueprint (`ABP_`) |
| **템플릿 애님 블푸** | 스켈레톤 없이 만든 Animation Blueprint **Template** — 여러 아바타의 부모 |
| **자식 애님 블푸** | 템플릿을 상속하고 스켈레톤 · 애니메이션만 채운 아바타 전용 애님 블푸 |

## 참고 문서 (JUN_Study)

- `Graphics/005200_unreal_playable_character_curriculum.md` — 전체 커리큘럼 (이 프로젝트는 M1 · M2 · M4 의 실습장)
- `Graphics/005212_lyra_linked_anim_layers_main_abp_vs_item_layers.md` — "로직은 Base 에, 데이터는 자식에"
- `Graphics/005215_anim_layer_interface_role_vs_cast_multi_character.md` — 다캐릭터 구조와 의존 방향
- `Graphics/005225_unreal_game_thread_vs_worker_thread_animation.md` — Thread Safe Update
- `Graphics/005250_unreal_root_motion_vs_capsule_speed.md` · `005275_unreal_enable_root_motion_when_to_use.md` — 루트 · 속도 규칙
