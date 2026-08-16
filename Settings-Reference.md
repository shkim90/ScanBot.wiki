# Settings Reference

`Settings.json`(첫 실행 시 실행파일 옆에 생성되며, **Config** 페이지에서 실시간 편집 가능)은
Config 페이지의 4개 탭과 대응하는 4개 섹션으로 구성됩니다. 어떤 설정이 즉시 반영되고 어떤 게
재시작이 필요한지는 [Pipeline Overview](Pipeline-Overview)를 참고하세요.

*`Settings.json` (written next to the executable on first run, editable live via the __Config__
page) has four sections, matching the Config page's four tabs. See
[Pipeline Overview](Pipeline-Overview) for which settings take effect immediately vs. require a
restart.*

## Scan (`Settings.Digitizer`)

| Field | Default | 설명 (Notes) |
|---|---|---|
| `Device` | `0` | 어떤 디지타이저 하드웨어를 쓸지: `0`/`1` → `VidarScanService`(Vidar 하드웨어, `VidarToolkit` 서브모듈 경유), `2` → `MtScanService`(Mt 하드웨어, `MtToolkit` 경유). **재시작해야 반영됩니다.** *Which digitizer hardware to drive. Restart required to take effect.* |
| `Resolution` | `300` | 스캔 해상도 (DPI). *Scan resolution in DPI.* |
| `Density` | `D3_50` | 스캔 밀도 설정 (`MtToolkit`의 `MtDensity` enum). *Scan density setting (`MtDensity` enum, from `MtToolkit`).* |
| `MaxImageHeightInInches` | `17` | 스캔 이미지 높이 상한. *Upper bound on scanned image height.* |
| `Rotate` | `true` | 스캔 이미지 회전 여부. *Whether to rotate the scanned image.* |
| `GapThreshold` | `63900` | 필름 프레임 사이 간격을 감지하는 픽셀값 기준. *Pixel-value threshold used to detect the gap between film frames.* |

## OCR (`Settings.Ocr`)

| Field | Default | 설명 (Notes) |
|---|---|---|
| `Engine` | `1` | 사용할 `IOcrEngine` — 전체 표는 [OCR Engines](OCR-Engines) 참고. **재시작 필요**, 단 `Host`가 `"localhost"`면 이 값과 무관하게 `NullOcrEngine`이 쓰입니다. *Which `IOcrEngine` to use. Restart required, unless `Host` is `"localhost"`.* |
| `Host` | `magicndt.zotech.com.tw` | OCR 백엔드 주소 (host 또는 `host:port`). 테스트용으로 OCR을 완전히 우회하려면 `localhost`(포트 붙여도 됨)로 설정 — [OCR Engines](OCR-Engines) 참고. *Address of the OCR backend. Set to `localhost` to bypass OCR entirely for testing.* |
| `Confidence` | `0.9` | 원시 문자 박스를 채택할 최소 OCR 신뢰도 (0~1); `MagicBoxEngine`/`NewMagicBoxEngine`/`OcrEngine` 내부에서 사용 (`GoogleVisionEngine`은 신뢰도로 필터링 안 함). *Minimum OCR confidence for a raw character box to be kept; not used by `GoogleVisionEngine`.* |
| `RecognizeOrientation` | `false` | `orientation_hint_tags` 마커를 인식해서 뒤집힌 이미지를 재스캔할지 — [ImageTemplate.yml](ImageTemplate-yml) 참고. *Whether to detect orientation markers and re-scan after flipping a misoriented image.* |
| `MergeXDistanceInMm` | `8` | 인접 OCR 문자 박스를 하나의 필드로 합칠 가로 병합거리 — [ImageTemplate.yml](ImageTemplate-yml) 참고. *Horizontal merge distance for fusing adjacent OCR character boxes into one field.* |
| `MergeYDistanceInMm` | `2` | "같은 줄"로 볼 세로 병합 허용오차 — [ImageTemplate.yml](ImageTemplate-yml) 참고. *Vertical ("same line") merge tolerance.* |

> 예전 버전(`MergeDistanceInMm` 단일 필드)에서 업그레이드하는 사이트는, 새 버전에서 처음
> `Settings.Load()`가 실행될 때 그 옛날 값이 `MergeXDistanceInMm`과 `MergeYDistanceInMm` 양쪽에
> 자동으로 마이그레이션됩니다 (`Settings.MigrateMergeDistance` 참고).
>
> *Sites upgrading from a version with a single `MergeDistanceInMm` field have that old value
> migrated automatically into both `MergeXDistanceInMm` and `MergeYDistanceInMm` the first time
> `Settings.Load()` runs on the new version (see `Settings.MigrateMergeDistance`).*

## Store (`Settings.Store`)

| Field | Default | 설명 (Notes) |
|---|---|---|
| `RootFolderPath` | `""` | 스캔된 TIFF가 저장되는 위치; 비어있거나 없으면 실행파일 옆 `Store` 폴더로 대체. *Where scanned TIFFs are stored; falls back to a `Store` folder next to the executable if unset or missing.* |
| `UploadFolderPath` | `""` | `UploadService`가 외부에서 넣어준 이미지 파일을 가져올 폴더 (폴더가 실제 존재해야 감시 시작). *Folder `UploadService` watches for externally-dropped image files to import.* |
| `RotateOnUpload` | `false` | `UploadFolderPath`에서 가져온 이미지 회전 여부. *Rotate images picked up from `UploadFolderPath`.* |
| `BitsPerPixelOnUpload` | `16` | 업로드된 이미지의 예상 비트 심도. *Bit depth expected for uploaded images.* |
| `DensityRangeOnUpload` | `[0, 4.0]` | 업로드된 이미지의 예상 광학 밀도 범위. *Expected optical density range for uploaded images.* |
| `AutoUploadDelay` | `5` | `UploadService`가 새 파일을 가져오기 전 대기시간(초) — 아직 쓰는 중인 파일을 중간에 읽지 않도록. *Delay (seconds) before `UploadService` picks up a new file, so a still-being-written file isn't read mid-copy.* |
| `ExportFolderPath` | `""` | 설정하면 처리된 모든 이미지가 여기로도 복사됩니다 (`StoreService.ExportFile`) — [Pipeline Overview](Pipeline-Overview) 참고. *If set, every processed image is also copied here.* |
| `ExportPathPattern` | `yy-MM/dd` | `ExportFolderPath` 아래 하위폴더 패턴 (날짜 형식). *Subfolder pattern (date format) under `ExportFolderPath`.* |
| `SendToServer` | `false` | 매칭된 필름을 DICOM 변환 후 PACS 서버로 전송할지 여부. *Whether to send matched films to the PACS server as DICOM after conversion.* |
| `ServerHost` | `localhost` | PACS 서버 주소. *PACS server address.* |
| `ServerPort` | `104` | PACS 서버 포트 (104는 표준 DICOM 포트). *PACS server port (104 is the standard DICOM port).* |
| `ServerAeTitle` | `SERVER` | PACS 서버의 DICOM AE Title. *DICOM AE Title of the PACS server.* |
| `ClientAeTitle` | `CLIENT` | 이 애플리케이션이 자신을 식별하는 DICOM AE Title. *DICOM AE Title this application identifies itself as.* |
| `ProtocolName` | `""` | 전송되는 DICOM 파일에 기록되는 프로토콜명. *Protocol name recorded on sent DICOM files.* |

## Control (`Settings.Control`)

| Field | Default | 설명 (Notes) |
|---|---|---|
| `SerialPort` | `COM1` | 필름 피더/컨트롤 하드웨어용 시리얼 포트. *Serial port for the film feeder/control hardware.* |
| `NewAutoFeeder` | `false` | 신형 오토피더 하드웨어/프로토콜 사용 여부. *Selects the newer auto-feeder hardware variant/protocol.* |
