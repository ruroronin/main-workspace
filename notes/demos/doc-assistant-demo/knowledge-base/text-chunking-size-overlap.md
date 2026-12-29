# Text chunking: size, overlap and cut points

**What it is:** search doesn't compare a question with a whole manual. It compares it with small pieces called **chunks**, each embedded separately in Step 5. `split_text()` in `chunk.py` turns a page's text into chunks:
- A page up to `CHUNK_MAX_CHARS` (2,000 characters, ~400-500 tokens) is one chunk. Most pages fit (median page ~1,000 characters).
- A longer page is cut into the **fewest roughly equal parts**. A 4,500-character page becomes 3 parts of ~1,700 characters, not 2,000 + 2,000 + 500. A small leftover piece would match nothing useful.
- **Overlap:** the last ~300 characters (`CHUNK_OVERLAP_CHARS`) of one part are repeated at the start of the next, so a sentence cut at a boundary is still whole in one of them.
- **Cut points:** each cut may move up to ±20% (`CHUNK_CUT_WINDOW`) from its ideal position to land on the best spot. In order of preference: a line ending a sentence (`. ! ? :`), then any line break, then a space, and as a last resort a hard cut.
- A chunk **never crosses a page break**, so each chunk cites exactly one page.

**Why it's used here:** a chunk has to be small enough to be about one thing (one fault, one procedure), so it matches a precise question, and big enough to make sense on its own. Line breaks in a PDF are visual line ends, not paragraphs: the median line is 33 characters. That's why "a line that ends a sentence" is the preferred cut, not "any line break". Result: 1,567 text chunks, median 1,212 characters, none over 2,000.

**Trade-offs:**
- Measured in characters, not tokens, so no tokenizer is needed before the embedding model is chosen. The cost is that the token count is only approximate.
- One-page chunks give exact citations, but a procedure that runs over a page break is split in two. Revisit only if the eval shows it.
- Overlap stores ~15% of the text twice, which makes the index slightly bigger. Retrieval may also return two neighbouring chunks that say much the same thing.
- 2,000 / 300 are starting values, to be tuned against the eval in Step 10.
- Pages whose text is just a heading (the rest was tables) become very short chunks. See the STATE.md action item.

**Explain to a client in 3-4 sentences:** "The system doesn't search whole manuals. It searches short passages, about a third of a page to a page each, cut where sentences end. Neighbouring passages share a few lines, so a sentence is never cut in half and lost. Each passage stays within one page, so every answer can point to exactly one page. The passage size is a setting that we tune using a set of real test questions."
