# Bible Texts — Verification Report

**Date:** Dec 8, 2026. **For:** The Living Word Bible app (goal_5410190dd7d6).
**Verified by:** `verify.py` in this folder (run it again any time: `python3 verify.py`).
**Result: ALL CHECKS PASSED.**

## Deliverables

| File | Version | Books | Verses | Size | SHA-256 |
|---|---|---|---|---|---|
| `kjv.json` | King James Version | 66 | 31,102 (OT 23,145 / NT 7,957) | 4,218,679 | `e95a98fe…87ce1d1` |
| `kjv-apocrypha.json` | KJV Apocrypha (Deuterocanon) | 7 | 4,103 | 555,132 | `f3dc8921…a524d6` |
| `web.json` | World English Bible | 66 | 31,103 slots (5 empty by design, see below) | 4,088,861 | `8eda5df8…562a807` |
| `rvr1909.json` | Reina-Valera 1909 (Spanish) | 66 | 31,102 | 4,008,098 | `6565ad1a…04fb5d` |
| `rvr1909-versification-notes.json` | RVR versification cross-reference | — | 106 entries | 11,119 | `843a516d…12121da` |

Format (all files): `{"translation", "language", "books": [{"name", "testament", "chapters": [[verse, verse, ...], ...]}]}`. Chapters are arrays of verse strings, 1-indexed by position (verse N is at index N−1). Book order is the canonical order in every file, so the app can switch versions by book index. RVR books also carry `name_local` (Spanish book name).

## Sources (all public domain — license verified before use)

- **KJV + KJV Apocrypha + (initial) RVR:** `scrollmapper/bible_databases` (GitHub, MIT-licensed repo of public-domain texts). README confirms: KJV (1769), KJVA (1769, incl. Apocrypha), SpaRV = "La Santa Biblia Reina-Valera (1909)".
- **WEB:** official distribution from ebible.org (`eng-web_usfm.zip`, USFM source). The WEB preface in the download states: "Because the World English Bible is in the Public Domain (not copyrighted), it can be freely copied, distributed, and redistributed without any payment of royalties."
- **RVR1909 (final):** Spanish Wikisource, "Biblia Reina-Valera 1909" (Revisión de 1909, published 1923 by the American Bible Society / British and Foreign Bible Society committee). Fetched via the MediaWiki API, 1,189 chapter pages. See "Source problem found and fixed" below.

**NOT used:** Reina-Valera 1960 — it is copyrighted (Sociedades Bíblicas Unidas) and was never downloaded. ESV / NIV / NKJV / NASB — copyrighted, not in v1.

## Checks performed (all passed)

- Book count: 66 (7 for Apocrypha); no duplicate book names; canonical order.
- Chapter counts per book match the standard canon (Genesis 50 … Psalms 150 … Matthew 28 … Revelation 22; Apocrypha: Tobit 14, Judith 16, Wisdom 19, Sirach 51, Baruch 6, 1 Maccabees 16, 2 Maccabees 15).
- Verse totals: KJV exactly 31,102 (OT 23,145 / NT 7,957 — the standard counts); RVR1909 exactly 31,102; Apocrypha 4,103 (Tobit 244, Judith 339, Wisdom 436, Sirach 1,392, Baruch 213, 1 Maccabees 924, 2 Maccabees 555).
- No unexpected empty verses; no leftover USFM/markup (`\`, `|`, `strong=`) in any file; zero consecutive identical verses in any file (parser-duplication check).
- Spot checks verbatim: Genesis 1:1, Psalm 23:1, John 3:16, Romans 8:28, Philippians 4:13 in KJV/WEB/RVR1909; Tobit 1:1 and Wisdom 1:1 in the Apocrypha; Juan 3:16 in RVR1909. All match their sources exactly.

## Source problem found and fixed — RVR1909

The scrollmapper SpaRV JSON (first source tried) has **18 empty verses** — slots with empty strings. Investigation showed two causes:
1. **Real versification differences** (content lives under a neighboring reference in the Spanish Bible, e.g. KJV Numbers 12:16 = RVR Numbers 13:1; 2 Samuel 20:26 merged into RVR 20:25).
2. **Genuine gaps in that file** — verses that exist in the real RVR1909 but are empty in scrollmapper (e.g. Job 38:39–41, Job 40:20–24). Confirmed missing by checking the real text on Wikisource.

**Fix:** rebuilt `rvr1909.json` from Spanish Wikisource (complete, 31,102 verses, zero empties). The scrollmapper file is NOT used. Three Wikisource quirks were handled in `fetch_rvr_wikisource.py`:
- Book titles in Spanish; Nahum is titled "Nahúm" (accented); Obadiah's single chapter lives on the book page as a numbered list, not a `/1` subpage.
- Two pages (Génesis/48, Proverbios/27) wrongly label their verses `{{vers|1|N}}` — the page's chapter number is authoritative, not the template's first parameter. (Caught because Genesis 1 would otherwise have been overwritten by Genesis 48's text.)
- Psalm superscriptions are numbered verse 0 on Wikisource (124 of them); merged into verse 1, exactly as the KJV file does ("Salmo de David. Jehová es mi pastor…").
- 106 verses carry a Wikisource `(CH-V)` editorial annotation noting the verse's number in English versification; stripped from the reading text, preserved in `rvr1909-versification-notes.json` for the app's cross-version mapping.

## Known quirks the app must handle

1. **WEB omits 5 verses by translation decision** (Majority Text basis; the verse number exists in USFM with only a footnote): Luke 17:36, Acts 8:37, Acts 15:34, Acts 24:7, Romans 16:25. They are empty strings in `web.json` so verse positions stay aligned. **The reader must skip empty verses in display and audio** (do not show a blank verse). WEB also places the Romans doxology at the end of chapter 14 (Romans 14:24–26) instead of 16:25–27, so Romans 16 has 25 verses and Romans 14 has 26 — net WEB total 31,103 slots.
2. **Psalm superscriptions are inside verse 1** in KJV and RVR1909 ("A Psalm of David. The Lord is my shepherd…"). This is the authentic printed text (in Hebrew versification the superscription IS verse 1). The audio reader will read it aloud — that is correct KJV audio behavior.
3. **KJV has one bracketed word removed:** 1 John 2:23 "[but]" → "but". The brackets marked an italic/supplied word; the reading text is cleaner without them.
4. **RVR1909 orthography is the 1923 printing** ("En el principio creó Dios…", "fué", "á"). Juan 3:16 is identical to the scrollmapper 1909 text. This is the genuine 1909 revision, not the 1960.
5. **Apocrypha file is the 7 Deuterocanon books only** (Tobit, Judith, Wisdom, Sirach, Baruch, 1 Maccabees, 2 Maccabees), extracted from the 14-book KJV Apocrypha. Baruch includes the Letter of Jeremiah as chapter 6, as in the KJV.

## Reproduce / rebuild

- `convert.py` — builds `kjv.json`, `kjv-apocrypha.json`, `web.json` from the raw downloads in this folder (`kjv-raw.json`, `kjva-raw.json`, `web-usfm.zip` + extracted `web-usfm-src/`).
- `fetch_rvr_wikisource.py` — builds `rvr1909.json` from Wikisource (reuses the cached `rvr1909-wikisource-raw.json`; re-fetches only missing pages).
- `verify.py` — runs every check above; exit code 0 = all passed.
