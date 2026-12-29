# PDF text-extractability (why it's checked before chunking)

**What it is:** a PDF can hold its content two ways — as real text (characters a program can select/copy, searchable) or as a flat image of a page (e.g. a scanned paper manual, or a photo of a nameplate). `data/sources.csv`'s `text_ok` column records, for each of the 30 collected pump manuals, whether a quick extraction check pulled out real text.

**Why it's checked now, before Step 3/4:** the whole pipeline — chunking (Step 4), embeddings (Step 5), retrieval (Step 7) — assumes it has text with page numbers. An image-only PDF yields no text at all from a normal parser (or garbage characters), silently breaking that page, with no citation possible for anything on it. Checking this upfront, during collection, means any scanned manual gets flagged for an OCR decision before it's a surprise three steps later when a citation is missing.

**Result for this demo:** all 30 manuals (Grundfos, Xylem/Lowara, Wilo, KSB) passed the check — they're all manufacturer-published digital PDFs with real text, so no OCR step is needed for this demo's document set.

**Trade-offs:**
- "Passed the check" here is a per-document yes/no from a quick extraction pass — it doesn't guarantee every page's layout (tables, diagrams with embedded labels, multi-column fault-code tables) extracts cleanly; that's exactly what Step 3's parsing report is for.
- If a future client's real documents include scanned paper manuals, that's an added step (OCR, e.g. via a model or a dedicated OCR tool) with its own cost and accuracy trade-off — not needed here because the sources were chosen partly for being clean digital PDFs (see `DECISIONS.md`).

**Explain to a client in 3-4 sentences:** "Before we touch your documents, we check whether the computer can actually read the text inside them — a manual that was typed and exported as PDF is readable; a manual that's a scan of a paper page, or a photo, often isn't without extra work. All the manuals we used for this demo were clean digital PDFs, so this wasn't an issue. For your real documents, if any are old scans, we'd flag that upfront and agree on an OCR step and its cost before building on top of them."
