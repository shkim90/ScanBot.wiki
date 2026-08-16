# Pipeline Overview

아래 각 단계는 `ScanBot/Services/`의 별도 클래스이며, `Startup.ConfigureServices`에서 싱글턴/호스티드
서비스로 함께 연결됩니다. `BotService`(`IHostedService`)가 최상위 오케스트레이터입니다: 시작 시
스캔/컨트롤/업로드 서비스의 `Start()`를 호출하고, 이후로는 스캐너의 `FilmScanned` 이벤트에 반응해서
나머지 파이프라인을 진행합니다.

*Each stage below is a separate class in `ScanBot/Services/`, wired together as singletons/hosted
services in `Startup.ConfigureServices`. `BotService` (`IHostedService`) is the top-level
orchestrator: on startup it calls `Start()` on the scan/control/upload services, and reacts to the
scanner's `FilmScanned` event for the rest of the pipeline.*

```
IScanService (VidarScanService or MtScanService, or ImportImageFile for a file-based import)
        |  ScanEventArgs { Image, Resolution, ScanId, Imported }
        v
BotService.ScanService_FilmScanned
        |
        +--> OcrService.FindTags(image, resolution)              -> Dictionary<string,string> tags
        |
        +--> StoreService.AddScanDate / AddDigitizerInfo(tags)     - fills in tags OCR can't read
        |
        +--> StoreService.SaveImage / CreateImageRef               - saves the TIFF, tracks it in AppDbContext
        |
        +--> (optional) StoreService.ExportFile                    - copies the image to Settings.Store.ExportFolderPath
        |
        +--> ImageTemplate.Default.FilmTypes.FirstOrDefault(t => t.ContainsTags(tags))
        |       |
        |       +-- no match -> Log.Warning("Film type not recognized"), stop here
        |       |
        |       +-- matched -> DicomService.CreateDicomFile(image, resolution, tags, filmType)
        |                             |
        |                             +--> (if Settings.Store.SendToServer) StoreService.SendFile(dicomFile)
        |                                         |
        |                                         +-- success -> StoreService.PurgeData(imageFilePath)
```

## 디지타이저 / 스캔 입력 (Digitizer / scan input)

`IScanService`는 물리적 하드웨어를 추상화합니다:
- `VidarScanService` — Vidar 디지타이저 (`Settings.Digitizer.Device` 0 또는 1), `VidarToolkit` 서브모듈 경유
- `MtScanService` — Mt 디지타이저 (`Device` 2), `MtToolkit` 서브모듈 경유
- 두 구현 모두 `ImportImageFile(data, resolution, rotate)`을 지원해서, 실제 하드웨어 대신 기존
  이미지 파일을 가져와 스캔을 대체할 수 있습니다 — 실제 스캐너가 없을 때 스캔을 대신 채우는
  방식입니다 (OCR 쪽의 동등한 기능은 [OCR Engines](OCR-Engines)의 `localhost` 우회 참고).

*`IScanService` abstracts over the physical hardware:*
- *`VidarScanService` - Vidar digitizer (`Settings.Digitizer.Device` 0 or 1), via the `VidarToolkit` submodule*
- *`MtScanService` - Mt digitizer (`Device` 2), via the `MtToolkit` submodule*
- *Either implementation also supports `ImportImageFile(data, resolution, rotate)` for importing an
  existing image file instead of driving real hardware - this is what feeds a scan when there's no
  physical scanner attached (see [OCR Engines](OCR-Engines) for the OCR-side equivalent, the
  `localhost` bypass).*

## OCR

`OcrService.FindTags`가 태그 판독 단계입니다 — 엔진 선택은 [OCR Engines](OCR-Engines), 원시 OCR
결과가 어떻게 `Dictionary<string,string>` 태그값이 되는지는 [ImageTemplate.yml](ImageTemplate-yml)을
참고하세요.

*`OcrService.FindTags` is the tag-reading step - see [OCR Engines](OCR-Engines) for the engine
selection and [ImageTemplate.yml](ImageTemplate-yml) for how raw OCR output becomes a
`Dictionary<string,string>` of tag values.*

## 저장 (Storage)

`StoreService`가 로컬 TIFF 저장소와 `AppDbContext`(EF Core) 데이터베이스를 관리합니다 — DICOM/PACS
전송 성공 여부와 무관하게 스캔된 모든 이미지(`ImageRef`)를 추적합니다. `FilmTypes`에 안 걸리는
필름도 그대로 저장되고 **Images** 페이지에서 조회 가능하며, 단지 DICOM 변환/전송만 안 될 뿐입니다.

*`StoreService` owns the local TIFF store and the `AppDbContext` (EF Core) database that tracks
every scanned image (`ImageRef`), independent of whether it ever gets a DICOM/PACS send - a film
that doesn't match any `FilmTypes` entry is still saved and browsable in the **Images** page, it
just doesn't get converted/sent.*

## DICOM / PACS

`DicomService.CreateDicomFile`가 매칭된 태그와 필름타입 템플릿으로부터 `DicomFile`을 만들고
(`fo-dicom` 사용), `StoreService.SendFile`이 `Settings.Store`에 설정된 PACS 서버로 `DicomScu`를
통해 전송합니다 (`ServerHost`/`ServerPort`/`ServerAeTitle`/`ClientAeTitle`). 전송이 확인되면
`StoreService.PurgeData`가 이제 불필요해진 로컬 사본을 제거합니다 (`Settings.Store`의 보관기간
설정에 따름) — [Settings Reference](Settings-Reference) 참고.

*`DicomService.CreateDicomFile` builds a `DicomFile` from the matched tags and film-type template
(using `fo-dicom`); `StoreService.SendFile` sends it via `DicomScu` to the PACS server configured
in `Settings.Store` (`ServerHost`/`ServerPort`/`ServerAeTitle`/`ClientAeTitle`). On a confirmed
send, `StoreService.PurgeData` removes the now-redundant local copy (per
`Settings.Store.AutoUploadDelay`/retention settings) - see [Settings Reference](Settings-Reference).*

## 웹 UI (Web UI)

Blazor Server 앱(`Pages/`, `Shared/`)이 다음을 제공합니다:
- **Images** (`/`) — 스캔된 이미지 조회, 날짜별 필터, 검토/재전송
- **Edit** — OCR이 잘못 읽거나 인식 못 한 이미지의 태그를 수동으로 수정
- **Config** — `ScanConfig`/`OcrConfig`/`StoreConfig`/`ControlConfig` 탭. 파이프라인이 읽는 것과
  같은 `Settings` 싱글턴 인스턴스를 편집합니다. 대부분의 필드(Host, Confidence, 병합거리,
  RecognizeOrientation 등)는 서비스들이 같은 mutable 객체를 참조하고 있어서 **즉시 반영**되지만,
  `Settings.Ocr.Engine`과 `Settings.Digitizer.Device`는 **재시작해야 반영**됩니다 — `Startup.ConfigureServices`가
  시작 시점의 값으로 딱 한 번 구체적인 `IOcrEngine`/`IScanService` 구현체를 결정하기 때문입니다.

*The Blazor Server app (`Pages/`, `Shared/`) provides:*
- *__Images__ (`/`) - browse scanned images, filter by date, review/re-send*
- *__Edit__ - manually correct tags on an image the OCR pipeline read wrong or didn't recognize*
- *__Config__ - `ScanConfig` / `OcrConfig` / `StoreConfig` / `ControlConfig` tabs, editing the same
  `Settings` singleton instance the pipeline reads from. Most fields (Host, Confidence, merge
  distances, RecognizeOrientation, ...) take effect immediately since services hold a live
  reference to the same mutable object - but `Settings.Ocr.Engine` and `Settings.Digitizer.Device`
  only take effect after restarting the application, since `Startup.ConfigureServices` picks the
  concrete `IOcrEngine`/`IScanService` implementation once, at startup, based on their value at
  that time.*
