# Living Word Bible Texts

Public-domain Bible texts used by The Living Word app, as structured JSON.

- `kjv.json` — King James Version, 66 books, 31,102 verses (public domain)
- `kjv-apocrypha.json` — KJV Apocrypha, 7 Deuterocanon books, 4,103 verses (public domain)
- `web.json` — World English Bible, 66 books (public domain; 5 verses intentionally empty — the WEB omits Luke 17:36, Acts 8:37, Acts 15:34, Acts 24:7, Romans 16:25 by translation decision)
- `rvr1909.json` — Reina-Valera 1909 (Spanish), 66 books, 31,102 verses (public domain)

Format: books in canonical order, each with `name`, `testament`, and `chapters` as arrays of verse strings (1-indexed by position). See `VERIFICATION.md` for sources, counts, and spot-checks.

These texts are public domain. Reina-Valera 1960 is copyrighted and is NOT included.
