# Comparison conventions (KSTS XII, Kāmakalāvilāsa root verses)

- The two passes agree on 613 of 618 tokens (words, daṇḍas and verse numbers, as `compare/diff_passes.py` counts them); the 5 differences are settled in `decisions.tsv`, each from a page crop.
- Both passes divide the text into the same 59 units, including the three dotted fragments before verse 26 (units 27-29, scan pp. 35-38); pass A's unit numbers are used.
- Printed hyphens are kept as printed (they mostly separate compound members, e.g. स्वर-व्यञ्जन-बिन्दुत्रय-…); a line-end hyphen is kept, and the next line's letters follow it without a space. No sandhi is applied or repaired.
- Misprints are kept as printed and marked `sic` in the unit notes (verse 18 समंष्टि, verse 27 नवनादयमी, verse 52 स्वांशाञ्जेष्ठ); printing irregularities in punctuation are also noted (verse 33 double daṇḍa at the half-verse; verse 46 number printed in single daṇḍas).
- Rows of printer's dots marking lost text are rendered as runs of ASCII periods; the count is recorded as printed (d003).
- Footnote markers (the asterisk on verse 47) are not part of the text; marker and footnote are kept in the unit's `footnotes` field.
- Verse 34: its second half is on printed p. 37, which the main scan lacks; it is read from `source/supplement_printed_p37.pdf` (PROTOCOL.md, Amendment 1). Both passes read it there.
- Every decision cites the crop it was made from.
