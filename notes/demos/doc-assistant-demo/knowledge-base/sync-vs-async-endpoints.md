# Sync (`def`) vs async (`async def`) endpoints

**What it is:** FastAPI accepts both. An `async def` route runs on the single event loop. While it waits (`await`) other requests run, but any *blocking* call inside it (a normal database driver, a model encode) freezes every request. A plain `def` route is run by FastAPI in a thread pool (about 40 threads), so blocking calls only hold up their own thread.

**Why `def` here (D4):** everything `/ask` does blocks: bge-m3 encoding (sentence-transformers), psycopg queries, and in Step 8 the Claude call. With `def` there's no way to accidentally freeze the server, and ~40 questions at once is plenty for a demo or a team tool. The middleware is `async` only because FastAPI requires it; it does no blocking work.

**Trade-offs:**
- Threads share objects. One bge-m3 model is loaded once and used by every thread, with no lock (decision 2026-12-29). The known risk is a tokenizer error, `Already borrowed`, when threads encode at once. 40 threads encoding together gave no errors, including on the first use after loading, when the tokenizer changes its settings. Test again after upgrading `transformers` or `tokenizers`. A shared file is different: the cost log needs a lock once `/ask` writes to it (Step 8).
- Async scales to many more waiting requests (useful for streamed answers or hundreds of users). It needs async versions of everything (`AsyncAnthropic`, async psycopg, the model pushed to a thread), and that touches `retrieve()` and `generate_answer()`.

**Explain to a client in 3-4 sentences:** "The server handles each question on its own worker, a bit like several clerks at a counter, so one slow question doesn't hold up the others. That handles dozens of simultaneous questions, far more than a maintenance team generates. If you later needed hundreds of users at once, or answers that appear word by word, we'd switch to a different serving style. That's a contained change, not a rebuild."
