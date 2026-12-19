# Backend development

How to write server code for `{{BACKEND_DIR}}` and its stand-in `{{MOCK_DIR}}`.
Read it before changing anything under either directory, and before adding,
changing or removing any API.

The files and modules named here describe the current code. A redesign may change
them. Update this document in the same branch.

{{OTHER_SERVICES: other services in the repository that have their own README,
and which rules here apply to them. Delete the paragraph if there are none.}}

## The shape of the backend

{{SHAPE: one paragraph on the app: the FastAPI app, the address it listens on,
what sits behind it (the upstream API) and what it adds in front of it.}}

| Where | What lives there |
| --- | --- |
| `{{ROUTES_DIR}}` | HTTP routers, one file per domain, registered in {{ROUTER_REGISTRY_FILE}} |
| `{{PASSTHROUGH_FILE}}` | Catch-all forwarding any unmatched `/api/*` to the upstream API. Delete the row if there is none |
| `{{EVENTS_DIR}}` | Socket.IO handlers. Delete the row if there are none |
| `{{SERVICES_DIR}}` | Long-lived work: stream relays, the upstream client, background services |
| `{{DEPENDENCIES_FILE}}` | FastAPI dependencies shared by the routes |
| `{{UPSTREAM_CLIENT_FILE}}` | The shared `httpx.AsyncClient` for calls to the upstream API |
| `{{SETTINGS_FILE}}` | All configuration, through `pydantic-settings` |
| `{{MOCK_DIR}}` | A fake of the upstream API on the same contract, for development without the real one |
| `{{TESTS_DIR}}` | pytest suites for both |

{{EXTRA_ROWS: one row for each further directory of the backend.}}

Two consequences:

- **The passthrough is registered last**, so a route this backend owns must be
  registered above it. Added below, it is silently proxied to the upstream API,
  which answers 404.
- **An endpoint the upstream API owns needs no route here.** Write one only when
  the backend adds something: aggregation, caching, its own store, a translation
  the UI needs.

## Before you add an API

**Check that it does not already exist**, in this order:

1. `{{ROUTES_DIR}}`, for a route that already covers it.
2. The upstream API surface, listed in {{LINK: the mock's coverage table}}. What
   the upstream API answers, the passthrough already serves.
3. {{LINK: the document that lists the Socket.IO events each namespace accepts
   and emits, or delete this item}}.

**A new endpoint is justified only when the resource or the semantics differ**,
never because an existing one is close. Try these first:

- A query parameter or filter on the existing endpoint.
- An extra field in the existing response. Adding one is backwards compatible; a
  parallel endpoint returning the same thing plus a field is not.
- The right HTTP method on the existing path. `POST /api/orders/items/delete`
  beside `DELETE /api/orders/items` is two endpoints for one operation.

When it is justified, follow what is already in use: `/api/<domain>/<resource>`,
plural nouns, the verb in the method, and the status codes the frontend handles
({{STATUS_CODES: for example `200`, `201`, `204`, `400`, `404`, `409`, `422`,
`500`}}). Never answer `200` with an error in the body.

**Two more belong to the backend's other job, being a proxy**, and are already
in use: `502` when a call to the upstream API failed, because it could not be
reached or answered with an error; `504` where a route enforces a deadline of its
own. The passthrough relays any status its upstream answered with unchanged.
`503` is also in use, outside this convention: {{503_CASES: which routes answer
503 and when, with the detail text}}.
Prefer them to `500` for anything that went wrong beyond this process, because
they say which side to look at. Both still carry a plain-string `detail`:
{{FRONTEND_REQUEST_HELPER: the frontend function that renders it}} shows that
string and falls back to a bare status message when there is none, so a
structured body on these reaches the user as a bare status number.

{{ACCESS_POLICY: **Give it an access rule.** Where the permission rules for a
route or event live, which permission each needs, what an unlisted one needs, and
the test file that covers them. Delete the paragraph if the project has no such
policy.}}

## Changing or removing an API

An endpoint has four consumers. Update them in the same branch.

| Consumer | Where |
| --- | --- |
| The frontend caller | `{{FRONTEND_SERVICES_DIR}}` |
| The mock | `{{MOCK_DIR}}` |
| The tests | `{{TESTS_DIR}}` |
| The architecture docs | {{DOCS_DIR: where the API is documented}} |

Grep for the path before removing it, and for the field name before renaming a
response field: the frontend indexes by string, so a rename that compiles still
breaks the page.

Errors are `HTTPException` with a short readable `detail`, because the
frontend shows `detail` to the user. The technical version goes to the log. A
structured `detail` (a validator returning `{errors, warnings}`, a conflict
returning `{code, message}`) is fine and has to stay stable, since the caller
renders its shape.

## Mock parity

The mock lets a developer without the upstream API drive the UI. It is worth
having only while it answers the way the real upstream API does.

- **Change an endpoint the mock covers, and change the mock in the same commit.**
  {{COVERAGE_TABLE: where the coverage table is}} says which those are.
- **A new endpoint a UI flow depends on goes into the mock too**, or that page
  stops being developable locally. One nothing reaches yet can wait.
- **Pin the contract in a test.** `{{MOCK_TEST_FILE}}` asserts the field names the
  UI reads. The invented values behind them stay unpinned.
- **Copy the real response shape** from {{UPSTREAM_ROUTES: where the upstream
  API defines its responses}}. Put the payload in `{{MOCK_FIXTURES_FILE}}` as a
  constant, with a comment naming the consumer that fixes its shape.
- **Refresh the coverage table** when the covered set moves, and paste the output
  into the mock's README with the date:

  ```bash
  {{COVERAGE_COMMAND}}
  ```

- **Record deliberate differences** from the upstream API in the mock's README.

## Asynchronous work and I/O

- **Every handler is `async`.** One blocking call stalls every connection on the
  process, Socket.IO streams included.
- **CPU and filesystem work goes off the loop**, through `asyncio.to_thread`.
  Image conversion is one case.
- **One client, reused.** `{{UPSTREAM_CLIENT_CLASS}}` owns a single
  `httpx.AsyncClient`. One per request drops pooling and leaks sockets.
- **Every outbound call has a timeout.** The upstream API being down is the
  normal failure and must surface as an error rather than a hung request.

  {{TIMEOUT_EXCEPTIONS: the documented exceptions to this rule, such as
  long-lived SSE relays and large downloads. For each: which module opens its own
  client, which timeout it reads with, and why the default does not fit. Delete
  if there are none.}}
- **Propagate cancellation.** When a client leaves an SSE or Socket.IO stream,
  the task feeding it stops.
- **Background tasks are owned.** Anything started is stopped by the code that
  started it. {{BACKGROUND_TASKS: where background tasks are started and stopped,
  for example the app's lifespan function.}}

## Configuration, validation and errors

- **Configuration lives in `{{SETTINGS_FILE}}`** and comes from the environment.
  No host, port, path or timeout in a handler, no secret in the repo.
- **Validate at the boundary** with pydantic models. Reading `body["name"]` out
  of a raw dict is validation by `KeyError`.
- **Do not swallow exceptions.** `except Exception: pass`, and a bare `except`
  returning a default, both delete the evidence. Catch the specific exception,
  map it to a status code, log the original.
- **Fail where it happened.** Do not substitute a fallback value several layers
  below the caller that needs to know.

## Logging

- `logger.error` for broken, `logger.warning` for degraded, `logger.info` for
  one-off lifecycle lines, `logger.debug` for tracing. Anything per-message or
  per-frame is `debug`.
- **Log once, at the boundary that handles the error.** The same failure logged
  at every layer makes a log nobody reads.
- Include what identifies the call: method, path, upstream host, status.
  {{LOG_EXAMPLE: a function in the project that names what could not be
  reached}} is the pattern.

### What a log must not carry

- **No secrets and no personal data**: passwords, tokens, API keys, session
  ids, cookies, and anything that names or describes a person.
- **No user content above `debug`.** On {{CONTENT_PATHS: the paths that carry
  free text, such as an assistant or voice feature}} that means what the user
  said or typed, transcripts, prompts, the model's replies, tool-call arguments
  and results, text to be spoken, and the error bodies an upstream API or the
  model server sends back, which can echo any of these. Log what identifies the
  event instead: the tool name, argument keys, lengths, durations, the exception
  type, the HTTP status. The services log at `INFO` by default, so a
  `logger.debug` line stays off the journal.
- **Redaction is a second line.** {{REDACTION: where the project redacts logs, if
  it does, and what it hides.}} A redactor cannot recognise a sentence, so the
  rule above is applied where the line is written.

This follows the [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
("Data to exclude"), the
[OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md#capturing-instructions-inputs-and-outputs),
which leave prompts, completions and tool arguments out of telemetry unless
the user opts in, and
[Sentry's guidance](https://docs.sentry.io/platforms/python/data-management/sensitive-data/)
to scrub data before it leaves the application.

## Testing

```bash
{{TEST_COMMANDS: install the test dependencies (first time only), then run the
backend suite, and from which directory}}
```

- **Tests are contract tests.** They pin the field names a consumer reads and the
  status codes it branches on, leaving the fixture values free.
- **A bug gets a test that reproduces it first**, per `CONTRIBUTING.md` §3.
- **Never loosen an assertion or mock something out to reach green.** A failing
  test is a finding: report it and fix the cause.
- **CI runs Python 3.10**, which is what the deployed machine has. A venv on a
  newer interpreter passes suites that fail there. See
  [ci.md](ci.md#reproducing-a-ci-failure-locally).

## Before you call it done

| Check | How |
| --- | --- |
| Tests | {{TEST_COMMAND}}, on Python 3.10 |
| The app still builds | {{BUILD_CHECK: a command that creates the app object, what CI checks}} |
| The mock agrees | Run the mock and exercise the changed flow in the browser without the upstream API |
| Every consumer updated | The four rows in [Changing or removing an API](#changing-or-removing-an-api) |
| Docs updated | {{DOCS_TO_UPDATE: the documents for behaviour, and the mock README's coverage table for a new endpoint}} |
