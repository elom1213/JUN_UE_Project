---
id: B000020-plan
title: 빌드 화면 크기 전환 계획서 — 작은 · 중간 · 큰 창
type: plan
status: 계획
created: 2026-12-16
updated: 2026-12-16
engine: UE 5.8.4
tags: [unreal, packaging, build, window, resolution, game-user-settings]
---

# B000020 — 빌드 화면 크기 전환 계획서 (작은 · 중간 · 큰 창)

> **상태** 계획 · **생성** 2026-12-16 · **엔진** UE 5.8.4
> **앞 문서** [B000010-plan](B000010_windows_packaging_build_plan.md) (Windows 패키징) — 이 문서는 그 빌드에 **창 크기를 고르는 장치**를 더한다.

---

## 0. 목표 · 결론 먼저

**목표** — 패키징한 `Project_JUN.exe` 를 **작은 창 · 중간 창 · 큰 창** 세 가지 크기로 볼 수 있다.

**크기**

| 이름 | 크기 | 쓰는 때 |
|------|------|---------|
| 작은 창 | **1280 × 720** | 에디터 · 문서 옆에 띄워 놓고 볼 때 |
| 중간 창 | **1600 × 900** | 기본. 처음 실행하면 이 크기 |
| 큰 창 | **1920 × 1080** | 자세히 볼 때 · 녹화 |
| (전체 화면) | 모니터 크기 | `Alt+Enter` — 엔진에 이미 있다 |

- 셋 다 **16:9, 창 모드**다. 카메라 화각 · UI 비율이 크기마다 같아서 비교가 된다.
- 숫자는 바꿔도 된다. 창이 모니터보다 크면 엔진이 화면에 맞게 줄인다 — **큰 창은 FHD(1920 × 1080) 모니터에서는 창으로 다 들어가지 않는다** (제목 표시줄 몫). 그 모니터에서는 전체 화면을 쓴다.

**결론 — 세 방법이 있고, B + C 를 한다. A 는 아무것도 고치지 않고 지금 쓸 수 있다.**

| 방법 | 무엇 | 언제 바뀌나 | 프로젝트 수정 | Shipping | 판단 |
|------|------|-------------|---------------|----------|------|
| **A. 실행 인자** | `Project_JUN.exe -Windowed -ResX=1280 -ResY=720` 을 담은 `.bat` 3개 | 실행할 때 | 없음 | 됨 | **바로 쓴다.** 다시 빌드할 필요가 없다 |
| **B. 실행 중 키** | `F6` · `F7` · `F8` 로 크기 전환 (Game User Settings) | 실행 중 | `BP_JUN_PlayerController` | 됨 | **채택.** 끄지 않고 바꾼다 |
| **C. 첫 실행 기본값** | `Config/DefaultGameUserSettings.ini` 로 "처음엔 중간 창" | 첫 실행 | 설정 파일 1개 | 됨 | **채택.** 안 하면 처음에 전체 화면으로 뜬다 |
| D. 콘솔 | `~` → `r.SetRes 1280x720w` | 실행 중 | 없음 | **안 됨** | Development 에서 임시로만 |

**근거 (5.8 엔진 소스로 확인)**

- A — `GameEngine.cpp` 의 `ConditionallyOverrideSettings` · `DetermineGameWindowResolution` 이 `-Windowed` · `-FullScreen` · `-ResX=` · `-ResY=` · `-Res=` 를 읽는다.
- B — `GameUserSettings.h` 의 `SetScreenResolution` · `SetFullscreenMode` · `ApplyResolutionSettings` · `SaveSettings`.
- C — `GameUserSettings.cpp` 의 `PreloadResolutionSettings` 가 창을 만들기 전에 `GameUserSettings` 설정에서 `Version` · `FullscreenMode` · `ResolutionSizeX` · `ResolutionSizeY` 를 읽는다. **`Version` 이 5 가 아니면 나머지를 읽지 않는다.** 기본 창 모드는 `WindowedFullscreen` (그래서 아무 설정이 없으면 전체 화면).

---

## 1. 단계

☐ 는 진행표. 메뉴 · 노드 이름은 5.8 에디터에서 하나씩 눌러 확인한 것이 아니다 — 다르면 그 줄에 적는다.

### W1. 방법 A — 실행 인자 `.bat` (5분, 다시 빌드하지 않는다)

버전 폴더의 `Windows/` **옆**에 `.bat` 세 개를 둔다 ([A000020-convention](../conventions/A000020_unreal_folder_structure.md) 5장 — 기록 파일과 같은 자리).

```
Build/v001_Dev_<날짜>/
├── Windows/
├── Run_Small.bat
├── Run_Medium.bat
└── Run_Large.bat
```

`Run_Small.bat`

```bat
@echo off
start "" "%~dp0Windows\Project_JUN.exe" -Windowed -ResX=1280 -ResY=720
```

`Run_Medium.bat` 은 `-ResX=1600 -ResY=900`, `Run_Large.bat` 은 `-ResX=1920 -ResY=1080`.

| ☐ | 작업 |
|---|------|
| ☐ | `.bat` 3개를 만든다 |
| ☐ | 각각 실행해 창 크기가 다른지 본다 |

- `%~dp0` 는 `.bat` 이 있는 폴더다. 버전 폴더를 통째로 옮기거나 다른 버전 폴더로 복사해도 그대로 동작한다.
- 창 위치를 정하려면 `-WinX=100 -WinY=100` 을 더한다.
- 한 줄로 쓰려면 `-Res=1280x720w` (`w` = 창 모드, `f` = 전체 화면).
- **실행 인자는 저장된 설정을 이긴다.** B 로 크기를 바꿔 저장해 두어도 `.bat` 로 켜면 `.bat` 의 크기로 뜬다.
- 남에게 줄 때 `Windows/` 만 압축하면 `.bat` 은 빠진다. 같이 주려면 `.bat` 을 `Windows/` 안에 넣고 경로를 `"%~dp0Project_JUN.exe"` 로 바꾼다.

**완료 조건** — `.bat` 세 개가 세 가지 크기로 띄운다.

### W2. 방법 B — 실행 중 키로 전환 (20분)

`BP_JUN_PlayerController` 에 더한다. [B000010-plan](B000010_windows_packaging_build_plan.md) K0 의 `Esc` 종료와 같은 자리, 같은 성격(테스트용 장치)이다.

**키** — `F6` 작은 창 · `F7` 중간 창 · `F8` 큰 창.
`F1` ~ `F5` · `F9` 는 Development 빌드에서 엔진의 디버그 뷰 모드(`BaseInput.ini` 의 `DebugExecBindings` — `F1` 와이어프레임 … `F5` 셰이더 복잡도, `F9` 스크린샷)에 묶여 있어 피했다. 숫자 키는 나중에 게임 입력으로 쓸 수 있어 남겨 둔다.

**① 함수 `SetWindowSize`** — My Blueprint → Functions `+`

| 입력 | 타입 |
|------|------|
| `Width` | Integer |
| `Height` | Integer |

```
SetWindowSize(Width, Height)
  → Get Game User Settings                                   (반환값을 아래 네 노드의 Target 에 연결)
  → Set Screen Resolution     Resolution = Make IntPoint(X = Width, Y = Height)
  → Set Fullscreen Mode       In Fullscreen Mode = Windowed
  → Apply Resolution Settings Check for Command Line Overrides = ✗
  → Save Settings
```

**② Event Graph**

```
키보드 이벤트 F6 [Pressed] → SetWindowSize(1280,  720)
키보드 이벤트 F7 [Pressed] → SetWindowSize(1600,  900)
키보드 이벤트 F8 [Pressed] → SetWindowSize(1920, 1080)
```

| ☐ | 작업 | 메모 |
|---|------|------|
| ☐ | 함수 `SetWindowSize` | 노드 다섯 개. `Make IntPoint` 는 `Resolution` 핀을 우클릭 → Split Struct Pin 으로 대신해도 된다 |
| ☐ | 키 이벤트 3개 | 그래프 우클릭 → `F6` 검색 → Keyboard Events 아래 항목 |
| ☐ | Compile · Save | |

- **`Check for Command Line Overrides` 는 끈다.** 켜면 `.bat` 로 실행했을 때 실행 인자의 크기가 다시 덮어써서 키가 먹지 않는 것처럼 보인다.
- **`Save Settings`** 가 있으면 마지막으로 고른 크기를 기억해 다음 실행에 그 크기로 뜬다. 매번 기본 크기로 시작하길 원하면 이 노드를 뺀다.
- 입력 액션(`IA_*`)으로 만들지 않고 키 이벤트로 둔다 — 설정 메뉴가 생기면 이 장치는 지운다. 그때도 `SetWindowSize` 함수는 그대로 쓴다.
- **에디터 뷰포트의 Play 에서는 확인할 수 없다** (창이 에디터 것이다). 툴바 Play 옆 `⋮` → **Standalone Game** 으로 띄우거나 빌드에서 본다.
- 저장되는 곳 — Development 빌드는 `<버전 폴더>/Windows/Project_JUN/Saved/Config/Windows/GameUserSettings.ini`. 이 파일을 지우면 C 의 기본값으로 돌아간다. (Shipping 은 사용자 폴더 `AppData\Local\Project_JUN\Saved\…` — 빌드에서 확인)

**완료 조건** — Standalone Game 에서 `F6` · `F7` · `F8` 로 창 크기가 바뀐다.

### W3. 방법 C — 첫 실행을 중간 창으로 (5분)

`Project_JUN/Config/DefaultGameUserSettings.ini` 를 **새로 만든다** (에디터 메뉴에 없는 파일이라 직접 만든다).

```ini
[/Script/Engine.GameUserSettings]
Version=5
FullscreenMode=2
LastConfirmedFullscreenMode=2
ResolutionSizeX=1600
ResolutionSizeY=900
LastUserConfirmedResolutionSizeX=1600
LastUserConfirmedResolutionSizeY=900
```

| 키 | 뜻 |
|----|----|
| `Version=5` | 설정 형식 버전(`UE_GAMEUSERSETTINGS_VERSION`). **없거나 다르면 이 절 전체가 무시되고 전체 화면으로 뜬다.** 엔진을 올린 뒤 기본값이 안 먹으면 이 숫자부터 본다 |
| `FullscreenMode=2` | `0` 전체 화면 · `1` 창 전체 화면(테두리 없음) · `2` 창 |
| `ResolutionSizeX` · `Y` | 창 크기 |
| `LastConfirmed…` · `LastUserConfirmed…` | "확인된 마지막 값". 위와 같은 값으로 둔다 |

| ☐ | 작업 |
|---|------|
| ☐ | 파일을 만든다 |
| ☐ | 에디터가 켜져 있었다면 다시 켠다 (설정 파일은 시작할 때 읽는다) |

- git 이 추적하는 파일이다 — 다른 PC 의 빌드도 중간 창으로 시작한다.
- 이 값은 **저장된 설정이 없을 때만** 쓰인다. B 의 `Save Settings` 로 한 번 저장하면 그쪽이 이긴다.
- **미확인** — 창을 만들기 전 단계(`PreloadResolutionSettings`)가 이 키들을 읽는 것은 소스로 확인했다. `Config/DefaultGameUserSettings.ini` 가 패키징 결과에 실제로 실려 읽히는지는 **빌드에서 확인**한다(W4). 안 되면 4장.

**완료 조건** — 파일이 있고, W4 에서 첫 실행이 1600 × 900 창.

### W4. 다시 패키징 · 확인 (B000010-plan K3 → K4)

W2 · W3 은 프로젝트를 바꾸므로 **새 버전 폴더에 다시 패키징**한다. W1 의 `.bat` 은 새 버전 폴더로 복사한다.

| ☐ | 확인 | 안 되면 |
|---|------|---------|
| ☐ | `Project_JUN.exe` 를 그냥 실행 → **1600 × 900 창**으로 뜬다 | 전체 화면 → W3 의 `Version`, 4장 |
| ☐ | `F6` → 1280 × 720, `F7` → 1600 × 900, `F8` → 1920 × 1080 | 반응 없음 → 창을 한 번 클릭(포커스). W2 의 Compile · Save 를 패키징 전에 했는지 |
| ☐ | `F6` 으로 바꾸고 끈 뒤 다시 실행 → 작은 창으로 뜬다 | `Save Settings` 노드 |
| ☐ | `Run_Large.bat` 으로 실행 → 저장된 크기와 상관없이 큰 창 | `.bat` 의 경로 · 인자 |
| ☐ | `.bat` 으로 켠 뒤에도 `F6` 이 먹는다 | `Check for Command Line Overrides` 가 켜져 있다 |
| ☐ | `Alt+Enter` → 전체 화면, 다시 `Alt+Enter` → 창 | |
| ☐ | 크기를 바꿔도 캐릭터 · 카메라 화각이 같고 화면이 찌그러지지 않는다 | 창 크기가 16:9 가 아니다 |

**완료 조건** — 위 7줄 통과. B000010-plan 7장 실행 기록 표에 새 버전 한 줄.

---

## 2. 방법 D — 콘솔 (참고)

Development 빌드에서 `~` → 아래 입력. 프로젝트를 고치지 않고 임의의 크기를 시험할 때 쓴다.

```
r.SetRes 1280x720w        창
r.SetRes 1920x1080f       전체 화면
r.SetRes 2560x1440wf      창 전체 화면 (테두리 없음)
```

Shipping 에는 콘솔이 없다.

---

## 3. git 에 남는 것

| 파일 | git | 메모 |
|------|-----|------|
| `Config/DefaultGameUserSettings.ini` (W3) | **추적** — 커밋한다 | |
| `BP_JUN_PlayerController.uasset` (W2) | 에셋 — 이 저장소의 에셋 푸시 규칙을 따른다 | |
| `Run_*.bat` (W1) | 제외됨 (`Build/` 안) | 버전 폴더를 새로 만들 때 복사한다. 원본을 저장소에 두고 싶으면 그때 자리를 정한다 |
| 빌드의 `Saved/Config/Windows/GameUserSettings.ini` | 제외됨 (`Build/` 안) | 실행 중 저장되는 사용자 설정 |

---

## 4. 문제 해결

| 증상 | 원인 | 대응 |
|------|------|------|
| W3 을 했는데 첫 실행이 전체 화면 | `Version` 이 없거나 5.8 의 값과 다르다 · 파일이 빌드에 실리지 않았다 · 예전에 저장된 `GameUserSettings.ini` 가 남아 있다 | ① `Version=5` 확인. ② 빌드의 `Saved/Config/Windows/GameUserSettings.ini` 를 지우고 다시 실행. ③ 그래도 안 되면 `BP_JUN_PlayerController` 의 `BeginPlay` 끝에서 `SetWindowSize(1600, 900)` 을 한 번 부른다 (대신 `Save Settings` 로 기억한 크기는 매번 덮인다) |
| 키를 눌러도 크기가 안 바뀐다 (에디터) | 뷰포트 Play 다 | Standalone Game 또는 빌드에서 확인 |
| `.bat` 으로 켜면 키가 안 먹는다 | `Check for Command Line Overrides` ✅ | 끈다 (W2) |
| 큰 창이 화면 밖으로 나가거나 줄어든다 | 모니터(또는 작업 영역)가 창보다 작다 | 그 모니터에서는 `Alt+Enter`. 또는 큰 창 숫자를 줄인다 |
| 창은 커졌는데 화면이 흐리다 | 해상도 스케일(Resolution Quality)이 100 미만 | 콘솔 `r.ScreenPercentage 100` 으로 확인. 지금 프로젝트는 건드린 적이 없어 기본값 |
| `F6` ~ `F8` 이 다른 동작을 한다 | 디버그 키와 겹침 (5.8 `BaseInput.ini` 에는 없다) | 다른 키로 바꾼다 |

---

## 5. 미확인 사항

- `DefaultGameUserSettings.ini` 가 패키징 결과에 실려 첫 실행에 적용되는지 (W4 첫 줄).
- Shipping 빌드에서 설정이 저장되는 정확한 경로.
- W2 의 노드 이름 · 핀 이름이 5.8 에디터에서 그대로인지 (C++ 함수 이름은 소스로 확인했다).
- 모니터 배율(Windows 디스플레이 배율 125% · 150%)에서 창의 실제 크기 — 엔진은 픽셀 기준으로 만들므로 배율이 높은 모니터에서는 창이 작아 보일 수 있다.

---

## 6. 실행 기록 (할 때 채운다)

| 날짜 | 단계 | 결과 | 메모 |
|------|------|------|------|
| | W1 | | |
| | W2 · W3 · W4 | | |
