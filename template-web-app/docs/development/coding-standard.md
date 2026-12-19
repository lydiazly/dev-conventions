# Coding standard

The rules every change to this repository follows: naming, comments, language
style, shell, formatting, tests, CI and review. It covers the whole repository
and links to the area documents for the detail:

| Area | Detail lives in |
| --- | --- |
| Frontend design, components, accessibility, async, console | [frontend-development.md](frontend-development.md) |
| Text on a page | [i18n-development.md](i18n-development.md), [ui-translations.md](ui-translations.md) |
| Backend, APIs, the mock | [backend-development.md](backend-development.md) |
| Tests | [testing.md](testing.md) |
| CI | [ci.md](ci.md) |
| Releases | [releases.md](releases.md) |
| Issues, commits, pull requests, bugs, versioning | [CONTRIBUTING.md](../../CONTRIBUTING.md) |

Where this document and an area document disagree, the area document wins and
this one is corrected.

{{SIBLING_REPOS: if other repositories keep their own copy of this standard,
say which, and that the shared rules are kept the same in all of them.}}

Sections 5 and 6 are language sections. Keep the ones the project uses, and
replace the rest with its own.

## 1. Scope and existing code

- **New and changed code follows this standard**, even where the code around it
  does not. Existing code is not a template: check a pattern against this
  standard before you copy it.
- **A refactor or redesign may replace the current structure.** AGENTS.md §3 says
  what to settle before it starts.
- **Do not reformat or restyle code you are not otherwise changing.** A style
  fix mixed into a feature buries the real change in the diff.
- **A violation you walk past is reported**, and becomes a GitHub issue if it is
  worth tracking (AGENTS.md §3).
- **Bulk changes go in their own pull request**: a repository-wide format, an
  import sort, a rename across files. Each needs agreement first, because it
  conflicts with every open branch.

## 2. General rules

- **The code is the source of truth.** Check a document or comment against the
  code before you rely on it.
- **Write for the runtime the code meets**: {{RUNTIMES, for example Python 3.10
  (`.python-version`) and the Node in `.nvmrc`}}. A newer local interpreter
  passes code the target machine rejects.
- **Smallest change that solves the problem.** No speculative options, no
  abstraction with one caller, no handling for cases that cannot occur.
- **Reuse before you write.** Search for a helper, component, route or event that
  already does the job. Name where the lists are kept.
- **Fail where it happened.** Do not swallow an exception or substitute a
  default several layers below the code that needs to know.
- **No secrets in the repository.** Configuration comes from the environment;
  `.env` files stay untracked.
- **No generated output in the repository**: build directories, dependency
  directories, virtual environments, caches, models. Lock files are committed
  and kept in step with their manifests.

## 3. Naming

| Thing | Convention | Example |
| --- | --- | --- |
| Python module, package, function, variable | `snake_case` | `device_registry.py`, `get_context()` |
| Python class, pydantic model | `PascalCase` | `DeviceContext` |
| Python constant | `UPPER_SNAKE_CASE` | `STREAM_TIMEOUT` |
| Python private name | leading underscore | `_unreachable_detail` |
| Python test file | `tests/test_<behaviour as a sentence>.py` for a new file; existing `test_<subject>.py` files keep their names | `test_a_silent_stream_is_reopened.py` |
| TS file, function, variable | `camelCase` | `buildUrl` |
| TS type, interface, class | `PascalCase` | `ApiError` |
| TS module constant | `UPPER_SNAKE_CASE` | `REQUEST_ID_HEADER` |
| TS test file | `<module>.spec.ts` beside the module | `cameras.spec.ts` |
| Vue component file | `PascalCase.vue` | `StatusBanner.vue` |
| Shell script | `snake_case.sh`. A systemd unit and its template keep the unit's `kebab-case` name | `after_pull.sh`, `my-service.service.template` |
| HTTP path | `/api/<domain>/<resource>`, plural nouns, verb in the method | `GET /api/orders/items` |
| JSON field | `snake_case` | `device_id` |
| Environment variable | `UPPER_SNAKE_CASE` | `UPSTREAM_URL` |
| Document | `kebab-case.md` under `docs/` | `coding-standard.md` |
| Branch | `<type>/<what-it-does>`, kebab-case | `fix/list-loads-without-a-refresh` |

Delete the rows for languages the project does not use. A name says what a thing
is or does in the domain's words. Avoid abbreviations a newcomer would have to
look up, and generic names such as `data`, `info`, `handle` or `manager` without
a qualifier.

## 4. Comments and docstrings

All comments, docstrings, identifiers and commit messages are in English.

**A comment says why.** The code already says what it does. Write a comment for:

- a constraint the code cannot show: a device's behaviour, a browser quirk, a
  protocol rule, a timing;
- a choice that looks wrong and is deliberate, with the reason;
- the issue behind a workaround, as `#123` for this repository or a full URL for
  another one.

Do not write comments that restate the code, narrate history ("changed from X
to Y"), or carry commented-out code. Git keeps the history.

**Keep comments true.** A change that makes a comment wrong updates or removes
it in the same commit.

**State only what you have checked.** Before you write what a comment says about
this code, another module, a caller or the hardware, check it against the code
or against a source the comment cites. Leave out a guess, or mark it as a guess
and name the issue that will resolve it.

**Describe the code as it is now.** A comment does not report the change that
produced it ("added a retry", "fixed per review") and is not addressed to the
reviewer. That belongs in the commit message or the pull request.

**Do not copy values into a comment.** Where a comment needs a value, a list of
callers, a port or a timeout, it names the constant, the issue or the document
that defines it. A copied value goes out of date when the original changes.

**Keep comments short.** A comment inside a function body is three lines or
fewer. A comment that records a constraint the code cannot show, of the kinds
listed above, or a concurrency or safety invariant, may be up to eight lines,
and names the issue or source behind it where there is one. An explanation that
needs more, or that spans several files, goes in a document under `docs/`, and
the comment links to it. Do not split one explanation into several adjacent
comments to stay under the limit. A docstring opens with a one-sentence summary
and documents only the function's contract. When a block needs a long comment to
be understood, try a clearer name or a smaller function first.

**Write complete sentences** that a developer can follow without the
conversation or the pull request that produced the code.

**TODO** comments name an issue: `# TODO(#123): drop once the upstream sends ...`.
A TODO without an issue is lost.

**Python docstrings** follow Google style. A one-line docstring is enough for a
short, self-evident function. Use the multi-line form with `Args`, `Returns` and
`Raises` when there is more to say:

```python
# Illustrative; not a function in this repository.
async def publish_plan(plan_id: str, device: DeviceContext) -> PublishResult:
    """Write a plan's files to the device and record the deployment.

    The database records a deployment only after the device confirms the
    files, so a failed write leaves the previous deployment in place.

    Args:
        plan_id: The plan to deploy.
        device: The plan's device context.

    Returns:
        What was written and the version recorded.

    Raises:
        HTTPException: 409 when the device is busy.
    """
```

Every module starts with a docstring of one or two sentences saying what it
holds.

**TypeScript** uses `/** ... */` on exported functions, classes and types whose
behaviour is not evident from the name and signature, and `//` inside a body.
Point to one file in the project as the pattern: the doc comment says what the
thing guarantees and why it exists.

## 5. Python

Applies to {{PYTHON_DIRS}}. The backend's own rules (async, configuration,
validation, logging, mock parity) are in
[backend-development.md](backend-development.md).

### Version and typing

- {{PYTHON_VERSION}}. Use what that version has and nothing from a later one
  (for Python 3.10: no `ExceptionGroup`, `tomllib`, `typing.Self`, `StrEnum`).
- Annotate function signatures wherever practical (AGENTS.md §6), and
  variables where the type is not obvious.
- `str | None`, never `Optional[str]`. Built-in generics (`list[int]`,
  `dict[str, Any]`), never `typing.List` or `typing.Dict`. Import abstract types
  from `collections.abc`.
- Validate data at the boundary with pydantic models. Pass the validated
  model on; code past the boundary does not index raw dicts.

### Structure

- Imports at the top of the module, in three groups separated by a blank line:
  standard library, third party, this repository. Inside a package, import
  its own modules relatively.
- One concept per module. Split a module that grows past one responsibility.
- Module-level `logger = logging.getLogger(__name__)`. No `print()` outside
  command-line scripts.
- Paths with `pathlib.Path`. Text files opened with `encoding="utf-8"`.
- Times in UTC on the wire and in storage: `datetime.now(timezone.utc)`, never a
  naive `datetime.now()`.

### Errors

- Catch the specific exception you can handle, close to where it is raised.
  No bare `except:`, no `except Exception: pass`.
- Re-raise with context: `raise HTTPException(...) from exc`.
- Log once, at the boundary that handles the error, with what identifies the
  call (method, path, upstream, status).
- An HTTP error is an `HTTPException` with a short, readable `detail`, because
  the user sees it.

### Async

- Every handler is `async`. Blocking I/O and CPU work go through
  `asyncio.to_thread`.
- Every outbound call has a timeout. List the documented exceptions (long-lived
  streams, downloads) in the backend document.
- A task you start has an owner that stops it.
- Shared state touched from several tasks is documented in one place. Read it
  before adding a background task.

## 6. TypeScript and Vue

Applies to {{FRONTEND_DIR}}. Design, accessibility, layout, async and console
rules are in [frontend-development.md](frontend-development.md); text on a page
is in [i18n-development.md](i18n-development.md).

### TypeScript

- `strict` is on, together with `noUnusedLocals`, `noUnusedParameters` and
  `noFallthroughCasesInSwitch`. Do not weaken them.
- No `any` in new code. Use `unknown` and narrow it, or write the type.
  `@ts-ignore` is not used; `@ts-expect-error` with a comment saying why, when
  there is no alternative.
- Types shared across features live in one directory. A type used by one module
  stays in it.
- Import through the path alias for anything outside the current feature
  directory.
- Prefer `const`. `let` only when the variable is reassigned; never `var`.
- `===` and `!==` only.
- Errors thrown are `Error` subclasses, never strings or plain objects.
- HTTP goes through the one wrapper the project provides, not a bare `fetch`.

### Vue

- `<script setup lang="ts">` first, then `<template>`, then `<style scoped>`.
- Props and emits typed with `defineProps<...>()` and `defineEmits<...>()`.
- Views stay thin. Logic worth testing goes into a composable, a service or a
  utility module, where the test runner can reach it.
- Shared state lives in a store, or at module level in a composable for
  app-wide UI state.
- Styles come from the project's tokens and classes. No hard-coded colours,
  fonts or radii.
- Text on the page goes through the translation function. Values sent, saved or
  compared are never translated.
- Everything a component starts (timer, listener, subscription,
  `AbortController`, `requestAnimationFrame`) is released in `onUnmounted`.

## 7. Shell scripts

{{SCOPE: the directories that hold shell scripts.}}

- `#!/usr/bin/env bash` and `set -euo pipefail` at the top. A script that has to
  carry on after a failing check uses `set -uo pipefail` and says why.
- A header comment: what the script does, how to call it, what it changes on the
  machine.
- A script that changes the machine reports by default, or offers a report-only
  flag (for example `--check`). Destructive or privileged steps are explicit.
- Quote every expansion (`"$var"`).
- Resolve paths from the script's own location, never from the caller's working
  directory.
- Check new or changed scripts with `shellcheck` when it is available.

## 8. Formatting and linting

State here which formatter and linter the project uses, and whether CI enforces
them. If a tool is chosen but not adopted yet, say so, and describe the target
style.

| Language | Target |
| --- | --- |
| Python | `ruff format`, line length 88 |
| Python | `ruff check --select E4,E7,E9,F` (syntax, imports, undefined and unused names) |
| TypeScript, Vue | {{STYLE, for example 2-space indent, single quotes, no semicolons, trailing commas, about 100 columns}} |
| YAML, JSON | 2-space indent |
| Markdown | Prose wrapped at about 80 columns |

**Python.** Write new code to the Ruff style within 88 columns. To check a file
by hand, without installing anything into the venv:

```bash
uvx ruff format --check <file>
uvx ruff check --select E4,E7,E9,F <file>
```

Name the rule set on the command line, because a recent Ruff enables far more
rules by default. Do not run `ruff format` over an existing file that is not
already formatted: format your own lines by hand and leave the rest (§1).

**Editor settings.** Trim trailing whitespace, end every file with a newline,
use LF line endings, and do not let the editor reformat files on save unless
the file already matches the target style.

## 9. Tests

Where the suites are, what a test has to guard, and their conventions are in
[testing.md](testing.md).

- **A behaviour change comes with a test**: a bug with a test that reproduces it
  first, a feature with a test of what it promises.
- **Tests pin the contract**: field names a consumer reads, status codes it
  branches on, the decision a function makes. They do not pin exact wording,
  styling or fixture values.
- **Expected values come from the behaviour you intend.** Take a test's cases
  and expected values from the issue, the requirement or the contract its
  consumer relies on, and write them out as literals. Do not run the code under
  test and paste what it returns. Do not take them from a document, a comment or
  a design until you have checked it against the code and the issue, because any
  of them can be out of date (AGENTS.md §1). When these disagree, or the
  intended behaviour is unclear, ask before you write the test. A
  characterization test, written to record today's behaviour before a refactor,
  says so in its docstring.
- **Test through the public API.** Check the result or the state a caller sees.
  A test that breaks when the code is refactored with no change in behaviour is
  checking the implementation: rewrite it. Use the real code where you can, a
  fake where you cannot, and mock only at a boundary: the network, another
  process or a hardware API.
- **An automated test is deterministic and isolated.** It sets the clock and the
  random seed it depends on, waits for a condition with a timeout in place of a
  fixed `sleep`, creates and removes its own files and state, and passes when
  run alone or in any order.
- **A flaky test is a bug.** Open an issue, skip the test with a reason that
  names the issue, and fix it. Do not rerun the suite or CI just to get a pass.
  Every skip or expected failure names its issue.
- **Check a new test fails without the change.** Revert the fix or break the
  code and see it go red. A test that cannot fail proves nothing.
- **Never loosen an assertion, skip a test or mock the failing part to reach
  green.** A failing test is a finding.
- **Location.** {{WHERE each suite lives, for example backend tests in
  `tests/test_*.py`, frontend specs beside the module as `*.spec.ts`.}}
- **No external network or real hardware in a CI test.** Use a local fake or a
  stub for the upstream.

```bash
{{COMMANDS that run each suite, and from which directory}}
```

## 10. Dependencies

- **Add a dependency only when the standard library or an existing dependency
  cannot do the job.** Each one is code to audit and a licence to record.
- Runtime packages and test or tooling packages are declared in separate files,
  in the component that uses them.
- Install through the package manager so the lock file moves with the manifest.
  CI installs from the lock file and fails if the two disagree.
- Check a new dependency's licence before adding it, and name the licence in
  the pull request.
- {{WHAT a dependency change needs on a deployed machine}}; say so in the pull
  request.

## 11. CI and deployment

**CI** is {{CI_SYSTEM and the workflow file}}, on every pull request to `main`
and every push to `main`. [ci.md](ci.md) has the detail.

| Job | Runs |
| --- | --- |
| {{JOB}} | {{WHAT it runs, and on which runtime}} |
| `ci` | Aggregates the above; the one check to read |

- Jobs run only when their paths change. Run the matching commands locally
  before you push.
- {{WHETHER a red CI blocks the merge.}} Treat it as blocking either way: fix
  it, or say in the pull request why it is red.
- A new job, or a new path for an existing job, updates the workflow, the path
  filter's test and the CI document together.
- Every job sets `timeout-minutes`, a new one included.

**Deployment** is {{manual or automated}}. {{HOW a merged change reaches a
machine, and which step waits for approval (AGENTS.md §10).}}

Version numbers follow [CONTRIBUTING.md](../../CONTRIBUTING.md) §6: no bump for
an ordinary change.

## 12. Commits, branches and pull requests

The process is in [CONTRIBUTING.md](../../CONTRIBUTING.md) §2 to §5. In short:

- One branch per issue, cut from the current `origin/main`, named
  `<type>/<what-it-does>`.
- Conventional Commits: `type(scope): summary`, imperative, lower case, no
  trailing period, ideally 72 characters or fewer. Types: `feat`, `fix`,
  `docs`, `chore`, `refactor`, `test`. The scope is optional.
- One logical change per commit. Formatting and behaviour in separate commits.
- `Fixes #<n>` closes the issue on merge; `Refs #<n>` links it.
- The pull request targets `main` and explains what changed, why, and how it was
  verified, so a reviewer who has not opened the issue can follow it.
- Documents and comments the change makes wrong are updated in the same branch
  (AGENTS.md §9).

## 13. Review checklist

Before asking for review, and when reviewing:

| Check | |
| --- | --- |
| Scope | Every changed line serves the issue. No drive-by reformatting |
| Runtime | Runs on {{the pinned runtimes}} |
| Types | Signatures annotated; no new `any` |
| Errors | No swallowed exception; errors reach the user as a readable sentence and the log with detail |
| Tests | New behaviour tested; the test fails without the change; suites pass locally |
| API | Existing API checked first; callers, mocks, tests and docs updated together |
| UI | {{UI checks, for example themes, small screens, keyboard, contrast, zoom, clean console}} |
| Text | Every visible string goes through the translation function, with an entry in each language |
| Formatting | New code follows the target style in §8; no whole-file reformatting |
| Docs | Affected documents and comments updated; translated counterparts kept in step |
| Secrets | No credentials, tokens or `.env` content in the diff |
