---
id: B000010-plan
title: Windows 실행 파일 빌드(패키징) 계획서 — LVL_JUN_AnimTest 에서 Vivian 조작
type: plan
status: 계획
created: 2026-12-15
updated: 2026-12-16
engine: UE 5.8.4
tags: [unreal, packaging, build, windows, cook]
---

# B000010 — Windows 실행 파일 빌드(패키징) 계획서

> **상태** 계획 · **생성** 2026-12-15 · **갱신** 2026-12-16 (결과물 위치 — 저장소 밖 → 저장소 루트 `Build/` 버전 폴더) · **엔진** UE 5.8.4
> **앞 문서** [A000010-plan](A000010_template_anim_blueprint_plan.md) (조작 가능한 Vivian) · **뒤 문서** [A000020-plan](A000020_foot_ik_control_rig_plan.md) (Foot IK)

---

## 0. 목표 · 결론 먼저

**목표** — 에디터 없이 실행되는 **`Project_JUN.exe`**. 더블클릭하면 `LVL_JUN_AnimTest` 에서 Vivian 으로 시작해 걷기 · 뛰기 · 점프 · 공격이 된다.

**결론**

| # | 결정 | 이유 |
|---|------|------|
| ① | 에디터 메뉴 **Platforms → Windows → Package Project** 로 만든다 | 처음 하는 빌드다. 명령줄(8장)은 같은 일을 하는 다른 입구이고, 익숙해진 뒤에 쓴다 |
| ② | 첫 빌드는 **Development** 구성 | 콘솔(`~`) · 로그 · 화면 디버그 문자가 살아 있어서, 빌드에서만 나는 문제를 볼 수 있다. Shipping 은 그다음(K5) |
| ③ | **`LVL_JUN_AnimTest` 한 장만** 넣는다 | 템플릿 레벨까지 쿠킹하면 시간 · 용량이 늘고, 실패 원인이 템플릿 쪽에서 나올 수 있다 |
| ④ | 결과물은 **저장소 루트의 `Build/` 아래 버전 폴더**에 둔다 (`Build/v###_<구성>_<날짜>/`). git 에는 넣지 않는다 — `.gitignore` 의 `/Build/` | 수백 MB ~ 수 GB 의 생성물이다. 프로젝트 옆에 두면 버전별로 찾기 쉽다. 폴더 규칙은 [A000020-convention](../conventions/A000020_unreal_folder_structure.md) 5장 (2026-12-16 변경 — 처음 계획은 "저장소 밖 폴더") |
| ⑤ | **A000020-plan(Foot IK) 전에 한 번** 만든다 | 아래 "언제 만드나" |

**언제 만드나 — Foot IK 전에 한 번, 후에 다시 한 번.**
에디터의 Play 와 빌드는 같지 않다. 빌드는 에셋을 실행용으로 변환(쿠킹)하고 에디터 전용 기능을 뺀다. 그래서 *에디터에서는 되는데 빌드에서는 안 되는* 문제가 따로 있다.
지금은 구성이 가장 단순하다(블루프린트 몇 개 + 애니메이션 몇 개). 이때 한 번 통과시켜 두면, Foot IK(Control Rig) 를 넣은 뒤 빌드가 깨졌을 때 **원인이 Foot IK 쪽이라고 바로 좁힐 수 있다.**
두 번째 빌드는 같은 절차의 K3 ~ K4 만 다시 하면 된다.

---

## 1. 용어 — "빌드" 라는 말이 가리키는 네 가지

| 말 | 하는 일 | 이 프로젝트에서 |
|----|---------|-----------------|
| **컴파일(Build)** | C++ 코드를 실행 파일로 만든다 | C++ 소스가 없다. 다만 4장의 "임시 타깃" 때문에 필요할 수 있다 |
| **쿠킹(Cook)** | `.uasset` 을 실행용 형식으로 변환한다. 에디터 전용 데이터를 뺀다 | 시간의 대부분이 여기서 든다 |
| **스테이징(Stage)** | 실행 파일 + 쿠킹된 콘텐츠 + 엔진 파일을 한 폴더에 모은다 | |
| **패키징(Package)** | 위 셋을 한 번에 하고 콘텐츠를 `.pak` 등으로 묶는다 | **이 문서에서 "빌드" 는 이것** |

**빌드 구성**

| 구성 | 콘솔 · 로그 | 속도 | 쓰는 때 |
|------|-------------|------|---------|
| Development | 있음 | 보통 | 확인용. 첫 빌드 |
| Shipping | 없음 | 가장 빠름 | 남에게 줄 최종본 |
| DebugGame | 있음 + 디버깅 정보 | 느림 | C++ 디버깅. 지금은 쓰지 않는다 |

---

## 2. 지금 상태 (2026-12-15 확인)

파일과 `unreal-mcp` 로 읽은 것이다. PC 마다 다를 수 있는 항목은 **이 문서를 쓴 PC 기준**이라고 표시했다 — 다른 PC 에서는 K0 에서 다시 본다.

| 항목 | 상태 | 영향 |
|------|------|------|
| 프로젝트 종류 | **블루프린트 전용** — `Source/` 폴더 없음 | Visual Studio 프로젝트 파일 없이 패키징한다 |
| `Config/DefaultEngine.ini` 의 Game Default Map | `/Game/ThirdPerson/Lvl_ThirdPerson` | 그대로 빌드하면 **템플릿 레벨 · 마네킹으로 시작**한다 → K1 |
| 같은 파일의 Global Default GameMode | `BP_ThirdPersonGameMode` | `LVL_JUN_AnimTest` 는 World Settings 의 GameMode Override 가 우선이므로 건드리지 않아도 된다 |
| 패키징 설정(`DefaultGame.ini` 의 `ProjectPackagingSettings`) | 없음 — 전부 기본값 | K2 에서 정한다 |
| `.uproject` 가 켠 플러그인 | `GameplayStateTree` · `ModelContextProtocol` · `AllToolsets` · `Terminal` · `ModelingToolsEditorMode`(에디터 전용으로 제한됨) | 4장 위험 1 |
| 프로젝트 플러그인 `Plugins/JUN`(JUN Tools) | 있는 PC 에서는 Python 전용, C++ 모듈 없음 | 컴파일할 것이 없다. 게임 실행에는 쓰이지 않는다 |
| `LVL_JUN_AnimTest` 가 참조하는 것 | `000000_Common/BP_JUN_GameMode` + 엔진 기본 메시 + 템플릿 콘텐츠(`LevelPrototyping` · `CubeColors` · `Materials` · `ThirdPerson/MI_ThirdPersonColWay`) | 쿠킹은 참조를 따라가므로 자동으로 포함된다. 4장 위험 4 |
| Windows SDK | (이 PC) 설치됨 — 에디터가 Win64 를 `Valid` 로 판정 | 다른 PC 는 K0 |
| Visual Studio | (이 PC) 설치됨 — Community 2026 | UE 5.8 이 이 버전을 받아들이는지는 확인하지 못했다. 4장 위험 1 |
| `Content/` 크기 | 약 0.8 GB (템플릿 포함) | 결과물은 이보다 작을 것으로 예상(한 레벨이 참조하는 것만 들어간다) |

---

## 3. 단계

각 단계는 **완료 조건**을 만족해야 다음으로 넘어간다. ☐ 는 진행표.
메뉴 이름은 UE 5.x 기준으로 적었고 **5.8 에디터에서 하나씩 눌러 확인한 것은 아니다** — 이름이 다르면 그 줄에 적어 둔다.

### K0. 빌드 전에 끝낼 것 (30분)

| ☐ | 작업 | 왜 |
|---|------|----|
| ☐ | [A000010-plan](A000010_template_anim_blueprint_plan.md) **P5-8 확인표 6줄**을 에디터 Play 에서 통과 | 에디터에서 안 되는 것은 빌드에서도 안 된다. 빌드 한 번이 길어서 여기서 거르는 것이 싸다 |
| ☐ | **File → Save All** | 저장되지 않은 변경은 빌드에 들어가지 않는다 |
| ☐ | **끝내는 방법을 넣는다** (아래) | 빌드는 전체 화면으로 뜨고 마우스가 게임에 잡힌다. 넣지 않으면 `Alt+F4` 로만 끌 수 있다 |
| ☐ | Platforms 메뉴에서 Windows 항목에 경고 아이콘이 없는지 | SDK 가 없으면 여기에 표시된다. 있으면 6장 |
| ☐ | `.gitignore` 에 `/Build/` 가 있는지 본다 (`git check-ignore Build/x` 가 `Build/x` 를 출력) | 없으면 결과물이 추적 대상으로 보인다 |
| ☐ | 결과물 폴더를 만든다 — **`<저장소 루트>\Build\v###_<구성>_<날짜>`** (첫 빌드 예 `Build\v001_Dev_20261216`). 번호는 7장 표의 마지막 버전 + 1 | 패키징 1회 = 폴더 1개. 규칙은 [A000020-convention](../conventions/A000020_unreal_folder_structure.md) 5장 |
| ☐ | 저장소 루트까지의 경로가 짧고 한글 · 공백이 없는지 본다 | 경로가 길면 Windows 의 260자 제한에 걸려 쿠킹이 실패할 수 있다. 버전 폴더 이름이 약 20자를 더한다 |
| ☐ | 디스크 여유 **10 GB 이상** (저장소가 있는 드라이브) | 쿠킹 중간물이 `Project_JUN/Saved/Cooked` 에, 결과물이 `Build/` 에 쌓인다. 버전마다 결과물 전체 크기가 든다 |

**끝내는 방법 — `Esc` 로 종료** (권장, 5분)

`BP_JUN_PlayerController` 의 Event Graph 에 더한다.

```
키보드 이벤트 Escape   [Pressed]      (그래프 우클릭 → "Escape" 검색 → Keyboard Events 아래 항목)
  → Quit Game   (Specific Player = Self 또는 비움, Quit Preference = Quit)
```

- 테스트용 임시 장치다. 입력 액션(`IA_*`)으로 만들지 않고 키 이벤트로 둔다 — 메뉴가 생기면 지운다.
- 에디터 Play 에서 `Esc` 는 원래 "Play 종료" 단축키라 이 노드가 실행되지 않는다. 동작 확인은 빌드에서 한다.

**완료 조건** — P5-8 6줄 통과, 전부 저장, `Build/` 아래 이번 버전 폴더 생성.

### K1. 시작 레벨 지정 (5분)

**Edit → Project Settings → Project → Maps & Modes**

| ☐ | 항목 | 값 | 메모 |
|---|------|----|------|
| ☐ | **Game Default Map** | `LVL_JUN_AnimTest` | 빌드된 게임이 처음 여는 레벨 |
| ☐ | Editor Startup Map | (선택) `LVL_JUN_AnimTest` | 에디터를 열 때 뜨는 레벨. 빌드와 무관 |
| ☐ | Default GameMode | **건드리지 않는다** | `LVL_JUN_AnimTest` 의 World Settings → GameMode Override = `BP_JUN_GameMode` 가 이 값을 이긴다 |

- 이 설정은 `Config/DefaultEngine.ini` 에 저장된다. **git 이 추적하는 파일**이므로 다른 PC 에도 전달된다.
- 그 결과 Common 설정이 `000000_Common` 의 레벨을 가리킨다. 템플릿 레벨(`Lvl_ThirdPerson`)을 더는 기본으로 쓰지 않는다는 뜻이고, 이 프로젝트의 방향과 맞다.

**완료 조건** — `DefaultEngine.ini` 의 `GameDefaultMap` 이 `/Game/JUN/000000_Common/Level/LVL_JUN_AnimTest` 로 바뀜.

### K2. 패키징 설정 (10분)

**Edit → Project Settings → Project → Packaging** (일부 항목은 섹션 아래 `▼ Advanced` 를 펼쳐야 보인다)

| ☐ | 항목 | 값 | 이유 |
|---|------|----|------|
| ☐ | **Build Configuration** | `Development` | 결정 ② |
| ☐ | **List of maps to include in a packaged build** | `+` → `LVL_JUN_AnimTest` **하나만** | 결정 ③. 비워 두면 조건에 따라 `Content/` 의 모든 레벨이 쿠킹 대상이 될 수 있다 |
| ☐ | Use Pak File | ✅ (기본값) | 콘텐츠를 파일 몇 개로 묶는다 |
| ☐ | Full Rebuild | ✗ (기본값) | 두 번째 빌드부터 바뀐 것만 다시 쿠킹한다 |
| ☐ | Include Prerequisites Installer | ✅ (기본값) | 다른 PC 에서 실행할 때 필요한 런타임 설치 파일을 함께 넣는다 |
| ☐ | For Distribution | ✗ | Shipping 최종본에서만 켠다(K5) |

- 이 설정은 `Config/DefaultGame.ini` 에 저장된다. git 이 추적한다.
- 이 표에 없는 항목은 기본값 그대로 둔다.

**(선택) 프로젝트 이름 · 창 제목** — Project Settings → Project → Description 의 `Project Displayed Title` 에 `Project JUN` 을 넣으면 창 제목이 바뀐다. 첫 빌드에서는 건너뛰어도 된다.

**완료 조건** — `DefaultGame.ini` 에 `[/Script/UnrealEd.ProjectPackagingSettings]` 절이 생기고 `MapsToCook` 에 `LVL_JUN_AnimTest` 한 줄.

### K3. 패키징 실행 (첫 회 10 ~ 40분 예상)

1. 툴바 **Platforms → Windows** 를 펼친다.
2. 위쪽 **Binary Configuration** 이 `Use Project Setting (Development)` 또는 `Development` 인지 본다.
3. **Package Project** 를 누른다.
4. 폴더 선택 창에서 K0 에서 정한 결과물 폴더를 고른다.
5. 화면 오른쪽 아래에 **"Packaging project for Windows…"** 알림이 뜬다. 알림의 **Show Output Log** 를 눌러 진행을 본다.
   - 로그는 `UATHelper: Packaging (Windows):` 로 시작하는 줄로 흘러간다.
   - 순서는 (컴파일) → `Cook` → `Stage` → `Package` → `Archive` 이고, 대부분의 시간이 `Cook` 의 셰이더 컴파일에서 든다.
6. 끝나면 알림이 **"Packaging complete!"** 로 바뀐다. 로그 끝에는 `BUILD SUCCESSFUL` 이 있다.
   실패하면 **"Packaging failed"** — 6장.

| ☐ | 지킬 것 |
|---|---------|
| ☐ | 진행 중에 **에디터를 닫지 않는다.** 에셋을 저장하지도 않는다 |
| ☐ | 실패하면 로그 창에서 **`Error:`** 를 검색해 **가장 위의 것**을 본다. 맨 아래의 `Unknown Cook Failure` · `ExitCode=25` 는 결과일 뿐 원인이 아니다 |
| ☐ | 전체 로그 파일 위치를 알아 둔다 — 엔진 설치 폴더가 아니라 사용자 폴더의 `AppData\Roaming\Unreal Engine\AutomationTool\Logs\…\Log.txt` (5.8 에서 위치가 다르면 Output Log 첫 부분의 `Log location:` 줄을 따른다) |

> 이 계획서를 쓴 PC 는 2026-12-15 하루에 예기치 않은 종료가 여러 번 있었다([B000050-review](../review/B000050_character_p5-3_p5-4_r1.md) 진단).
> 패키징 중에 PC 가 꺼져도 프로젝트 에셋은 상하지 않는다(쿠킹은 원본을 읽기만 한다). 다시 켜서 K3 을 처음부터 다시 하면 된다.
> 결과가 이상하면 K2 의 **Full Rebuild 를 한 번 켜고** 다시 빌드한다.

**완료 조건** — "Packaging complete", 결과물 폴더에 `Windows/` 폴더가 생김.

> **피드백 기록**
> - [B000070-review](../review/B000070_packaging_k3_r1.md) — 2026-12-16, 첫 패키징 실패: 컴파일 성공(위험 1 해소) · 쿠킹 584개 완주 뒤 `GameFeatureData` 오류로 실패 · K1 K2 가 설정 파일에 없음

### K4. 실행 · 확인 (15분)

**결과물 구조** (Development · Windows 기준)

```
<결과물 폴더>/Windows/
├── Project_JUN.exe                 ← 이것을 실행한다 (작은 실행기)
├── Engine/                         엔진 런타임 · 필수 설치 파일
└── Project_JUN/
    ├── Binaries/Win64/             진짜 게임 실행 파일
    ├── Content/Paks/               쿠킹된 콘텐츠 (.pak · .utoc · .ucas)
    └── Saved/Logs/                 실행하면 생긴다 — 빌드의 로그 (Development 만)
```

**에디터를 완전히 끄고** `Project_JUN.exe` 를 실행한다(에디터가 켜져 있으면 "에디터 덕분에 되는 것" 과 구별이 안 된다).

| ☐ | 확인 | 안 되면 |
|---|------|---------|
| ☐ | `LVL_JUN_AnimTest` 에서 Vivian 으로 시작한다 | 템플릿 레벨 · 마네킹 → K1 의 Game Default Map. 검은 화면 · 공중의 카메라 → 레벨의 Player Start, World Settings 의 GameMode Override |
| ☐ | WASD · 마우스 · Shift · Space · 좌클릭이 에디터 Play 와 같다 | 입력만 안 됨 → 6장 "입력" 줄 |
| ☐ | Idle · 걷기 · 뛰기 · 점프 · 공격 애니메이션이 나온다 | A 포즈 → `ABP_Vivian` 의 `AnimSet` 칸 저장 여부, K3 전에 Save All 을 했는지 |
| ☐ | `Esc` 로 종료된다 (K0 에서 넣었다면) | `Alt+F4` |
| ☐ | `~` 키로 콘솔이 열린다 → `stat fps` 입력 | Development 가 아닌 구성으로 빌드된 것 |
| ☐ | `Project_JUN/Saved/Logs/Project_JUN.log` 에서 `Error` · `Warning: Accessed None` 검색 | 나오면 그 줄을 그대로 기록 — 다음 피드백의 근거 |

**알아 둘 조작** — `Alt+Enter` 창 모드 전환 · `Alt+F4` 강제 종료 · 콘솔에서 `r.SetRes 1280x720w` 로 창 크기 지정 · `showdebug animation` 은 Development 에서만.
작은 · 중간 · 큰 창을 `.bat` · 키 · 첫 실행 기본값으로 고르는 장치는 [B000020-plan](B000020_window_size_presets_plan.md).

**완료 조건** — 위 6줄 통과. 결과물 폴더 크기와 빌드에 걸린 시간을 이 문서 7장에 적는다.

### K5. Shipping 빌드 (선택 — 남에게 줄 때)

K4 가 통과한 뒤에만 한다.

| ☐ | 작업 |
|---|------|
| ☐ | Platforms → Windows → Binary Configuration = **Shipping** (또는 K2 의 Build Configuration) |
| ☐ | 결과물 폴더를 **새 버전 폴더**로 (예 `Build\v003_Ship_<날짜>`) — Development 와 섞이지 않게 |
| ☐ | Package Project → K4 표를 다시 본다 |

- Shipping 에는 **콘솔 · `stat` · 화면 디버그 문자 · 실행 폴더의 로그가 없다.** `Print String` 도 화면에 나오지 않는다.
- 전달할 때는 `Windows/` 폴더 전체를 압축한다. `.exe` 하나만 보내면 실행되지 않는다.
- 받는 PC 에서 "런타임이 없다" 는 오류가 나면 `Engine/Extras/Redist/` 아래의 설치 파일을 먼저 실행한다(K2 의 Include Prerequisites Installer 로 들어가는 파일. 정확한 폴더 이름은 결과물에서 확인).

---

## 4. 위험 · 미확인 사항

| # | 위험 | 영향 | 대응 |
|---|------|------|------|
| 1 | **기본값이 아닌 플러그인 때문에 컴파일이 필요할 수 있다.** 블루프린트 전용 프로젝트는 엔진에 들어 있는 미리 만든 게임 실행 파일을 쓰는데, `.uproject` 가 기본 구성에 없는 런타임 플러그인(`GameplayStateTree` · `ModelContextProtocol`)을 켜면 에디터가 프로젝트 전용 실행 파일을 **임시로 컴파일**하려 한다 | Visual Studio 와 C++ 빌드 도구가 필요하다. 설치돼 있어도 UE 5.8 이 요구하는 버전과 맞지 않으면 K3 의 첫 단계에서 실패한다. **이 프로젝트에서 실제로 컴파일이 일어나는지는 확인하지 못했다** — 첫 빌드 로그로 판가름 난다 | 6장 "컴파일" 줄. 근본 대응은 게임에 필요 없는 플러그인을 게임 타깃에서 빼는 것(아래). **2026-12-16 첫 빌드에서 확인 — 컴파일이 일어났고 성공했다** (34초, Visual Studio 2026 의 14.44 툴체인. [B000070-review](../review/B000070_packaging_k3_r1.md) 2.1) |
| 2 | 에디터 도구 플러그인(`ModelContextProtocol` · `AllToolsets`)이 **게임 빌드에 함께 들어간다** | 용량이 늘고, 실행 중 MCP 서버(포트 8000)를 여는 코드가 게임에 포함될 수 있다 | `.uproject` 에서 두 플러그인에 `"TargetAllowList": ["Editor"]` 를 더한다(`ModelingToolsEditorMode` 에 이미 쓰인 방식). **`.uproject` 는 git 추적 파일이고 MCP 연결에 영향을 줄 수 있으므로**, 첫 빌드가 실패하거나 포트가 열리는 것을 확인한 뒤에 사용자가 정한다. 이 제한은 **쿠킹 오류에는 효과가 없다** — 쿠킹은 에디터 프로세스가 하므로 에디터 전용 플러그인도 로드된다 |
| 3 | Experimental 플러그인의 쿠킹 오류 | K3 실패 | 오류 줄의 플러그인 이름을 보고 2번 대응 |
| 4 | **레벨이 `JUN/` 밖의 템플릿 콘텐츠를 참조한다** (`CubeColors` · `Materials` · `ThirdPerson` · `LevelPrototyping`) | 빌드에는 문제없다(참조를 따라 포함된다). 다만 이 폴더들은 git 에 올라가지 않으므로 **다른 PC 에서 레벨을 열면 재질이 빠져 보일 수 있다**. A000010-plan P1 은 `LevelPrototyping` 만 레벨 안에서 허용했다 | 급하지 않다. 정리하려면 `CubeColors` · `Materials` · `ThirdPerson` 재질을 `LevelPrototyping` 재질로 바꾸거나 `000000_Common` 으로 옮긴다 |
| 5 | 패키징 중 PC 종료 | 빌드 중단 | K3 의 메모 — 다시 실행. 에셋은 안전 |
| 6 | 이 문서의 메뉴 이름 · 결과물 구조 · 로그 위치 | 5.8 에서 다를 수 있다 | 다르면 그 줄에 적는다 |

---

## 5. git 에 남는 것 · 남지 않는 것

| 파일 | git | 메모 |
|------|-----|------|
| `Config/DefaultEngine.ini` (K1) · `Config/DefaultGame.ini` (K2) | **추적** — 커밋한다 | 다른 PC 도 같은 설정으로 빌드한다 |
| `BP_JUN_PlayerController.uasset` (K0 의 `Esc`) | 에셋 — 이 저장소의 에셋 푸시 규칙을 따른다 | |
| `Project_JUN/Saved/Cooked` · `Saved/StagedBuilds` · `Intermediate` | 제외됨 (`.gitignore`) | 지워도 다음 빌드에서 다시 만든다 |
| `.gitignore` 의 `/Build/` 줄 | **추적** — 커밋한다 | 모든 PC 에서 결과물 폴더가 제외된다 |
| 결과물 폴더 `Build/` (저장소 루트) | 제외됨 (`.gitignore` 의 `/Build/`) | 버전 폴더 · `BuildInfo.txt` · 로그 사본 전부 git 에 남지 않는다. **버전 이력은 7장 표가 맡는다** — `Build/` 를 지워도 표는 남는다 |

---

## 6. 문제 해결

| 증상 (로그에서 찾을 말) | 원인 | 대응 |
|--------------------------|------|------|
| Platforms 메뉴의 Windows 에 경고 · `SDK Not Setup` · `Unable to find valid SDK` | Windows SDK 없음 | Visual Studio Installer → **Desktop development with C++** 워크로드(Windows SDK 포함) 설치 후 에디터 재시작 |
| **컴파일** — `requires a temporary target` · `Unable to find a valid toolchain` · `No compatible Visual Studio` · `error C…` · `error MSB…` | 4장 위험 1 | ① VS Installer 에서 **Desktop development with C++** · **Game development with C++** 워크로드 설치. ② 그래도 안 되면 로그가 요구하는 컴파일러 버전을 VS Installer 의 Individual components 에서 설치. ③ 4장 위험 2 의 `TargetAllowList` 로 플러그인을 에디터 전용으로 제한하고 다시 시도 |
| `Plugin '…' failed to load because module '…' could not be found` (실행할 때) | 런타임 플러그인 모듈이 빌드에 없음 | 위와 같음 (③ 이 가장 빠르다) |
| `LogCook: Error:` + 에셋 경로 | 그 에셋이 깨졌거나 참조가 끊김 | 에디터에서 그 에셋을 열어 컴파일 · 저장. 쓰지 않는 에셋이면 K2 의 맵 목록이 한 장인지 확인 |
| `Unknown Cook Failure` · `ExitCode=25` 만 보임 | 결과 요약 줄 | 로그 **위쪽**에서 첫 `Error:` 를 찾는다. 쿠킹의 원인은 UAT 로그 폴더의 **`Cook-<날짜-시각>.txt`** 에 있다 |
| `LogGameFeatures: Error: Asset manager settings do not include a rule for assets of type GameFeatureData` (쿠킹은 끝까지 가는데 `Cook failed`) | `AllToolsets` → `GameFeaturesToolset` → `GameFeatures` 플러그인이 켜져 있는데 Asset Manager 에 `GameFeatureData` 항목이 없다. 에디터를 켤 때도 나는 오류이고, 쿠킹에서는 `Error` 하나로 실패가 된다 (2026-12-16 첫 빌드) | Project Settings → Game → Asset Manager → Primary Asset Types to Scan 에 `GameFeatureData` 를 더한다 — [B000070-review](../review/B000070_packaging_k3_r1.md) 고칠 것 1 |
| 경로가 너무 길다는 오류 (`path too long` · `260`) | 결과물 폴더 경로가 김 | 더 짧은 폴더로 (K0) |
| 실행하면 템플릿 레벨 · 마네킹 | Game Default Map | K1 |
| 실행하면 검은 화면 | 시작 레벨이 쿠킹되지 않았거나 Player Start 없음 | K2 의 맵 목록, 레벨의 Player Start |
| **입력**만 안 됨 (에디터에서는 됨) | 창이 포커스를 못 받았거나 IMC 등록 실패 | 화면을 한 번 클릭. 빌드 로그에서 `Accessed None` 검색 → [B000060-review](../review/B000060_character_p5-5_p5-8_r1.md) 고칠 것 1 |
| 재질이 회색 체크무늬 | 재질이 쿠킹에서 빠짐 | 그 재질이 레벨에서 실제로 참조되는지. 4장 위험 4 |
| 첫 실행이 느리고 버벅임 | 셰이더 · PSO 가 처음 만들어지는 중 | 정상. 두 번째 실행에서 비교 |

---

## 7. 실행 기록 (빌드할 때 채운다)

패키징이 **성공할 때마다 한 줄**. 이 표가 버전 목록이다 (`Build/` 는 git 에 없다).

| 버전 (폴더 이름) | 날짜 | 구성 | 커밋 | 걸린 시간 | 결과물 크기 | 컴파일이 일어났나 (위험 1) | 메모 |
|------------------|------|------|------|-----------|-------------|-----------------------------|------|
| `v001_Dev_<날짜>` | | Development | | | | | |

- **버전** — `Build/` 아래 폴더 이름 그대로. 번호는 구성과 상관없이 하나로 이어 붙인다 (Dev 다음에 Ship 을 만들면 `v002_Ship_…`).
- **커밋** — 빌드할 때의 `git rev-parse --short HEAD`. 커밋하지 않은 에셋 변경이 있으면 메모에 적는다 (해시만으로는 빌드 내용이 정해지지 않는다).
- **실패한 빌드는 줄을 만들지 않는다.** 버전 폴더를 비우고 같은 번호로 다시 한다. 실패 원인은 메모나 피드백 문서에.
- 같은 내용을 버전 폴더의 `BuildInfo.txt` 에도 적고, 패키징 로그(K3 의 `Log.txt`)를 `UAT_Log.txt` 로 복사해 둔다 — 형식은 [A000020-convention](../conventions/A000020_unreal_folder_structure.md) 5.3.

---

## 8. 참고 — 명령줄로 같은 빌드 하기

에디터 메뉴가 내부에서 부르는 것은 엔진의 `RunUAT` 스크립트다. 에디터를 띄우지 않고 빌드할 때 쓴다. **K3 이 한 번 성공한 뒤에** 시도한다.
옵션은 UE 5.x 기준이고 5.8 에서 확인하지 않았다 — K3 의 Output Log 맨 위에 실제로 실행된 명령이 찍히므로 그것과 비교해 맞춘다.

```
"<엔진 설치 폴더>\Engine\Build\BatchFiles\RunUAT.bat" BuildCookRun ^
  -project="<저장소>\Project_JUN\Project_JUN.uproject" ^
  -platform=Win64 -clientconfig=Development ^
  -build -cook -stage -pak -archive ^
  -archivedirectory="<결과물 폴더>" ^
  -map=LVL_JUN_AnimTest
```

- `<엔진 설치 폴더>` 는 Epic Games Launcher 로 설치한 UE 5.8 의 위치다. PC 마다 다르다.
- `-clientconfig=Shipping` 으로 바꾸면 K5 와 같다.

---

## 9. 이 계획서 뒤

1. [A000020-plan](A000020_foot_ik_control_rig_plan.md) (Foot IK) 진행.
2. Foot IK 가 에디터에서 동작하면 **K3 → K4 를 다시** 실행한다. Control Rig 는 플러그인 · 쿠킹 대상이 늘어나는 변화라, 여기서 깨지면 원인이 그쪽이다.
3. 그때 결과를 7장 표에 한 줄 더한다.
