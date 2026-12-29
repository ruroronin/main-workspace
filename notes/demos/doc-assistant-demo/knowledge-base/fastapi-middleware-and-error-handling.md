# FastAPI middleware and exception handlers (one error shape)

**What it is:** two FastAPI hooks that run around the `/ask` route.
- **Middleware** (`@app.middleware("http")`, `add_request_id` in `api.py`) wraps *every* request: code before `call_next(request)` runs on the way in, code after runs on the way out. Here it assigns the request id, times the request, writes the log line, and catches any unhandled exception as a JSON 500.
- **Exception handlers** (`@app.exception_handler(...)`) turn a specific kind of error into a response. `RequestValidationError` (bad body → 422 `invalid_request`) and Starlette's `HTTPException` (404, 405) both return the same body: `{"error": {"code", "message", "request_id"}}`.

- **Database down → 503 `database_unavailable`.** `DatabaseUnavailableError` (can't connect) and `psycopg.OperationalError` (connection lost mid-search) have their own handler. 503 means "temporary, try again"; 500 means "a bug". The host and port go to the log only.

**Why it's used here:** the UI (Step 9) and the eval (Step 10) then handle one error shape, and no Python traceback or internal path ever reaches a client (D3). The 500 is caught in the middleware, not in a handler, because Starlette sends a 500 handler's response from outside the middleware, so it would lose the `X-Request-ID` header.

**Trade-offs:**
- The 422 message is rebuilt from field names and reasons only. FastAPI's default echoes the caller's input back, which can be long, private or unprintable.
- A handler must not fail itself. `http_error()` assumes `detail` is a string, so an `HTTPException` raised with a dict would turn into a 500. Nothing does that today.
- `@app.middleware` uses Starlette's `BaseHTTPMiddleware`. It's simple, but it isn't suited to streamed responses. Revisit only if answers are streamed.

**Explain to a client in 3-4 sentences:** "Every request passes through one checkpoint that labels it, times it and logs it. If anything goes wrong, whether a badly formed question or an internal failure, the caller always gets the same kind of tidy error message with a reference number, never a technical dump of our internals. Support can look up that reference number in the logs to see exactly what happened."
