# Backend development

How to write server code for `{{BACKEND_DIR}}` and its stand-in `{{MOCK_DIR}}`.
Read it before changing anything under either directory, and before adding,
changing or removing any API.

The files and modules named here describe the current code. A redesign may change
them. Update this document in the same branch.

## The shape of the backend

{{SHAPE: one paragraph on the app: the FastAPI app, the address it listens on,
what sits behind it (the upstream API) and what it adds in front of it.}}

| Where | What lives there |
| --- | --- |
| `{{ROUTES_DIR}}` | HTTP routers, one file per domain, registered in {{ROUTER_REGISTRY_FILE}} |
| `{{PASSTHROUGH_FILE}}` | Catch-all forwarding any unmatched `/api/*` to the upstream API. Delete the row if there is none |
| `{{SERVICES_DIR}}` | Long-lived work: stream relays, the upstream client, background services |
| `{{SETTINGS_FILE}}` | All configuration, through `pydantic-settings` |
| `{{MOCK_DIR}}` | A fake of the upstream API on the same contract, for development without the real one |
| `{{TESTS_DIR}}` | pytest suites for both |

- **The passthrough is registered last**, so a route this backend owns must be
  registered above it. A route added below it is silently proxied to the upstream
  API, which then answers 404.
- **An endpoint the upstream API owns needs no route here.** Write one only when
  the backend adds something: aggregation, caching, its own store, a translation
  the UI needs.

## Before you add an API

**Check that it does not already exist**: search `{{ROUTES_DIR}}`, then the
upstream API surface in {{LINK: the mock's coverage table}}, which the passthrough
already serves.

**A new endpoint is justified only when the resource or the semantics differ.**
Try a query parameter, an extra response field (adding one is backwards
compatible) or the right HTTP method on the existing path first.

- Paths are `/api/<domain>/<resource>`, with plural nouns and the verb in the
  method.
- The status code says what happened. Never answer `200` with an error in the
  body.
- `502` means the upstream API could not be reached or answered with an error, and
  `504` means a deadline passed. Prefer them to `500` for anything that went wrong
  beyond this process. The passthrough relays the upstream's status unchanged.

{{ACCESS_POLICY: where the permission rules for a route or event live, and what an
unlisted one needs. Delete the paragraph if the project has no such policy.}}

## Changing or removing an API

An endpoint has four consumers. Update them in the same branch.

| Consumer | Where |
| --- | --- |
| The frontend caller | `{{FRONTEND_SERVICES_DIR}}` |
| The mock | `{{MOCK_DIR}}` |
| The tests | `{{TESTS_DIR}}` |
| The documents | {{DOCS_DIR: where the API is documented}} |

Grep for the path before removing it, and for the field name before renaming a
response field.

Errors are `HTTPException` with a short readable `detail`, because the frontend
shows `detail` to the user. The technical version goes to the log.

## Mock parity

The mock lets a developer without the upstream API drive the UI, so it has to
answer the way the real upstream API does.

- **Change an endpoint the mock covers, and change the mock in the same commit.**
  A new endpoint a UI flow depends on goes into the mock too.
- **Copy the real response shape** from {{UPSTREAM_ROUTES: where the upstream
  API defines its responses}}, and pin the field names the UI reads in
  `{{MOCK_TEST_FILE}}`.
- **Keep the mock's README current**: its coverage table
  (`{{COVERAGE_COMMAND}}`) and the deliberate differences from the upstream API.

## Asynchronous work and I/O

- **Never block the event loop.** One blocking call in an `async` handler stalls
  every connection on the process. Blocking I/O and CPU work go through
  `asyncio.to_thread`.
- **One `httpx.AsyncClient`, reused.** One per request drops pooling and leaks
  sockets.
- **Every outbound call has a timeout.** The upstream API being down is the
  normal failure and must surface as an error. {{TIMEOUT_EXCEPTIONS: the
  documented exceptions, such as long-lived SSE relays, and why. Delete if there
  are none.}}
- **Propagate cancellation.** When a client leaves a stream, the task feeding it
  stops.
- **Background tasks are owned.** The code that starts one stops it.

## Configuration and validation

- **Configuration lives in `{{SETTINGS_FILE}}`** and comes from the environment.
  No host, port, path or timeout in a handler.
- **Validate at the boundary** with pydantic models. Reading `body["name"]` out
  of a raw dict is validation by `KeyError`.

## Logging

- `logger.error` for broken, `logger.warning` for degraded, `logger.info` for
  one-off lifecycle lines, `logger.debug` for tracing and for anything
  per-message or per-frame.
- **Log once, at the boundary that handles the error**, with what identifies the
  call: method, path, upstream host, status.
- **No secrets and no personal data**: passwords, tokens, API keys, session
  ids, cookies, and anything that names or describes a person.
- **No user content above `debug`**: what the user typed or said, prompts, model
  replies, tool-call arguments and results, and upstream error bodies, which can
  echo any of these. Log the tool name, lengths, durations, the exception type or
  the status instead. A redactor cannot recognise a sentence, so apply this where
  the line is written.

## Before you call it done

| Check | How |
| --- | --- |
| Tests | {{TEST_COMMAND}}, on the Python version the deployed machine has |
| The app still builds | {{BUILD_CHECK: a command that creates the app object, what CI checks}} |
| The mock agrees | Run the mock and exercise the changed flow in the browser without the upstream API |
| Every consumer updated | The four rows in [Changing or removing an API](#changing-or-removing-an-api) |
