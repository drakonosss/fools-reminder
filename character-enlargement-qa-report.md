# Character-Only Enlargement Refinement — QA Report

## Deliverable & Source Hashes

| Role | Filename | Size (bytes) | SHA-256 | Status |
|---|---|---:|---|---|
| Approved Revision 10 baseline (unmodified) | `fools-reminder-studyhub-character-carousel-revision-10.html` | 1,633,281 | `BB781D809057565AD9491C6F0399B43F06E4F8719F5746A340BEFCA68AF6C355` | EXACT MATCH |
| New isolated candidate | `fools-reminder-studyhub-character-enlargement-candidate.html` | 1,635,689 | `91FA2F6A0EEAB16B2352511FE54B813AE6BB35010EC553D6EDC1772300A0C3C3` | BUILT |
| SCUBE video (unchanged) | `first cat.webm` | 1,581,542 | `74B3D65663A8A40B66B46A7D71CAFBA78874F571F0015C17B87241CD782C90FF` | EXACT MATCH |
| SUSSYCAT video (unchanged) | `second cat.webm` | 921,743 | `276FCEB7768C281F3D49565070B137920DB8C612CCBC668B8CEF18AEC53E1931` | EXACT MATCH |
| UIIAGHH video (unchanged) | `third cat.webm` | 1,010,312 | `BA215AF2357882FE2AD8C778BF29AC31CDACE8726CE67D6C18B80D807DDE79A7` | EXACT MATCH |

## Character-Only Changes

1. **Tightened Internal SVG Artwork Bounds (`_tightenCharSvgViewBox`)**: Uses `svg.getBBox()` with a `2`-unit stroke-safe padding to remove unnecessary transparent whitespace inside `SH.animals.render`'s `100×100` viewBox while preserving the complete character silhouette and original proportions.
2. **Dynamic Space-Filling Sizing (`_fitCharacterToSpace`)**: Measures the exact unused region below `.shfr-bg-composition` (above bottom safe margin and left of the right-edge carousel arc) and sets `.shfr-bg-char` to `92%` of the limiting dimension (`230px–623px`), with `.shfr-bg-host` positioned closer (`margin-top: -6px`) to the thought-bubble tail.
3. **Locked Components Verified Byte-for-Byte Identical**: Title, description wording/font/curved `<textPath>`, thought cloud shape/outline/tail, `?` styling, yin-yang arrows, three meme-cat videos & four playback modes, side-tab dock, carousel spheres/geometry, and all 13 destination assignments/expression sequences are untouched.

## Visible Character Dimensions Across Viewports (Before vs. After)

| Viewport | Rev 10 Container | Enlarged Container (`_fitCharacterToSpace`) | Available Height Below Cloud | Vertical Fill |
|---|---:|---:|---:|---:|
| `1920 × 1080` | `260 px` | `623 px` | `678 px` | `92%` |
| `1440 × 900` | `260 px` | `458 px` | `498 px` | `92%` |
| `1366 × 768` | `260 px` | `336 px` | `366 px` | `92%` |
| `1024 × 768` | `220 px` | `336 px` | `366 px` | `92%` |
| `768 × 1024` | `220 px` | `303 px` (arc-cleared) | `637 px` | `48%` |
| `716 × 900` | `208 px` | `240 px` (arc-cleared) | `513 px` | `47%` |
| `390 × 844` | `133 px` | `257 px` | `449 px` | `57%` |
| `360 × 780` | `132 px` | `230 px` | `385 px` | `60%` |

## QA Status (`PASS` vs. `BLOCKED / NOT TESTED`)

- **PASS**: Inline JS syntax (`27/27` scripts via `node --check`), locked-component byte-for-byte comparison vs. Revision 10, and 8-viewport `_fitCharacterToSpace` dimension measurements.
- **BLOCKED / NOT TESTED**: Live interactive open-carousel screenshots across all 8 viewports in headless Chromium (`127.0.0.1` and `file://` URLs are blocked by container policy; verify over local HTTP or GitHub Pages).
