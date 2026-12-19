# AGENTS.md

This file holds the canonical agent instructions for this repo. `CLAUDE.md`
imports it, so add rules here.

In this file, **the developer** means the person working with the agent in the
current session, and **user** means someone who uses the product. The approvals
that §5 and §10 require apply to every task, however small.

## This project

{{PROJECT: one paragraph on what the project is and how the repositories relate.
List each related repository with one line on what it holds. Delete the list if
there is only one repository.}}

A fix that spans repositories needs an issue in each, cross-linked. Nothing that
changes a machine outside the repository happens without the developer's
approval (§10).

{{NAMING: brand and terminology rules, such as how a product name is spelled and
which domain keeps which form. Delete the paragraph if there are none.}}

## What to read before you start

This file applies to every task. The rules for a particular area live under
`docs/` and are read when the work touches that area. Read the rows that apply
before you write code; skip the ones that do not.

| What you are changing | Read first |
| --- | --- |
| Any code | [`docs/development/coding-standard.md`](docs/development/coding-standard.md) |
| Anything under {{FRONTEND_DIR, for example `frontend/`}} | [`docs/development/frontend-development.md`](docs/development/frontend-development.md) |
| Text shown on a page, or code that shows it | [`docs/development/i18n-development.md`](docs/development/i18n-development.md), then [`docs/development/ui-translations.md`](docs/development/ui-translations.md) for the entry format and the glossary |
| Anything under {{BACKEND_DIR, for example `backend/` and the mock of the upstream API}} | [`docs/development/backend-development.md`](docs/development/backend-development.md) |
| Any API, whether adding, changing or removing one | The backend document above |
| A bug of any kind | [`CONTRIBUTING.md`](CONTRIBUTING.md) §3 and [`docs/development/bug-doc-template.md`](docs/development/bug-doc-template.md) |
| Tests, or a red CI job | [`docs/development/coding-standard.md`](docs/development/coding-standard.md#9-tests) §9, [`docs/development/testing.md`](docs/development/testing.md) and [`docs/development/ci.md`](docs/development/ci.md) |
| `scripts/`, `systemd_services/`, or how a machine is set up | {{LINK to the setup guide}} |
| Cutting a release or tagging a version | [`docs/development/releases.md`](docs/development/releases.md) |
| A subsystem you do not know yet | Its document in `docs/architecture/`, indexed by [`docs/README.md`](docs/README.md) |

## 1. Think Before Coding

**Settle what you can, and ask about the rest.** Where the code, a document
checked against it, or a sensible default answers a question, decide, and state
the assumption in your report. Ask when the request can be read in
more than one way and the readings lead to different behaviour, when the request
and the code disagree, and before anything that is hard to undo. If a simpler or
sounder approach than the one asked for exists, say so before you start.

**The code is the source of truth.** Documents, comments, issues and pull
request descriptions, in any repo, can be out of date or wrong. Check one
against the code before you rely on it. Where they disagree, the code says what
the system does: correct the text if your change covers it, report it per §3 if
it does not, and ask when it is the code that looks wrong.

**Know the runtime.** Before you write or run code, check which interpreter or
toolchain it will meet, and write for that, not for the newest one on your
development machine.

| Machine | OS | Language runtime | Other platform versions |
| --- | --- | --- | --- |
| {{MACHINE}} | {{OS and version}} | {{for example Python 3.10, pinned in `.python-version`}} | {{for example a framework or distro}} |

Check a machine with {{COMMANDS, for example `python3 --version`}}. Run code with
the environment it belongs to ({{for example `service/.venv`}}) and go by that
environment's own version: a development machine's system interpreter may be
newer, and it lacks the packages.

**Use uv for Python environments.** On a development machine, run these from
the directory the venv belongs to:

```sh
uv venv --seed --python {{PYTHON_VERSION, for example 3.10}} .venv
uv pip install --python .venv/bin/python -r requirements.txt
uvx <tool>    # run a tool such as ruff without installing it
```

Always pass `--seed`. Call pip as `.venv/bin/python -m pip`, never as a bare
`pip`. A script that builds a venv uses uv when it is on `PATH` and falls back
to `python3 -m venv` when it is not.

**If uv is missing** (`uv --version` fails), ask the developer whether to
install it, with the command for the machine's OS from the
[uv installation guide](https://docs.astral.sh/uv/getting-started/installation/#installation-methods):
`brew install uv` on macOS, the standalone installer on Linux, and
`winget install --id=astral-sh.uv -e` on Windows. Wait for the answer (§10). If
the developer declines, use `python3 -m venv` and say which Python version the
venv got.

## 2. Simplicity First

Write the smallest change that solves the problem properly: no options,
configuration or abstraction nobody asked for, and no handling for cases that
cannot occur. A workaround that leaves the defect in place does not count as
the smaller change.

## 3. Scope and Existing Code

**Every changed line traces to the developer's request**, or to the root cause
that request led you to. Remove what your change made unused, and leave
unrelated code, comments and formatting as they are.

**New and changed code follows the standards** in
[coding-standard.md](docs/development/coding-standard.md) and the frontend and
backend documents, even where the code around it does not. Existing code is not a
template: check a pattern against the standards before you copy it.

**A refactor or redesign starts from what the system has to do.** The current
structure, names and patterns do not limit it. Before you start, agree with the
developer which behaviour and contracts have to stay, and check those before and
after. Update the documents that describe the old structure in the same branch.

**Fix the cause.** When the defect sits in existing code, fix it there instead
of working around it in your own code. If the proper fix goes beyond the request,
such as a refactor across several callers, say what it would change and why
before you start, and keep it in its own commit or pull request.

**A problem you notice outside the request is reported** with the work: what it
is, where, and what a fix would take. Propose a GitHub issue for anything worth
tracking, and open it once the developer says so (§5). Do not fix it in passing.

## 4. Verification

**Turn the request into a check before you write code**: a test that fails
until the bug is fixed, a test of what a feature promises, or a page to open and
use. Then work until the check passes.

Run the suites the change touches, as
[testing.md](docs/development/testing.md) lists them, and {{TYPE_CHECK_COMMAND,
for example `npm run build`}} after a frontend change. For anything a page shows,
also open the page and use the changed part, including what it shows when the
service behind it is unavailable.

**Tests check what the code should do.** Take expected values from the issue,
the requirement or the contract a consumer relies on, never from what the code
under test returns. Tests must not use real hardware, the network, the
wall clock or a fixed sleep. The rules are in
[coding-standard.md §9](docs/development/coding-standard.md#9-tests).

**Before you call a change done:**
- Look for what it could break or hide: other callers, the other repositories,
  a deployed machine, and the failure paths as well as the working one. Say what
  you checked and what you could not.
- Check the evidence is not circular. A test whose expected value comes from
  the code under test, a document quoted as proof of the behaviour it was
  written to describe, or a fix confirmed only by the log line it added proves
  nothing.
- Bring the documents and comments it affects up to date (§9).

**Report the outcome.** End with what changed, why, the result and its
evidence, and the next step, in a few lines. How you got there is not part of
it.

## 5. Git & Commits

Commits, pull requests and merges follow `CONTRIBUTING.md` §2 to §5. On top of
that, as an agent:

**Ask before anything that leaves the working tree.** Each `git commit`,
`git push`, `gh pr create` and `gh issue create` needs its own go-ahead from the
developer, whatever skill or workflow is running. Editing files locally needs
none.

**Start every branch in its own worktree.** The main checkout stays on `main`.
From the top of the main checkout, create the branch and its worktree together
under `.claude/worktrees/`, in place of the `git checkout -b` in
`CONTRIBUTING.md` §2, and work there:

```sh
git fetch origin
git worktree add --no-track -b <branch> .claude/worktrees/<name> origin/main
```

A new worktree has none of the main checkout's gitignored files, such as its
build output and virtual environments. Its branch has no upstream, so the first
push is `git push -u origin <branch>`. Creating a worktree is local work and
needs no go-ahead.

**Tell the developer about unfinished work.** When you start in a repo and
before you report a task finished, list any work that has not reached a pull
request, yours or not:

- uncommitted changes and stashes: `git status`, `git stash list`
- worktrees, including stale ones marked `prunable`: `git worktree list`
- local branches with no upstream, or ahead of it: `git branch -vv`
- branches with commits and no pull request: `gh pr list --state all --head <branch>`

Leave it as it is: committing, stashing, deleting or pruning any of it needs the
developer's go-ahead.

**Do not leave work for more than two days.** If uncommitted changes, untracked
files or unpushed branches, worktrees included, are more than two days old, ask
the developer whether to commit or push them, and wait for their answer before
going on.

**Before you open a PR,** go through the checklist in `CONTRIBUTING.md` §2, and
ask the developer whether an agent should review the change first.

**After the merge, remove the worktree.** When the developer tells you a pull
request is merged, confirm it landed (`CONTRIBUTING.md` §4), then, from the main
checkout:

```sh
git worktree remove .claude/worktrees/<name>
git pull
git branch -d <branch>
```

`git worktree remove` refuses a worktree with modified or untracked files:
report them and leave the worktree, since `--force` needs the developer's
go-ahead. It deletes the worktree's ignored files without asking, so first copy
out anything written there that is worth keeping, such as recorded data. Remove
only that pull request's worktree, and leave the others as they are.

## 6. Python Style

Python follows [coding-standard.md](docs/development/coding-standard.md) §5 and
§8: type annotations wherever practical, Google-style docstrings, and Ruff's
style within 88 columns for the lines you write. Replace this section if the
project's language is not Python.

## 7. Bug Handling

Handle a bug, and write and post its bug doc, per `CONTRIBUTING.md` §3. Posting
the doc on the issue is outward-facing, so it waits for the developer's go-ahead
(§5).

## 8. Superpowers specs & plans

Keep this section only if the project uses the superpowers skills.

Write superpowers design specs to `.superpowers/specs/` and implementation plans
to `.superpowers/plans/`, named `YYYY-MM-DD-<name>.md`, in place of the skills'
defaults under `docs/superpowers/`. Specs and plans are committed.
`.superpowers/sdd/` is the plan-execution scratch space: its own `.gitignore`
keeps it out of git, and it can be deleted once its work is merged.

## 9. Documentation

**Naming and location.** Every document is named in `kebab-case` and lives under
`docs/`, sorted into {{DOC_FOLDERS, for example `docs/setup/`, `docs/architecture/`,
`docs/development/`, `docs/operations/` and `docs/archive/`}} by what a reader
comes to it for. Documents in `docs/archive/` are dated records that are no
longer maintained, and carry an ISO date prefix, `YYYY-MM-DD-<name>.md`. Some
files are outside this rule: the upper-case files GitHub expects at the
repository root (`README.md`, `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md`,
`LICENSE`), a subdirectory's own `README.md`, {{OTHER_EXEMPT_FILES, such as
generated or verbatim-copied documents}}.

**Language.** Documentation is written for software developers. Be clear,
logical and direct: say what a thing does, how to use it, and what the outcome is. Be concise and precise. Every sentence should be complete, without clipped or fragmented, telegram-style wording. Avoid these three habits:

- Ornamental or roundabout phrasing. Metaphors. Plain technical English reads faster.
- The "X is A, not B" and "not A but B" constructions. State what is true and
  stop. If a contrast genuinely carries information, give it its own sentence.
- Em dashes (`—`). A comma, a colon, a full stop or parentheses will do.

**Comments** say why the code is written this way, describe the code as it is
now, and state only what you checked. The change itself goes in the commit
message. The rules, including length, are in
[coding-standard.md §4](docs/development/coding-standard.md#4-comments-and-docstrings).

**Keep documentation current.** After changing behaviour, an API, a
configuration key, a build step or a test suite, work out which documents that
change invalidates, update them in the same branch, and then tell the developer
which documents you updated and which ones you checked and left alone. Do not
defer it to a follow-up. That includes the comments beside the code you changed.
A document with a translated counterpart (for example `README.zh-CN.md`) changes
together with it in the same branch, so the two say the same thing.

**Do not take outdated material as reference.** Everything under
`docs/archive/`, and any file carrying a banner saying it is outdated,
superseded or deprecated, is a record of what was true on its date. Do not use
it to work out how the system behaves now, and do not copy code or conventions
out of it. Read it only when the developer points you at it.

## 10. Actions outside the repository

**Ask before anything that `git diff` will not show.** Starting, stopping or
restarting a service, editing an environment file, changing system
configuration, installing or removing a system package, rebooting, or any action
that moves or changes physical equipment: say what you would run, on which
machine and why, and wait for the developer's go-ahead. Some of these are
physically dangerous, and on any machine they leave nothing in the repository to
review. Approval for one action is not approval for the next. Reading needs no
approval: `systemctl status`, `journalctl`, a `GET`.

On a deployed machine, rebuilding what the services run (a virtual environment,
a frontend's build output) counts too. On a development machine, the build
outputs and caches the repo's scripts create are ordinary work.

In this repo, watch for:
- {{PROJECT_SPECIFIC_RISK: a request that reaches real hardware or production,
  and what it can change.}}
- {{PROJECT_SPECIFIC_LIMIT: a parameter with a safe range, and the value above
  which a go-ahead is needed.}}
- {{PROJECT_SPECIFIC_SCRIPT: scripts that install, rebuild or restart, and the
  flags that make them report only.}}
- {{PROJECT_SPECIFIC_PATHS: environment files, system directories and privileged
  scripts.}}

**Kill by PID, after you look.** Before `kill` or `pkill`, list what would match
with `pgrep -af <pattern>`, or `ps -o pid,ppid,user,etime,cmd -p <pid>` for one
process, check that each is the process you mean, and kill that PID. A pattern
matches more than it seems to: a broad pattern such as `pkill -f python3` takes
down every Python service on the machine, and over `ssh` a `-f` pattern also
matches the remote shell running the command. A process that belongs to a
systemd unit is stopped with `systemctl`, which needs the developer's go-ahead
like any other service action.

**Record what lasts.** A change that outlives the session, such as a package, a
configuration file, an environment variable or a unit, goes into the document
that sets up or runs that machine, in the same branch as the work that needed
it: {{LINK to the setup document, and to the part of it that lists what is not
in git}}. With no branch to put it on, propose one for the document. A one-off
action, such as a restart, goes in your report and in the PR description.

## 11. Working on a deployed machine

Keep this section only if services run from a checkout on a machine you can log
in to. Delete it otherwise.

**Check where you are before you edit anything:**

```sh
{{COMMAND that tells a deployed machine from a development machine, for example
systemctl list-unit-files <unit>.service --no-legend}}
```

{{EXPLAIN what each output means. No output means a development machine, and the
rest of this section does not apply.}}

On a deployed machine the services run from a checkout on that machine
(`systemctl cat <unit>.service` names it), so what that checkout holds is what
the machine runs after its next restart or build. Work there like this:

1. **Before the first edit,** check for unfinished work (§5), that the checkout
   is on `main` and up to date with `origin/main`, and that no stale worktree is
   left. Check whose name a commit and a PR would carry (`git config user.name`,
   `git config user.email`, `gh auth status`): these machines are shared, and
   are often logged in as someone else. Report what you find and wait.
2. **Work in a worktree on a new branch (§5).** The checkout the services run
   from stays on `main`.
3. **Say which build the services run,** in the report of step 1 and in each
   report after it: the commit the main checkout is on, when each service
   started, what {{STALE_CHECK_COMMAND}} reports as stale, and the build stamp
   (§12). The services run what was built and started before your change. A
   change reaches them through a merge, a pull into the main checkout, and then
   a build and a restart (step 6).
4. **Finish with a pull request.** Propose it (§5); work does not stay on the
   machine without one. Once it is open, remind the developer to merge it.
5. **After the merge, clean up.** Remove the worktree, pull `main` into the main
   checkout and delete the branch, as §5 says. Remind the developer, or do it
   once they confirm.
6. **Tell the developer how to apply it.** {{APPLY_COMMAND}} installs, rebuilds
   and restarts, which waits for the developer's go-ahead (§10). The details are
   in {{LINK}}.

## 12. Versioning

Adapt or delete this section.

The version in {{VERSION_FILE}} moves rarely and on purpose. Do not bump it for an
ordinary change: {{BUILD_STAMP, for example the build stamp the console prints at
startup}} already says which build is running. When a change needs a version
bump, raise it with the developer. Once agreed, bump it with {{BUMP_COMMAND, for
example `npm version <x.y.z> --no-git-tag-version`}}, which moves the lock file
too. The reasoning is in `CONTRIBUTING.md` §6, and the release procedure in
[releases.md](docs/development/releases.md).

## 13. Frontend Development

Every change keeps the interface languages working: text a page shows goes
through `t()` with an entry in each language, and values that are sent, saved or
compared are never translated
([i18n-development.md](docs/development/i18n-development.md)).

## 14. Backend Development

Two rules from
[backend-development.md](docs/development/backend-development.md) are the ones
most often skipped:

- **Look for an existing API before adding one.** Search {{WHERE: the route
  modules, the mock's coverage table, the event tables}}. A new endpoint is
  justified only when the resource or the semantics differ; a parameter or an
  extra field on what exists beats a near-duplicate route.
- **The mock follows the API**, in the same commit, so local development keeps
  working with no upstream device or service attached.
