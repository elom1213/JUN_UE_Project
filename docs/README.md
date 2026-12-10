# D__2050_Project_JUN — 문서 색인

> **생성** 2026-12-10 · 언리얼 프로젝트 `Project_JUN` (UE **5.8.4**, `Saved/Logs` 기준) 의 설계 · 규칙 · 작업 계획 문서.
> 공부 노트(원리)는 `JUN_Study/Graphics/0052xx` 에 있고, 이 폴더는 **이 프로젝트에서 실제로 무엇을 어떻게 만드는지**만 다룬다.

## 폴더 구조

```
docs/
├── README.md                  ← 이 문서 (색인)
├── conventions/               ← 오래 유지되는 "규칙". 바뀌면 갱신일을 남긴다
│   ├── unreal_naming_convention.md     에셋 이름 규칙
│   └── unreal_folder_structure.md      Content 경로 구조 규칙
└── plan/                      ← 한 번 실행하고 끝나는 "작업 계획서". 번호 = 실행 순서
    └── 0010_template_anim_blueprint_plan.md   템플릿 애님 블푸 + Vivian 자식 애님 블푸
```

**왜 둘로 나누나** — 규칙은 모든 계획서가 참조하는 *기준*이고, 계획서는 *일회성 작업 기록*이다.
한 파일에 섞으면 계획서가 끝난 뒤에도 규칙을 찾으러 지난 계획서를 뒤져야 한다.

- 계획서 번호는 `0010` 부터 10 단위로 붙인다 (사이에 끼울 자리를 남긴다 — `0010_Vivian` 폴더 번호와 같은 방식).
- 계획서가 끝나면 문서 맨 위 상태를 `완료` 로 바꾸고 지우지 않는다 (무엇을 왜 그렇게 정했는지의 근거).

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
