# Template: robot-side repository

**English** | [中文](README.zh-CN.md)

For a repository with a robot's API service (FastAPI on an older system
Python), its ROS 2 workspace, and the shell scripts and systemd units that run
on the robot. Copy this directory into a new repository, replace the
placeholders, and delete what the project does not need. The web-application
template is `../template-web-app/`.

## What is in it

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Rules for AI agents and developers: how to think, scope and verify a change (§1 to §4), git (§5), docs (§9), actions outside the repo (§10), working on a robot (§11) |
| `CLAUDE.md` | Stub that imports `AGENTS.md` |
| `CONTRIBUTING.md` | Issue triage, branches, commits, pull requests, bug documentation, review, versioning by build stamp |
| `docs/README.md` | Index of the documentation |
| `docs/development/coding-standard.md` | Naming, comments, Python (3.8), ROS 2, C++, shell, tests, CI, review checklist |
| `docs/development/ci.md` | CI jobs, path filters, timeouts |
| `docs/development/bug-doc-template.md`, `bug-doc-example.md` | Template for the bug write-up that is posted as a comment on the issue, and a completed example for an invented bug |
| `.github/ISSUE_TEMPLATE/` | Bug report and feature request templates |

The files cross-reference each other by section number. Before you delete or
renumber a section, search for references to it.

## How to fill it in

1. Find the placeholders with `grep -rn '{{' .`. A placeholder is text in double
   braces, `{{...}}`: a name, a name with a description, or a phrase. Replace
   the whole placeholder, braces included.
2. Delete AGENTS.md §8 (superpowers) if it does not apply. Delete the "Reuse
   before you write" paragraph in AGENTS.md §2 if the project has no sibling
   repository, that is, another repository with similar robot-side code.
3. Add `.github/workflows/ci.yml`, the component READMEs, and the documents that
   the placeholders refer to (robot setup guide, architecture documents).

## Differences from template-web-app

- The runtime is an older system Python (3.8) and a ROS 2 distribution (for
  example Foxy). AGENTS.md §1 and §6, and coding-standard.md §2, give the
  annotation and distribution cautions that follow from it.
- §10 and §11 cover a physical robot: moving it, volume limits, and restarting
  the service that owns the ROS stack.
- There is no version file. A release tags the repository, and a build stamp
  that the API reports identifies the running build (CONTRIBUTING.md §6).
- There are no frontend, i18n or backend-API documents. Those belong in the web
  application repository.
- The documents for each part are the component READMEs and architecture
  documents. The table in AGENTS.md links to them.

## Development conventions

[AGENTS.md](AGENTS.md) sets the rules for agents and developers. Its §1 to §4
are based on the [Claude Code Guidelines](https://github.com/multica-ai/andrej-karpathy-skills),
which reduce common LLM coding mistakes, and are adapted to the coding standard
in this template. [CONTRIBUTING.md](CONTRIBUTING.md) sets
the workflow for issues, branches and pull requests, and
[docs/development/coding-standard.md](docs/development/coding-standard.md) holds
the coding rules. The template sets the following conventions, and they have no
placeholders to fill in:

- The project uses GitHub and the `gh` CLI, and its default branch is `main`.
- Agents work in git worktrees under `.claude/worktrees/`. They do not commit,
  push, open a PR or file an issue without approval from the developer.
- Commit messages follow Conventional Commits. Each branch is linked to its
  issue, and the commit footer contains `Fixes #<n>`.
- Comments, identifiers and commit messages are in English. Documentation files
  have `kebab-case` names and live under `docs/`.
- In AGENTS.md, *the developer* means the person working with the agent in the
  current session, and every approval comes from them.

<details>
<summary>📖 Sources for the comment and test rules</summary>

The comment rules in [coding-standard.md §4](docs/development/coding-standard.md#4-comments-and-docstrings)
and the test rules in [§9](docs/development/coding-standard.md#9-tests) are based on these sources:

| Rule | Source |
| --- | --- |
| Before writing a long comment, try a clearer name or a smaller function | Google, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html); Ellen Spertus, [Best practices for writing code comments](https://stackoverflow.blog/2021/12/23/best-practices-for-writing-code-comments/), Stack Overflow Blog, 2021 |
| Keep comments inside a function body short | [Linux kernel coding style](https://www.kernel.org/doc/html/latest/process/coding-style.html), §8 |
| Write comments in complete sentences | [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html), §3.8.6 |
| A comment states only what has been checked | Kang, Milliken and Yoo, [Identifying Inaccurate Descriptions in LLM-generated Code Comments via Test Execution](https://arxiv.org/abs/2406.14836), 2024: about a fifth of the comments written by the best-performing model contained inaccurate statements |
| Write expected values out as literals, and take them from the intended behaviour | [Software Engineering at Google, ch. 12](https://abseil.io/resources/swe-book/html/ch12.html), "Don't Put Logic in Tests"; Konstantinou, Degiovanni and Papadakis, [Can we find bugs using LLM-generated oracles?](https://arxiv.org/abs/2410.21136), 2024: LLM-generated tests mainly capture the program's actual behaviour |
| Test through the public API, and rewrite a test that fails after a refactor that did not change behaviour | [Software Engineering at Google, ch. 12](https://abseil.io/resources/swe-book/html/ch12.html), "Test via Public APIs", "Test State, Not Interactions" and "Strive for Unchanging Tests" |
| Use the real code, then a fake, and mock only at a boundary | [Software Engineering at Google, ch. 13](https://abseil.io/resources/swe-book/html/ch13.html), "Prefer Realism Over Isolation" |
| Keep automated tests deterministic and isolated, with no fixed sleeps, and fix a flaky test | Martin Fowler, [Eradicating Non-Determinism in Tests](https://martinfowler.com/articles/nonDeterminism.html), 2011; [Software Engineering at Google, ch. 11](https://abseil.io/resources/swe-book/html/ch11.html), on test size and flaky tests |

None of these sources gives a number of lines for a comment. The limits of three
lines, or eight for a constraint the code cannot show, are this project's own.
Rules that this table does not list are also this project's own.

</details>

## What was left out

The template omits content that only one robot needs: architecture, setup and
operations documents, the behaviour-tree document, calibration documents, and
the robot-specific hardware, network and tunnel details in AGENTS.md §10.
