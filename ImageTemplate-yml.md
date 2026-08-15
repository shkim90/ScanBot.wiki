# ImageTemplate.yml

`ImageTemplate.yml` (next to the executable, loaded once via `ImageTemplate.Default`) defines how
raw OCR output becomes a `Dictionary<string,string>` of tag values, and which combination of tags
identifies a film type. This is normally a site-specific file tuned against real scanned film, not
the generic sample shipped in this repo.

## Pipeline recap

For each image: OCR returns raw character/word boxes -> noise (`ignored_tag_patterns`) is filtered
out -> adjacent boxes are merged into whole field values (`Label.Merge`) -> each merged label is
matched against `tags[].pattern` -> matched groups are checked against `tags[].multiplicity` ->
accepted tag values are checked against `film_types[].tag_keys` to pick a film type. See
[Pipeline Overview](Pipeline-Overview) for where this sits in the larger flow.

## `tags`

```yaml
- key: Location
  pattern: '\d{2,3}|0E'
  multiplicity: 2
  separator: '-'
  dicom_tag: (0008,103e)
```

- `pattern` - a regex matched against the **whole** merged label text (anchored as `^(pattern)$` -
  see [Bugs to avoid](#bugs-to-avoid) below for why this matters).
- `multiplicity` (default 1) - how many separate merged labels must match this pattern for the tag
  to be accepted. `Location` above expects exactly 2 (e.g. "01" and "02"); if 1 or 3 are found
  instead, the whole tag is rejected (not truncated - the site never gets a partial value).
- `separator` - used to join `multiplicity > 1` values, ordered left-to-right by X position.
- A named `(?<value>...)` capture group extracts just that part of the match as the tag's value
  (e.g. `Point`'s `PN-(?<value>\w+)` strips the `PN-` prefix); without one, the whole match is used.
- `date_format` (e.g. `yyMMdd`) - when set, `pattern` is ignored entirely for matching purposes;
  instead the label text is scanned (unanchored) for a run of `date_format.Length` digits and that
  run must parse as a valid date in that format. This is how a garbage numeric string of the right
  length (e.g. a wrongly-merged blob that happens to be 6 digits) gets rejected even though it
  matches `pattern`'s shape - month/day must actually be valid.
- `dicom_tag` - the DICOM tag (group,element) this value is written to.

## Character merging: `MergeXDistanceInMm` / `MergeYDistanceInMm` / `lock_when_matched`

Adjacent OCR character boxes are fused into one label by `Label.Merge` (`ScanBot.Data/Label.cs`)
using two independent distances (`Settings.Ocr.MergeXDistanceInMm`/`MergeYDistanceInMm`, converted
to pixels using the image's actual DPI):

- **Y distance** - vertical tolerance for "this is the same physical line". True same-line pairs
  are typically only 5-15px apart; keep this tight (small, e.g. 2mm) so two different lines never
  fuse.
- **X distance** - horizontal gap bridged between characters of the *same* field. This often needs
  to be much wider than the Y distance (e.g. 8mm+) to bridge a field whose characters got printed
  with wide spacing - but a value wide enough for that can also fuse two *different*, adjacent
  fields together if they happen to sit close enough on the page.

`lock_when_matched: true` on a tag prevents this: once a merged group's text already fully matches
that tag's pattern, nothing more is allowed to merge into (or out of) it. **Only set this on a tag
whose complete pattern is a fixed length and unambiguous** (e.g. `Piece_No_2: 'P\d{1}'` - always
exactly 2 characters when complete). A variable-length pattern (e.g. `\d{1,3}`) is unsafe to lock:
the shortest alternative can match before the real value has finished merging, silently truncating
it and freeing the remaining digits to be wrongly claimed by some other tag's generic pattern
(this exact bug, `Location` swallowing a stray digit that should have kept merging into
`Piece_No_1`, is why this warning exists).

## `ignored_tag_patterns`

Noise tokens engraved on the film that aren't data (e.g. an `IQI` image-quality-indicator marker).
Matched against the **whole** label text, anchored, both before merging (so noise can't fuse onto
real data) and again after merging (as a safety net for noise OCR detects as several fragments
that only becomes a complete match once merge reassembles it).

## `orientation_hint_tags`

Markers (e.g. `#1`-`#4`) printed to indicate the film's physical orientation. When
`Settings.Ocr.RecognizeOrientation` is on, finding one of these flips the image per its `flip`
value (`horizontal` / `vertical` / `both` / none) and re-runs OCR once. These labels are exempt
from `ignored_tag_patterns` filtering (see [OCR Engines](OCR-Engines)) and never merge with
anything else.

## `string_mapping`

Simple find/replace applied to merged label text before tag matching (e.g. `['e', 'O']` to correct
a specific OCR misread) - a blunt tool; prefer a more specific tag pattern first if possible.

## `film_types`

```yaml
- id: 1
  tag_keys: [Ship, Point, Block, Date]
```

The first entry whose `tag_keys` are *all* present in the accepted tags wins
(`FilmTypeTemplate.ContainsTags`); extra accepted tags beyond that list don't disqualify a match.
If no entry matches, the film is still saved (see [Pipeline Overview](Pipeline-Overview)) but not
converted to DICOM or sent, and `Log.Warning("Film type not recognized")` is logged.

## `study_tag_keys` / `laser_marker_rows`

- `study_tag_keys` - the subset of tags used to group images into the same DICOM Study (via
  `ImageTemplate.GetStudyTags`, used by `DicomService` to generate a stable Study UID).
- `laser_marker_rows` - row layout for `LaserMarkerService`, which drives a physical laser engraver
  to print tag values back onto film stock (a separate, optional hardware feature - not part of the
  OCR-read pipeline).

## Bugs to avoid

These are lessons from real tuning sessions against production data (see the sibling
[ScanBotOcrDiagnostics](https://github.com/infoRADCo/Magicbox_Verify) tool, built specifically to
replay pipeline changes against real scans before touching this file):

- **Pattern collisions across tags matter, in list order.** A label is assigned to the *first*
  tag in `tags` whose pattern matches. If two tags' patterns can both match the same literal value
  (e.g. a generic `\d[A-Z]\d{0,2}` pattern on one tag also happens to match a specific literal like
  `0E` that another tag's pattern also lists explicitly), whichever tag is listed first always wins
  - even if that's the wrong one for that specific value. Prefer narrowing the more generic
  pattern (e.g. with a negative lookahead excluding the specific literal) over reordering the list,
  since reordering can silently change resolution for other collisions you haven't noticed yet.
- **`ignored_tag_patterns` and generic tag patterns can silently swallow real data.** A pattern
  meant to catch noise (e.g. a bare single letter) can also match legitimate data that happens to
  look the same (e.g. a trailing `F` in a date like `231228F` if a bare `F` pattern isn't anchored
  correctly, or a real field's leading digit that looks like noise in isolation). Check real
  production `UnmatchedLabels`/`RejectedTags` output before assuming a pattern only matches what
  you intended.
- **A widened merge X-distance that fixes one fragmented field can just as easily fuse two
  different fields that happen to sit close together elsewhere on the page** (Ship immediately
  followed by Location immediately followed by a Tank number, for example) - there is often no
  single distance value that's simultaneously wide enough to fix the fragmentation and narrow
  enough to avoid new fusions. `lock_when_matched` (fixed-length patterns only, see above) is the
  way to widen the distance safely for the fields that need it without risking the others.
