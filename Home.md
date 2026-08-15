# ScanBot Wiki

ScanBot automates end-to-end digitization of industrial NDT (non-destructive testing) film: it
drives a film digitizer/scanner, reads the identifying tags engraved on each film via OCR,
converts the result to DICOM, and sends it to a PACS server - with a Blazor web UI for
configuration, review, and manual correction.

## Pages

- **[Pipeline Overview](Pipeline-Overview)** - what happens between "film scanned" and "DICOM sent", and which class owns each step
- **[OCR Engines](OCR-Engines)** - the four interchangeable OCR backends, how one is selected, and how to run without a live OCR server
- **[ImageTemplate.yml](ImageTemplate-yml)** - how tag patterns, character merging, and film-type matching work together
- **[Settings Reference](Settings-Reference)** - every field in `Settings.json` / the Config UI
- **[Development](Development)** - building, running locally, the git branch workflow used in this repo, and the sibling diagnostics tool

## Related repository

[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify) is a standalone console
tool that replays the same OCR pipeline (merge + tag matching) against a folder of existing TIFF
files, with per-stage CSV/Excel logging - used to tune `ImageTemplate.yml` and the merge-distance
settings against real production data before changing them here. See [Development](Development)
for how the two repos relate.
