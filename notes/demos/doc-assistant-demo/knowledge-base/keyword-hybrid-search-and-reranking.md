# Keyword search, hybrid search and re-ranking

**What they are:** three ways to improve on plain vector search.
- **Keyword search** matches the exact words or codes in the text. It finds `E030` because the characters are there, not because the meaning is close.
- **Hybrid search** runs vector and keyword search and merges the two ranked lists.
- **Re-ranking** takes, say, the top 50 from the first search and has a second, slower model read each one next to the question and re-order them. It can only re-order what the first search found.

**What this project does:** a targeted hybrid (decision 2026-12-29). Search by meaning always runs. If the question contains a fault code, a second search finds the chunks with that exact code and gives the closest ones up to 5 of the 8 places (`RETRIEVE_CODE_SLOTS`); the rest are filled by meaning. There is no general keyword search and no re-ranking.

**Why it's needed here:** search by meaning handles descriptions well ("breaker trips after a short time") but barely tells alarm 13 from alarm 31. Share of codes with the right table in the top 8, two wordings each, measured 2026-12-29:

| Codes | By meaning only | With exact codes |
|---|---|---|
| 188 codes in cause/remedy tables (CUE, Stratos MAXO-D-Z, Stratos PICO-Z) | 51% | 98% |
| 74 Wilo EFC alarms, listed as running text (reviewer check) | 49% | 82% |

**How a code is recognised (regular expressions):**
- A plain number counts only right after a word like *alarm* or *error* (`RETRIEVE_CODE_WORDS`), so "5.5 kW" doesn't.
- A capital letter with 2-4 digits (`E07`) counts anywhere.
- The letter and leading zeros are ignored when searching, because the display may show `E407` where the manual prints `407`.

**Trade-offs:**
- General keyword search made things worse in a quick trial (40% against 61% by meaning, one wording): "alarm", "code" and "check" are in every fault table and drown out the one word that matters.
- The rule only helps if it recognises the code. At the review, `error message 12` and `e30` weren't recognised, and those questions got search by meaning only.
- It can also fire by mistake: `M16 bolts` looks like a code. Keeping 3 places for meaning limits the damage.
- Common numbers stay hard: `1` appears in 1,089 of 2,456 chunks, so the right one may not be among the closest 5.
- A re-ranker adds a second model: more memory and time, which counts on a small server without a GPU.

**Is it safe with user input?** The code is limited to a letter and digits before it goes into the search pattern, and is passed as a parameter, so a question can't inject SQL or its own pattern. Difficult 1,000-character questions took under 2 ms to scan and under 0.1 s to search.

**Explain to a client in 3-4 sentences:** "Searching by meaning is what lets a technician describe a problem in their own words and still find the right page. Fault codes are different: E30 and E31 mean nothing on their own, so there we need an exact match, like Ctrl+F across all the manuals at once. Our system combines the two: it looks for the exact code and for the meaning, and keeps the best of both. We measure each combination on your own codes before choosing, because the textbook version isn't always the one that works."
