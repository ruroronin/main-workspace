# Request ids and request logging

**What it is:** every request gets a fresh random id (`uuid.uuid4().hex`, 32 characters). It's returned in the `X-Request-ID` header and in the body (`request_id`, or `error.request_id`), and written on every log line for that request. The log has one line per request: id, method, path, status, duration in ms (D6).

**Why it's used here:** when a technician says "it gave me an error", the id on screen finds the exact log lines, including the traceback of a 500, which the client never sees. At `DEBUG`, a second line with the same id lists the retrieved chunks with their distances and the search time. For a wrong answer it separates the two causes: right page not in the list = search problem; in the list = answer problem. Claude cost logging (Step 8) can carry the same id.

**Privacy and safety choices:**
- The question text is logged only at `LOG_LEVEL=DEBUG`. A client's questions can contain their own data (customer names, site details).
- No query string, IP or body in the request line, for the same reason.
- An incoming `X-Request-ID` is ignored, and the question is logged with `%r`, which escapes newlines. Both stop a caller from writing fake lines into the logs (log injection).
- Logs go to stdout, which is what Docker collects in Step 11.

**Trade-offs:** plain-text lines are easy to read but need parsing for log tools that expect JSON. Ignoring the caller's id means the id can't be traced across several services. That's fine with one API; add it when the API sits behind something that already assigns ids.

**Explain to a client in 3-4 sentences:** "Every question gets a reference number that shows up in the app and in our logs. If something looks wrong, you send us the number and we can see exactly what happened to that question. By default we don't store the text of your technicians' questions in the logs. We record only that a question came in, how long it took and whether it worked."
