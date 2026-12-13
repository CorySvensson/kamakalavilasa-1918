# Kāmakalāvilāsa of Puṇyānanda: the root verses of the 1918 Kashmir Series print, transcribed letter by letter from the page images

**Version 0.9: public review draft.** Corrections are welcome (see "Report a correction" below). Version 1.0 follows an independent human proofreading.

**Series:** one of the Akṣara Editions, Sanskrit texts transcribed letter by letter from public-domain prints: https://github.com/CorySvensson/sanskrit-akshara-editions

> न जायते म्रियते वा विपश्चिन् नायं कुतश्चिन् न बभूव कश्चित् ।\
> अजो नित्यः शाश्वतोऽयं पुराणो न हन्यते हन्यमाने शरीरे ॥
>
> na jāyate mriyate vā vipaścin nāyaṃ kutaścin na babhūva kaścit |\
> ajo nityaḥ śāśvato 'yaṃ purāṇo na hanyate hanyamāne śarīre ||
>
> *The knowing self is not born and does not die. It came from nowhere and became no one. Unborn, eternal, everlasting, ancient, it is not slain when the body is slain.*

> *These editions are dedicated to Śiva and Śakti, who answered me in a time of need when all I had to offer was a plea for help. To the sages who first taught these words, the gurus who passed them on, the scribes who copied them leaf by leaf, and the families, temples and libraries who kept them safe over the centuries, so that we may read them today. To my family, who gave me the time and space to do this work. And to those who have passed from this life into the next: not lost, only gone on ahead.*
>
> *May all who read them find the same grace.*

**By:** Cory Svensson, computer engineer and independent researcher. Contact: C.J.Svensson@proton.me. ORCID: https://orcid.org/0009-0007-1628-6065.

## What this is
A letter-by-letter transcription of the root verses (kārikās) of the Kāmakalāvilāsa of Puṇyānanda, as printed in large type between the commentary (not named on the title page, which says only सटीकः, "with a commentary") in Kashmir Series of Texts and Studies XII (Srinagar, printed at Bombay, 1918), edited with notes by Mukunda Rāma Śāstrī (1860-1921, per the Deutsche Nationalbibliothek authority record GND 1130592227; the title page spells the name Mukunda Rāma Shāstrī). The print is in the public domain. The commentary and the editor's matter are not transcribed.

It records what is printed: misprints are kept and marked *sic* in the notes with the expected form; the rows of printer's dots that mark lost text before verse 26 are kept as printed. It is not a translation and not a critical edition.

The git history of this repository is part of the evidence: every transcription step was committed as it was made (rules in `PROTOCOL.md`, fixed before the first transcription commit; one amendment, dated and explained).

## Files
- `release/`: the established text in Devanagari and IAST (plain text, one unit per line). Hyphens: kept as printed (most separate compound members); a hyphen at a line end is kept, and the next line's letters follow it without a space (compare/CONVENTIONS.md).
- `established/text.json`: every unit with its scan page, printed page, notes, *sic* flags, the editor's footnote, and the decisions that settled it.
- `passA/`, `passB/`: the two independent transcriptions, each with its method and the page crops it used.
- `compare/`: the machine comparison of the two passes (`differences.tsv`, `boundaries.tsv`), every difference settled from the page image (`decisions.tsv`, crops in `compare/crops/`), the conventions (`CONVENTIONS.md`), a cross-check that used an outside e-text only to point at places worth re-reading (`CROSSCHECK.md`, `crosscheck_decisions.tsv`), and the scripts (`compare/tools/`).
- `source/SHA256.txt`: the fingerprints of the scans used. The scans themselves are not stored here: the main scan is the Internet Archive scan of KSTS XII from the Jangamwadi Math collection (CC0 scan dedication; identifier sJlE_kama-kala-vilas-of-punya-nand-with-commentary-and-notes-by-pt.-mukund-ram-shastr); printed page 37, missing from it, comes from the Digital Library of India scan (Internet Archive identifier in.ernet.dli.2015.486748, scan page 43).

## How to check any unit yourself
1. Download the scans from the Internet Archive and compare their SHA-256 with `source/SHA256.txt` (the supplement is that single page, extracted with `pdfseparate -f 43 -l 43`).
2. Look up the unit in `established/text.json`; open the scan page given in `scan_page` and read it against our text.
3. To rebuild from the two passes, run from the repository root, in order: `python3 compare/diff_passes.py`, `python3 compare/tools/establish.py`, `python3 compare/tools/export_text.py` (there are no cross-check corrections to apply in this text).

## Limits
- Both passes were made by the same AI system (Claude, an Anthropic model), run as two separate sessions without access to each other's output, under the author's direction. Independence is procedural: an outside human proofreader is the condition for version 1.0.
- The comparison found two places where one pass had written the expected word instead of the printed one (verse 18 समंष्टि, verse 52 -ञ्जेष्ठ-). They are kept as printed, with crops.
- The page with the second half of verse 34 comes from a different scan of the same printing (black-and-white, heavier strokes); nothing in the verse is lost.
- Third-party e-text readings are not reproduced; only our own decisions are recorded.

## Report a correction
Give the unit number and scan page, and what the page shows. Every accepted correction is listed in `CHANGELOG.md` with its evidence.

## Licence and citation
Transcription, notes and audit files: Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE`. The 1918 print itself is public domain.

**How to credit** (the attribution requested under CC BY 4.0): "Transcription: Cory Svensson, Akṣara Editions (https://github.com/CorySvensson/kamakalavilasa-1918), CC BY 4.0". How to cite in scholarship: `CITATION.cff`.
