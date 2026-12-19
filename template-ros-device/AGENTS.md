# AGENTS.md

This file holds the canonical agent instructions for this repo. `CLAUDE.md`
imports it, so add rules here.

In this file, **the developer** means the person working with the agent in the
current session, and **user** means someone who uses the product. The approvals
that §5 and §10 require apply to every task, however small.

## This project

{{PROJECT: one paragraph on what the project is and how the repositories relate.
This repository is the robot half: the robot's API service and its ROS 2
workspace. List each related repository (for example the web application or UI half)
with one line on what it holds.}}

A fix that spans repositories needs an issue in each, cross-linked. Nothing that
moves the robot or changes a machine outside the repository happens without the
developer's approval (§10).

{{NAMING: brand and terminology rules, such as how a product name is spelled and
which domain keeps which form. Delete the paragraph if there are none.}}

## What to read before you start

This file applies to every task. The rules and background for a particular
area live under `docs/` and in each component's README, and are read when the
work touches that area. Read the rows that apply before you write code; skip
the ones that do not.

| What you are changing | Read first |
| --- | --- |
| Any code | [`docs/development/coding-standard.md`](docs/development/coding-standard.md) |
| Anything under {{API_DIR, for example `api_service/`}} | {{its README}}, plus {{the polling and latency document}} for an endpoint a UI will poll |
| Anything under {{ROS_WS_DIR, for example `ros_ws/`}} | {{its README}}, plus {{the navigation or motion architecture document}} |
| A behaviour tree, a node of the behaviour-tree package, or a plan meant for this robot | {{LINK to the behaviour-tree document}} |
| A bug of any kind | [`CONTRIBUTING.md`](CONTRIBUTING.md) §3 and [`docs/development/bug-doc-template.md`](docs/development/bug-doc-template.md) |
| Tests, or a red CI job | [`docs/development/coding-standard.md`](docs/development/coding-standard.md#9-tests) §9 and [`docs/development/ci.md`](docs/development/ci.md) |
| `scripts/`, `systemd_services/`, or how a robot is set up | {{LINK to the robot setup guide}} |
| Cutting a release or tagging a version | [`CONTRIBUTING.md`](CONTRIBUTING.md) §6 |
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

**Know the runtime.** Before you write or run Python or ROS code, check which
interpreter and which ROS 2 distribution it will meet, and write for those.

| Machine | OS | Python | ROS 2 |
| --- | --- | --- | --- |
| Robot | {{for example Ubuntu 20.04}} | {{for example 3.8, the system `python3`, which CI tests the API on}} | {{for example Foxy}} |
| {{OTHER_MACHINE, for example the server that hosts the web application}} | {{OS}} | {{Python, pinned in that repo's `.python-version`}} | {{distribution, and whether anything runs on it}} |

Check a machine with `python3 --version` and `ls /opt/ros`. Run Python with
{{API_DIR}}`/.venv/bin/python`, which is what the service runs: a development
machine's system `python3` may be newer, and it lacks the packages. Code in
{{ROS_WS_DIR}} has to build and run on the robot's distribution. An end-of-life
distribution has little current documentation, and most examples you will find
are for later ones, so check an API, a launch argument, a parameter or a message
field against the robot's distribution before you use it. §6 says what the
Python version means for type annotations.

**Use uv for Python environments.** On a development machine, run these from
{{API_DIR}}:

```sh
uv venv --seed --python {{ROBOT_PYTHON, for example 3.8}} .venv
uv pip install --python .venv/bin/python -r requirements.txt -r requirements-dev.txt
uvx <tool>    # run a tool such as ruff without installing it
```

Always pass `--seed`. Call pip as `.venv/bin/python -m pip`, never as a bare
`pip`. A script that builds a venv uses uv when it is on `PATH` and falls back
to `python3 -m venv` when it is not. Build and run the ROS workspace in
{{ROS_WS_DIR}} with the system Python, outside any uv venv.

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

**Reuse before you write.** Before you write a new module or subsystem, check
whether {{SIBLING_REPO, for example the repository for the other robot type}}
already has one. The two repositories may differ in implementation and in code
structure, so ask the developer before you copy from it, and say what you found
and what the copy would need to change. Copy only code whose licence allows it.
In the commit that copies it, record the source, its commit, the date it was
copied and every changed file. Delete this paragraph if there is no sibling
repository.

## 3. Scope and Existing Code

**Every changed line traces to the developer's request**, or to the root cause
that request led you to. Remove what your change made unused, and leave
unrelated code, comments and formatting as they are.

**New and changed code follows the standards** in
[coding-standard.md](docs/development/coding-standard.md), even where the code
around it does not. Existing code is not a template: check a pattern against the
standards before you copy it.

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
until the bug is fixed, a test of what a feature promises, or a step to run on
the robot. Then work until the check passes.

Run the suites the change touches: the table in
[coding-standard.md §9](docs/development/coding-standard.md#9-tests) lists each
one and how to run it. A change that CI does not cover is built and tested on the
robot's distribution, and the pull request says where and how.

**Tests check what the code should do.** Take expected values from the issue,
the requirement or the contract a consumer relies on, never from what the code
under test returns. Tests must not use a robot, the network, the wall clock or a
fixed sleep. The rules are in
[coding-standard.md §9](docs/development/coding-standard.md#9-tests).

**Before you call a change done:**
- Look for what it could break or hide: other callers, the other repository,
  a deployed robot, and the failure paths as well as the working one. Say what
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
style within 88 columns for the lines you write. Write for the robot's Python
version (§1). On 3.8, use `Optional[...]`, `List[...]` and `Dict[...]` from
`typing` in Pydantic models and FastAPI route signatures, because 3.8 evaluates
those annotations at runtime and rejects `str | None` and `list[int]` there.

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

**Ask before anything that `git diff` will not show.** Moving the robot,
starting, stopping or restarting a service, editing an environment file,
changing system configuration, installing or removing a system package,
rebooting: say what you would run, on which machine and why, and wait for the
developer's go-ahead. On a robot some of these are physically dangerous, and on
any machine they leave nothing in the repository to review. Approval for one
action is not approval for the next. Reading needs no approval: `systemctl
status`, `journalctl`, a `GET`.

On a robot, rebuilding what the services run ({{BUILD_OUTPUTS, for example the
ROS workspace's `install/`, the API's `.venv`, a compiled C extension}}) counts
too. On a development machine, the build outputs and caches the repo's scripts
create are ordinary work.

In this repo, watch for:
- A request to a real robot that moves it or changes what it runs: teleop, a
  navigation goal, a mission, an actuator such as a flipper or arm, the raw
  passthrough endpoints for topics, services and actions, a `ros2 topic pub` to a
  topic that drives it, and the endpoints that start or stop the robot system.
  {{LIST the project's own.}}
- Setting a volume above {{SAFE_VOLUME, for example 80%}} on the robot, whether
  through the API, a UI, or `pactl` and `amixer` on the robot. Playing a sound,
  and a volume at or below the limit, need no go-ahead.
- Restarting the robot API's service when that kills the whole ROS stack: say
  what restarts on its own and what stays down until someone starts it again.
- {{PROJECT_SPECIFIC_SCRIPT: the scripts that build, install or start units, and
  the flags that make them report only.}}
- {{PROJECT_SPECIFIC_PATHS: the API's `.env`, network setup scripts that write
  system profiles, unit installers, tunnel or relay configuration, and anything
  that publishes a port off the robot for as long as it runs.}}

**Kill by PID, after you look.** Before `kill` or `pkill`, list what would match
with `pgrep -af <pattern>`, or `ps -o pid,ppid,user,etime,cmd -p <pid>` for one
process, check that each is the process you mean, and kill that PID. A pattern
matches more than it seems to: when the API runs as `python3 run.py` and the ROS
stack runs as its child processes, `pkill -f python3` takes both down, and over
`ssh` a `-f` pattern also matches the remote shell running the command. A
process that belongs to a systemd unit is stopped with `systemctl`, which needs
the developer's go-ahead like any other service action.

**Record what lasts.** A change that outlives the session, such as a package, a
configuration file, an environment variable or a unit, goes into the document
that sets up or runs that machine, in the same branch as the work that needed
it: {{LINK to the robot setup guide, and to the part of it that lists what does
not come from git}}, or the document under `docs/` for the area. With no branch
to put it on, propose one for the document. A one-off action, such as a restart
or a drive, goes in your report and in the PR description.

## 11. Working on a robot

**Check where you are before you edit anything:**

```sh
systemctl list-unit-files {{API_UNIT}}.service {{OTHER_UNIT}}.service --no-legend
```

{{EXPLAIN what each output means, for example the API's unit means a robot and
the other unit a server.}} No output means a development machine, and the rest
of this section does not apply.

On a robot the services run from a checkout on that machine
(`systemctl cat {{API_UNIT}}.service` names it), so what that checkout holds is
what the machine runs after its next restart or build. Work there like this:

1. **Before the first edit,** check for unfinished work (§5), that the checkout
   is on `main` and up to date with `origin/main`, and that no stale worktree is
   left. Check whose name a commit and a PR would carry (`git config user.name`,
   `git config user.email`, `gh auth status`): these machines are shared, and
   are often logged in as someone else. Report what you find and wait.
2. **Work in a worktree on a new branch (§5).** The checkout the services run
   from stays on `main`.
3. **Say which build the services run,** in the report of step 1 and in each
   report after it: the commit the main checkout is on, the build stamp the API
   reports ({{WHERE, for example a field of `GET /api/system/info`;
   [`CONTRIBUTING.md`](CONTRIBUTING.md) §6}}), when the service started, and what
   {{STALE_CHECK_COMMAND}} reports as stale when run in the main checkout
   ({{BUILD_OUTPUTS}}). The services run what was built and started before your
   change. A change reaches them through a merge, a pull into the main checkout,
   and then a build and a restart (step 6).
4. **Finish with a pull request.** Propose it (§5); work does not stay on the
   machine without one. Once it is open, remind the developer to merge it.
5. **After the merge, clean up.** Remove the worktree, pull `main` into the main
   checkout and delete the branch, as §5 says. Remind the developer, or do it
   once they confirm.
6. **Tell the developer how to apply it.** {{STALE_CHECK_COMMAND}} reports what
   the pull left stale. Its remedies ({{LIST: the build flag, the dependency
   install, and restarting the API's service and then starting the ROS stack
   again}}) each wait for the developer's go-ahead (§10). The details are in
   {{LINK to the setup guide's section on what to run after a pull}}.
