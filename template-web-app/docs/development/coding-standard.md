# Coding standard

The rules every change to this repository follows: naming, comments, language
style, shell, formatting, tests and CI. It covers the whole repository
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
- **Do not reformat or restyle code you are not otherwise changing.** Report a
  violation you notice (AGENTS.md §3).
- **Bulk changes go in their own pull request**, such as a repository-wide format
  or a rename across files. Each needs agreement first, because it conflicts with
  every open branch.

## 2. General rules

- **Write for the runtime the code meets**: {{RUNTIMES, for example Python 3.10
  (`.python-version`) and the Node in `.nvmrc`}}. A newer local interpreter
  passes code the target machine rejects.
- **Reuse before you write.** Search for a helper, component, route or event that
  already does the job.
- **Fail where it happened.** Do not swallow an exception or substitute a
  default several layers below the code that needs to know.
- **No secrets in the repository.** Configuration comes from the environment;
  `.env` files stay untracked.
- **No generated output in the repository**: build directories, dependency
  directories, virtual environments, caches, models. Lock files are committed.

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

**Describe the code as it is now.** A comment does not restate the code, report
the change that produced it ("added a retry", "fixed per review"), or keep
commented-out code. Git keeps the history.

**State only what you have checked**, against the code or a source the comment
cites. Mark a guess as a guess. A change that makes a comment wrong updates it in
the same commit.

**Do not copy values into a comment.** Name the constant, the issue or the
document that defines the value.

**Keep comments short**, in complete sentences. A comment inside a function body
is three lines or fewer, or up to eight when it records a constraint the code
cannot show. A longer explanation goes in a document under `docs/`, and the
comment links to it. When a block needs a long comment to be understood, try a
clearer name or a smaller function first.

**TODO** comments name an issue: `# TODO(#123): drop once the upstream sends ...`.

**Python docstrings** follow Google style. One line is enough for a
self-evident function. Add `Args`, `Returns` and `Raises` when there is more to
say:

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

## 5. Python

Applies to {{PYTHON_DIRS}}. The backend's own rules (async, configuration,
validation, logging, mock parity) are in
[backend-development.md](backend-development.md).

### Version and typing

- {{PYTHON_VERSION}}. Use what that version has and nothing from a later one
  (for Python 3.10: no `ExceptionGroup`, `tomllib`, `typing.Self`, `StrEnum`).
- Annotate function signatures wherever practical, and variables where the type is
  not obvious.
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
- Types shared across features live in one directory.
- Prefer `const`; never `var`. `===` and `!==` only.
- Errors thrown are `Error` subclasses, never strings or plain objects.

### Vue

- `<script setup lang="ts">` first, then `<template>`, then `<style scoped>`.
- Props and emits typed with `defineProps<...>()` and `defineEmits<...>()`.
- Views stay thin. Logic worth testing goes into a composable, a service or a
  utility module, where the test runner can reach it.
- Shared state lives in a store, or at module level in a composable for
  app-wide UI state.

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

To check a file by hand, without installing anything into the venv:

```bash
uvx ruff format --check <file>
uvx ruff check --select E4,E7,E9,F <file>
```

Name the rule set on the command line, because a recent Ruff enables far more
rules by default. Do not run a formatter over an existing file that is not
already formatted: format your own lines and leave the rest (§1).

## 9. Tests

Where the suites are, how to run them and what a test has to guard are in
[testing.md](testing.md).

- **A behaviour change comes with a test**: a bug with a test that reproduces it
  first, a feature with a test of what it promises.
- **Tests pin the contract**: field names a consumer reads, status codes it
  branches on, the decision a function makes. They do not pin exact wording or
  fixture values.
- **Expected values come from the behaviour you intend.** Take them from the
  issue, the requirement or the contract a consumer relies on, and write them out
  as literals. Do not run the code under test and paste what it returns. When the
  intended behaviour is unclear, ask before you write the test. A
  characterization test, written to record today's behaviour before a refactor,
  says so in its docstring.
- **Test through the public API.** A test that breaks when the code is refactored
  with no change in behaviour is checking the implementation: rewrite it. Use the
  real code where you can, a fake where you cannot, and mock only at a boundary:
  the network, another process or a hardware API.
- **An automated test is deterministic and isolated.** It controls the clock and
  the random seed, waits for a condition in place of a fixed `sleep`, cleans up
  after itself, and passes when run alone or in any order.
- **A flaky test is a bug.** Skip it with a reason that names its issue, and fix
  it. Do not rerun the suite just to get a pass.
- **Check a new test fails without the change.** A test that cannot fail proves
  nothing.
- **Never loosen an assertion, skip a test or mock the failing part to reach
  green.** A failing test is a finding.
- **No external network or real hardware in a CI test.** Use a local fake or a
  stub for the upstream.

## 10. Dependencies

- **Add a dependency only when the standard library or an existing dependency
  cannot do the job.** Check its licence first, and name the licence in the pull
  request.
- Install through the package manager so the lock file moves with the manifest.
  CI installs from the lock file and fails if the two disagree.
- {{WHAT a dependency change needs on a deployed machine}}; say so in the pull
  request.

## 11. CI and deployment

[ci.md](ci.md) lists the jobs and the paths that trigger them. Run the matching
commands locally before you push. Treat a red CI as blocking: fix it, or say in
the pull request why it is red.

**Deployment** is {{manual or automated}}. {{HOW a merged change reaches a
machine, and which step waits for approval (AGENTS.md §10).}}

## 12. Commits, branches and pull requests

Commits, branches and pull requests follow
[CONTRIBUTING.md](../../CONTRIBUTING.md) §2 to §5. Formatting and behaviour
changes go in separate commits.
