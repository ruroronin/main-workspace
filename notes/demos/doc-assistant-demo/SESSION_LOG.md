# SESSION_LOG — doc-assistant-demo

| Date | Start | End | Duration | Focus |
|---|---|---|---|---|
| 2026-11-25 | 14:20 | 15:41 | 1h21m | Planning (PLAN.md, STATE.md, budget split) + Step 1 (env/project setup) |
| 2026-11-25 | 20:10 | 20:46 | 36m | Step 2 — equipment family decision, document collection (30 PDFs), source list, .gitignore fix, commit/push |
| 2026-11-26 | 10:06 | 12:21 | 2h15m | Step 3 — parsing library decision (pdfplumber), language check, edge-case decisions, table check, parser steps 1–3 |
| 2026-11-26 | 13:43 | 17:05 | 3h22m | Step 3 — parser sub-steps 4–11 (table widening, side tabs, flags, headers/footers, JSONL, full run + report), rotated-page fix, docs/parsing.md |
| 2026-11-27 |  | 11:51 |  | Step 3 close-out — case study draft, .idea/ gitignore, understanding check, commit + merge to develop |
| 2026-11-27 | 15:53 | 17:11 | 1h18m | Stale-parsed-files fix (branch, review, merge); Step 4 — data stats, lingua chosen + added, decisions 1–5 (page filter, boundaries, size/overlap, tables, chunk record) |
| 2026-11-28 | 11:16 | 12:30 | 1h14m | Step 4 sub-step 1 — table context interface + edge cases (captions below added, decision recorded), page-coordinate check, pieces 1–2 written and verified (TableRecord, page_height, sorted tables) |
| 2026-11-29 | 11:41 | 13:21 | 1h40m | Step 4 sub-step 1 pieces 3–5 — table_context() with guards, header/footer filtering of context, full re-run verify (report identical, 115 header lines removed from context), docs/parsing.md updated, committed |
| 2026-11-29 | 15:10 | 18:31 | 3h21m | Step 4 sub-step 2 (page filter: stats pass, language list, declaration/address rules, classify_page, read_csv_rows refactor, removed stray lingua-autotranslate dep, committed) + sub-step 3 (separator decision, split_text/find_cut/next_start written, real-page check) |
| 2026-11-30 | 12:14 | 19:00 | 6h46m | Step 4 — sub-step 3 understanding check; footer fix in parser (edge lines, digits/word order ignored, 0.4, removed-lines CSV; decision logged); few-words language rule; sub-step 4 table chunks; sub-step 5 chunk records + report; sub-step 6 spot-check set up; (cid) glyph fix. End time approximate (session not ended) |
| 2026-12-02 |  | 10:11 |  | Step 4 close-out — spot-check sorted (nothing to fix now), table-context decision logged, docs/chunking.md written, Step 4 merged into develop |
| 2026-12-02 | 10:21 | 12:47 | 2h26m | Step 5 — planning + 10 decisions (bge-m3 local, etc.); sub-step 0 NFKC check (kept, documented); sub-step 1 deps (CUDA torch verified on GPU); sub-step 2 config; sub-step 3 interface/edge cases presented |
| 2026-12-02 | 13:51 | 18:34 | 4h43m | Step 5 — sub-step 3 model check (batch 8 chosen), 4 DB helper (native Windows Postgres on 5432/5433 → container on 5435), 5 schema, 6a load_chunks, 6b load_model/embed_texts, 6c rebuild_chunks_table; 6d design confirmed |
| 2026-12-03 | 10:35 | 12:15 | 1h40m | Step 5 close-out — 6d main() (fail-early test), 7 full run + verify (2,456 rows, identical on re-run), 8 sanity search on grundfos_seg (3 findings for Step 7/8), 9 docs/embeddings.md + README port note, 10 understanding checks; merged into develop. CLAUDE.md §9 study-page rule; Step 5 study page published |
| 2026-12-03 | 13:03 | 13:54 | 0h51m | Step 6 — planning (D1–D9 logged, D4 sync vs async explained), study page published; sub-step 1 deps (fastapi 0.165.1, uvicorn 0.55.0, httpx 0.29.0; docs checked), 2 config, 3 schemas.py; 4 stub signatures presented |
| 2026-12-03 | 15:08 | 17:52 | 2h44m | Step 6 close-out — sub-steps 4–10 (stubs, app + /ask + request id, error handlers, request logging, 20 API tests, README + docs/api.md, understanding check); merged into develop. PLAN Step 11 spend protection added. Step 7 planned (R1–R6 logged), study page published, 14-query dev set, config RETRIEVE_TOP_K, retrieve() body (Ricardo); sub-step 4 measurement script presented |
| 2026-12-19 | 17:57 | 18:05 | 0h08m | Step 7 sub-step 4 — RETRIEVE_EVAL_K config applied, measurement helpers specified + helper test; paused |
| 2026-12-22 | 15:39 | 16:41 | 1h02m | Step 7 sub-step 4 — action items checked against the code; target date moved to 2027-01-10; `rank_of_expected` written and tested (4/4); paused at its understanding check |
| 2026-12-29 | 12:01 | 16:10 | 4h09m | Step 7 — measurement script finished, 5 fault-code questions added, k/re-ranking/contents-page decisions; API wiring (startup check, 503, faster DB timeout, test fakes), retrieval logging, docs/retrieval.md; review found 61% on 188 fault codes → exact code search added (98%); second review OK to merge |
