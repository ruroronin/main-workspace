# How the Step 4 chunking decisions were made (2026-11-27)

These are study notes on the *process* behind the decisions. The decisions themselves are in `DECISIONS.md`.

## 1. Fix the inputs before designing
- The reviewer listed two IMPORTANT items. One (stale parsed files) was a fix to the parser's output, so we did it first, on its own branch (`fix/clear-stale-parsed`).
- The other (table context) was really chunker design, so it moved into Step 4 rather than being "fixed" before it.
- Rule: fix problems in what the next step *reads* before building that step. Fold design questions into the step they belong to.

## 2. Measure the data before choosing numbers
We didn't pick a chunk size from a blog post. Two read-only stats scripts (numbers only, no text printed) gave:
- page length: median ~300 tokens, p90 ~800, max ~5,800
- tables: median 5 rows × 2 columns (~75 tokens), max 48 rows / 42 columns
- language: ~59% English; four manuals are mostly translations of the same content
- boilerplate: 49 declaration pages, 15 address pages, 34 blank pages

Each decision below quotes one of these numbers. That's how you defend a choice to a client: "we measured your documents, and here's why".

## 3. Decide in dependency order
1. **Which pages to keep.** This decides what gets chunked at all.
2. **Chunk boundaries.** This decides what a citation can be.
3. **Size and overlap.** This only means something once boundaries are fixed.
4. **Tables.** Tables are a special case of 2 and 3.
5. **The record.** It reflects everything above (e.g. `page` became a single int because of 2 and 4d).

## 4. The concept that was confusing: two separate choices
"Structure / sentence / size-based" answers **how you cut**. "Page-bounded vs whole document" answers **what you cut**. They're independent:
- Option A = size-based cutting applied to **each page** (our choice)
- Option C = size-based cutting applied to **the whole document**

Both use overlap. The only difference is whether a chunk can run past a page break. With a median page smaller than one chunk, C would make most citations a page range. A keeps them to exactly one page.

Size-based is the robust default. Two refinements make it better than a blind cut:
- **Respect separators:** cut at a line break, then at a sentence end, and only at a word as a last resort. This is "recursive" splitting.
- **Overlap:** repeat the end of one chunk at the start of the next, so a thought cut in half still appears whole in one chunk.

## 5. Check a tool before trusting it
- **The language-detector choice came from current docs, not memory.** langdetect hasn't been released since 2021, its classifiers stop at Python 3.8, and results change from run to run. lingua was released in 2026, supports 3.12, publishes accuracy on short text and can say "not sure".
- **We ran it on the real data before writing the rule.** That run showed the language set was much wider than expected, about 30 languages. It also showed obviously wrong guesses (Yoruba, Telugu) on English pages full of model codes. Both findings changed the rule: restrict the language list, and keep pages lingua is unsure about.

## 6. When unsure, pick the cheaper mistake
- **Language filter:** dropping a real English fault-code page is worse than keeping an occasional duplicate. So unsure pages are kept and flagged.
- **Tiny pages:** a 20-token page like "E04, overvoltage" is exactly what technicians ask about. Merging it with the next page would blur the citation, so it stays as its own chunk.
- **Continued tables:** joining them into one chunk would break one-page citations. Carrying the header forward fixes the meaning without breaking the citation.

## 7. Plan the check together with the rule
Every filter produces a report: dropped and unsure page numbers per document. You then spot-check a few in the PDFs. A rule you can't check is a rule you can't explain to a client.

## 8. Write down what's deferred and what would trigger it
- **Cross-page text continuity:** revisit if the eval shows answers broken by page breaks.
- **Characters instead of tokens:** switch if the Step 5 embedding model has a tight token limit.
- **Size and overlap values:** tuned against the eval in Steps 7 and 10.
