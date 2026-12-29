# Table chunks: Markdown, row splits, context, continued tables

**What it is:** `table_chunks()` in `chunk.py` turns each table the parser found into one or more chunks. There are four rules:
1. **Markdown rows.** The table becomes `| E04 | Overvoltage | Check supply |` with a `| --- |` line after the first row. Empty cells become blank, line breaks inside a cell become spaces, and a `|` inside a cell is escaped.
2. **Row splits.** A table longer than 2,000 characters is split by rows into the fewest roughly equal parts. Each part repeats the first row, so its columns stay labelled. A single row is never split.
3. **Context.** Each chunk's `context` list holds the manual (`grundfos Grundfos CUE, electronic manual`), the text lines directly above the table, and any line directly below it that looks like a caption (`CHUNK_CAPTION_PATTERN`: `Table 4.2`, `Tabela 3`, `Quadro 1`). Other lines below are usually the next section's heading and would mislabel the table.
4. **Continued tables.** Two conditions must hold. First, the last table on page n has nothing below it. Second, the first table on page n+1 has nothing above it and the same number of columns. If both hold, the second table gets the first one's context and header row. It stays its own chunk citing page n+1. In this set: 49 continuations (e.g. `grundfos_cue` alarm codes over pp. 9-16, `wilo_stratos_maxo_d_z` error codes over pp. 144-152).

**Why it's used here:** fault-code tables are what technicians look up most. A row like `E04 | Overvoltage` on its own doesn't say which pump or which table, so neither search nor Claude can use it reliably. Markdown keeps the grid in a form Claude reads well. Repeating the header keeps every split part understandable. Result: 889 table chunks, median 360 characters.

**Trade-offs:**
- Context is "the nearest lines", not the section heading, so sometimes it's the tail of the previous paragraph. Section-heading tracking is deferred until retrieval or the eval shows a need (decision 2026-12-02).
- The continuation rule is a heuristic. A new, untitled table at the top of the next page with the same column count would wrongly inherit the previous table's header and context. In the 49 cases found, the inherited header fits.
- The header is compared exactly. If the parser read it slightly differently on each page, the continued chunk gets two header rows (`ksb_iln_ilnc_ilnr` p.49). That's harmless.
- Tables without ruling lines aren't detected, so their content stays in the text chunk instead.

**Explain to a client in 3-4 sentences:** "Tables, like fault-code lists, are stored as tables, not as loose text, and each one is labelled with the pump, the manual and the heading above it. A row that just says 'E04 – Overvoltage' is stored knowing it belongs to the Grundfos CUE alarm table. Long tables are split into pieces that each repeat the column headings, and a table that carries on over the next page keeps its headings there too. So when a technician asks about a code, the system finds the right row and can cite the exact page."
