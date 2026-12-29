# PDF parsing with pdfplumber (text, tables, cleanup)

**What it is:** a PDF doesn't store "paragraphs". It stores individual characters with x/y positions, plus lines and rectangles. pdfplumber reads those objects page by page and rebuilds lines of text from character positions. `src/doc_assistant_demo/parse.py` turns every page into one record (`doc_id`, `page_number`, `page_height`, `text`, `tables`, `flags`; each table is `rows` + `bbox` + `lines_above`/`lines_below`, see `table-context-and-page-coordinates.md`) in `data/parsed/<doc_id>.jsonl`, and writes one row per document to `data/parsing_report.csv`.

**Table detection:** pdfplumber finds tables from the ruling lines drawn on the page. Horizontal and vertical lines form a grid, and each grid cell becomes a table cell. That's why it works well on boxed fault-code tables. Three fixes in this project:
- **Fake tables:** layout boxes (header bars, cover frames) look like grids. Tables with fewer than 2 rows/columns or under half their cells filled are ignored, and their text stays in the page text.
- **Open-sided tables:** Grundfos alarm tables have horizontal rules but no outer vertical lines, so the first and last columns were lost. The parser adds vertical lines where the horizontal rules end and reads the table again.
- **Tables without any lines** (Grundfos mechanical manuals) aren't detected at all. Their content stays as plain page text, so it's still searchable but not split into cells.

**Other cleanup:** sideways text (navigation tabs, landscape pages) is either dropped or read in the right direction. Repeated headers/footers at the page edges are removed (see `header-footer-detection.md`). Characters in a font the PDF doesn't map to letters come out as `(cid:NN)` codes. They're filtered out before anything reads the page, so they can't become junk chunks (50 such chunks before the fix, e.g. `wilo_efc` p.91). Pages are flagged (`empty`, `likely_scanned`, `rotated`), never dropped, so page numbering stays intact.

**Trade-offs:**
- Simple and transparent: every rule can be explained and tuned (`config.py`). The cost is hand-written fixes per layout. Docling (ML-based) recognizes tables better on its own but is heavier and harder to explain. It's kept as the fallback.
- Tables are stored apart from the text, which stops table content from appearing twice. On its own that would lose where the table sat and the heading above it. Since Step 4 sub-step 1, each table keeps its position and its nearby lines, so chunking can add the context back.
- No OCR: text that exists only inside an image is not read. None of the 30 manuals needed it.
- Header/footer removal ignores digits and word order, so page-numbered footers are caught. Headers that change per chapter still survive.

**Explain to a client in 3-4 sentences:** "A PDF stores letters and lines at positions on a page, not readable paragraphs, so the first job is rebuilding clean text from it, page by page. We use an open-source tool that also recognizes tables from their grid lines, which matters because fault-code tables are exactly what your technicians look up. We remove clutter like repeated headers and sideways navigation tabs, and we keep every page's number so the answer can point to it. Anything the tool can't read cleanly is flagged in a per-document report instead of silently skipped."
