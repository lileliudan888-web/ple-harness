# ple-harness: a tool-calling agent loop for Physical-Engineering's Last Exam

A WebSocket harness for the Google Agent Harness competition
(Physical-Engineering's Last Exam). It calls the Google-sponsored
`google-cloud/gemini-3.8-flash` model, so it needs no API key in evaluation.

## How it works

`solve(session)` in `harness.py` implements the agent loop; `serve.py` only
starts the WebSocket server on `$PORT` via `taskbridge.py`:

1. Sends a concise system prompt, the task instruction, and three tools
   (`bash`, `read_file`, and `write_file`).
2. Executes each tool call inside the task container via `session.exec`,
   `session.read_file`, or `session.write_file`, and returns the output to the
   model along with the remaining task time in minutes.
3. When the model responds without calling a tool, that response becomes
   `final_message`. If a response is empty or truncated at the token limit, the
   loop nudges the model to continue (up to `MAX_NUDGES = 3` times) and
   concatenates truncated replies.
4. Four minutes before the task deadline (`WRAP_UP_SEC`), any in-flight model
   call is cancelled and the model is asked for its final summary with
   `tool_choice="none"`.
5. Transient API failures (`429`, `5xx`, or dropped connections) are logged and
   retried with backoff (`RETRY_WAITS`, 5 seconds to 2 minutes, stopping before
   the wrap-up deadline) without polluting the conversation history. If the
   endpoint returns a `400` context-length error, the older half of long tool
   outputs is trimmed to the first 1,000 characters (`CUT_KEEP`) and the call
   is retried.

### Completion guard

Before the final message is sent, the loop verifies the work: at least one
deliverable file must have been written this session, and the most recently
written file is read back to confirm it exists and is not empty. A run that
tries to finish without a verified deliverable is sent back once to write one.
This guards against the cheapest zero-score failure — a convincing summary
with no artifact on disk. The guard is skipped during wrap-up so a run never
misses its deadline waiting on verification.

Every non-empty text response updates `session.final_message` so `taskbridge`
still sends the latest summary if the task is cancelled. Token usage is
reported after each call via `session.usage`. Assistant messages are appended
via `model_dump()` so provider-specific fields (like Gemini's thought
signatures) are preserved across turns.

| File | Purpose |
|---|---|
| `serve.py` | Server entry point (starts `harness.solve` on `$PORT`) |
| `harness.py` | Agent loop, tool definitions, completion guard |
| `taskbridge.py` | Serve protocol implementation (shared across Python samples) |
| `requirements.txt` | Pinned `openai` and `websockets` dependencies |
| `submission.yaml` | Model declaration, build command, and server startup command |
| `TASKS.md` | The 29 public dev tasks: name, entry, status, result slots |
| `LICENSE` | Apache License 2.0 |

## Local mock run

`kit check` needs Docker, which this machine cannot run (see
`PHASE0_STATUS.md` in the project notes). The loop is instead verified
against a local mock evaluator and a scripted mock model — no containers, no
model spend. The mock tooling lives outside this repo, in the project scratch
directory; see its run report for the latest verified run.

## Customizing

Because the OpenAI SDK reads `OPENAI_BASE_URL` and `OPENAI_API_KEY` (which the
evaluator sets for every model), you can switch to any model in the kit docs
just by changing `model_api` in `submission.yaml`.

- For models with smaller context windows, set a lower `MAX_OUTPUT_TOKENS`
  (default `32000`) under `env:` in `submission.yaml`.
- Always generate your `artifacts/` with the same `model_api` you submit.

To keep the code small, this harness omits task MCP tools (so `kit check`
prints a warning at the `mcp` stage), streaming, and compaction into notes (it
only cuts old tool results once the context is full).
