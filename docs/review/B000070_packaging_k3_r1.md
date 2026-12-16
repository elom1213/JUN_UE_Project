---
id: B000070-review
title: B000010-plan K3 피드백 1회차 — 첫 패키징 실패 (Cook failed · GameFeatureData · K1 K2 미반영)
type: review
status: 진행
created: 2026-12-16
updated: 2026-12-16
target: B000010-plan
phase: [K1, K2, K3]
round: 1
tags: [unreal, packaging, cook, game-features, asset-manager, review]
---

# B000070 — B000010-plan K3 피드백 1회차 (첫 패키징 실패: Cook failed)

> **상태** 진행 (고칠 것 2개 반영 대기 — 4장)
> **대상** [B000010-plan](../plan/B000010_windows_packaging_build_plan.md) K3 (원인 하나는 K1 · K2 에 있다) · **작업** 사용자, 에디터 · **피드백** 2026-12-16
> **이전 회차** 없음 · **짝 문서** [A000030-review](A000030_first_packaging_cook_failure_review.md) (상황 · 원인을 찾은 과정 · 해결 선택지)

---

## 0. 요청

> 플랜대로 빌드했는데 아래 오류가 발생해
>
> UATHelper: Error: Packaging (Windows): Cook failed.
> (see C:\Users\USER\AppData\Roaming\Unreal Engine\AutomationTool\Logs\C+Program+Files+Epic+Games+UE_5.8\Log.txt for full exception trace)
> UATHelper: Packaging (Windows): AutomationTool exiting with ExitCode=25 (Error_UnknownCookFailure)
> UATHelper: Packaging (Windows): BUILD FAILED
> PackagingResults: Error: Unknown Cook Failure
>
> 또 다른 로그리포트가 있으면 검사하고 오류 원인 파악해

## 1. 진단

**어떤 상황인가** — 컴파일은 성공했고, 쿠킹도 **584개 패키지를 전부 끝냈다.** 그런데 쿠킹 프로세스가 시작할 때 `Error` 한 종류를 로그에 남겼고, 그 때문에 종료 코드 1 로 끝나 패키징이 멈췄다.
에셋이 깨진 것이 아니라 **프로젝트 설정 한 줄이 없는 것**이다. 별개로, 이번 쿠킹에는 `LVL_JUN_AnimTest` 가 들어가지 않았다.

| # | 발견 | 원인 | 어디 |
|---|------|------|------|
| 1 | `Cook failed` · `ExitCode=25` | `LogGameFeatures: Error: Asset manager settings do not include a rule for assets of type GameFeatureData` — Game Features 플러그인이 켜져 있는데 Asset Manager 에 `GameFeatureData` 항목이 없다 | 계획서에 없던 것 (계획의 빈틈) |
| 2 | 쿠킹 결과에 `LVL_JUN_AnimTest` · `BP_Vivian` · `BP_JUN_GameMode` 가 없고 `Lvl_ThirdPerson` 이 있다 | K1 (Game Default Map) · K2 (패키징 설정)가 설정 파일에 반영되지 않았다 | K1 · K2 |

1번만 고치면 빌드는 성공하지만 **템플릿 레벨 · 마네킹으로 시작하는 실행 파일**이 나온다. 둘 다 고쳐야 한다.

**근거**

- **쿠킹 로그** `…\AutomationTool\Logs\C+Program+Files+Epic+Games+UE_5.8\Cook-2026.12.16-11.34.36.txt`
  - `Error:` 가 붙은 줄은 **두 줄뿐**이고 같은 원인이다 (1565행 `LogGameFeatures: Error: …`, 1570행 `LoadErrors: Error: … Add entry to PrimaryAssetTypesToScan?`). `Warning:` 줄은 없다.
  - `Cooked packages 584 Packages Remain 0 Total 584` → `Finalisation: End` → `Done!` 까지 갔다. 쿠킹 자체는 완주했다.
  - 그 뒤 `Took 193.88s to run UnrealEditor-Cmd.exe, ExitCode=1` — 로그에 `Error` 가 있으면 쿠킹 프로세스는 완주해도 실패로 끝난다.
- **UAT 로그** `Log.txt` — `Log.json` 의 `Error` 수준 항목 3개(위 두 줄 + `Cook failed`).
- **에디터 로그** `Project_JUN/Saved/Logs/Project_JUN.log` 1729 · 1734행 — **에디터를 켤 때도 같은 오류가 난다.** 패키징 때문에 생긴 문제가 아니라 원래 있던 것이고, 에디터에서는 넘어가지만 쿠킹에서는 실패 사유가 된다.
- **왜 Game Features 가 켜져 있나** — `.uproject` 의 `AllToolsets` → 엔진 `AllToolsets.uplugin` 이 `GameFeaturesToolset` 을 켬 → `GameFeaturesToolset.uplugin` 이 `GameFeatures` 를 켬. 프로젝트는 Game Feature 플러그인을 쓰지 않는다.
- **K1 · K2** — `Config/DefaultEngine.ini` 의 `GameDefaultMap` 이 아직 `/Game/ThirdPerson/Lvl_ThirdPerson` (파일 수정일 2026-12-14). `Config/DefaultGame.ini` 에 `ProjectPackagingSettings` 절이 없다 (수정일 2026-12-10). 쿠킹 결과 메타데이터(`Saved/Cooked/Windows/Project_JUN/Metadata/DevelopmentAssetRegistry.bin`)에 `LVL_JUN_AnimTest` 0건, `Lvl_ThirdPerson` 있음.
- **결과물 폴더** `Build/v001_Dev_20261216/` 는 비어 있다 (쿠킹에서 멈춰 스테이징 전).

**확인하지 못한 것**

- 1번을 고친 뒤 다른 오류가 더 나오는지 — 쿠킹 로그에 다른 `Error` 가 없으므로 없을 것으로 보지만, **다시 빌드해야 확정된다.**
- K1 · K2 를 에디터에서 **하지 않은 것인지, 했는데 저장되지 않은 것인지.** 파일로는 구분할 수 없다.
- K0 의 `Esc` 종료 노드가 들어갔는지 (`unreal-mcp` 가 연결되지 않아 그래프를 읽지 못했다).
- 2.2 의 1번 방법 A (Message Log 의 링크)가 5.8 에디터에 실제로 보이는지.

## 2. 피드백

### 2.1 맞게 한 것

| 항목 | 확인 |
|------|------|
| 결과물 폴더 `Build/v001_Dev_20261216` | UAT 명령의 `-archivedirectory=D:/D__2050_Project_JUN/Build/v001_Dev_20261216` — [A000020-convention](../conventions/A000020_unreal_folder_structure.md) 5장대로 |
| 구성 Development | `-clientconfig=Development` |
| **컴파일 (계획서 위험 1)** | **일어났고 성공했다.** `Project_JUN.exe` 를 임시 타깃으로 컴파일 · 링크, 34초. Visual Studio 2026 Community 의 14.44 툴체인 + Windows SDK 10.0.22621 을 UE 5.8.4 가 받아들였다. 위험 1 은 이 PC 에서 해소 |
| 셰이더 | 2,474개 컴파일, 오류 없음 |

### 2.2 고칠 것

**1. Asset Manager 에 `GameFeatureData` 항목을 더한다** (빌드를 막는 것)

- 문제 — Game Features 플러그인은 시작할 때 Asset Manager 설정에 `GameFeatureData` 타입이 있는지 검사하고, 없으면 `Error` 를 낸다. 쿠킹은 `Error` 가 하나라도 있으면 실패로 끝난다.
- 고칠 방법 (둘 중 하나)
  - **A. Message Log 의 링크** — 에디터 **Window → Message Log → Load Errors**. `… Add entry to PrimaryAssetTypesToScan?` 줄의 링크를 누르면 에디터가 항목을 넣는다. (5.8 에서 링크가 보이는지는 확인하지 못했다)
  - **B. 직접 넣기** — **Project Settings → Game → Asset Manager → Primary Asset Types to Scan** 에 `+`:

    | 칸 | 값 |
    |----|----|
    | Primary Asset Type | `GameFeatureData` |
    | Asset Base Class | `GameFeatureData` |
    | Has Blueprint Classes | ✗ |
    | Is Editor Only | ✗ |
    | Directories | 비워 둔다 (Game Feature 플러그인이 없다) |
    | Rules → Cook Rule | `Always Cook` |

- 확인 — `Config/DefaultGame.ini` 에 `[/Script/Engine.AssetManagerSettings]` 절과 `GameFeatureData` 가 든 `+PrimaryAssetTypesToScan=` 줄이 생긴다. **에디터를 다시 켰을 때 Output Log 에 `GameFeatureData` 오류가 없어야 한다** — 이것이 패키징 전에 볼 수 있는 확인이다.
- `DefaultGame.ini` 는 git 추적 파일이다. 다른 PC 도 같은 오류가 났을 것이므로 커밋한다.

**2. K1 · K2 를 다시 하고 저장됐는지 파일로 확인한다**

- 문제 — 지금 설정으로는 `LVL_JUN_AnimTest` 가 쿠킹되지 않는다. `MapsToCook` 가 비어 있어 Game Default Map 인 `Lvl_ThirdPerson` 을 기준으로 쿠킹했다.
- 고칠 방법 — 계획서 K1 (Game Default Map = `LVL_JUN_AnimTest`) · K2 (Build Configuration · List of maps to include) 를 다시 한다. Project Settings 는 바꾸는 즉시 파일에 쓰이므로 따로 저장 버튼은 없다 — 값을 바꾼 뒤 **파일을 열어 확인**한다.
- 확인 — 두 완료 조건 그대로:
  - `DefaultEngine.ini` 의 `GameDefaultMap=/Game/JUN/000000_Common/Level/LVL_JUN_AnimTest.LVL_JUN_AnimTest`
  - `DefaultGame.ini` 에 `[/Script/UnrealEd.ProjectPackagingSettings]` 절과 `+MapsToCook=(FilePath="/Game/JUN/000000_Common/Level/LVL_JUN_AnimTest")`

### 2.3 개선 제안 (급하지 않음)

- **`AllToolsets` 를 `TargetAllowList: ["Editor"]` 로 제한하는 것(계획서 위험 2)은 이 오류를 고치지 못한다.** 쿠킹은 에디터 프로세스(`UnrealEditor-Cmd.exe`)가 하므로 에디터 전용 플러그인도 쿠킹 중에 로드된다. 위험 2 의 대응은 게임 실행 파일의 용량 · MCP 포트 문제에만 해당한다.
- 이번 쿠킹은 **FULL COOK** 이었다 (`Incremental Cooks are disabled by default in Editor.ini`). 계획서 K2 의 "Full Rebuild ✗ → 두 번째부터 바뀐 것만" 은 5.8 기본 설정에서 그대로 성립하지 않을 수 있다. 다만 셰이더는 DDC 에 남아 두 번째는 빨라진다(이번 DDC 적중 62%).
- 실패한 빌드이므로 버전 번호를 쓰지 않는다 — 비어 있는 `Build/v001_Dev_20261216` 에 그대로 다시 패키징한다 (날짜가 바뀌면 폴더 이름의 날짜만 고친다).

### 2.4 질문과 답

**Q. 또 다른 로그 리포트가 있나?**
있다. 패키징 한 번에 로그가 세 군데 생긴다.

| 로그 | 위치 | 무엇이 있나 |
|------|------|-------------|
| UAT 로그 | `…\AppData\Roaming\Unreal Engine\AutomationTool\Logs\C+Program+Files+Epic+Games+UE_5.8\Log.txt` (+ `Log.json`) | 전체 흐름 — 컴파일 · 쿠킹 호출 · 실패 요약 |
| **쿠킹 로그** | 같은 폴더의 `Cook-<날짜-시각>.txt` | **쿠킹 실패의 진짜 원인은 여기**. `Error:` 로 검색 |
| 컴파일 로그 | 같은 폴더의 `UBA-Project_JUN-Win64-Development.txt` | 임시 타깃 컴파일 |
| 에디터 로그 | `Project_JUN/Saved/Logs/Project_JUN.log` | Output Log 와 같은 내용 (`UATHelper:` 줄) |

요청에 붙은 마지막 세 줄(`LogAudioDerivedData … CompileFailed`)은 오류가 아니다 — 에디터가 "실패" 알림음(`/Engine/EditorSounds/Notifications/CompileFailed`)을 재생하려고 압축한 기록이다.

## 3. 다음 작업 순서

1. 에디터에서 **고칠 것 1** (Asset Manager 항목) → 에디터를 다시 켜서 Output Log 에 `GameFeatureData` 오류가 사라졌는지 본다.
2. **고칠 것 2** (K1 · K2) → `DefaultEngine.ini` · `DefaultGame.ini` 를 열어 확인.
3. K0 의 나머지(`Esc` 종료 노드 · Save All)를 다시 본다.
4. K3 — `Build/v001_Dev_<날짜>` 에 다시 패키징.
5. 또 실패하면 `Cook-<날짜-시각>.txt` 에서 `Error:` 의 첫 줄을 찾는다.

## 4. 반영 결과

다음 회차에서 채운다.

| # | 항목 | 결과 | 확인 |
|---|------|------|------|
| 1 | Asset Manager 에 `GameFeatureData` 항목 | ☐ | |
| 2 | K1 `GameDefaultMap` · K2 `MapsToCook` | ☐ | |
