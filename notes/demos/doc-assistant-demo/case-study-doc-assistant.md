# Case study: Technical documentation assistant

> **Status:** in progress (written as the project advances; polished once it's done).
> **Last updated:** 2026-11-27 · Steps 1–3 of 12 done (setup, document collection, PDF parsing).

## The problem

Service technicians spend a lot of time searching through equipment manuals: hundreds of pages, often printed in 10–15
languages, with fault codes buried in tables. The answer is usually somewhere in the documentation, but finding it on
site takes too long.

## What it does

A technician types a question in plain language, such as *"What does alarm code 210 mean on the CU 300?"*, and gets a
short answer. Every statement cites the exact document and page it came from. If the documents don't contain the answer,
the assistant says so instead of guessing.

## The document set

The demo uses real, public manuals for one equipment family, **centrifugal pumps**, from **four major pump
manufacturers**: Grundfos, Xylem (Lowara), Wilo and KSB. That's 30 PDFs in total: installation and operating manuals for
the mechanical side, and controller manuals with fault-code tables for the electronic side.

I chose pumps because good manuals for them are publicly available, technicians really do ask the kind of questions
they answer, and pumps run in almost every industrial site. Using several brands instead of one tests the system against
different document layouts, which is what a real client's documentation library looks like.

## Key decisions so far

**Citations point to the page you actually open.** Each citation uses the page number shown in the PDF viewer, not the
number printed in the manual's footer. Footer numbers are missing in some manuals and shifted by covers and translated
sections in others. A technician following a citation should land on the right page the first time.

**A simple, transparent PDF parser.** Before choosing, I compared five open-source tools: pdfplumber, pypdf, Docling,
PaperMage and Unstructured. I went with **pdfplumber**. It reads page by page, so the page number is always known, and its
table detection can be inspected and tuned. Docling has stronger automatic table recognition, but it relies on heavy
machine-learning models that are harder to run and to explain. I kept it as a fallback and didn't end up needing it.

**Documents in any language, answers in English.** Manuals are parsed in full, in every language they contain. For this
demo, questions and answers are in English only, to keep the scope tight. Because of that, the search model chosen later
must be multilingual, and duplicate translations will be filtered before indexing. That way the system can later support
other languages without having to re-parse the documents.

**Tables kept as tables.** Fault-code tables are the most valuable content for troubleshooting. They're stored as rows
and cells, separate from the running text, so a code stays linked to its cause and remedy.

## Challenges solved during parsing

- **Tables with no side borders.** Some Grundfos alarm tables have horizontal lines but no outer vertical lines, so the
  "alarm code" and "type" columns were silently dropped. The parser now detects when a table's lines extend past its
  detected edges and re-reads it at full width, with safeguards so it never merges into a neighbouring table.
- **Page decorations mistaken for tables.** Header bars and cover frames were being picked up as tables. A simple check
  (enough rows, columns and filled cells) rejects them without losing their text.
- **Sideways text.** A vertical "English (GB)" navigation tab on every Grundfos page came out backwards as
  `hsilgnE`. Small amounts of sideways text are now removed. Pages that are fully landscape are read in the correct
  direction instead.
- **Repeated headers and footers.** Lines that appear on most pages of a document, such as "Original Instructions", are
  removed so they don't clutter search results.
- **Nothing silently lost.** Empty pages, landscape pages and image-only pages are flagged, not dropped, so page numbering
  always stays correct. A single broken PDF can't stop the whole run.

**Result:** all 30 manuals parsed successfully, producing hundreds of structured tables (186 from a single KSB manual).
A per-document report records the outcome for each file.

## Known limits, chosen on purpose

These are handled later, or not at all, and the reasons are documented:
- no OCR, because all 30 manuals contain real text
- tables without any ruling lines stay as plain text, which is still searchable
- tables that continue onto the next page are joined later, when the documents are split into searchable chunks
- labels inside technical drawings aren't extracted reliably

## What's next

- Split the documents into searchable chunks that keep their page references.
- Build semantic search using a local embedding model, which costs nothing per query.
- Generate answers with Claude, with every citation checked against the retrieved pages.
- Evaluate against 20 technician-style questions. The target is at least 16 answered correctly with the right page.
- Measure the cost per question.
- Deploy at a public URL.

## Stack

Python, pdfplumber, PostgreSQL with pgvector, FastAPI, the Claude API, React and Docker.
