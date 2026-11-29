# Pass A method record

- Start time (UTC): 2026-11-29 21:53
- Input: `source/scan.pdf` only (62 pages). SHA-256 checked against `source/SHA256.txt` at start: matches (a845a6d1...0a694418).
- Tools: pdftoppm (poppler), ImageMagick (convert, identify, montage), python3 (PIL/numpy only to locate ink bands and to count printed dots), `tools/add_record.py`, and a small helper `tools/crop_a.sh` (400 dpi crop from 300 dpi page coordinates). Tesseract was not used at all.
- Workflow: 40 dpi contact sheets of all 62 pages to locate the large-type root verses; 300 dpi grayscale renders of pp. 9-62 (git-ignored `passA/pages/`), each verse read from a crop of the 300 dpi page shown at about 240 dpi; 400 dpi (and some 800 dpi) close crops for doubtful letters, kept in `passA/crops/`.
- Reading: every letter read by eye from page images (300 dpi strips; 400 dpi close crops for doubtful letters, kept in `passA/crops/`).

## Page extent
- Scan pp. 1-8: covers, title pages, preface and imprint (editor's matter, not transcribed).
- Scan p. 9 (printed 1, unnumbered): invocation, the title heading, the commentator's opening verse, verse 1.
- Scan pp. 10-55 and 58-60: text (root verses in large type, commentary in small type). Scan p. 20 is a photograph of an open two-page spread (printed pp. 12-13).
- Printed page 37 is missing from the scan: scan p. 43 is printed 36 and scan p. 44 is printed 38. Lost with it: the second half of verse 34, its number, and the commentary on it. (Supplied after the pass by amendment 1 from `source/supplement_printed_p37.pdf`; see decision log.)
- Printed page 49 is photographed twice (scan pp. 55 and 58); both images were read and agree.
- Scan p. 60 (printed 51): end of verse 55, three rows of dots, the colophon, the editor's closing verses 1-2. Printed p. 52 (editor's verse 3, ॥ तिलकम् ॥, benedictions, library stamp) is photographed twice, as scan pp. 56 and 61; scan pp. 57 and 62 are the same blank leaf twice.

## Conventions
- Verse lines joined with one space; printed line-end hyphen kept as '-' joined to the next line's first letter.
- One space before every daṇḍa following a word; verse numbers as printed (e.g. "॥ १ ॥").
- Misprints recorded as printed, with a "sic" note.
- Hyphens printed inside a compound as separators (e.g. in verses 9, 10, 13, 15, 18, 29, 30, 33) are kept as '-' exactly where printed, whether mid-line or at line end.
- A verse whose halves are separated by a page turn or by commentary is one record; its scan_page lists every page used.
- Rows of printed dots (lacunae) are transcribed as one full stop per printed dot, counted by script on the 300 dpi image and checked by eye.
- Footnote asterisks in a root verse are kept in deva as '*' attached to the word; the footnote text goes in "footnotes".
- printed_page is given in Devanagari numerals as printed in the running head (verse 1's page carries no number, so null).

## Decision log
- Verse 1: a speck at the top right of मा in प्रकाशमात्रतनुः is below the headline; read as dirt, not anusvāra (listed as uncertain).
- Before the line numbered २६ the book prints three lacunose pieces in root-verse type: 'एका परा' + 16 dots (scan 35), 12 dots + 'तदन्या ... सृष्ट्यात्मा ।' / 'तेन नवात्मा जाता माता' + 24 dots + '॥' (scan 36-37), and '..सा मध्यमाभिधानाभ्याम् ॥ २६ ॥' (scan 38). Each is kept as a separate verse record (n 27-29) in printed order; only the last carries a number. A checker may prefer to merge them.
- Verse 34: only the first half survives in the scan (page lost); recorded with printed_number null and a note, so the printed numbers run 1-55 with 34 absent.
- Verse 17 (मय्यस्ताः) was first read ध्य; after comparing the same type's ध्य (मध्यं, verse 22; षोडशारमध्यास्ते, verse 45) with य्य (विषयमय्यो, verse 42; संविन्मय्यः, verse 46) it was revised to य्य (crop cmp_dhya_yya_800dpi.png). The revision was committed openly in the verses 41-44 commit.
- Verse 47 footnote: text given in full in the record's footnotes because it is marked on the root verse.
- Commentary, running heads, page numbers, the editor's preface and title matter, the commentator's opening verse, the invocation above the heading, the editor's closing verses and the benedictions are omitted by scope (noted in records 1 and 59).
- 2026-11-29 (amendment 1, after the pass A close): verse 34 completed. Second half read by eye from `source/supplement_printed_p37.pdf` (single page, printed 37; SHA-256 checked against `source/SHA256.txt`), rendered with pdftoppm -r 300 -gray, with 400/600 dpi crops `passA/crops/supp_p37_*.png`. Record n 37 now carries printed_number ३४. The supplement page is a different copy and digitisation (1-bit 600 ppi CCITT) of the same setting: heavier, blotchy strokes and specks; one speck between या and दि listed as uncertain. Used only for printed p.37.

## What went wrong
- An early attempt at a 400 dpi crop used coordinates guessed from a reduced view and missed the line; fixed by writing `tools/crop_a.sh`, which scales 300 dpi coordinates to 400 dpi.
- Several crops first missed their line and were re-cut under the same name; a few useless crops were deleted before commit.
- Verse 17's conjunct was first entered as ध्य and corrected after a cross-comparison (see decision log); verse 42 and 46 readings were made after the comparison.
- The scan's page disorder (missing printed p. 37; duplicate printed pp. 49 and 52; out-of-order scan pp. 56-57) was only noticed during reading, not at the overview stage.
- The rights note in PROTOCOL.md places the end of text on p. 61; in this scan's own PDF page numbering the colophon is on p. 60.

## Totals
- Units: 59 (1 heading, 57 verse records, 1 colophon).
- Numbered verses: 55 distinct printed numbers, १-५५ with no gap or duplicate (३४ completed from the supplement page, amendment 1); plus 2 unnumbered lacunose pieces before २६ (n 27, 28; n 29 carries २६).
- Uncertain entries: 19. Sic notes: 3 (verse 27 नवनादयमी; verse 33 mid-verse ॥; verse 46 number in single daṇḍas).
- Footnotes: 1 (verse 47).
- Crops kept: 64 files in passA/crops/ (3 from the supplement page).
- End time (UTC): 2026-11-29 22:12 (final commit).
