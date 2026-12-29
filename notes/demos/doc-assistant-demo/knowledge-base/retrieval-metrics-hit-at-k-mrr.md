# Measuring retrieval: hit@k and MRR

**What it is:** two numbers that say how well search finds the right page, computed over a set of test questions whose right page is known (`eval/retrieval_dev.jsonl`, 19 questions: 18 with an answer, 1 without).
- **hit@k:** the share of questions whose right page is somewhere in the top k results. hit@1 = "first result is right"; hit@8 = "the right page reaches Claude at k=8".
- **MRR (mean reciprocal rank):** per question, 1 if the right page is 1st, ½ if 2nd, ⅓ if 3rd, 0 if not found; then the average. It rewards putting the right page *high*, not just somewhere in the list.

**Why it's used here:** Step 7's done-when is "the correct top-k chunks come back consistently". These numbers turn "consistently" into a measurement, and they pick k: if hit@5 = hit@8, k=5 is enough and saves tokens. Listing *what outranked* the right page shows which fix is worth making (TOC chunks, other brands, very short chunks) before re-chunking anything (R5).

**Rules in this project:**
- A question with no right page (Q6, "not in the manual") is left out of hit@k and MRR. Its top hit is printed for inspection, because "no answer" is judged in Step 8.
- A question with two valid pages (Q5) counts its better-ranked one.
- Measured at a larger k than used (`RETRIEVE_EVAL_K`), so you can see *how far* a miss is: rank 9 needs a small change, rank 60 means a real gap.
- The dev set is separate from the Step 10 eval questions (R6). Tuning on the eval would inflate the 16/20 score.

**A score is only as good as its questions.** The dev set scored hit@8 = 1.00, with 7 of 7 fault codes found. A reviewer check on 2026-12-29 asked about all 188 codes in three manuals and found the right table in the top 8 for only 61%. Seven successes in a row are still compatible with a true miss rate of about 1 in 3. When one *type* of question is the known weak spot, test many of that type. `measure_retrieval.py` now does this for fault codes on every run.

**A test can also flatter by what it leaves out.** That fault-code check scores 0.98, but it reads codes only from tables with a cause and a remedy column, and asks in two fixed wordings. The Wilo EFC lists its 74 alarms as running text, so it isn't in the check; there the same search scores about 0.82. And `error message 12`, a wording the code rule didn't recognise at the time of the review, scored 0.42. So always say what a score covers: which manuals, which wordings.

**Trade-offs:** 18 questions is small, so one question is ~6 points. Read the per-question ranks, not just the averages. The rank counts the right *page*; a page split into several chunks could score a hit with the wrong chunk (checked: not the case for the current 18). The metrics measure retrieval only; a right page can still produce a wrong answer, which is Step 10's job.

**Explain to a client in 3-4 sentences:** "Before we let the AI write any answers, we test the search on its own. We ask a set of questions where we already know the right page, and measure how often that page comes back in the first few results and how high it ranks. That tells us whether the AI is being handed the right material, and which problems are worth fixing, with numbers rather than impressions. The final quality test uses a different set of questions, so we can't fool ourselves by tuning to the test."
