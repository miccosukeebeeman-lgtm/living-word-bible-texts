# Verification — Ethiopian-canon extras (81-book build)

**File:** `ethiopian-extra.json` (794,197 bytes)
**SHA-256:** `f19e2a97d2429dc5b30f7eb4bcf7b14cae6840435d6fd0b383793b225c3db75f`
**Books:** 8 — **Total verses:** 4,537
**Verifier:** `verify81.py` — counts, empties, markup, duplicates all clean.
**Date:** 2026-12-09. Built by `build_ethiopian_extra.py` (`build_all()`).

Format is the same as the Dec 8 build: `{"translation", "language", "books":
[{"name", "testament", "chapters": [[verse strings], ...]}]}`, chapters as arrays
of verse strings 1-indexed by position. Each book carries `source` and `license`.

## Books, sources, counts

| Book | Ch | Verses | Source / translator | License |
|---|---|---|---|---|
| 1 Enoch | 108 | 1,062 | R.H. Charles 1917, Project Gutenberg #77935 | Public domain |
| Jubilees | 50 | 1,307 | R.H. Charles, sacred-texts.com/bib/jub/ (Wayback copies, all 76 chapter pages jub12–jub87) | Public domain |
| I Esdras | 9 | 448 | KJV Apocrypha, extracted from `kjva-raw.json` (scrollmapper KJVA) | Public domain |
| II Esdras | 16 | 874 | KJV Apocrypha, extracted from `kjva-raw.json` (scrollmapper KJVA) | Public domain |
| Psalm 151 | 1 | 7 | Brenton's Septuagint 1851, eBible.org USFM (`20-PSAeng-Brenton.usfm`) | Public domain |
| 1 Meqabyan | 6 | 208 | Wikisource community translation, "Translation: 1 Meqabyan" (Wayback copy) | **CC BY-SA 4.0 — attribution required** |
| 2 Meqabyan | 21 | 423 | Wikisource community translation, "Translation: 2 Meqabyan" (Wayback copy) | **CC BY-SA 4.0 — attribution required** |
| 3 Meqabyan | 10 | 208 | Wikisource community translation, "Translation: 3 Meqabyan" (Wayback copy) | **CC BY-SA 4.0 — attribution required** |

## Verification performed

- `verify81.py` (same checks as `verify.py`): book/chapter/verse counts against the
  standard counts, no empty verses except the two documented 2 Meqabyan slots,
  no leftover markup, no duplicated verses. **All clean.**
- Spot-checks (26 verses, first/middle/last of each book) verified verbatim against
  the source files: Enoch 1:1, 10:1, 72:1, 90:42, 108:15; Jubilees i:1, xxii:21,
  xxii:26, xxv:10, l:13; I Esdras 1:1, 9:55; II Esdras 1:1, 16:78; Psalm 151 v1–v7;
  1 Meqabyan 1:1, 6:38; 2 Meqabyan 1:1, 21:27; 3 Meqabyan 1:1, 10:20. **All match.**
- No Ge'ez/Amharic characters anywhere; English only.

## Gaps and caveats — read before shipping

### 1 Meqabyan: 6 chapters in the source, canonical is 36
The Wikisource text is divided into **6 chapters**, not the canonical Ge'ez 36.
The source text carries no markers for the 36-chapter breaks, so the division
**cannot be resolved cleanly — it ships as-is in 6 chapters**. Do not invent
verse divisions. Chapter counts: 28, 28, 38, 37, 39, 38 = 208 verses.

### Curtin public-domain premise was wrong for the full books
The task premise said D.P. Curtin (2018) translations are public domain for
1 & 2 Meqabyan. They are not, for the full books: the Curtin "First Book of
Ethiopian Maccabees" page contains **only Chapter 1** (1:1–1:28) and states
"Chapters 2-36 not in the public domain." The complete free texts used here are
the Wikisource **community translations (CC BY-SA 4.0)** for all three books.
**Attribution is required** — the app must credit the Wikisource translators
for the Meqabyan books (see the `source` field per book).

### 2 Meqabyan: two empty verse slots (same convention as WEB)
Ch.16 has 14 verses numbered 1–8, 10–15 (v.9 skipped in the source); ch.21 has
27 verses numbered 1–8, 10–28 (v.9 skipped). Empty strings hold those positions
so every other verse keeps its number. Total is 423 slots (421 real verses).

### 3 Meqabyan: source page carries a deletion notice
The Wikisource page was "being considered for deletion at Proposed deletions"
when fetched. The CC BY-SA 4.0 license is irrevocable for the published version
already fetched, but the page may disappear from Wikisource — the local copy in
this folder is the authoritative text now.

### 1 Enoch: print quirks, not parser errors
Total 1,062 matches the commonly cited Charles total, but 11 per-chapter counts
differ from that external table — the print itself is the authority:
XV 12 (not 11), XXXIV 3 (not 4), XLV 6 (not 4), LIV 10 (not 7), LX 24 (not 25),
LXVI 3 (not 5), XCIII 14 (not 10), XCIV 11 (not 12), CII 11 (not 14),
CIV 13 (not 12), CVI 19 (not 22). Charles prints XCII before XCI physically;
the parser reorders to canonical. XCI 12–17 (printed inside the XCIII section)
are reassigned to XCI. XC 42 verses includes the 13–19 doublet printed out of
order (13, 16, 19, 14, 15, 17, 18). **10 bracketed segments were dropped**
(whole-clause alternative renderings or one editor's note, which would otherwise
read doubled): I, XXXIX, XLVI (×3), LI, LVIII, LXII, LXXVII, LXXX. Bracketed
doublet XCIII 11–14 is kept as verses. `†`/`‡` doubt marks stripped.

### Jubilees: source typos recovered (print is the authority)
- Verse markers use `.` , `,` and `:` interchangeably in the print
  (xxii.21 is "21,", xxii.26 is "26:").
- iii.23 printed "32." (digit transposition); xxv.10 printed "19." (misprint,
  confirmed by the sequence resuming at 11). vi.15, ix.9, xiii.13: number present
  but period missing. iv.6, xiii.3, xvii.3: number dropped, only its period left.
  xviii.2: lone-period leading break.
- **Heading errors in the source itself:** jub39 is headed "(xvi. 15-18)" but is
  **xvii.15–18** (Mastema test, sits between xvii.1–14 and xviii.1–19).
  jub44 headed "(xx. i-ii)" runs to v.11; jub46 headed "(xxi. 1-25)" runs to
  v.26; jub73 headed "(xxxviii. 1-4)" runs to v.14. Per-chapter counts in this
  file are the counts the text actually carries (xvii 18, xxi 26, total 1,307).
- Editorial markers removed: "[paragraph continues]" (31×), "Footnotes" heading
  and footnote text, "Next:" navigation, cross-page footnote reference numbers,
  `†`/`‡` doubt marks. No verse text was altered beyond these removals.

### Psalm 151
Verse 1 merges the superscription ("This Psalm is a genuine one of David,
though supernumerary, composed when he fought in single combat with Goliad.")
with "I was small among my brethren..." — mirrors the KJV superscription-in-
verse-1 convention. Main text reads "Goliad" with footnote "Alex. Goliath" —
kept verbatim. Footnotes and `\add` markers stripped, words kept.

### Esdras
Straight extraction from `kjva-raw.json`; verse text identical to the source
(verified 1:1 and 9:55 / 16:78). Naming "I Esdras"/"II Esdras" matches the
existing file's "I Maccabees"/"II Maccabees".

## What this does NOT do
- Does not edit the app, publish, or push to GitHub. Local files only.
- Does not resolve the 1 Meqabyan 6-vs-36 chapter mismatch (see above).
- The 3 Meqabyan source page may vanish from Wikisource; keep the local copy.
