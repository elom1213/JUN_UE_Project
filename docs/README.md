# D__2050_Project_JUN — 문서 색인

> **생성** 2026-12-10 · 언리얼 프로젝트 `Project_JUN` (UE **5.8.4**, `Saved/Logs` 기준) 의 설계 · 규칙 · 작업 계획 문서.
> 공부 노트(원리)는 `JUN_Study/Graphics/0052xx` 에 있고, 이 폴더는 **이 프로젝트에서 실제로 무엇을 어떻게 만드는지**만 다룬다.

## 폴더 구조

```
docs/
├── README.md                  ← 이 문서 (색인)
├── WORKLOG.md                 ← 작업 일지 (현재 월, 최신 날짜가 위). 지난 달은 worklog/YYYY-MM.md 로
├── CONSOLE_COMMANDS.md        ← 콘솔 커맨드 색인 — 문서에 나온 커맨드 · 용도 · 언급된 문서. 커맨드를 적는 커밋에서 함께 갱신
├── conventions/               ← 오래 유지되는 "규칙". 바뀌면 갱신일을 남긴다
│   ├── A000010_unreal_naming_convention.md   에셋 이름 규칙
│   └── A000020_unreal_folder_structure.md    Content 경로 구조 규칙 · 원본(FBX) · 패키징 결과물(`Build/`) 폴더 규칙
├── plan/                      ← 한 번 실행하고 끝나는 "작업 계획서". 번호 = 실행 순서
│   ├── A000010_template_anim_blueprint_plan.md   템플릿 애님 블푸 + Vivian 자식 애님 블푸
│   ├── A000020_foot_ik_control_rig_plan.md       발 · 지면 정렬 Control Rig (Foot IK)
│   ├── A000030_locomotion_warping_compare_plan.md   Distance Matching · Warping ON/OFF 비교 장치
│   ├── A000040_vivian_physics_ambient_overlay_plan.md   Vivian 피직스(Kawaii · Post Process 애님 블푸) + 앰비언트 오버레이
│   ├── A000050_attack_combo_montage_plan.md      콤보 공격 — `AM_*_Atk_Combo` 섹션 · 입력 창 · 선입력
│   ├── A000060_idle_break_plan.md                아이들 브레이크 — 가만히 둘 때 나오는 1회성 대기 모션 (무작위 · 대기 시간)
│   ├── A000070_stop_transition_foot_lock_plan.md   멈춤 동작 — Stop 전이 + 발 고정 (Foot Lock)
│   ├── A000080_neutral_start_stop_turn_plan.md   출발 · 멈춤 · 급회전 연결 — 리타깃한 `Neutral` 세트 (Start · Stop 상태 + 180도 회전 몽타주)
│   ├── A000090_camera_wheel_zoom_plan.md          마우스 휠 카메라 확대 · 축소 — `CameraBoom` 거리 + Timeline
│   ├── A000100_multi_camera_switch_plan.md       여러 카메라 · 숫자 키 교체 — 부모에 n 쌍, 자식마다 위치 조절
│   ├── A000110_head_look_at_camera_plan.md       머리가 카메라를 바라보기 — 앞쪽 각도 범위 · 가는 속도와 오는 속도 따로
│   ├── B000010_windows_packaging_build_plan.md   Windows 실행 파일 빌드(패키징) — LVL_JUN_AnimTest
│   └── B000020_window_size_presets_plan.md       빌드 화면 크기 전환 — 작은 · 중간 · 큰 창 (.bat · 키 · 첫 실행 기본값)
└── review/                    ← 만든 결과물에 대한 질문 · 검토 기록. 번호 = 검토 순서
    ├── A000010_content_structure_review.md       Content 경로 구조 검토 (6자리 폴더 번호 · 공격 IA)
    ├── A000020_physics_post_process_vs_alternatives_review.md   피직스 — Post Process 없이 하는 길 · 메인 → Post Process 평가 순서
    ├── A000030_first_packaging_cook_failure_review.md   첫 패키징 빌드 오류 — 상황과 해결 과정 (Cook failed · GameFeatureData)
    ├── B000010_abp_template_p3-4_r1.md           A000010-plan P3-4 피드백 1회차 (1차본)
    ├── B000020_abp_template_p3-4_r2.md           A000010-plan P3-4 피드백 2회차 (2차본 · 변수화 질문)
    ├── B000030_abp_template_p3-4_p4_r3.md        A000010-plan P3-4 · P4 피드백 3회차 (P3 마무리)
    ├── B000040_character_p5-1_p5-2_r1.md         A000010-plan P5-1 · P5-2 피드백 1회차 (입력 · 몽타주)
    ├── B000050_character_p5-3_p5-4_r1.md         A000010-plan P5-3 · P5-4 피드백 1회차 (캐릭터 베이스 · 플레이어 컨트롤러)
    ├── B000060_character_p5-5_p5-8_r1.md         A000010-plan P5-5 ~ P5-8 피드백 1회차 (첫 플레이: A 포즈 · 입력 없음)
    ├── B000070_packaging_k3_r1.md                B000010-plan K3 피드백 1회차 (첫 패키징 실패: GameFeatureData · K1 K2 미반영)
    └── B000080_foot_ik_p2_r1.md                  A000020-plan P2 피드백 1회차 (레이어 자리 · FootIKAlpha 계산: bUseFootIK 기본값)
    ├── B000090_foot_ik_p2_p3_p4_r1.md            A000020-plan P2 · P3 · P4 피드백 1회차 (ABP_Vivian_Layers 가 템플릿의 자식 · AnimLayerClass 타입)
    ├── B000100_foot_ik_p3_r2.md                  A000020-plan P3 피드백 2회차 (앞으로 나간 발의 무릎 꺾임 = 폴 벡터 · 트레이스 Start.Z)
    ├── B000110_foot_ik_p3_r3.md                  A000020-plan P3 피드백 3회차 (턱을 밟아도 왼발이 안 변해 보임 = 캡슐이 먼저 올라감 · 골반 내리기 없음)
    ├── B000120_jump_restart_foot_ik_blend_r1.md  A000010-plan P3-4 · A000020-plan P2 피드백 1회차 (착지 직후 재점프에 JumpStart 없음 = 별칭에 Land 없음 · 점프 때 발 IK 가 늦게 풀림)
    ├── B000130_foot_ik_p3_r4.md                  A000020-plan P3 피드백 4회차 (풀이 D — 골반 · 양발은 동작, 보간이 발에 안 걸림 · Clamp 의 Maximum)
    ├── B000140_foot_ik_p3_r5.md                  A000020-plan P3 피드백 5회차 (B000130 반영 확인 · 보간 결과를 변수에 담아 선 정리)
    ├── B000150_foot_ik_p3_r6.md                  A000020-plan P3 피드백 6회차 (풀이 E 발 회전 연결 확인 · 쿼터니언 변수 · 이펙터를 Transform 변수로)
    ├── B000160_warping_compare_p1-3_r1.md        A000030-plan 1.3 피드백 1회차 (GetMirrors 함수 — 출력 타입 · 실행 선 · MirrorPawns 변수 먼저)
    ├── B000170_warping_compare_p1-3_r2.md        A000030-plan 1.3 피드백 2회차 (Act_Move — 정의 노드와 호출 노드 · Get Forward Vector 옮겨 잇기)
    ├── B000180_warping_compare_p1-3_r3.md        A000030-plan 1.3 피드백 3회차 (카메라 방향에 따라 느려짐 = 방향 벡터의 한 축만 연결)
    ├── B000190_warping_compare_p1-3_r4.md        A000030-plan 1.3 피드백 4회차 (컴파일 오류 = 컨트롤러의 MirrorPawns 를 꺼냄 · Actor 핀에 Self 없음)
    ├── B000200_warping_compare_p1-3_r5.md        A000030-plan 1.3 피드백 5회차 (B000190 반영 확인 · 레벨에 조작 · 거울 놓기)
    ├── B000210_warping_compare_p1-3_r6.md        A000030-plan 1.3 피드백 6회차 (캐릭터가 셋 = 조작 캐릭터의 Auto Possess Player 가 Disabled)
    ├── B000220_warping_compare_p3_r1.md          A000030-plan P3 피드백 1회차 (Stride Warping 구현 점검 — 계획대로 완성 · 발 IK 스위치 미연결)
    ├── B000230_camera_zoom_z3_r1.md             A000090-plan Z3 피드백 1회차 (BeginPlay 의 Set ZoomTarget 맞음 · ZoomMin 이름 끝에 탭 문자)
    ├── B000240_neutral_stop_n3_r1.md            A000080-plan N3 피드백 1회차 (Stop 에 안 들어감 = Move 에서 나가는 두 전이의 우선순위가 같음)
    ├── B000250_neutral_start_n4_r1.md           A000080-plan N4 피드백 1회차 (뛰기 출발이 바로 Move 로 = MaxSpeed 대신 GroundSpeed 로 판단 · Distance 커브 이름 빠짐)
    ├── B000260_neutral_start_n4_r2.md           A000080-plan N4 피드백 2회차 (B000250 전부 반영 · 남은 것은 클립 6개의 커브 압축 Uniform Indexable)
    ├── B000270_distance_matching_understanding_r1.md  Distance Matching 이해 점검 (사용자 설명의 맞는 곳 · 고칠 곳 — 속도가 아니라 거리, 구간이 아니라 매 프레임)
    ├── B000280_neutral_turn_n5_r1.md            A000080-plan N5 피드백 1회차 (카메라 방향에 따라 급회전이 안 나옴 = 벡터 × 벡터 · 섹션 연결이 안 끊겨 회전이 이어짐)
    └── B000290_neutral_turn_n5_r2.md            A000080-plan N5 피드백 2회차 (+X 를 볼 때 A → D 급회전이 안 나옴 = 같은 Multiply 가 아직 벡터 × 벡터)
```

**왜 둘로 나누나** — 규칙은 모든 계획서가 참조하는 *기준*이고, 계획서는 *일회성 작업 기록*이다.
한 파일에 섞으면 계획서가 끝난 뒤에도 규칙을 찾으러 지난 계획서를 뒤져야 한다.

- **문서 번호 = 분류 글자 1개 + 6자리 숫자** (예 `A000010`). 파일 이름은 `<번호>_<snake_case_제목>.md`.
  번호는 **폴더마다 따로** 매긴다 — 폴더가 문서 종류를, 글자가 그 폴더 안의 분류를, 숫자가 분류 안의 순서를 맡는다.

  | 폴더 | `type` | 글자 | 분류 |
  |------|--------|------|------|
  | `plan/` | `plan` | `A` | 애니메이션 · 캐릭터 작업 |
  | `plan/` | `plan` | `B` | 빌드 · 패키징 · 배포 |
  | `conventions/` | `convention` | `A` | 언리얼 규칙 |
  | `review/` | `review` | `A` | 언리얼 프로젝트 검토 |
  | `review/` | `review` | `B` | 계획서 실행 피드백 — 아래 "계획서 피드백 문서" |

  새 분류가 생기면 그 폴더 안에서 `B` · `C` … 로 넓히고 이 표에 한 줄 더한다.
- **문서 ID = `<번호>-<type>`** (예 `A000010-plan` · `A000010-convention`). 번호는 폴더끼리 겹치므로
  본문에서 다른 문서를 가리킬 때는 번호만 쓰지 말고 **항상 ID 전체**를 쓴다. 문서 제목(H1)에는 번호만 써도 된다.
- 번호는 `000010` 부터 10 단위로 붙인다 (사이에 끼울 자리를 남긴다). 6자리라 RAG 등으로 문서가 많아져도 자릿수가 모자라지 않는다.
  Content 폴더 번호(`000010_Vivian`, 6자리 · 글자 없음)와는 **앞 글자**로 구분한다.
- `README.md` · `WORKLOG.md` · `CONSOLE_COMMANDS.md` 는 번호 없는 **고정 경로** 문서다 (다른 문서 · 메모리가 이 경로를 가리킨다).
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

## 계획서 피드백 문서 (`review/B*`)

사용자가 계획서(`plan/`)의 일부를 에디터에서 작업하고 피드백을 요청하면, 그 기록은 **계획서가 아니라 `review/` 에 `B` 분류로** 남긴다.
계획서는 "무엇을 할지"만 담고, "어떻게 했고 무엇이 틀렸는지"는 피드백 문서가 담는다 (2026-12-14 결정 —
계획서 한 단계에 평가가 3회 쌓여 읽기 어려워진 것이 계기).

- **피드백 1회 = 파일 1개.** 한 파일에 이어 붙이지 않는다. 번호는 `B` 분류 안에서 다음 10 단위.
- **파일 이름** `B<번호>_<대상 요약>_<단계>_r<회차>.md` (예 `B000010_abp_template_p3-4_r1.md`). 회차는 같은 대상 · 단계 안에서 센다.
- **frontmatter** — 공통 필드에 더해 대상을 이 필드로 가리킨다 (폴더를 대상별로 나누지 않는다):
  ```yaml
  target: A000010-plan      # 대상 문서 ID
  phase: [P3-4]             # 대상 단계 (여러 개 가능)
  round: 1                  # 같은 대상 · 단계 안의 회차
  status: 진행              # 진행 = 반영 대기 항목 있음 · 완료 = 전부 반영 확인
  ```
- **본문 순서** — 문서 맨 위 상태 줄에 대상 · 작업 날짜 · 피드백 날짜 · 이전 / 다음 회차 링크.
  0. **요청** — 사용자 요청 원문 인용
  1. **진단** — 어떤 상황인가(한두 문장) · 근거(무엇으로 확인했나: MCP · `.uasset` · 로그) · 확인하지 못한 것
  2. **피드백** — 맞게 한 것 / 고칠 것(급한 순, 문제 → 이유 → 고칠 방법) / 개선 제안 / 질문과 답
  3. **다음 작업 순서**
  4. **반영 결과** — 다음 회차에서 항목별 ✅ · ◐ · ☐ 와 확인 회차를 채운다. 전부 ✅ 면 `status: 완료`
- **계획서에는 링크 한 줄만** — 해당 단계 아래 `> **피드백 기록**` 목록에 `[B…-review](…) — 날짜, 한 줄 요약` 을 더한다.
  계획서 자체가 틀렸던 것(계획의 빈틈)은 피드백 문서에 적고, 계획서 본문도 고친다.
- 같은 요청에 "계획을 더 자세히 써 달라" 가 섞이면 그 부분은 계획서로, 평가는 피드백 문서로 나눈다.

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
