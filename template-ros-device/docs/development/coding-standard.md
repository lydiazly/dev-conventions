# Coding standard

The rules every change to this repository follows: naming, comments, Python,
ROS 2, C++, shell, formatting, tests and CI. It covers the whole
repository and links to the documents that hold the detail:

| Area | Detail lives in |
| --- | --- |
| The API service | {{LINK to the API service README and the document on polling cost and latency}} |
| The ROS 2 workspace | {{LINK to the workspace README and the architecture document}} |
| Threads, executors, stopping | {{LINK to the concurrency and stop-safety document}} |
| Vendored packages | {{LINK to the vendored packages README}} |
| CI | [ci.md](ci.md) |
| Issues, commits, pull requests, bugs | [CONTRIBUTING.md](../../CONTRIBUTING.md) |

Where this document and one of those disagree, the more specific document wins
and this one is corrected.

{{SIBLING_REPOS: if other repositories keep their own copy of this standard,
say which, and that the shared rules are kept the same in all of them.}}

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
- **Out of scope:** {{VENDORED_DIR: the directory of third-party code}} (edited
  only when necessary and recorded in its README), {{OBSOLETE_PATHS: obsolete
  packages and directories, if any}}, and `docs/archive/`.

## 2. General rules

- **Write for the robot**: Ubuntu 20.04, the system Python 3.8, ROS 2 Foxy. A
  development machine with a newer Python or ROS distribution accepts code the
  robot rejects. Check every ROS API, launch argument, parameter and message
  field against Foxy.
- **Reuse before you write.** Search the API service and the existing ROS packages
  for a route, helper or node that already does the job.
- **Fail where it happened.** Do not swallow an exception or substitute a
  default several layers below the code that needs to know.
- **Stopping is safe by default.** Code on {{MOTION_PATHS: the paths that move
  the robot, such as drive, tool or mission code}} leaves the robot stopped when
  a command, a connection or a process goes away. Read {{LINK to the concurrency
  and stop-safety document}} before changing it.
- **No secrets in the repository.** Configuration comes from the environment
  through {{CONFIG_MODULE: the module that reads it}}; `.env` files stay
  untracked.
- **No generated output in the repository**: the ROS workspace's `build/`,
  `install/` and `log/`, `.venv/`, caches, models, wheels.

## 3. Naming

| Thing | Convention | Example |
| --- | --- | --- |
| Python module, package, function, variable | `snake_case` | `mission_manager.py`, `stop_mission()` |
| Python class, pydantic model | `PascalCase` | `Settings` |
| Python constant | `UPPER_SNAKE_CASE` | `STREAM_TIMEOUT` |
| Python private name | leading underscore | `_unreachable_detail` |
| API service test file | `tests/test_<behaviour as a sentence>.py` for a new file; existing `test_<subject>.py` files keep their names | `test_a_mission_ends_with_the_robot_stopped.py` |
| ROS package | `snake_case` | `my_robot_bringup` |
| ROS node, topic, service, action, parameter | `snake_case` | `chassis_driver`, `/chassis_driver/status` |
| Launch file | `<name>.launch.py` | `bringup_no_nav.launch.py` |
| C++ file | `snake_case.cpp`, `snake_case.hpp` | `cancel_goal.hpp` |
| C++ class, struct | `PascalCase` | `CancelGoal` |
| C++ function, method | `camelCase`, or the base class's name when overriding | `getRobotPose()`, `tick()` |
| C++ member variable | `snake_case_` with a trailing underscore | `node_` |
| C++ header guard | `PACKAGE__FILE_HPP_` | `MY_ROBOT_BT__CANCEL_GOAL_HPP_` |
| Shell script | `snake_case.sh`, also under the systemd directory. A systemd unit and its template keep the unit's `kebab-case` name | `update_robot.sh`, `my-robot-api.service.template` |
| HTTP path | `/api/<domain>/<resource>` | `/api/robot/status` |
| JSON field | `snake_case` | `max_speed` |
| Environment variable | `UPPER_SNAKE_CASE` | `API_PORT` |
| Document | `kebab-case.md` under `docs/` | `coding-standard.md` |
| Branch | `<type>/<what-it-does>`, kebab-case | `fix/start-a-patrol-at-the-first-waypoint` |

A name says what a thing is or does in the domain's words. Avoid abbreviations
a newcomer would have to look up, and generic names such as `data`, `info`,
`handle` or `manager` without a qualifier.

## 4. Comments and docstrings

All comments, docstrings, identifiers and commit messages are in English.

**A comment says why.** The code already says what it does. Write a comment for:

- a constraint the code cannot show: the chassis firmware, a sensor's
  behaviour, a Foxy limitation, a timing;
- a choice that looks wrong and is deliberate, with the reason;
- the issue behind a workaround, as `#123` for this repository or a full URL for
  another one;
- a unit, frame or sign convention wherever a number carries one (m/s, rad,
  `base_link`, positive yaw is left).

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

**TODO** comments name an issue: `# TODO(#123): drop once the MCU reports ...`.

**Python docstrings** follow Google style. One line is enough for a
self-evident function. Add `Args`, `Returns` and `Raises` when there is more to
say:

```python
# Illustrative; not a function in this repository.
def fold_joint_angle(raw_deg: float) -> float:
    """Fold a 0 to 360 joint reading into a signed angle.

    The fold sits at the one angle the joint cannot reach, so overshooting a
    limit by a few degrees does not read as the opposite end of the range.

    Args:
        raw_deg: The angle the MCU reports, 0 to 360.

    Returns:
        The angle in degrees, negative below the fold.
    """
```

Every module, and every ROS node's main class, starts with a docstring of one
or two sentences saying what it does. A node's docstring also lists the topics
it subscribes and publishes and the parameters it reads.

**C++** uses Doxygen comments (`/** @brief ... */`) on classes and public
methods, and `//` inside a body. A Behavior Tree node lists its ports in the
class comment.

## 5. Python

Applies to {{PYTHON_DIRS: the API service directory, the Python packages in the
ROS workspace's `src/`, and the scripts directories}}.

### Version and typing

All Python here runs on **Python 3.8**.

- Annotate function signatures wherever practical, and variables where the type is
  not obvious.
- Prefer `str | None` and built-in generics (`list[int]`, `dict[str, int]`).
  3.8 accepts them only with `from __future__ import annotations` at the top of
  the file.
- Pydantic models and FastAPI route signatures evaluate their annotations at
  runtime, and 3.8 rejects those forms there even with that import. Use
  `Optional[...]`, `List[...]` and `Dict[...]` from `typing` in them.
- Nothing newer than 3.8. The ones that slip through most often:

  | Not in 3.8 | Use |
  | --- | --- |
  | `asyncio.to_thread` (3.9) | `loop.run_in_executor(None, fn, *args)` |
  | `str.removeprefix`, `str.removesuffix` (3.9) | slicing after `startswith`, `endswith` |
  | `dict1 \| dict2` (3.9) | `{**dict1, **dict2}` |
  | `functools.cache` (3.9) | `functools.lru_cache(maxsize=None)` |
  | `zoneinfo` (3.9) | `datetime.timezone.utc`; UTC on the wire |
  | `match` (3.10) | `if` / `elif` |
  | parenthesised context managers (3.10) | nested `with`, or `contextlib.ExitStack` |

- Validate data at the boundary with pydantic models. Pass the validated model
  on; code past the boundary does not index raw dicts.

### Structure

- Imports at the top of the module, in three groups separated by a blank line:
  standard library, third party (ROS included), this repository.
- One concept per module. {{LAYOUT: where routes, long-lived work and models
  live in the API service.}}
- API service modules log through `logger = logging.getLogger(__name__)`. ROS
  nodes log through `self.get_logger()`. No `print()` outside command-line
  scripts.
- Paths with `pathlib.Path`. Text files opened with `encoding="utf-8"`.
- Times in UTC on the wire and in storage. Durations and timeouts on a
  monotonic clock (`time.monotonic()`), which NTP cannot step.

### Errors

- Catch the specific exception you can handle, close to where it is raised.
  No bare `except:`, no `except Exception: pass`.
- Re-raise with context: `raise HTTPException(...) from exc`.
- Log once, at the boundary that handles the error, with what identifies it
  (route, topic, service, upstream).
- An HTTP error is an `HTTPException` with a short, readable `detail`, because
  the client shows it to the operator.

### The API service

- **{{CONSUMER: the main consumer of the API}} reads it.** An endpoint change is
  a contract change: {{WHERE the caller, the mock API and its tests live}}.
  Change both sides together, with an issue in each repository, cross-linked.
- **Never block the event loop.** A blocking call in an `async` handler stalls
  every request and stream. ROS calls, subprocesses and file work go through
  `run_in_executor`, or the handler is a plain `def`, which FastAPI runs in its
  thread pool.
- **No subprocess on a hot path.** An endpoint a client polls answers from
  cached state. {{LINK to the document on polling cost and latency}} says why
  and what each call costs.
- **Every outbound call and service call has a timeout.**
- **The status code says which side failed**: `4xx` for a request the robot
  refuses, `503` for a workflow or service that is not running, `502` and `504`
  for a ROS service or a local server that failed or timed out, `500` for a
  fault in the API itself. Never answer `200` with an error in the body.

### ROS 2 nodes (Python)

- Declare every parameter with `declare_parameter` and a default, and read it
  once at start-up unless the node supports changing it.
- Never block in a callback. Long work goes to a timer, a separate thread, or
  a separate callback group with a multi-threaded executor.
- Per-message logging is at `debug` level or throttled.
- A node that commands motion publishes zero velocity on shutdown, and
  {{DRIVE_GATE: the node or mux that gates drive commands}} stays in the path.
- New entry points are registered in the package's `setup.py`, and new data
  files are installed through `data_files`, or `colcon build` leaves them out.

## 6. C++

Applies to the C++ packages in the ROS workspace's `src/` outside
{{VENDORED_DIR}}, today {{CPP_PACKAGES: the C++ packages}}.

- **C++17**, as {{CPP_PACKAGE}}'s `CMakeLists.txt` sets it.
- **Formatting** follows {{CLANG_FORMAT_FILE: path of the `.clang-format`
  file}} ({{STYLE: base style, indent, column limit, pointer alignment}}). If
  existing files are not all formatted, format new files whole, and only your
  own lines in existing ones.
- Header guards `PACKAGE__FILE_HPP_`, headers under
  `include/<package>/`. Code in the package's namespace.
- `rclcpp::Node::SharedPtr` passed in; no global node.
- Ownership through `std::shared_ptr` and `std::unique_ptr`. No `new` without an
  owner.
- `RCLCPP_ERROR`, `RCLCPP_WARN`, `RCLCPP_INFO`, `RCLCPP_DEBUG` for logging;
  `_THROTTLE` variants for anything per message.
- A Behavior Tree node returns `RUNNING` while it waits; it never blocks in
  `tick()`. It cancels what it started in `halt()`, or in `onHalted()` for a
  `StatefulActionNode`.
- Behavior Tree is `behaviortree_cpp_v3`, the version Foxy's Nav2 uses.

## 7. Shell scripts

Applies to {{SHELL_DIRS: the directories that hold shell scripts, systemd
helpers and git hooks}}.

- `#!/usr/bin/env bash` and `set -euo pipefail` at the top. A script that has to
  carry on after a failing check uses `set -uo pipefail` and says why.
- A header comment: what the script does, how to call it, what it changes on the
  machine.
- A script that changes the machine reports by default, and changes it only
  with an explicit flag (for example `update_robot.sh --apply`).
- Quote every expansion (`"$var"`).
- Resolve paths from the script's own location, never from the caller's working
  directory.
- A script that should run only on a robot checks for one first
  (`systemctl list-unit-files my-robot-api.service`).
- Check new or changed scripts with `shellcheck` when it is available.
  {{CI_SHELL: whether CI checks shell scripts.}}

## 8. Formatting and linting

{{STATE: which formatter and linter the project uses, and whether CI enforces
them. If a tool is chosen but not adopted yet, say so, and describe the target
style.}}

| Language | Target | Today |
| --- | --- | --- |
| Python | `ruff format`, line length 88, target `py38` | {{TODAY}} |
| Python | `ruff check --select E4,E7,E9,F --target-version py38` (syntax, imports, undefined and unused names) | {{TODAY}} |
| ROS packages with `ament_lint_auto` ({{PACKAGES}}) | `ament_lint_auto` with `ament_lint_common`: `ament_copyright`, `ament_cppcheck`, `ament_cpplint`, `ament_flake8`, `ament_lint_cmake`, `ament_pep257`, `ament_uncrustify`, `ament_xmllint` | Run by `colcon test` |
| C++ | `clang-format` with {{CLANG_FORMAT_FILE}} | {{TODAY}} |
| YAML, XML, launch | 2-space indent | |
| Markdown | Prose wrapped at about 80 columns | |

To check a Python file by hand, without installing anything into the venv:

```bash
uvx ruff format --check --target-version py38 <file>
uvx ruff check --select E4,E7,E9,F --target-version py38 <file>
```

Name the rule set on the command line, because a recent Ruff enables far more
rules by default. Format a C++ file you create with `clang-format -i <file>`. Do
not run a formatter over an existing file that is not already formatted: format
your own lines and leave the rest (§1).

## 9. Tests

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
  the network, another process, the ROS graph or the hardware.
- **An automated test is deterministic and isolated.** It controls the clock and
  the random seed, waits for a condition in place of a fixed `sleep`, cleans up
  after itself, and passes when run alone or in any order.
- **A flaky test is a bug.** Skip it with a reason that names its issue, and fix
  it. Do not rerun the suite just to get a pass.
- **Check a new test fails without the change.** A test that cannot fail proves
  nothing.
- **Never loosen an assertion, skip a test or mock the failing part to reach
  green.** A failing test is a finding.
- **Keep a test only when its failure would matter**: the robot is left unsafe, a
  contract is broken, data is lost, a decision takes the wrong branch, or a fixed
  bug comes back. One test per behaviour.
- **No robot, ROS graph or hardware in an API service test.** They run in CI on
  a plain Python 3.8 image.

| What | Where | How |
| --- | --- | --- |
| API service | `{{API_DIR: the API service directory}}/tests/` | {{COMMAND, for example `cd <api dir> && .venv/bin/python -m pytest`}}, in CI on Python 3.8 |
| {{OTHER_SUITE, for example bring-up scripts}} | {{WHERE}} | {{COMMAND, and whether it runs in CI}} |
| ROS packages | `<workspace>/src/<pkg>/test/` | `colcon build --packages-select <pkg>` then `colcon test --packages-select <pkg>` on a Foxy machine; {{WHETHER it runs in CI}} |
| Behaviour on the robot | on-stand, by hand | Needs approval before anything moves (AGENTS.md §10) |

{{ROS_CI: whether CI builds or tests the ROS workspace.}} A change there is
built and tested on Foxy, and the pull request says where and how.

## 10. Dependencies

- **Add a dependency only when the standard library, ROS or an existing
  dependency cannot do the job.** Check its licence first, and name the licence in
  the pull request.
- The version must support Python 3.8, and the ROS package must exist for
  Foxy.
- API service runtime packages go in `{{API_DIR}}/requirements.txt`, test and
  tooling packages in `requirements-dev.txt`. ROS dependencies go in the
  package's `package.xml`.
- A vendored package is recorded in {{VENDORED_README: the vendored packages
  README}}: upstream, commit, licence and every local modification.
- A dependency change needs {{INSTALL_COMMAND: the command that installs
  dependencies or the rebuild step}} on each robot; say so in the pull request.

## 11. CI and deployment

[ci.md](ci.md) lists the jobs and the paths that trigger them. Run the matching
commands locally before you push. {{UNCOVERED: what CI does not cover, such as
the ROS workspace and the shell scripts}} is checked by hand. Treat a red CI as
blocking: fix it, or say in the pull request why it is red.

**Deployment** is {{manual or automated}}. {{HOW a merged change reaches a
robot, for example the checkout on that machine, the pull, the script that
reports what is stale, and which of its remedies change what the robot runs and
so wait for approval (AGENTS.md §10).}}

## 12. Commits, branches and pull requests

Commits, branches and pull requests follow
[CONTRIBUTING.md](../../CONTRIBUTING.md) §2 to §5. Formatting and behaviour
changes go in separate commits.
