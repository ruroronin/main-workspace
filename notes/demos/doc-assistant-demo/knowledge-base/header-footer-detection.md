# Header and footer detection

**What it is:** `remove_repeated_lines()` in `parse.py` removes running headers and footers (`en - Original Instructions`, `Ixo N 7 of 34`) from every page. Here's how it works:
- **Only the page edges count.** The first and last 2 non-blank lines of each page are candidates (`PARSE_HEADER_FOOTER_EDGE_LINES`).
- **Lines are compared loosely.** Digits become `#` and word order is ignored. So `12 / 56` and `13 / 56` are the same line, and so are the alternating odd/even footers `6 of 34 Ixo N` and `Ixo N 7 of 34`.
- **A line seen on at least 40% of the pages** (`PARSE_HEADER_FOOTER_MIN_RATIO`) is removed from those pages and from the context lines of that page's tables.
- Every removed pattern and how often it was removed is written to `data/header_footer_removed.csv`. A page left with no text and no tables is flagged `empty`.

**Why it's used here:** a footer repeated on every page ends up in every chunk. It adds noise to the embeddings, makes unrelated pages look alike, and creates junk chunks like `12 / 56`. A running header next to a table would also become that table's "context". Measured on all 30 manuals: 2,388 lines removed, none of them content.

**Trade-offs:**
- Edges only, because matching anywhere would also remove repeated real content (`Fig. 1`, figure callout numbers: 1,043 lines in the test).
- The 40% threshold was measured. At 50% the per-language footers of multilingual manuals were missed (each language covers only part of the pages). At 30% a real repeated table header was removed.
- Known gaps: headers that change per chapter, and footers whose text differs between odd and even pages (some Wilo manuals). These survive and sometimes show up in table context.
- Not applied to documents under 4 pages, because there's too little repetition to tell a footer from content.

**Explain to a client in 3-4 sentences:** "Every manual repeats its title, document number and page number on every page. Left in, that repetition makes all pages look alike to the search and fills answers with clutter. We find the lines that repeat at the top and bottom of the pages, even when the page number changes, and remove them. Every removal is listed in a report, so we can show that only headers and footers were taken out."
