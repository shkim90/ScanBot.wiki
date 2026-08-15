# OCR Engines

`OcrService` depends on `IOcrEngine`, a one-method interface:

```csharp
interface IOcrEngine
{
    Task<List<Label>> FindLabels(Image<Gray, byte> byteImage);
}
```

`Startup.ConfigureServices` registers exactly one concrete implementation, chosen by
`Settings.Ocr.Engine`:

| `Engine` | Class | Backend |
|---|---|---|
| 0 | `MagicBoxEngine` | `POST /ocr/predict` on `Settings.Ocr.Host` |
| 1 (default) | `NewMagicBoxEngine` | `POST /ocr/upload` on `Settings.Ocr.Host`, retries for up to 1 minute before throwing `TimeoutException` |
| 2 | `GoogleVisionEngine` | Google Cloud Vision API (needs `CloudKey.json` service-account credentials next to the executable) |
| 3 | `OcrEngine` | `POST /api/recognition/` on `Settings.Ocr.Host` |

Each engine returns raw character/word boxes (`Label { Text, Rect }`). `MagicBoxEngine`,
`NewMagicBoxEngine`, and `OcrEngine` each filter results by `Settings.Ocr.Confidence` internally
before returning; `GoogleVisionEngine` does not filter by confidence at all.

## Running without a live OCR server

If `Settings.Ocr.Host` is `"localhost"` (matched case-insensitively, and ignoring an optional
`:port` suffix - e.g. `"localhost:8000"` also matches), `Startup.ConfigureServices` registers
**`NullOcrEngine`** instead of whichever engine `Settings.Ocr.Engine` names - it always returns an
empty label list with no network call. This lets you exercise the rest of the pipeline (scan
import, storage, DICOM/PACS) without a recognition backend, regardless of which engine is
otherwise configured.

This check happens once, in `Startup.ConfigureServices`, ahead of the normal engine switch - it is
not a per-engine special case, so it applies no matter what `Settings.Ocr.Engine` is set to.

## From raw boxes to tag values

After `IOcrEngine.FindLabels` returns, `OcrService.FindLabels` (private):

1. Filters out labels matching `ImageTemplate.yml`'s `ignored_tag_patterns` (film markers like
   `IQI` that aren't data) - done before merging, and again after, as a safety net; see
   [ImageTemplate.yml](ImageTemplate-yml).
2. Marks `OrientationHint` on any label matching `orientation_hint_tags` (before the
   ignored-pattern filter runs, and exempt from it, so a marker can never be dropped before it's
   recognized as one).
3. Calls `Label.Merge` to fuse adjacent character boxes into whole field values - see
   [ImageTemplate.yml](ImageTemplate-yml) for the merge-distance and locking settings that control
   this step.

If `Settings.Ocr.RecognizeOrientation` is on and a recognized orientation marker is found,
`OcrService.FindTags` flips the image and re-runs the whole `FindLabels` step once before matching
tags, so a film scanned upside-down (or mirrored) still reads correctly.
