# Unicode normalization (NFKC)

**What it is:** the same visible text can be stored as different characters. The ligature `ﬁ` is one character, `fi` is two. A full-width `Ａ` is not the same character as `A`. Unicode normalization rewrites text into one standard form. **NFC** only merges equivalent forms (e.g. an `é` stored as `e` plus an accent mark becomes one `é`). **NFKC** goes further and replaces "compatibility" characters with their plain equivalents. `parse.py` uses NFKC via `pdfplumber.open(..., unicode_norm="NFKC")`.

**Why it's used here:** PDFs from typesetting software often contain ligatures. Without normalization, "configuration" is stored as `con` + `ﬁ` + `guration`. A search for "configuration" may then miss it, and the embedding model sees an unusual token. Normalizing makes text from all four brands consistent before chunking and embedding.

**Trade-offs:**
- NFKC also flattens technical notation: `m³` becomes `m3`, `10⁻³` becomes `10−3` (which reads like "10 minus 3"), `½` becomes `1⁄2`, `℃` becomes `°C`. Checked on every character in the 30 PDFs (DECISIONS 2026-12-02): nothing changes meaning in this set, so NFKC stays. Re-check on a client's documents.
- **Questions get the same treatment.** `retrieve()` NFKC-normalises the question before embedding it. A technician typing `m³/h` then matches chunks stored as `m3/h`. Both sides of a comparison have to be prepared the same way.
- The alternative is NFC plus a small replacement table for ligatures only. It's safer for symbols but has to be maintained by hand.
- Normalization runs once at parse time and costs nothing to run again.

**Explain to a client in 3-4 sentences:** "PDFs sometimes store letters in odd ways. For example, 'fi' can be stored as one special character, so a search for a word can miss it even though it's right there on the page. We convert all text into one standard form first, so searching works the same across every manufacturer's manuals. We also check that this doesn't change technical notation such as units and exponents, so the numbers in an answer match the manual."
