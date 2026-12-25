# SpacingRosterBerth

[配布ZIPをダウンロード](./SpacingRosterBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

### Constrained text-spacing style reuse with exact PDF TJ compensation

Normalizing character/word spacing (Tc/Tw) on a typographic proof sheet can change glyph positions and even the next text-run start. SpacingRosterBerth finds a small shared set of declared spacing pairs under an editor-defined cap and per-run restrictions, minimizing nonzero TJ adjustment operands. It preserves all glyph origins and run endpoints exactly in a bounded rational model, builds actual before/after PDFs, and checks real renderers, origins and extraction before releasing the candidate.

## Offline use
Python 3.10+, pypdf, Pillow, PyMuPDF, local pdftoppm, pdftotext and Ghostscript. Tested Linux Poppler 26.05.0, Ghostscript 10.05.1, pypdf 6.21, PyMuPDF 1.26.6. ReportLab only for overview PDF regeneration. No account, network or paid component.

    python3 native.py examples/main/manifest.json my-result
    python3 native.py examples/compression/manifest.json compression-result
    python3 native.py examples/nonfinite/manifest.json held-result
    python3 native.py examples/main/manifest.json bound-result --source examples/main/result/source.pdf

Destination must not exist; source untouched. Existing PDF input is accepted only if byte-exact to the generated canonical source for the supplied manifest. No arbitrary document conversion. Invalid input or execution errors leave no final result folder.

## Manifest
For example:
    {"styles":{"Zero":["0","0"],"Words":["0","2"]},"max_styles":1,
     "lines":[{"matrix":["1","0","0","1","28","220"],"runs":[
       {"id":"RunA","font_size":"20","scale":"100","rise":"0",
        "original":["0","2"],"allowed":["Zero","Words"],
        "items":[{"text":"AB C"},{"move":"-20"},{"text":"D"}]}
     ]}]}

1–10 numerically distinct style pairs; Tc/Tw -12..12 pt; max_styles 1..pool size. Runs have unique identifier, font size 6..40, horizontal scale 25..200%, rise -15..15, source pair and nonempty allowed style IDs (one ID locks style), 1..32 glyph codes and 1..80 items. Numeric values are bounded decimal strings, at most six fractional places. Source move -2000..2000; positive subtracts from cursor. 1..8 lines, max 24 runs. Each line has independent bounded invertible PDF Tm, allowing simple rotation/shear. Runs sequential, no cursor reset. Page 512×320 pt with safe margin. Original synthetic Type3 fixed widths: literal space 250, A600, B650, C550, D700; no other text, font, writing mode, clipping or graphics. A red D endpoint witness follows every line with fixed 16 pt, 100% scale, zero spacing/rise.

## Exact model
Let fs be font size, h=Tz/100. After each code, displacement = h*(width*fs/1000 + Tc + Tw for literal space, minus TJ*fs/1000). For spacing change from S to T, TJ' = TJ + 1000*(T.c-S.c + (T.w-S.w for space))/fs. Preserve leading adjustments, combine consecutive numeric moves, include trailing compensation to preserve the next run start. Reject nonfinite decimals, more than 12 fractional places or abs(new operand)>20000; no rounding.

Enumerate style subsets under cap (at most 1023). Objective: (1) minimum nonzero TJ numbers across all runs, including leading/trailing after merging, (2) minimum used styles, (3) minimum changed source pairs by run, (4) lexicographically smallest style-ID sequence in input order. Source move count is canonical merged nonzero operands, source spacing count distinct numeric pairs. A tighter style cap may increase TJ numbers; no file size claim.

## Deliverables and native gates
Source.pdf and plan.json (exact rational page glyph origins, run ends, sentinel origins, selected styles and rewritten TJ). Only verified.pdf is a released candidate. Mathematical HOLD leaves plan and source. Native HOLD keeps source, plan, receipt and diagnostic PNGs while deleting candidate.pdf. pypdf parsed stream and width checks, MuPDF get_texttrace code sequence and origins including spaces and sentinels (0.003 pt tolerance), Poppler/Ghostscript 72/144 dpi whole RGB byte equality, pypdf and Poppler raw extraction source/candidate equality including whitespace. No fallback search among mathematically inferior/equal plans after native rejection. This conservative gate does not establish accessibility or all viewer behavior. Visual equality and text extraction can disagree.

## Evidence
Seven named fixtures: five approved, two mathematical HOLD. Main 4 source spacing pairs -> 2 selected styles, 3 -> 12 canonical moves (minimum under cap). Compression 7 -> 0 explicit moves by two styles. Rotation/shear, leading/trailing, fractional Tz/rise approved. Nonfinite fs=12 adjustment and mandatory different styles under cap 1 held.
16 extra calibration cases: 23 total, 12 verified / 3 math HOLD / 8 native HOLD. Seven native holds visually exact but pypdf whitespace changes; one math/origin-exact case differs in 58 Ghostscript 72 dpi pixels (max channel delta60, other three render modes equal). Representative two native holds packaged. 48 approved raster pairs / 19,660,800 pixels exact. 116 native glyph/sentinel origin pairs; max model error 0.00004834pt, before/after delta 0.0000077pt. Both extraction paths equal in all 12 released candidates. Wrong-terminal adjustment removed: 566 changed pixels across two native renderers, 1.599995422pt origin error. Canonical source reuse succeeded, modified source and existing destination refused.
Independent absolute-position/exhaustive style-assignment oracle 587 examples, 458 feasible /129 held, 12,113 complete and 6,761 cap-valid assignments, 3,283 selected codes; optimal choices agree.

Different from Type3AdvanceBerth (font width dictionaries), KernBranch (font pairing), and PageTreeBerth/FormScopeBerth (resource scopes): sequential text operator normalization. Real archival files, other engines/versions, printer output and overall accessibility untested.

    bash tests/verify_release.sh /path/to/new-verification-folder

Original synthetic media only. See README.ja.md, SOURCES.md, MIT LICENSE, overview.pdf.
