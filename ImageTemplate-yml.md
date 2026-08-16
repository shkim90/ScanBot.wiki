# ImageTemplate.yml

`ImageTemplate.yml`(실행파일 옆에 위치, `ImageTemplate.Default`에서 한 번만 로드)은 원시 OCR
결과가 어떻게 `Dictionary<string,string>` 태그값으로 바뀌는지, 그리고 어떤 태그 조합이 어떤
필름타입인지를 정의합니다.

*`ImageTemplate.yml` (next to the executable, loaded once via `ImageTemplate.Default`) defines how
raw OCR output becomes a `Dictionary<string,string>` of tag values, and which combination of tags
identifies a film type.*

> ⚠️ **이 저장소에 들어있는 `ImageTemplate.yml`은 예시일 뿐입니다 (특정 회사 전용).**
> 태그 이름(`Ship`, `Point`, `Block`, `Drawing`, `Piece`, `Joint`...)과 정규식 패턴은 이 템플릿을
> 만든 특정 조선/제조 회사의 필름 각인 표기 방식에 맞춘 것입니다. **다른 회사에서 ScanBot을 쓴다면
> 필름에 찍히는 태그 종류, 이름, 순서, 형식(정규식)이 전부 다를 가능성이 높습니다** — 예를 들어
> 실제 운영 환경에서는 `Piece_No_1`/`Piece_No_2`/`Tank_No`/`Ndt_No` 같은, 이 샘플에는 아예 없는
> 완전히 다른 태그 체계를 쓰는 경우도 있었습니다. 새로운 현장에 배포할 때는 **이 파일을 그대로
> 쓰지 말고**, 실제 필름에 찍힌 태그를 보고 `tags`/`film_types`를 그 회사 표기법에 맞게 새로
> 작성해야 합니다. (아래 예시들은 전부 이 저장소의 샘플 파일 기준입니다.)
>
> **⚠️ The `ImageTemplate.yml` shipped in this repo is only a sample - written for one specific
> company.** The tag names (`Ship`, `Point`, `Block`, `Drawing`, `Piece`, `Joint`, ...) and regex
> patterns match that company's own film-engraving convention. **A different company using
> ScanBot will very likely need a completely different set of tags, names, ordering, and pattern
> formats** - production deployments have used entirely different tag schemes not present in this
> sample at all (e.g. `Piece_No_1`/`Piece_No_2`/`Tank_No`/`Ndt_No`). When deploying to a new site,
> **don't reuse this file as-is** - look at what's actually engraved on that site's film and write
> `tags`/`film_types` to match their own convention. (All examples below are based on this repo's
> sample file.)

## 파이프라인 요약 (Pipeline recap)

각 이미지마다: OCR이 원시 문자/단어 박스를 반환 → 노이즈(`ignored_tag_patterns`) 제거 → 인접
박스를 온전한 필드값으로 병합(`Label.Merge`) → 병합된 각 라벨을 `tags[].pattern`과 매칭 →
매칭된 그룹 수를 `tags[].multiplicity`와 대조 → 확정된 태그값들을 `film_types[].tag_keys`와
비교해서 필름타입 결정.
[Pipeline Overview](Pipeline-Overview)에서 전체 흐름 중 이 단계의 위치를 확인하세요.

*For each image: OCR returns raw character/word boxes -> noise (`ignored_tag_patterns`) is filtered
out -> adjacent boxes are merged into whole field values (`Label.Merge`) -> each merged label is
matched against `tags[].pattern` -> matched groups are checked against `tags[].multiplicity` ->
accepted tag values are checked against `film_types[].tag_keys` to pick a film type. See
[Pipeline Overview](Pipeline-Overview) for where this sits in the larger flow.*

## `tags`

```yaml
- key: Location
  pattern: '\d{2,3}|0E'
  multiplicity: 2
  separator: '-'
  dicom_tag: (0008,103e)
```

- `pattern` — 병합된 라벨 텍스트 **전체**와 매칭되는 정규식입니다 (`^(pattern)$`로 앵커링됨 —
  아래 [피해야 할 버그](#피해야-할-버그-bugs-to-avoid)에서 왜 이게 중요한지 설명).
  *`pattern` - a regex matched against the __whole__ merged label text (anchored as `^(pattern)$` -
  see [Bugs to avoid](#bugs-to-avoid) below for why this matters).*
- `multiplicity` (기본값 1) — 이 태그가 인정되려면 몇 개의 별도 병합라벨이 매칭돼야 하는지.
  위 `Location`은 정확히 2개(예: "01"과 "02")를 기대합니다 — 1개나 3개가 나오면 태그 전체가
  거부됩니다(일부만 채택되는 게 아니라, 그 사이트는 아예 값을 못 받습니다).
  *`multiplicity` (default 1) - how many separate merged labels must match this pattern for the tag
  to be accepted. `Location` above expects exactly 2 (e.g. "01" and "02"); if 1 or 3 are found
  instead, the whole tag is rejected (not truncated - the site never gets a partial value).*
- `separator` — `multiplicity > 1`일 때 X좌표 기준 왼쪽부터 순서대로 값을 이어붙이는 구분자.
  *`separator` - used to join `multiplicity > 1` values, ordered left-to-right by X position.*
- 이름 있는 캡처그룹 `(?<value>...)`이 있으면 매칭 부분 중 그 부분만 태그값으로 추출합니다
  (예: `Point`의 `PN-(?<value>\w+)`는 `PN-` 접두사를 제거합니다); 없으면 매칭 전체를 사용합니다.
  *A named `(?<value>...)` capture group extracts just that part of the match as the tag's value
  (e.g. `Point`'s `PN-(?<value>\w+)` strips the `PN-` prefix); without one, the whole match is used.*
- `date_format`(예: `yyMMdd`) — 설정되면 매칭 시 `pattern`은 아예 무시되고, 대신 라벨 텍스트에서
  `date_format.Length`자리 숫자를 (앵커 없이) 찾아서 그 값이 해당 형식의 유효한 날짜로 파싱되는지
  검사합니다. 이 덕분에 `pattern` 모양은 맞지만 실제로는 말이 안 되는 값(예: 우연히 6자리가 된
  잘못 병합된 덩어리)은 월/일이 실제로 유효하지 않으면 걸러집니다.
  *`date_format` (e.g. `yyMMdd`) - when set, `pattern` is ignored entirely for matching purposes;
  instead the label text is scanned (unanchored) for a run of `date_format.Length` digits and that
  run must parse as a valid date in that format. This is how a garbage numeric string of the right
  length (e.g. a wrongly-merged blob that happens to be 6 digits) gets rejected even though it
  matches `pattern`'s shape - month/day must actually be valid.*
- `dicom_tag` — 이 값이 기록될 DICOM 태그 (그룹,요소).
  *`dicom_tag` - the DICOM tag (group,element) this value is written to.*

## 글자 병합: `MergeXDistanceInMm` / `MergeYDistanceInMm` / `lock_when_matched`

인접한 OCR 문자 박스는 `Label.Merge`(`ScanBot.Data/Label.cs`)가 두 개의 독립된 거리값
(`Settings.Ocr.MergeXDistanceInMm`/`MergeYDistanceInMm`, 이미지 실제 DPI로 픽셀 환산)을 사용해서
하나의 라벨로 합칩니다:

*Adjacent OCR character boxes are fused into one label by `Label.Merge` (`ScanBot.Data/Label.cs`)
using two independent distances (`Settings.Ocr.MergeXDistanceInMm`/`MergeYDistanceInMm`, converted
to pixels using the image's actual DPI):*

- **Y거리** — "같은 물리적 줄"로 볼 수 있는 세로 허용오차. 진짜 같은 줄인 쌍은 보통 5~15px밖에
  안 떨어져 있으니, 이 값을 타이트하게(작게, 예: 2mm) 유지해야 서로 다른 두 줄이 절대 안 붙습니다.
  *__Y distance__ - vertical tolerance for "this is the same physical line". True same-line pairs
  are typically only 5-15px apart; keep this tight (small, e.g. 2mm) so two different lines never
  fuse.*
- **X거리** — **같은** 필드 안의 문자 사이를 잇는 가로 간격. 글자 간격이 넓게 새겨진 필드를
  붙이려면 Y거리보다 훨씬 넓어야 할 때가 많은데(예: 8mm 이상), 그 정도로 넓으면 페이지에서 가까이
  붙어있는 **서로 다른** 필드끼리도 합쳐버릴 수 있습니다.
  *__X distance__ - horizontal gap bridged between characters of the *same* field. This often needs
  to be much wider than the Y distance (e.g. 8mm+) to bridge a field whose characters got printed
  with wide spacing - but a value wide enough for that can also fuse two *different*, adjacent
  fields together if they happen to sit close enough on the page.*

`lock_when_matched: true`를 태그에 설정하면 이걸 막을 수 있습니다: 병합된 그룹의 텍스트가 이미
그 태그 패턴과 완전히 일치하면, 그 이후로는 아무것도 더 붙지 못합니다. **패턴이 완성됐을 때
길이가 고정이고 모호하지 않은 태그에만 사용하세요** (예: `Piece_No_2: 'P\d{1}'` — 완성되면 항상
정확히 2글자). 가변 길이 패턴(예: `\d{1,3}`)에는 위험합니다: 가장 짧은 경우의 수가 실제 값이 다
합쳐지기도 전에 먼저 매칭돼서, 값이 조용히 잘리고 남은 숫자가 다른 태그의 일반적인 패턴에
잘못 채여갈 수 있습니다 (실제로 `Location`이 `Piece_No_1`으로 계속 합쳐졌어야 할 숫자 한 자리를
가로채간 버그가 정확히 이 이유 때문에 생겼고, 이 경고가 여기 있는 이유입니다).

*`lock_when_matched: true` on a tag prevents this: once a merged group's text already fully matches
that tag's pattern, nothing more is allowed to merge into (or out of) it. __Only set this on a tag
whose complete pattern is a fixed length and unambiguous__ (e.g. `Piece_No_2: 'P\d{1}'` - always
exactly 2 characters when complete). A variable-length pattern (e.g. `\d{1,3}`) is unsafe to lock:
the shortest alternative can match before the real value has finished merging, silently truncating
it and freeing the remaining digits to be wrongly claimed by some other tag's generic pattern
(this exact bug, `Location` swallowing a stray digit that should have kept merging into
`Piece_No_1`, is why this warning exists).*

## `ignored_tag_patterns`

필름에 찍혀있지만 데이터가 아닌 노이즈 토큰(예: `IQI` 화질 지시계 마커). 병합 **전**에 한 번(노이즈가
실제 데이터에 붙지 못하도록), 병합 **후**에 한 번 더(OCR이 노이즈를 여러 조각으로 인식해서 병합
후에야 완전한 매칭이 되는 경우를 위한 안전망) — 라벨 텍스트 **전체**와 앵커링되어 매칭됩니다.

*Noise tokens engraved on the film that aren't data (e.g. an `IQI` image-quality-indicator marker).
Matched against the __whole__ label text, anchored, both before merging (so noise can't fuse onto
real data) and again after merging (as a safety net for noise OCR detects as several fragments
that only becomes a complete match once merge reassembles it).*

## `orientation_hint_tags`

필름의 물리적 방향을 나타내려고 찍은 마커(예: `#1`~`#4`). `Settings.Ocr.RecognizeOrientation`이
켜져 있으면, 이 중 하나가 발견되면 `flip` 값(`horizontal`/`vertical`/`both`/없음)에 따라 이미지를
뒤집고 OCR을 한 번 더 실행합니다. 이 라벨들은 `ignored_tag_patterns` 필터에서 제외되며
([OCR Engines](OCR-Engines) 참고) 다른 무엇과도 병합되지 않습니다.

*Markers (e.g. `#1`-`#4`) printed to indicate the film's physical orientation. When
`Settings.Ocr.RecognizeOrientation` is on, finding one of these flips the image per its `flip`
value (`horizontal` / `vertical` / `both` / none) and re-runs OCR once. These labels are exempt
from `ignored_tag_patterns` filtering (see [OCR Engines](OCR-Engines)) and never merge with
anything else.*

## `string_mapping`

태그 매칭 전에 병합된 라벨 텍스트에 적용되는 단순 찾기/바꾸기(예: 특정 OCR 오독을 고치기 위한
`['e', 'O']`) — 무딘 도구이니, 가능하면 더 구체적인 태그 패턴을 먼저 고려하세요.

*Simple find/replace applied to merged label text before tag matching (e.g. `['e', 'O']` to correct
a specific OCR misread) - a blunt tool; prefer a more specific tag pattern first if possible.*

## `film_types`

```yaml
- id: 1
  tag_keys: [Ship, Point, Block, Date]
```

`tag_keys`가 **전부** 확정된 태그에 존재하는 첫 번째 항목이 채택됩니다 (`FilmTypeTemplate.ContainsTags`);
그 목록 밖의 추가 태그가 있어도 매칭에는 지장 없습니다. 어느 것도 안 맞으면 필름은 그대로
저장은 되지만([Pipeline Overview](Pipeline-Overview) 참고) DICOM 변환/전송은 안 되고,
`Log.Warning("Film type not recognized")`가 기록됩니다.

*The first entry whose `tag_keys` are *all* present in the accepted tags wins
(`FilmTypeTemplate.ContainsTags`); extra accepted tags beyond that list don't disqualify a match.
If no entry matches, the film is still saved (see [Pipeline Overview](Pipeline-Overview)) but not
converted to DICOM or sent, and `Log.Warning("Film type not recognized")` is logged.*

## `study_tag_keys` / `laser_marker_rows`

- `study_tag_keys` — 같은 DICOM Study로 묶을 태그의 부분집합 (`ImageTemplate.GetStudyTags` 사용,
  `DicomService`가 안정적인 Study UID를 생성할 때 씀).
  *`study_tag_keys` - the subset of tags used to group images into the same DICOM Study (via
  `ImageTemplate.GetStudyTags`, used by `DicomService` to generate a stable Study UID).*
- `laser_marker_rows` — `LaserMarkerService`용 행 레이아웃. 물리적 레이저 각인기를 구동해서 태그
  값을 필름에 다시 새겨넣는 별도의 선택적 하드웨어 기능이며, OCR 판독 파이프라인과는 무관합니다.
  *`laser_marker_rows` - row layout for `LaserMarkerService`, which drives a physical laser engraver
  to print tag values back onto film stock (a separate, optional hardware feature - not part of the
  OCR-read pipeline).*

## 피해야 할 버그 (Bugs to avoid)

아래는 실제 운영 데이터로 튜닝하면서 얻은 교훈입니다 (이 파일을 실제로 건드리기 전에 파이프라인
변경사항을 실제 스캔 데이터로 재현해보는 자매 툴
[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify) 참고):

*These are lessons from real tuning sessions against production data (see the sibling
[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify) tool, built specifically to
replay pipeline changes against real scans before touching this file):*

- **태그 간 패턴 충돌은 목록 순서대로 처리됩니다.** 라벨은 `tags` 목록에서 패턴이 매칭되는
  **첫 번째** 태그에 배정됩니다. 두 태그의 패턴이 같은 값에 둘 다 매칭될 수 있으면(예: 일반적인
  `\d[A-Z]\d{0,2}` 패턴이, 다른 태그가 명시적으로 나열한 특정 리터럴 `0E`에도 우연히 매칭되는
  경우), 그게 틀린 태그라도 목록에서 먼저 나온 쪽이 항상 이깁니다. 목록 순서를 바꾸는 것보다는
  더 일반적인 패턴 쪽을 좁히는 게(예: 특정 리터럴을 제외하는 부정 전방탐색 추가) 낫습니다 —
  순서를 바꾸면 미처 못 본 다른 충돌의 결과까지 조용히 바뀔 수 있습니다.
  *__Pattern collisions across tags matter, in list order.__ A label is assigned to the *first*
  tag in `tags` whose pattern matches. If two tags' patterns can both match the same literal value
  (e.g. a generic `\d[A-Z]\d{0,2}` pattern on one tag also happens to match a specific literal like
  `0E` that another tag's pattern also lists explicitly), whichever tag is listed first always wins
  - even if that's the wrong one for that specific value. Prefer narrowing the more generic
  pattern (e.g. with a negative lookahead excluding the specific literal) over reordering the list,
  since reordering can silently change resolution for other collisions you haven't noticed yet.*
- **`ignored_tag_patterns`와 일반적인 태그 패턴이 실제 데이터를 조용히 삼킬 수 있습니다.** 노이즈를
  잡으려는 패턴(예: 단독 알파벳 하나)이 우연히 똑같이 생긴 진짜 데이터도 잡을 수 있습니다(예: `F`
  단독 패턴이 정확히 앵커링 안 되면 `231228F`같은 날짜의 끝 `F`까지 지워버림, 또는 어떤 필드의
  맨 앞자리 숫자가 그것만 떼놓고 보면 노이즈처럼 보이는 경우). 패턴이 의도한 것만 잡는지는
  실제 운영 데이터의 `UnmatchedLabels`/`RejectedTags` 출력을 직접 확인하세요.
  *__`ignored_tag_patterns` and generic tag patterns can silently swallow real data.__ A pattern
  meant to catch noise (e.g. a bare single letter) can also match legitimate data that happens to
  look the same (e.g. a trailing `F` in a date like `231228F` if a bare `F` pattern isn't anchored
  correctly, or a real field's leading digit that looks like noise in isolation). Check real
  production `UnmatchedLabels`/`RejectedTags` output before assuming a pattern only matches what
  you intended.*
- **한 필드의 조각남을 고치려고 넓힌 병합 X거리가, 페이지 어딘가에서 우연히 가까이 붙어있는 다른
  두 필드를 합쳐버릴 수 있습니다** (예: Ship 바로 뒤에 Location, 그 뒤에 Tank 번호가 붙어있는 경우).
  조각남도 고치면서 새로운 오병합도 안 생기게 하는 값이 아예 없는 경우도 많습니다.
  `lock_when_matched`(고정길이 패턴 한정, 위 참고)가 필요한 필드만 안전하게 거리를 넓히는
  방법입니다.
  *__A widened merge X-distance that fixes one fragmented field can just as easily fuse two
  different fields that happen to sit close together elsewhere on the page__ (Ship immediately
  followed by Location immediately followed by a Tank number, for example) - there is often no
  single distance value that's simultaneously wide enough to fix the fragmentation and narrow
  enough to avoid new fusions. `lock_when_matched` (fixed-length patterns only, see above) is the
  way to widen the distance safely for the fields that need it without risking the others.*
