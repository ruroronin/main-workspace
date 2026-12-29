# Page-index citations (which "page number" an answer cites)

**What it is:** a manual has two different page numbers. One is the **PDF page index**: the 1st, 2nd, 3rd... page of the file, which is what the PDF viewer shows and jumps to. The other is the **printed page label** in the footer ("12", "en-4", or none at all). This project cites the PDF page index (`page_number` in each parsed record, taken from pdfplumber's `page.page_number`, starting at 1). See `DECISIONS.md` 2026-11-26.

**Why it's used here:** the promise of the demo is "every claim cites the exact document and page". A citation is only useful if the technician can open the PDF, type the number into the viewer and land on that page. Printed labels can't do that reliably. They're missing in some manuals, restart per language section in multilingual ones, and are shifted by covers.

**Trade-offs:**
- Reliable and the same for every brand, because it comes from the file structure and not from parsing footers.
- It won't match the number printed on a paper copy. A technician holding a printout sees "page 12" when the citation says "page 14". If a client works from paper, showing both numbers is the fix (deferred).
- Every page keeps a record, even empty or flagged ones, so the index never shifts. Chunking (Step 4) never crosses a page break: every chunk carries exactly one `page`, and dropped pages keep their numbers in `data/chunking_report.csv`.

**Explain to a client in 3-4 sentences:** "Each answer tells you the document and the page it came from. The page is the one your PDF viewer shows, so you can type it in and land exactly there. We don't use the number printed in the manual's footer, because many manuals skip it or restart it in each language section. If your team works from printed manuals, we can show both numbers."
