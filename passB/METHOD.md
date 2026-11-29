# Pass B: method record

Start time (UTC): 2026-11-29 22:15

## Inputs
- source/scan.pdf, 62 pages, SHA-256 a845a6d1af242f7ea1294bf36cfe25618c37f9db7166c3a22c5df7bd0a694418
- source/supplement_printed_p37.pdf, 1 page (printed p. 37 only), SHA-256 659766a3a95f47d04efcba7f03a58905856a20f5fe270d2ee4054f8e186acf92

Checksums verified against source/SHA256.txt at start.

## Tools
pdftoppm, ImageMagick (convert, identify), python3, tools/render.sh (output dir passB/pages), tools/strips_b.sh, tools/crop_b.sh, tools/add_record.py. Every letter read by eye from page images.

## Page extent
- Located from contact sheets of the whole scan at 70 dpi, then each page with root verses rendered at 300 dpi (passB/pages/h-NN.png) and read in crops; doubtful places re-rendered at 400 dpi from the PDF (kept in passB/crops/).
- Text begins on scan p. 9 (printed 1, title heading and verse 1) and the root text ends on scan p. 60 (printed 51: verse 55 and the colophon).
- Scan order is not straight at the end: scan 55 = printed 49; scan 56 = printed 62 (editor's closing page); scan 57 blank; scan 58 = printed 49 again; scan 59 = printed 50; scan 60 = printed 51; scan 61 = printed 62 again; scan 62 blank.
- Scan p. 20 is a photograph of an opening (printed pp. 12 and 13 side by side), rendered at 5737 x 4303 px at 300 dpi; verses 8 and 9 were read from it.
- Printed p. 37 is missing from scan.pdf (scan 43 = printed 36, scan 44 = printed 38); the second half of verse 34 was read from source/supplement_printed_p37.pdf (Amendment 1), which holds no other root text.

## Conventions
As in the task brief: lines of a verse joined with one space; a printed line-end hyphen kept as '-' joined to the next letter; one space before a daṇḍa that follows a word; verse numbers as printed; misprints recorded as printed with a sic note.

## Decision log
- Scope: root verses in large type, the title heading (scan 9) and the work's colophon (scan 60). Not transcribed: the commentary (including its quotations and its own row-of-dots lacunae), running heads, page numbers, the invocation line above the title, the commentator's opening verse, the editor's closing verses and benedictions (scans 60, 56/61), library stamps and the digitiser's footer.
- Verse numbers are given in the spaced form ' ॥ N ॥' even where printed unspaced (॥४॥, ॥२३॥, ॥३०॥, ॥३७॥, ॥३९॥-॥४२॥, ॥५०॥); the one exception is verse 46, whose number is printed between single daṇḍas ('।४६।') and is recorded as printed (sic).
- Verses split across pages (6, 17, 18, 34, 36, 55) and verses interrupted by commentary (23, 30, 31) are one record each, with the layout in notes.
- Two unnumbered pieces in root-verse type with rows of dots (after verse 25 on scan 35; across scans 36-37 before verse 26) are separate records of kind 'other'. Dot counts were measured by a column scan of the 400-dpi crop and are not claimed to be significant. Verse 26 itself is printed as one line beginning with two dots.
- A line ending in a virāma consonant with no printed hyphen (verses 33, 34, 53) is joined to the next line with a space; a printed hyphen is kept and joined directly.
- Verse 47 carries an asterisk footnote marker (above मुद्राकारेण); the marker is left out of deva and the footnote is given in 'footnotes'. No other footnote concerns a root verse.
- Misprints kept as printed with sic notes: verse 18 समंष्टि; verse 27 नवनादयमी; verse 33 double daṇḍa at the half-verse; verse 46 number in single daṇḍas; verse 52 स्वांशाञ्जेष्ठ (provisional, also listed as uncertain).
- Tesseract was not used; all locating and reading was by eye from rendered images.

## What went wrong
- The first 300-dpi render of scans 9-62 exceeded the shell timeout and finished in the background; no output was lost.
- Several 400-dpi crops were first placed at the wrong height (pixel offsets misjudged between page images of different sizes) and were re-cut; the misplaced files were overwritten or deleted.
- The first records were written with a space after a line-end hyphen; corrected to the stated convention (hyphen joined directly to the next letter) before the first commit.
- Scan p. 20 being a photograph and the out-of-order end pages (scans 56-61) cost time to establish the printed page sequence.

## Totals
- 59 units: 1 heading, 55 numbered verses (printed १ to ५५, no gap, no duplicate), 2 unnumbered fragments ('other'), 1 colophon.
- 14 uncertain entries (verses 17 x2, 18 x2, 39, 42 x2, 44, 46, 51, 52 x2; the two fragments' dot counts x2).
- sic notes: verses 18, 27, 33, 46, 52.
- 1 footnote (verse 47).
- 68 crops kept in passB/crops/.

End time (UTC): 2026-11-29 22:36 (final commit)
