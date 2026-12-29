# pytest fixtures, monkeypatch and fakes

**What it is:**
- A **fixture** is a function pytest runs to set up what a test needs. A test asks for it by naming it as a parameter. `autouse=True` (as in `fake_services` in `tests/test_api.py`) makes it apply to every test in the file. A fixture can also return a value, here the list of questions `retrieve()` received.
- **`monkeypatch`** is a built-in fixture that temporarily replaces an attribute, e.g. `monkeypatch.setattr(api, "retrieve", fake_retrieve)`, and puts the original back after the test.
- A **fake** is a small stand-in with the same inputs and outputs as the real function but no model, database or Claude call.

**Why it's used here:** the API tests check only what `api.py` does (contract shape, 422/404/405/500, request id, logs). They run in seconds and cost nothing. `api.retrieve` is patched, not `retrieve.retrieve`, because `api.py` did `from ... import retrieve`, so the name the route looks up lives in `api`.

**Trade-offs and the blind spot:** a fake only protects you while it matches the real function. This happened in Step 7: `retrieve()` gained `model` and `conn`, the fake still took only `question`, and all tests passed while a real `/ask` failed with a `TypeError`. The fakes are now built with `unittest.mock.create_autospec(retrieve, ...)`, which copies the real signature, so a call the real function would reject fails the test too. Even so, fakes don't test the real search. That's the job of the dev-set measurement and the Step 10 eval.

**Explain to a client in 3-4 sentences:** "We test the web layer on its own, with the search and the AI swapped for simple stand-ins. That makes the tests instant and free to run on every change, and they check that errors, reference numbers and logging behave correctly. The real search and the AI answers are tested separately, against real questions with known correct pages. Each kind of test covers what the other can't."
