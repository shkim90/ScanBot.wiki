# Pipeline Overview

Each stage below is a separate class in `ScanBot/Services/`, wired together as singletons/hosted
services in `Startup.ConfigureServices`. `BotService` (`IHostedService`) is the top-level
orchestrator: on startup it calls `Start()` on the scan/control/upload services, and reacts to the
scanner's `FilmScanned` event for the rest of the pipeline.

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

## Digitizer / scan input

`IScanService` abstracts over the physical hardware:
- `VidarScanService` - Vidar digitizer (`Settings.Digitizer.Device` 0 or 1), via the `VidarToolkit` submodule
- `MtScanService` - Mt digitizer (`Device` 2), via the `MtToolkit` submodule
- Either implementation also supports `ImportImageFile(data, resolution, rotate)` for importing an
  existing image file instead of driving real hardware - this is what feeds a scan when there's no
  physical scanner attached (see [OCR Engines](OCR-Engines) for the OCR-side equivalent, the
  `localhost` bypass).

## OCR

`OcrService.FindTags` is the tag-reading step - see [OCR Engines](OCR-Engines) for the engine
selection and [ImageTemplate.yml](ImageTemplate-yml) for how raw OCR output becomes a
`Dictionary<string,string>` of tag values.

## Storage

`StoreService` owns the local TIFF store and the `AppDbContext` (EF Core) database that tracks
every scanned image (`ImageRef`), independent of whether it ever gets a DICOM/PACS send - a film
that doesn't match any `FilmTypes` entry is still saved and browsable in the **Images** page, it
just doesn't get converted/sent.

## DICOM / PACS

`DicomService.CreateDicomFile` builds a `DicomFile` from the matched tags and film-type template
(using `fo-dicom`); `StoreService.SendFile` sends it via `DicomScu` to the PACS server configured
in `Settings.Store` (`ServerHost`/`ServerPort`/`ServerAeTitle`/`ClientAeTitle`). On a confirmed
send, `StoreService.PurgeData` removes the now-redundant local copy (per
`Settings.Store.AutoUploadDelay`/retention settings) - see [Settings Reference](Settings-Reference).

## Web UI

The Blazor Server app (`Pages/`, `Shared/`) provides:
- **Images** (`/`) - browse scanned images, filter by date, review/re-send
- **Edit** - manually correct tags on an image the OCR pipeline read wrong or didn't recognize
- **Config** - `ScanConfig` / `OcrConfig` / `StoreConfig` / `ControlConfig` tabs, editing the same
  `Settings` singleton instance the pipeline reads from. Most fields (Host, Confidence, merge
  distances, RecognizeOrientation, ...) take effect immediately since services hold a live
  reference to the same mutable object - but `Settings.Ocr.Engine` and `Settings.Digitizer.Device`
  only take effect after restarting the application, since `Startup.ConfigureServices` picks the
  concrete `IOcrEngine`/`IScanService` implementation once, at startup, based on their value at
  that time.
