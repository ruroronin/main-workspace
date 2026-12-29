# API startup: loading the model once and checking the table

**What it is:** FastAPI's `lifespan` function runs once, before the first question is accepted. In `api.py` it does two things, cheapest first:
1. `check_chunks_table()` confirms the `chunks` table exists, isn't empty, and was embedded with the model in `EMBED_MODEL`.
2. `load_model()` loads bge-m3 and keeps it in `app.state.model`, where every request reuses it.

**Why it's used here:** loading takes seconds, so doing it per question would be far too slow. The model check catches a silent failure: vectors from another model still give a "nearest" list, just a meaningless one, so technicians would get wrong pages with no error. If a check fails, the API refuses to start and says why ("fail fast").

**Trade-offs:**
- If the database is down at startup, the API doesn't start at all. If it goes down later, the API stays up, answers 503, and recovers by itself. Step 11 looks at the startup case again with Docker's restart policy.
- The check runs only at startup. After re-running `embed.py` with another model, restart the API.
- It checks the model name, not whether the manuals or chunks changed since the last embedding.

**Explain to a client in 3-4 sentences:** "When the system starts, it checks that the manual index is there and was built with the same AI model it's about to use. If something doesn't match, it refuses to start and tells us why, instead of quietly giving your technicians wrong pages. If the database drops out later, users see a clear 'try again shortly' message, and the system picks up again on its own once the database is back."
