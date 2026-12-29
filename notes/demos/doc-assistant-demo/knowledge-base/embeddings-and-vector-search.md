# Embeddings and vector search (how a question finds its page)

**What it is:** an embedding model (here bge-m3, run locally) turns a piece of text into a list of 1,024 numbers, a "meaning fingerprint". Texts that mean similar things get fingerprints that point in similar directions. Step 5 stored one fingerprint per chunk (its context lines + text). In Step 7, `retrieve()` turns the **question** into a fingerprint the same way. It then asks Postgres for the chunks whose fingerprints are closest (`embedding <=> question`, cosine distance: 0 = same direction, larger = less related) and keeps the top k (`RETRIEVE_TOP_K=8`).

**Why it's used here:** a technician writes "breaker trips after a short time" and the manual says "motor protection relay cuts out". The words differ but the meaning doesn't. Keyword search would miss that; vector search finds it.

**Rules that make it work:**
- **Same model, same preparation on both sides.** The question goes through the same NFKC normalisation and the same bge-m3 model as the chunks. A question embedded with a different model gives meaningless distances, which is why every row stores `embed_model` and the API checks it at startup.
- **Normalised vectors (length 1).** Cosine distance then compares direction only, so a long chunk doesn't win just for being long.
- **Always return top k, no distance cut-off (R3).** The Step 5 test showed an unanswerable question scoring 0.408, inside the range of answered ones (0.297–0.435). Distance says "most related", not "contains the answer". Step 8 decides whether the answer is there.

**Trade-offs:**
- Weak on exact strings (alarm codes, part numbers, model names): "alarm 30" looks much like "alarm 31" to an embedding. Measured 2026-12-29 on 188 fault codes: search by meaning alone put the right table in the top 8 only 51% of the time (two wordings). That's why `retrieve()` also searches for the exact code; see `keyword-hybrid-search-and-reranking.md`.
- k is a balance: more chunks catch more right pages but give Claude more noise and more paid input tokens (~260 tokens per chunk).
- Local model: free, and document text never leaves the machine. The costs are memory on the server, and loading the model takes ~10 s at startup.

**Explain to a client in 3-4 sentences:** "Every paragraph and table of your manuals gets a numeric 'meaning fingerprint'. When a technician asks a question, we compute the same fingerprint for the question and pull out the handful of manual passages whose fingerprints are closest. That's why it finds the right page even when the technician uses different words from the manual. The search runs on our own server, so your documents aren't sent to any outside search service."
