# Language detection and the page filter

**What it is:** before chunking, `classify_page()` in `chunk.py` decides for every PDF page: keep, drop or `unsure` (kept and flagged). The checks run in this order, and the first match wins: blank → declaration of conformity → address/contact page → language. Language comes from **lingua** (`lingua-language-detector`), a local statistical model that compares the letter patterns of a text with each language's profile. It returns a confidence per language, and all the confidences add up to 1. It's limited to the 31 languages that actually occur in the set (`CHUNK_LANGUAGES`).

**Why it's used here:** about a third of the pages are the same content in another language (one Lowara manual has ~30). If they were embedded, a question about "E04" would return the French, Spanish and Russian copies of the same table and push the English page out of the top results. Declaration and address pages are legal boilerplate that never answer a technician's question. Result: 1,975 pages → 1,169 keep, 95 unsure, 711 drop. Every decision and its reason is in `data/chunking_report.csv`.

**Trade-offs:**
- The two possible mistakes don't cost the same. Dropping a real English page loses an answer, while keeping a duplicate only adds a little noise. That's why low confidence (< 0.5) and "not English but under 30 real words" (number-heavy pages like pump curves) are kept as `unsure`, not dropped.
- Restricting the language list stops nonsense guesses (Yoruba) on pages full of model codes. A language missing from the list can't be detected, so its pages land on the nearest listed language or on `unsure`.
- It works per page, not per paragraph. A page mixing English and another language is decided by its majority language.
- The keyword check for declarations drops the whole page on one matching line. Checked: all 54 dropped pages really are declarations.
- Runs locally, with no API cost. The model needs a few hundred MB of memory, which is fine for a batch script.

**Explain to a client in 3-4 sentences:** "Many manuals contain the same instructions in 20 or 30 languages. Before anything is searchable, we detect each page's language and keep the English pages, so a question returns the page your technician can read instead of ten translations of it. Legal pages such as declarations of conformity and address lists are removed as well. When the detector isn't sure, we keep the page rather than risk losing a real fault-code table, and every page's decision is listed in a report you can check."
