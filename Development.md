# Development

## Solution layout

| Project | Purpose |
|---|---|
| `ScanBot` | The main Blazor Server app - pipeline services, web UI, `Startup.cs`. |
| `ScanBot.Data` | Shared data types (`Label`, DB entities) referenced by `ScanBot` and the standalone test tools below, kept dependency-light on purpose. |
| `VidarToolkit`, `MtToolkit` | Digitizer hardware SDK wrappers (git submodules upstream; committed as plain files in this fork, including the vendor-provided native DLLs under `VidarToolkit/Api/`, which are real binary dependencies - not build output, despite sitting in folders named `x64`/`x86` that `.gitignore` would otherwise exclude). |
| `MagicBoxTest`, `IOcrTest`, `GoogleVisionTest` | Small interactive test harnesses (open a file, call one engine, draw the returned boxes) for manually exercising one `IOcrEngine` implementation in isolation. |

## Building

```bash
dotnet build ScanBot.sln
```

Requires the .NET 6 SDK. `GoogleVisionTest` and anything using `GoogleVisionEngine` needs a
`CloudKey.json` Google service-account key placed next to the executable - this file is
git-ignored (it's a real secret) and the build doesn't fail without it (the `Content Include` in
`GoogleVisionTest.csproj` is conditional on the file existing).

## Running

Set `Settings.Ocr.Host` to `localhost` (see [OCR Engines](OCR-Engines)) to exercise the full
pipeline without a live OCR backend or physical scanner - combine with `IScanService.ImportImageFile`
(used when importing an existing image instead of driving hardware) to test end-to-end without
either piece of real equipment attached.

## CI

`.github/workflows/dotnet.yml` runs `dotnet build ScanBot.sln` on every push. It does **not**
build `GoogleVisionTest`'s Google Cloud Vision path with real credentials - CI has no
`CloudKey.json` and doesn't need one for the build to succeed.

## Git workflow used in this repo

- Every change goes on its own branch off `main`; `main` is never pushed to directly.
- Open a PR for review before merging - see the repo's closed PRs for examples of the review/fix
  cycle this codebase has been through (e.g. the merge-distance/lock-mechanism port and its
  follow-up bug-fix pass).
- Prefer a new commit per logical change over amending, so a review can track what changed and
  why one commit at a time.

## Relationship to ScanBotOcrDiagnostics

[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify) is a separate, standalone
console tool that re-implements this repo's OCR pipeline (`Label.Merge`, `ImageTemplate` matching)
against a folder of existing TIFF files, logging every intermediate stage (raw OCR response,
merge before/after, tag-match/reject reasons) that this app's production pipeline doesn't keep.
It exists specifically so that changes to merge distances, `lock_when_matched`, or
`ImageTemplate.yml` patterns can be validated against real production scans - with full visibility
into *why* a given image did or didn't match - before being applied here.

Because the two repos share this logic by hand-copying rather than a shared package (see
`ScanBot.Data/Label.cs` and `ScanBot/ImageTemplate.cs` vs their diagnostics-tool counterparts),
**a fix to the merge/matching algorithm in one repo should be ported to the other** to keep them
from drifting apart - they already have once, which is how a couple of the bugs documented in this
wiki's history were found in the first place.
