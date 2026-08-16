# ScanBot Wiki

ScanBot은 산업용 비파괴검사(NDT) 필름의 디지털화 전 과정을 자동화합니다: 필름 디지타이저/스캐너를
구동하고, 필름에 각인된 식별 태그를 OCR로 읽어서, 결과를 DICOM으로 변환한 뒤 PACS 서버로
전송합니다. 설정, 검토, 수동 보정을 위한 Blazor 웹 UI도 함께 제공합니다.

*ScanBot automates end-to-end digitization of industrial NDT (non-destructive testing) film: it
drives a film digitizer/scanner, reads the identifying tags engraved on each film via OCR,
converts the result to DICOM, and sends it to a PACS server - with a Blazor web UI for
configuration, review, and manual correction.*

## 페이지 목록 / Pages

- **[Pipeline Overview](Pipeline-Overview)** — 필름 스캔부터 DICOM 전송까지 전체 흐름과 단계별 담당 클래스 / what happens between "film scanned" and "DICOM sent", and which class owns each step
- **[OCR Engines](OCR-Engines)** — 서로 교체 가능한 4가지 OCR 엔진, 선택 방법, 실제 OCR 서버 없이 실행하는 법 / the four interchangeable OCR backends, how one is selected, and how to run without a live OCR server
- **[ImageTemplate.yml](ImageTemplate-yml)** — 태그 패턴, 글자 병합, 필름타입 매칭이 어떻게 함께 동작하는지 / how tag patterns, character merging, and film-type matching work together
- **[Settings Reference](Settings-Reference)** — `Settings.json`/설정 UI의 모든 항목 설명 / every field in `Settings.json` / the Config UI
- **[Development](Development)** — 빌드, 로컬 실행, 이 저장소의 git 브랜치 워크플로우, 그리고 자매 진단 툴과의 관계 / building, running locally, the git branch workflow used in this repo, and the sibling diagnostics tool

## 관련 저장소 / Related repository

[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify)는 기존 TIFF 파일 폴더를
대상으로 동일한 OCR 파이프라인(병합 + 태그 매칭)을 재현하면서, 단계별 CSV/Excel 로그를 남기는
독립 콘솔 툴입니다 — 여기(ScanBot) 설정을 바꾸기 전에 실제 운영 데이터로 `ImageTemplate.yml`과
병합거리 설정을 검증하는 용도로 사용합니다. 두 저장소의 관계는 [Development](Development)
페이지를 참고하세요.

*[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify) is a standalone console
tool that replays the same OCR pipeline (merge + tag matching) against a folder of existing TIFF
files, with per-stage CSV/Excel logging - used to tune `ImageTemplate.yml` and the merge-distance
settings against real production data before changing them here. See [Development](Development)
for how the two repos relate.*
