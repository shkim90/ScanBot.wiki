# Settings Reference

`Settings.json` (written next to the executable on first run, editable live via the **Config**
page) has four sections, matching the Config page's four tabs. See
[Pipeline Overview](Pipeline-Overview) for which settings take effect immediately vs. require a
restart.

## Scan (`Settings.Digitizer`)

| Field | Default | Notes |
|---|---|---|
| `Device` | `0` | Which digitizer hardware to drive: `0`/`1` -> `VidarScanService` (Vidar hardware, via the `VidarToolkit` submodule), `2` -> `MtScanService` (Mt hardware, via `MtToolkit`). **Restart required to take effect.** |
| `Resolution` | `300` | Scan resolution in DPI. |
| `Density` | `D3_50` | Scan density setting (`MtDensity` enum, from `MtToolkit`). |
| `MaxImageHeightInInches` | `17` | Upper bound on scanned image height. |
| `Rotate` | `true` | Whether to rotate the scanned image. |
| `GapThreshold` | `63900` | Pixel-value threshold used to detect the gap between film frames. |

## OCR (`Settings.Ocr`)

| Field | Default | Notes |
|---|---|---|
| `Engine` | `1` | Which `IOcrEngine` to use - see [OCR Engines](OCR-Engines) for the full table. **Restart required to take effect**, unless `Host` is `"localhost"`, in which case `NullOcrEngine` is used regardless of this value. |
| `Host` | `magicndt.zotech.com.tw` | Address of the OCR backend (host, or `host:port`). Set to `localhost` (optionally with a port) to bypass OCR entirely for testing - see [OCR Engines](OCR-Engines). |
| `Confidence` | `0.9` | Minimum OCR confidence (0-1) for a raw character box to be kept; used internally by `MagicBoxEngine`/`NewMagicBoxEngine`/`OcrEngine` (not `GoogleVisionEngine`, which doesn't filter by confidence). |
| `RecognizeOrientation` | `false` | Whether to detect `orientation_hint_tags` markers and re-scan after flipping a misoriented image - see [ImageTemplate.yml](ImageTemplate-yml). |
| `MergeXDistanceInMm` | `8` | Horizontal merge distance for fusing adjacent OCR character boxes into one field - see [ImageTemplate.yml](ImageTemplate-yml). |
| `MergeYDistanceInMm` | `2` | Vertical ("same line") merge tolerance - see [ImageTemplate.yml](ImageTemplate-yml). |

> Sites upgrading from a version with a single `MergeDistanceInMm` field have that old value
> migrated automatically into both `MergeXDistanceInMm` and `MergeYDistanceInMm` the first time
> `Settings.Load()` runs on the new version (see `Settings.MigrateMergeDistance`).

## Store (`Settings.Store`)

| Field | Default | Notes |
|---|---|---|
| `RootFolderPath` | `""` | Where scanned TIFFs are stored; falls back to a `Store` folder next to the executable if unset or missing. |
| `UploadFolderPath` | `""` | Folder `UploadService` watches for externally-dropped image files to import (only starts watching if the folder exists). |
| `RotateOnUpload` | `false` | Rotate images picked up from `UploadFolderPath`. |
| `BitsPerPixelOnUpload` | `16` | Bit depth expected for uploaded images. |
| `DensityRangeOnUpload` | `[0, 4.0]` | Expected optical density range for uploaded images. |
| `AutoUploadDelay` | `5` | Delay (seconds) before `UploadService` picks up a new file, so a still-being-written file isn't read mid-copy. |
| `ExportFolderPath` | `""` | If set, every processed image is also copied here (`StoreService.ExportFile`) - see [Pipeline Overview](Pipeline-Overview). |
| `ExportPathPattern` | `yy-MM/dd` | Subfolder pattern (date format) under `ExportFolderPath`. |
| `SendToServer` | `false` | Whether to send matched films to the PACS server as DICOM after conversion. |
| `ServerHost` | `localhost` | PACS server address. |
| `ServerPort` | `104` | PACS server port (104 is the standard DICOM port). |
| `ServerAeTitle` | `SERVER` | DICOM AE Title of the PACS server. |
| `ClientAeTitle` | `CLIENT` | DICOM AE Title this application identifies itself as. |
| `ProtocolName` | `""` | Protocol name recorded on sent DICOM files. |

## Control (`Settings.Control`)

| Field | Default | Notes |
|---|---|---|
| `SerialPort` | `COM1` | Serial port for the film feeder/control hardware. |
| `NewAutoFeeder` | `false` | Selects the newer auto-feeder hardware variant/protocol. |
