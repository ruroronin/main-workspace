# Cost logging (API usage tracking)

**What it is:** every call to the Claude API returns how many tokens it used (input tokens = the prompt + retrieved context sent in; output tokens = the answer generated). `src/doc_assistant_demo/cost_logging.py` takes that token count, multiplies it by the model's published $-per-million-tokens rate, and appends one row (timestamp, model, tokens in/out, $ cost) to `logs/api_usage.csv`.

**Why it's used here:** this demo runs on a fixed $19.91 API credit shared with demo 2 ($8 / $8 / $4 buffer, see `PLAN.md`). Without per-call logging there's no way to know, until the bill arrives, whether a chunking bug or a runaway eval loop just burned through the budget. Every real question asked — in dev, in the eval, in the recording — leaves a row Ricardo can sum and check against the split.

**Trade-offs:**
- A local CSV is the simplest possible store — no DB, no dashboard — correct for a one-person demo. It would not scale to multiple concurrent users (see the concurrency note below) or to multiple projects without manual merging.
- Pricing (`MODEL_RATES` in `cost_logging.py`) is a hardcoded table, not pulled from Anthropic live — it goes stale if pricing changes and has to be kept in sync by hand. It also only works if the model name used in code matches the dict key exactly; this needs re-checking once real API calls start (Step 5+), since the live API response's `model` field may not match the short names used today (`claude-haiku-4-5`, `claude-sonnet-5`).
- Nothing yet sums the log against the $8 budget automatically — today it's "log it and eyeball it," not "stop before it's exceeded."

**Explain to a client in 3-4 sentences:** "Every time the assistant calls Claude to answer a question, we record exactly how much that one answer cost — down to the fraction of a cent — in a simple log file. That means we always know the real running cost of the system, not just an estimate, and we can show you cost-per-question instead of a vague monthly guess. For a go-live, this is the same mechanism that would feed a budget alert so nobody gets a surprise bill."
