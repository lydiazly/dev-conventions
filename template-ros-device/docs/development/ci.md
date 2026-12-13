# Continuous Integration

GitHub Actions runs on every pull request to `main`, and on pushes to `main`.
Config: `.github/workflows/ci.yml`.

The orienting summary lives in {{LINK to the CI summary in the repository
README}}; this file is the detail.

## The jobs

| Job | What it does | Runs when |
| --- | --- | --- |
| `changes` | Works out which subsystems the PR touched | Always |
| {{TEST_JOB}} | {{WHAT it does: which requirements files it installs, which test command it runs, on which Python.}} Runs on **Python 3.8**, the robot's own interpreter, inside the `python:3.8-slim` container pinned by digest (the runner's own Ubuntu has no 3.8) | Only if {{PATHS: the directories and files whose change makes the job run}} changed |
| `ci` | Aggregates the results into one pass/fail | Always |

## What this changes for pull requests

- **Three checks appear, and `ci` is the one to read.** It is green only if
  nothing above it failed.
- **Jobs you did not affect are skipped rather than failed.** A docs-only PR
  skips {{TEST_JOB}} and finishes quickly. Touching `.github/workflows/ci.yml`
  runs it, so a change to the workflow is always tested.
- **Every job has a time limit**, which fails `ci` when reached: {{TEST_JOB}}
  stops after {{MINUTES}} minutes, `changes` and `ci` after {{MINUTES}}.
  {{TEST_JOB}} takes about {{MINUTES}} minutes, so a job that reaches the limit
  has a hung test. Its log stops at the last test file that started. Without a
  limit GitHub stops a job after 6 hours.
- **{{WHETHER a red `ci` blocks merging, and why.}}** Acting on a red check is
  {{ROLE}}'s job, per [CONTRIBUTING.md](../../CONTRIBUTING.md) §4.
- **{{TESTED_SUBSYSTEMS: which subsystems CI tests.}}** {{NOT_TESTED: which
  subsystems and test directories CI does not build or run, with the command to
  run them by hand after a change. A ROS 2 workspace needs a ROS 2 toolchain, so
  it is built and tested on a Foxy machine.}}
- **Not done, each its own decision:** {{NOT_DONE: for example a lint step, a
  lockfile so that a run does not resolve version ranges afresh, a `colcon`
  build of the ROS workspace in a ROS 2 container.}}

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
# API service: everyday run
cd {{API_DIR}} && python -m pytest

# API service: in the exact Python version CI uses, when local passes but CI fails
docker run --rm -v "$PWD/{{API_DIR}}:/src:ro" python:3.8-slim bash -c '
  mkdir /app && cd /src && tar cf - --exclude=.venv . | (cd /app && tar xf -)
  cd /app && pip install -r requirements.txt -r requirements-dev.txt && python -m pytest'

# the path-filter logic itself
bash .github/test_path_filter.sh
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
  tested by `.github/test_path_filter.sh`, so there is no action such as
  `dorny/paths-filter` to vet and pin. Only GitHub's own `actions/*` are used.
- **Values reach `run:` scripts through `env:`.** A `${{ }}` expression inside
  `run:` is pasted into the script before bash runs it, which allows script
  injection.
- **Branch protection** {{STATE: configured or not, and why}}. If `ci` is made
  required, require it and nothing else: a path-gated job such as {{TEST_JOB}}
  skips legitimately, and requiring it recreates the stuck check. Ban ad-hoc
  `[skip ci]` at the same time, since a skipped run creates no `ci` check.
