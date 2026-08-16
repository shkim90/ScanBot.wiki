# Development

## 솔루션 구성 (Solution layout)

| Project | 설명 (Purpose) |
|---|---|
| `ScanBot` | 메인 Blazor Server 앱 — 파이프라인 서비스, 웹 UI, `Startup.cs`. *The main Blazor Server app - pipeline services, web UI, `Startup.cs`.* |
| `ScanBot.Data` | `ScanBot`과 아래 독립 테스트 툴들이 공유하는 데이터 타입(`Label`, DB 엔티티) — 의도적으로 의존성을 가볍게 유지. *Shared data types (`Label`, DB entities) referenced by `ScanBot` and the standalone test tools below, kept dependency-light on purpose.* |
| `VidarToolkit`, `MtToolkit` | 디지타이저 하드웨어 SDK 래퍼 (원래는 git 서브모듈이지만, 이 포크에는 벤더 제공 네이티브 DLL(`VidarToolkit/Api/` 아래)을 포함해서 일반 파일로 커밋돼 있음 — `x64`/`x86` 폴더명 때문에 `.gitignore`가 원래는 제외했을 파일들이지만, 이건 빌드 산출물이 아니라 실제 바이너리 의존성입니다). *Digitizer hardware SDK wrappers (git submodules upstream; committed as plain files in this fork, including the vendor-provided native DLLs - real binary dependencies, not build output, despite sitting in folders named `x64`/`x86` that `.gitignore` would otherwise exclude).* |
| `MagicBoxTest`, `IOcrTest`, `GoogleVisionTest` | 파일 하나 열어서 엔진 하나 호출하고 반환된 박스를 그려보는 소규모 대화형 테스트 도구 — `IOcrEngine` 구현체 하나를 단독으로 수동 테스트할 때 사용. *Small interactive test harnesses for manually exercising one `IOcrEngine` implementation in isolation.* |

## 빌드 (Building)

```bash
dotnet build ScanBot.sln
```

.NET 6 SDK 필요. `GoogleVisionTest`와 `GoogleVisionEngine`을 실제로 쓰려면 실행파일 옆에
`CloudKey.json`(Google 서비스 계정 키)이 필요합니다 — 이 파일은 실제 시크릿이라 git에서
제외되어 있고, 없어도 빌드는 실패하지 않습니다 (`GoogleVisionTest.csproj`의 `Content Include`가
파일 존재 여부에 조건부로 걸려있음).

*Requires the .NET 6 SDK. `GoogleVisionTest` and anything using `GoogleVisionEngine` needs a
`CloudKey.json` Google service-account key placed next to the executable - this file is
git-ignored (it's a real secret) and the build doesn't fail without it.*

## 실행 (Running)

`Settings.Ocr.Host`를 `localhost`로 설정하면([OCR Engines](OCR-Engines) 참고) 실제 OCR
백엔드나 물리 스캐너 없이도 전체 파이프라인을 테스트할 수 있습니다 — `IScanService.ImportImageFile`
(실제 하드웨어 대신 기존 이미지를 가져올 때 사용)과 조합하면 둘 다 없이도 엔드투엔드 테스트가
가능합니다.

*Set `Settings.Ocr.Host` to `localhost` to exercise the full pipeline without a live OCR backend
or physical scanner - combine with `IScanService.ImportImageFile` to test end-to-end without
either piece of real equipment attached.*

## CI

`.github/workflows/dotnet.yml`가 매 push마다 `dotnet build ScanBot.sln`을 실행합니다. 실제
Google Cloud Vision 자격증명으로 `GoogleVisionTest`를 빌드하지는 **않습니다** — CI엔 `CloudKey.json`이
없고, 빌드 성공에도 필요 없습니다.

*`.github/workflows/dotnet.yml` runs `dotnet build ScanBot.sln` on every push. It does __not__
build `GoogleVisionTest`'s Google Cloud Vision path with real credentials - CI has no
`CloudKey.json` and doesn't need one for the build to succeed.*

## 이 저장소의 git 워크플로우 (Git workflow used in this repo)

- 모든 변경은 각자의 브랜치에서, `main`에서 분기해서 진행합니다; `main`에 직접 push하지 않습니다.
  *Every change goes on its own branch off `main`; `main` is never pushed to directly.*
- 머지 전에 PR로 리뷰받습니다 — 이 저장소의 닫힌 PR들을 보면 리뷰/수정 사이클의 예시를 볼 수
  있습니다 (예: 병합거리/lock 메커니즘 포팅과 그 후속 버그수정).
  *Open a PR for review before merging - see the repo's closed PRs for examples of the
  review/fix cycle this codebase has been through.*
- amend보다는 논리적 변경 하나당 새 커밋을 만드는 걸 선호합니다 — 리뷰할 때 무엇이 왜 바뀌었는지
  커밋 단위로 추적하기 쉽게.
  *Prefer a new commit per logical change over amending, so a review can track what changed and
  why one commit at a time.*

## ScanBotOcrDiagnostics와의 관계 (Relationship to ScanBotOcrDiagnostics)

[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify)는 이 저장소의 OCR
파이프라인(`Label.Merge`, `ImageTemplate` 매칭)을 기존 TIFF 파일 폴더에 대해 재현하는 별도의
독립 콘솔 툴로, 이 앱의 운영 파이프라인은 남기지 않는 모든 중간 단계(원시 OCR 응답, 병합 전/후,
태그 매칭/거부 사유)를 로그로 남깁니다. 병합거리, `lock_when_matched`, `ImageTemplate.yml`
패턴을 여기(ScanBot)에 적용하기 전에, 왜 특정 이미지가 매칭됐는지/안됐는지 완전히 들여다보면서
실제 운영 스캔 데이터로 검증하기 위해 만들어졌습니다.

*[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify) is a separate, standalone
console tool that re-implements this repo's OCR pipeline (`Label.Merge`, `ImageTemplate` matching)
against a folder of existing TIFF files, logging every intermediate stage that this app's
production pipeline doesn't keep. It exists specifically so that changes to merge distances,
`lock_when_matched`, or `ImageTemplate.yml` patterns can be validated against real production
scans before being applied here.*

두 저장소가 이 로직을 공유 패키지가 아니라 손으로 복사해서 유지하고 있기 때문에
(`ScanBot.Data/Label.cs`와 `ScanBot/ImageTemplate.cs` vs 진단 툴 쪽의 동일한 파일들),
**한쪽 저장소의 병합/매칭 알고리즘을 고치면 다른 쪽에도 포팅해서** 서로 어긋나지 않게 해야
합니다 — 실제로 한 번 어긋난 적이 있고, 그게 이 위키에 정리된 버그 중 일부를 발견하게 된
계기였습니다.

*Because the two repos share this logic by hand-copying rather than a shared package, __a fix to
the merge/matching algorithm in one repo should be ported to the other__ to keep them from
drifting apart - they already have once, which is how a couple of the bugs documented in this
wiki's history were found in the first place.*
