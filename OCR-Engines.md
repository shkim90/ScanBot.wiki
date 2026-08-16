# OCR Engines

`OcrService`는 메서드 하나짜리 인터페이스인 `IOcrEngine`에 의존합니다:

*`OcrService` depends on `IOcrEngine`, a one-method interface:*

```csharp
interface IOcrEngine
{
    Task<List<Label>> FindLabels(Image<Gray, byte> byteImage);
}
```

`Startup.ConfigureServices`가 `Settings.Ocr.Engine` 값에 따라 구현체를 하나만 등록합니다:

*`Startup.ConfigureServices` registers exactly one concrete implementation, chosen by
`Settings.Ocr.Engine`:*

| `Engine` | Class | Backend |
|---|---|---|
| 0 | `MagicBoxEngine` | `POST /ocr/predict` on `Settings.Ocr.Host` |
| 1 (기본값/default) | `NewMagicBoxEngine` | `POST /ocr/upload` on `Settings.Ocr.Host`, 최대 1분 재시도 후 `TimeoutException` / retries for up to 1 minute before throwing `TimeoutException` |
| 2 | `GoogleVisionEngine` | Google Cloud Vision API (실행파일 옆에 `CloudKey.json` 서비스 계정 키 필요 / needs `CloudKey.json` service-account credentials next to the executable) |
| 3 | `OcrEngine` | `POST /api/recognition/` on `Settings.Ocr.Host` |

각 엔진은 원시 문자/단어 박스(`Label { Text, Rect }`)를 반환합니다. `MagicBoxEngine`,
`NewMagicBoxEngine`, `OcrEngine`은 반환 전에 각각 `Settings.Ocr.Confidence` 기준으로 내부
필터링을 하지만, `GoogleVisionEngine`은 신뢰도로 필터링하지 않습니다.

*Each engine returns raw character/word boxes (`Label { Text, Rect }`). `MagicBoxEngine`,
`NewMagicBoxEngine`, and `OcrEngine` each filter results by `Settings.Ocr.Confidence` internally
before returning; `GoogleVisionEngine` does not filter by confidence at all.*

## 실제 OCR 서버 없이 실행하기 (Running without a live OCR server)

`Settings.Ocr.Host`가 `"localhost"`이면 (대소문자 무관, `:포트`가 붙어도 매칭 — 예:
`"localhost:8000"`도 매칭됨), `Startup.ConfigureServices`는 `Settings.Ocr.Engine`이 무엇이든
그 대신 **`NullOcrEngine`**을 등록합니다 — 네트워크 호출 없이 항상 빈 라벨 목록을 반환합니다.
덕분에 인식 백엔드 없이도 나머지 파이프라인(스캔 임포트, 저장, DICOM/PACS)을 그대로 테스트할 수
있습니다.

*If `Settings.Ocr.Host` is `"localhost"` (matched case-insensitively, and ignoring an optional
`:port` suffix - e.g. `"localhost:8000"` also matches), `Startup.ConfigureServices` registers
**`NullOcrEngine`** instead of whichever engine `Settings.Ocr.Engine` names - it always returns an
empty label list with no network call. This lets you exercise the rest of the pipeline (scan
import, storage, DICOM/PACS) without a recognition backend, regardless of which engine is
otherwise configured.*

이 검사는 `Startup.ConfigureServices`에서 딱 한 번, 기존 엔진 switch문보다 먼저 실행됩니다 —
특정 엔진에만 붙은 예외처리가 아니라서 `Settings.Ocr.Engine`이 무엇이든 항상 적용됩니다.

*This check happens once, in `Startup.ConfigureServices`, ahead of the normal engine switch - it is
not a per-engine special case, so it applies no matter what `Settings.Ocr.Engine` is set to.*

## 원시 박스에서 태그 값으로 (From raw boxes to tag values)

`IOcrEngine.FindLabels`가 반환한 후, `OcrService.FindLabels`(private 메서드)는:

*After `IOcrEngine.FindLabels` returns, `OcrService.FindLabels` (private):*

1. `ImageTemplate.yml`의 `ignored_tag_patterns`에 매칭되는 라벨(`IQI` 같은 데이터 아닌 필름
   마커)을 걸러냅니다 — 병합 전에 한 번, 안전망으로 병합 후에 한 번 더. 자세한 내용은
   [ImageTemplate.yml](ImageTemplate-yml) 참고.
   *Filters out labels matching `ImageTemplate.yml`'s `ignored_tag_patterns` (film markers like
   `IQI` that aren't data) - done before merging, and again after, as a safety net; see
   [ImageTemplate.yml](ImageTemplate-yml).*
2. `orientation_hint_tags`에 매칭되는 라벨에 `OrientationHint`를 표시합니다 (무시패턴 필터보다
   먼저 실행되고, 그 필터에서 제외되므로, 마커가 인식되기 전에 삭제되는 일이 없습니다).
   *Marks `OrientationHint` on any label matching `orientation_hint_tags` (before the
   ignored-pattern filter runs, and exempt from it, so a marker can never be dropped before it's
   recognized as one).*
3. `Label.Merge`를 호출해서 인접한 문자 박스를 온전한 필드값으로 합칩니다 — 병합거리/lock 설정은
   [ImageTemplate.yml](ImageTemplate-yml) 참고.
   *Calls `Label.Merge` to fuse adjacent character boxes into whole field values - see
   [ImageTemplate.yml](ImageTemplate-yml) for the merge-distance and locking settings that control
   this step.*

`Settings.Ocr.RecognizeOrientation`이 켜져있고 방향 마커가 인식되면, `OcrService.FindTags`가
이미지를 뒤집고 태그 매칭 전에 `FindLabels` 전체를 한 번 더 실행합니다 — 뒤집혀서 스캔된
필름도 정상적으로 읽히게 됩니다.

*If `Settings.Ocr.RecognizeOrientation` is on and a recognized orientation marker is found,
`OcrService.FindTags` flips the image and re-runs the whole `FindLabels` step once before matching
tags, so a film scanned upside-down (or mirrored) still reads correctly.*
