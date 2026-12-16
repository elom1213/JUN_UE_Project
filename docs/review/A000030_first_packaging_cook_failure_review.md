---
id: A000030-review
title: 첫 패키징 빌드 오류 — 상황과 해결 과정 (Cook failed · ExitCode=25 · GameFeatureData)
type: review
status: 진행
created: 2026-12-16
updated: 2026-12-16
tags: [unreal, packaging, cook, uat, game-features, asset-manager, troubleshooting, review]
---

# A000030 — 첫 패키징 빌드 오류 — 상황과 해결 과정

> **상태** 진행 (원인 파악 완료 · **해결은 아직 적용 · 검증 전** — 6장) · **생성** 2026-12-16 · **엔진** UE 5.8.4
> **대상 계획서** [B000010-plan](../plan/B000010_windows_packaging_build_plan.md) K3 (패키징 실행)
> **짝 문서** [B000070-review](B000070_packaging_k3_r1.md) — 같은 사건의 피드백 문서(고칠 것 체크리스트 · 반영 결과). 이 문서는 **무슨 일이 있었고 어떻게 원인을 찾았는지**를 남긴다.

---

## 0. 요청 (원문)

> 플랜대로 빌드했는데 아래 오류가 발생해
> UATHelper: Error: Packaging (Windows): Cook failed.
> … AutomationTool exiting with ExitCode=25 (Error_UnknownCookFailure) … BUILD FAILED … PackagingResults: Error: Unknown Cook Failure
> 또 다른 로그리포트가 있으면 검사하고 오류 원인 파악해

> 빌드 오류에 대한 상황과 해결 과정을 정리한 리뷰 문서를 제작해

## 1. 결론

| 질문 | 답 |
|------|----|
| **무엇이 실패했나** | 패키징의 두 번째 단계인 **쿠킹**. 컴파일은 성공했다 |
| **왜 실패했나** | 쿠킹 프로세스가 시작할 때 `Error` 를 한 종류 남겼다 — **Asset Manager 설정에 `GameFeatureData` 항목이 없다.** 쿠킹은 584개 패키지를 전부 끝냈지만, 로그에 `Error` 가 있으면 종료 코드 1 로 끝나고 패키징은 거기서 멈춘다 |
| **에셋이 깨졌나** | 아니다. 프로젝트 설정 한 항목이 없는 것이다 |
| **어떻게 고치나** | Project Settings → Game → Asset Manager 에 `GameFeatureData` 항목을 더한다 (5장) |
| **그것만 고치면 되나** | 아니다. 조사 중에 **두 번째 문제**를 찾았다 — K1 · K2 설정이 파일에 없어서, 빌드가 성공해도 `LVL_JUN_AnimTest` 가 아니라 템플릿 레벨이 들어간다 (4.2) |
| **지금 상태** | 원인 파악까지. 설정은 아직 고치지 않았고 다시 빌드하지 않았다 (2026-12-16 11:39 기준) |

---

## 2. 상황

### 2.1 무엇을 했나

[B000010-plan](../plan/B000010_windows_packaging_build_plan.md) 의 K3 — 에디터 **Platforms → Windows → Package Project**, 결과물 폴더 `Build/v001_Dev_20261216` (같은 날 정한 [A000020-convention](../conventions/A000020_unreal_folder_structure.md) 5장의 첫 버전 폴더).

에디터가 실제로 실행한 명령 (UAT 로그 첫 부분):

```
BuildCookRun -nocompileeditor -skipbuildeditor -cook -project=…/Project_JUN.uproject
  -platform=Win64 -installed -zenstore -stage -archive -package -build -pak -iostore -compressed -prereqs
  -archivedirectory=D:/D__2050_Project_JUN/Build/v001_Dev_20261216 -clientconfig=Development
```

### 2.2 시간 순서 (2026-12-16)

| 시각 | 단계 | 결과 |
|------|------|------|
| 11:30 | 결과물 폴더 생성 · 패키징 시작 | |
| 11:30 ~ 11:31 | **컴파일** — `Project_JUN.exe` 임시 타깃 (UnrealBuildTool, 11개 액션) | ✅ 성공, 34초 |
| 11:31 ~ 11:34 | **쿠킹** — `UnrealEditor-Cmd.exe -run=Cook` | 584 / 584 패키지 완주 → **종료 코드 1** |
| 11:34 | UAT 가 `Cook failed` 로 중단 | ❌ `ExitCode=25 (Error_UnknownCookFailure)` |
| — | 스테이징 · 패키징 · 아카이브 | 실행되지 않음. 결과물 폴더는 비어 있다 |

전체 3분 50초.

### 2.3 화면에 보인 것과 그 뜻

| Output Log 의 줄 | 뜻 |
|------------------|----|
| `Cook failed.` · `ExitCode=25 (Error_UnknownCookFailure)` · `Unknown Cook Failure` · `BUILD FAILED` | **결과 요약.** "쿠킹 프로세스가 0 이 아닌 코드로 끝났다" 는 말일 뿐 원인이 아니다 |
| `(see …\Log.txt for full exception trace)` | UAT 로그 위치. 여기에도 원인은 없고 **쿠킹 로그 파일 이름**이 있다 |
| `LogAudioDerivedData: … wave CompileFailed…` · `LogAudio: … /Engine/EditorSounds/Notifications/CompileFailed` | **오류가 아니다.** 에디터가 "실패" 알림음을 재생하려고 사운드를 압축한 기록. 이름에 `Failed` 가 있을 뿐이다 |

요청에 붙은 줄만으로는 원인을 알 수 없었다. 원인 줄은 그보다 위에 있었고 Output Log 에서 스크롤로 지나갔다.

---

## 3. 원인을 찾은 과정

### 3.1 순서

| # | 본 것 | 알게 된 것 |
|---|-------|-----------|
| 1 | UAT 로그 폴더 `…\AppData\Roaming\Unreal Engine\AutomationTool\Logs\C+Program+Files+Epic+Games+UE_5.8\` 의 파일 목록 | 로그가 `Log.txt` 하나가 아니다 — `Cook-2026.12.16-11.34.36.txt`(쿠킹) · `UBA-Project_JUN-Win64-Development.txt`(컴파일) · `Log.json` 이 함께 있다 |
| 2 | `Log.txt` 에서 `error` · `failed` · `exception` 검색 | 끝부분에 `CommandletException: Editor terminated with exit code 1 while running Cook … see log …\Cook-2026.12.16-11.34.36.txt`. 중간에 `LogGameFeatures: Error:` 한 쌍 |
| 3 | 쿠킹 로그에서 `Error:` · `Warning:` 검색 | `Error:` 는 **두 줄**(같은 원인), `Warning:` 은 0줄. 에셋 경로가 붙은 `LogCook: Error:` 는 없다 |
| 4 | 쿠킹 로그의 진행 줄과 끝부분 | `Cooked packages 584 Packages Remain 0 Total 584` → `Finalisation: End` → `Done!`. **쿠킹은 완주했다.** 크래시 · 어서트 흔적 없음 |
| 5 | `Log.txt` 의 컴파일 구간 | `Result: Succeeded` · `Total execution time: 34.26 seconds`. 컴파일은 원인이 아니다 |
| 6 | 에디터 로그 `Project_JUN/Saved/Logs/Project_JUN.log` | 같은 `GameFeatureData` 오류가 **에디터를 켤 때(11:24)** 도 있다. 패키징이 만든 문제가 아니다 |
| 7 | `.uproject` 와 엔진의 `AllToolsets.uplugin` · `GameFeaturesToolset.uplugin` | Game Features 플러그인이 왜 켜져 있는지 (4.1 의 사슬) |
| 8 | `Config/DefaultEngine.ini` · `DefaultGame.ini` · 쿠킹 결과 메타데이터 | 두 번째 문제 (4.2) |

### 3.2 지운 가설

| 가설 | 지운 근거 |
|------|-----------|
| 컴파일 실패 (계획서 위험 1 — Visual Studio 버전) | 컴파일 성공. Visual Studio 2026 Community 의 14.44 툴체인 + Windows SDK 10.0.22621 을 UE 5.8.4 가 받아들였다 |
| 에셋 손상 (전날 · 당일 PC 가 여러 번 꺼졌다) | `LogCook: Error:` + 에셋 경로 줄이 없고 584개가 전부 쿠킹됐다. 같은 날 Asset Doctor 검사도 손상 0 |
| 쿠킹 중 크래시 | `Done!` · `Execution of commandlet took: 3m 5s` 까지 정상 종료 순서 |
| 셰이더 컴파일 오류 | 2,474개 컴파일, 오류 줄 없음 |
| 경로 길이 (260자) | 관련 오류 줄 없음. 결과물 경로 약 55자 |
| 디스크 부족 | D 드라이브 여유 약 3.5 TB |

### 3.3 원인 줄

```
LogGameFeatures: Error: Asset manager settings do not include a rule for assets of type GameFeatureData,
                        which is required for game feature plugins to function
LoadErrors: Error: Asset Manager settings do not include an entry for assets of type GameFeatureData,
                   which is required for game feature plugins to function. Add entry to PrimaryAssetTypesToScan?
```

쿠킹 로그 1565 · 1570행. 쿠킹을 시작하기 전, 엔진 서브시스템이 올라오는 구간이다.

---

## 4. 원인

### 4.1 문제 1 — `GameFeatureData` (빌드를 막은 것)

**플러그인 사슬**

```
Project_JUN.uproject
  └─ AllToolsets  (Enabled)                    ← MCP 툴셋 묶음. 프로젝트가 직접 켠 것
       └─ GameFeaturesToolset                  ← AllToolsets.uplugin 이 켠다
            └─ GameFeatures                    ← GameFeaturesToolset.uplugin 이 켠다
                 └─ 시작할 때 Asset Manager 에 GameFeatureData 타입이 있는지 검사 → 없으면 Error
```

- 이 프로젝트는 Game Feature 플러그인을 만들거나 쓰지 않는다. **MCP 툴셋을 쓰려고 켠 플러그인이 딸려 온 것**이다.
- 엔진 기본 설정(`BaseGame.ini`)의 Asset Manager 에는 `Map` · `PrimaryAssetLabel` 두 타입만 있다. `GameFeatureData` 는 프로젝트가 직접 넣어야 한다.

**왜 에디터에서는 괜찮고 쿠킹에서는 실패인가**

| | 에디터 | 쿠킹 (`UnrealEditor-Cmd -run=Cook`) |
|--|--------|-------------------------------------|
| 같은 오류가 나나 | 난다 (Message Log 의 Load Errors) | 난다 |
| 그 뒤 | 계속 실행된다. 알림 하나로 지나간다 | 끝까지 쿠킹한다 |
| 끝날 때 | — | **로그에 `Error` 가 있었으므로 종료 코드 1** |
| UAT 의 해석 | — | 0 이 아니면 `Cook failed` → 뒤 단계를 하지 않는다 |

그래서 "쿠킹은 100% 됐는데 실패" 라는 모양이 된다. 쿠킹 대상 에셋과 아무 상관이 없는 오류 한 줄이 전체를 막는다.

### 4.2 문제 2 — K1 · K2 가 설정 파일에 없다 (조사 중 발견)

| 확인한 것 | 값 | 계획서의 완료 조건 |
|-----------|----|--------------------|
| `DefaultEngine.ini` 의 `GameDefaultMap` | `/Game/ThirdPerson/Lvl_ThirdPerson` (파일 수정일 2026-12-14) | `/Game/JUN/000000_Common/Level/LVL_JUN_AnimTest` |
| `DefaultGame.ini` 의 `[/Script/UnrealEd.ProjectPackagingSettings]` | 절이 없다 (파일 수정일 2026-12-10) | `MapsToCook` 에 `LVL_JUN_AnimTest` 한 줄 |
| 쿠킹 결과(`Saved/Cooked/…/DevelopmentAssetRegistry.bin`)의 `LVL_JUN_AnimTest` · `BP_Vivian` · `BP_JUN_GameMode` | 0건 | 들어 있어야 한다 |
| 같은 곳의 `Lvl_ThirdPerson` | 있음 | 없어야 한다 |

맵 목록이 비어 있어 쿠킹이 Game Default Map(템플릿 레벨)에서 참조를 따라갔다. 문제 1 만 고쳤다면 **빌드는 성공하고, 실행하면 마네킹이 나오는** 결과가 됐을 것이다.
에디터에서 K1 · K2 를 하지 않은 것인지, 했는데 파일에 쓰이지 않은 것인지는 파일로 구분할 수 없다.

---

## 5. 해결

### 5.1 문제 1 의 선택지

| 안 | 내용 | 판단 |
|----|------|------|
| **A. Asset Manager 에 항목 추가** | Project Settings → Game → Asset Manager → Primary Asset Types to Scan 에 `GameFeatureData` | **채택.** 오류 메시지가 요구하는 그대로이고, 플러그인 구성을 건드리지 않는다 |
| B. `AllToolsets` 를 끈다 | `.uproject` 에서 비활성 → `GameFeatures` 도 꺼진다 | 기각. MCP 툴셋이 사라져 에디터 연동 작업을 못 한다 |
| C. `AllToolsets` 에 `TargetAllowList: ["Editor"]` | 게임 타깃에서만 뺀다 (계획서 위험 2 의 대응) | **이 오류에는 효과 없음.** 쿠킹은 에디터 프로세스가 하므로 에디터 전용 플러그인도 로드되어 같은 검사를 한다 |

### 5.2 A 안 — 넣는 값

**Project Settings → Game → Asset Manager → Primary Asset Types to Scan → `+`**

| 칸 | 값 |
|----|----|
| Primary Asset Type | `GameFeatureData` |
| Asset Base Class | `GameFeatureData` |
| Has Blueprint Classes | ✗ |
| Is Editor Only | ✗ |
| Directories | 비워 둔다 (스캔할 Game Feature 플러그인이 없다) |
| Rules → Cook Rule | `Always Cook` |

또는 **Window → Message Log → Load Errors** 의 `… Add entry to PrimaryAssetTypesToScan?` 줄에 링크가 있으면 그것을 누른다 (5.8 에서 링크가 보이는지는 확인하지 못했다).

저장되면 `Config/DefaultGame.ini` 에 아래와 비슷한 줄이 생긴다 (에디터가 쓰는 정확한 모양은 적용 뒤 확인):

```ini
[/Script/Engine.AssetManagerSettings]
+PrimaryAssetTypesToScan=(PrimaryAssetType="GameFeatureData",AssetBaseClass="/Script/GameFeatures.GameFeatureData",bHasBlueprintClasses=False,bIsEditorOnly=False,Directories=,SpecificAssets=,Rules=(Priority=-1,ChunkId=-1,bApplyRecursively=True,CookRule=AlwaysCook))
```

**빌드 전에 확인하는 법** — 에디터를 다시 켜고 Output Log 에서 `GameFeatureData` 를 검색한다. 오류 줄이 없으면 쿠킹에서도 나지 않는다. 3분짜리 빌드를 돌리지 않고 확인할 수 있다.

### 5.3 문제 2

계획서 K1 · K2 를 다시 하고, **두 ini 파일을 열어** 4.2 표의 "완료 조건" 값이 들어갔는지 본다.

### 5.4 다시 빌드

`Build/v001_Dev_<날짜>` 에 그대로 다시 패키징한다 — 실패한 빌드는 버전 번호를 쓰지 않는다 ([A000020-convention](../conventions/A000020_unreal_folder_structure.md) 5.3).

---

## 6. 해결 진행

| # | 단계 | 상태 | 확인 |
|---|------|------|------|
| 1 | 원인 파악 — 문제 1 · 문제 2 | ✅ | 로그 · 설정 파일, 2026-12-16 |
| 2 | 문서 — [B000070-review](B000070_packaging_k3_r1.md), 계획서 6장 문제 해결 줄 · 위험 1 · 2 갱신 | ✅ | 2026-12-16 |
| 3 | Asset Manager 에 `GameFeatureData` 항목 | ☐ | `DefaultGame.ini` 에 절 없음 (11:39) |
| 4 | 에디터 재시작 후 Output Log 에 오류 없음 | ☐ | |
| 5 | K1 `GameDefaultMap` · K2 `MapsToCook` | ☐ | 두 ini 그대로 (11:39) |
| 6 | 다시 패키징 → `Packaging complete` | ☐ | |
| 7 | K4 실행 확인 (Vivian 으로 시작) | ☐ | |

3 ~ 7 이 끝나면 이 표를 채우고 `status: 완료` 로 바꾼다. 다시 빌드에서 다른 오류가 나오면 이 문서에 절을 더한다.

---

## 7. 이 사건에서 남길 것

1. **`ExitCode=25` · `Unknown Cook Failure` 는 원인이 아니다.** 원인은 UAT 로그 폴더의 **`Cook-<날짜-시각>.txt`** 에서 `Error:` 로 찾는다. `Log.txt` 는 흐름과 쿠킹 로그 이름을 알려 줄 뿐이다.
2. **쿠킹은 `Error` 한 줄로 실패한다 — 쿠킹 대상과 무관한 오류라도.** 그래서 **에디터를 켤 때 나는 `Error` 는 패키징 전에 0 으로 만든다.** 에디터에서 넘어가던 오류가 빌드를 막는다.
3. **"쿠킹이 끝까지 갔는가" 를 먼저 본다.** `Packages Remain 0` + `Done!` 이면 에셋 문제가 아니라 로그 오류 문제다. 중간에 멈췄으면 그 직전 에셋이 문제다.
4. **플러그인은 다른 플러그인을 켠다.** `.uproject` 에 없는 플러그인(`GameFeatures`)이 원인일 수 있다 — `.uplugin` 의 `Plugins` 목록을 따라간다.
5. **Project Settings 를 바꿨으면 ini 파일로 확인한다.** 계획서의 완료 조건이 파일 내용으로 적혀 있는 이유다. 이번에는 그 확인이 빠져 엉뚱한 레벨이 쿠킹됐다.
6. `Failed` 가 들어간 줄이 전부 오류는 아니다 (`CompileFailed` 알림음).

## 8. 확인하지 못한 것

- 문제 1 을 고친 뒤 **다른 오류가 더 나오는지.** 쿠킹 로그에 다른 `Error` 가 없으므로 없을 것으로 보지만 다시 빌드해야 확정된다. 스테이징 이후 단계는 한 번도 실행되지 않았다.
- 5.2 의 Message Log 링크가 5.8 에 있는지, 에디터가 ini 에 쓰는 정확한 줄.
- `Directories` 를 비운 항목을 에디터가 그대로 받아들이는지 (받지 않으면 존재하지 않는 경로 하나를 넣는 방법이 있다 — 적용할 때 확인).
- K0 의 `Esc` 종료 노드 여부 (`unreal-mcp` 미연결로 그래프를 읽지 못했다).
- 이 오류가 다른 PC 에서도 나는지 — 설정 파일이 같으므로 날 것으로 보지만 확인하지 않았다.
