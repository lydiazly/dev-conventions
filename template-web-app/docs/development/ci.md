# Continuous Integration

GitHub Actions runs on every pull request to `main`, and on pushes to `main`.
Config: `.github/workflows/ci.yml`.

Fill in the `{{...}}` placeholders from the workflow, and add one row to the
table below for each job it defines.

## The jobs

| Job | What it does | Runs when |
| --- | --- | --- |
| `changes` | Works out which subsystems the PR touched | Always |
| `backend` | Installs {{BACKEND_REQUIREMENTS, for example `requirements.txt` and `requirements-dev.txt`}}, imports the backend and builds the app ({{APP_FACTORY, for example `create_app()`}}), then runs `pytest`, all on **Python 3.10** from the `python:3.10-slim` image pinned by digest, checked against `.python-version` | Only if {{BACKEND_PATHS}} changed |
| `frontend` | `npm ci`, checks `package-lock.json` is what the pinned npm writes, then `npm run build` ({{BUILD_STEPS, for example type check plus Vite}}) and `npm run test`, all on the Node in **`.nvmrc`** | Only if {{FRONTEND_PATHS}} changed{{, plus any other file the bundle builds in}} |
| {{JOB: any further job, for example a second service's unit tests}} | {{WHAT it installs and runs, and on which runtime}} | Only if {{ITS_PATHS}} changed |
| `ci` | Aggregates the results of the jobs above into one pass/fail | Always |

## The path filter

The `changes` job turns the list of changed files into one true/false output per
subsystem, with a regular expression for each. On a pull request it diffs
`HEAD` against the base commit. On a push to `main` there is no base, so every
output is true and every job runs.

The filter lives in the workflow between `# BEGIN path-filter` and
`# END path-filter` markers, and {{PATH_FILTER_TEST, for example
`.github/test_path_filter.sh`}} extracts that block and checks it against a
list of file paths, so the test cannot drift from what CI runs. The workflow
file itself is in every subsystem's pattern, so editing it runs every job.

**A new job, or a new path for an existing job, updates the workflow, the path
filter's test and this document together.**

## What this changes for pull requests

- **Several checks appear, and `ci` is the one to read.** It is green only if
  nothing above it failed.
- **Jobs you did not affect are skipped rather than failed.** A docs-only PR
  finishes in seconds.
- **Every job has a time limit**, which fails `ci` when reached:
  the test jobs stop after {{TEST_TIMEOUT_MINUTES}} minutes, `changes` and `ci`
  after {{GATE_TIMEOUT_MINUTES}}. Each test job takes {{TYPICAL_RUNTIME, for
  example under 3 minutes}}, so a job that reaches the limit has a hung test.
  Its log stops at the last test file that started. Without a limit GitHub
  stops a job after 6 hours.
- {{BRANCH_PROTECTION: whether a red `ci` blocks merging. If branch protection
  is unavailable on the plan tier, say the check is advisory and who acts on it,
  per [CONTRIBUTING.md](../../CONTRIBUTING.md) §4.}}
- {{LINT_IN_CI: whether CI has a lint step, and which files are not checked at
  all, for example shell scripts.}}
- {{NOT_IN_CI: a test suite that exists but does not run in CI, why it needs
  something CI lacks (hardware, models, a service), and how it is run by hand.}}
- **CI runs `npm ci`, and `npm install` rewrites `package-lock.json`** when it
  disagrees with `package.json`. A build that runs `npm install` on a deployed
  machine can therefore leave the lock modified. That is a repair and it belongs
  in a commit: a committed lock file that is not what the pinned npm writes
  fails CI. Delete this bullet if no script runs `npm install`.

What a test has to guard, and what the suites do not cover, is in
[testing.md](testing.md).

## Turning CI off and on, and reading the limits

These need the GitHub CLI (`gh`), logged in with write access to the repository.
Name the workflow by its file, `ci.yml`: `gh` does not find a disabled workflow
by its name `CI`.

```bash
# Is CI on? Shows `active` or `disabled_manually`.
gh workflow list --all

# Turn CI off, and back on. This repository only; nothing runs while it is off,
# so a pull request opened meanwhile shows no checks.
gh workflow disable ci.yml
gh workflow enable ci.yml

# Each job's time limit, as main has it, and as this checkout has it
gh workflow view ci.yml --yaml | sed -n '/^jobs:/,$p' | grep -E '^  [a-z-]+:$|timeout-minutes'
sed -n '/^jobs:/,$p' .github/workflows/ci.yml | grep -E '^  [a-z-]+:$|timeout-minutes'
```

A job's limit is its `timeout-minutes` in `ci.yml`, changed by a pull request
like any other edit to the workflow.

## Reproducing a CI failure locally

```bash
# backend: from a venv with the requirements installed
cd {{BACKEND_DIR}} && python -c "{{APP_IMPORT_CHECK, for example from backend.app import create_app; create_app()}}" && python -m pytest

# backend: in the exact Python version CI uses, when local passes but CI fails
docker run --rm -v "$PWD/{{BACKEND_DIR}}:/src:ro" python:3.10-slim@sha256:{{IMAGE_DIGEST}} bash -c '
  mkdir /app && cd /src && tar cf - --exclude=.venv . | (cd /app && tar xf -)
  cd /app && pip install -r requirements.txt -r requirements-dev.txt \
    && python -c "{{APP_IMPORT_CHECK}}" \
    && python -m pytest'

# frontend: npm ci, to match CI (npm install would rewrite the lock)
cd {{FRONTEND_DIR}} && npm ci && npm run build && npm run test

# {{JOB}}: the command that job runs, from the repository root
{{COMMAND}}

# the path-filter logic itself
bash {{PATH_FILTER_TEST, for example .github/test_path_filter.sh}}
```

## Design rationale

- **One workflow, a `changes` job and a `ci` gate.** `on.pull_request.paths`
  filters a whole workflow. A required check whose workflow was filtered out
  stays "Expected" and blocks the pull request, while a job skipped by `if:`
  inside a workflow that ran reports `skipped`, which a required check accepts.
  So `changes` always runs, each subsystem job is gated on its outputs, and `ci`
  aggregates them. Two workflows with native `paths:` filters were rejected
  (their checks are either advisory or hang on docs-only PRs), and so was no
  filtering at all (every pull request pays for every job).
- **`ci` carries `if: always()`.** Without it, `ci` is itself skipped whenever
  a job it needs is skipped, which brings the stuck "Expected" check back.
  `success` and `skipped` pass; `failure` and `cancelled` fail.
- **No third-party actions for path filtering.** It is a few lines of bash,
  tested by {{PATH_FILTER_TEST}}, so there is no action such as
  `dorny/paths-filter` to vet and pin. Only GitHub's own `actions/*` are used.
- **Values reach `run:` scripts through `env:`.** A GitHub Actions expression (the
  `$` followed by double braces) inside `run:` is pasted into the script before
  bash runs it, which allows script injection.
- **Branch protection.** {{BRANCH_PROTECTION_STATUS: whether it is configured,
  and why not if it is not.}} When it is enabled, require `ci` and nothing else:
  the subsystem jobs skip legitimately, and requiring them recreates the stuck
  check. Ban ad-hoc `[skip ci]` at the same time, since a skipped run creates no
  `ci` check.
