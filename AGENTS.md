# AGENTS.md

Canonical agent instructions for this repo.
Edit this file, not `CLAUDE.md`. `CLAUDE.md` imports this file.

In this file, **the developer** means the person working with the agent in the
current session.

This file covers working in this repository. The `AGENTS.md` and `CLAUDE.md`
inside each `template-*/` directory are template content for other
repositories: they do not apply here.

## This project

This repository holds development conventions as templates. Each `template-*/`
directory is copied into a new repository and its `{{...}}` placeholders are
replaced there. The repository contains documents only.

| Directory | For |
| --- | --- |
| [`template-web-app/`](template-web-app/README.md) | A web application: FastAPI backend, Vue 3 and TypeScript frontend |
| [`template-ros-device/`](template-ros-device/README.md) | Software on a robot or device: FastAPI service, ROS 2, C++, shell scripts and systemd units |

A rule the templates share is usually worded the same in both. When you change
one, check whether the other needs the same change, and ask the developer if
it is unclear.

## 1. Git & Commits

**Ask before anything that leaves the working tree.** Never `git commit`,
`git push`, open a pull request, or file an issue on your own initiative:
propose it and wait for explicit approval. This binds AI assistants and
agent-driven workflows too, including plugin skills that execute plans: they may
read and edit files freely, but each commit, push, `gh pr create`, and
`gh issue create` needs its own go-ahead. Approval for one action is not
approval for the next. Editing files locally is not covered, and needs no
confirmation.

**Start every branch in its own worktree.** The main checkout stays on `main`.
From the top of the main checkout, create the branch and its worktree together
under `.claude/worktrees/`, and work there:

```sh
git fetch origin
git worktree add --no-track -b <branch> .claude/worktrees/<name> origin/main
```

Its branch has no upstream, so the first push is `git push -u origin <branch>`.
Creating a worktree is local work and needs no go-ahead.

**Commits:**

- **Conventional Commits:** `type(scope): summary`, with one of the types
  `feat`, `fix`, `docs`, `chore`, `refactor`, `test`. Scope is optional, e.g.
  `docs(web-app): …`.
- **Imperative summary**, lower-case, no trailing period, ideally ≤ 72 chars.
  Add a body only to explain *why*, not *what*.
- **Link the issue**, if there is one: end with `Fixes #<n>` to close it on
  merge, or `Refs #<n>` when the commit only relates to it.
- **One logical change per commit.** Don't mix unrelated edits.
- **Never commit directly to `main`**, and never commit secrets, large
  binaries, or generated artifacts.
- Stage named files (`git add -v <files>`) and check what is staged
  (`git diff --cached --name-only`) before you commit.

**Tell the developer about unfinished work.** When you start in this repo and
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

**Before you open a PR:**

1. **Catch up with `main`.** `git fetch origin`, see what has landed on `main`
   since you branched, and bring it into your branch (below). Reread the diff
   against the current `main`, so you are not proposing something that has
   already changed.
2. **Keep clear of other work.** Look for an open pull request touching the
   same files (`gh pr list`). Do not push to, rebase or reset another person's
   branch.
3. **Target `main`.** No stacked pull requests. A PR based on another branch
   merges into that branch, shows as "Merged", and the work never reaches
   `main`.
4. **Give `gh` long text with `--body-file`, never `--body`.** An inline body is
   a shell string: an apostrophe, a backtick or a `>` inside it can close the
   quoting and run the rest as commands. Write the text to a scratch file
   outside the repo and pass `--body-file <file>`.
5. **Ask the developer** whether an agent should review the change first.

**Bring the latest `main` into your branch** with `git fetch origin`, then
`git merge origin/main` or `git rebase origin/main`. Commit or stash your work
first. Only a rebase needs `git push --force-with-lease`, and never on a branch
others share.

**After the merge, remove the worktree.** When the developer tells you a pull
request is merged, confirm it landed with
`git fetch && git merge-base --is-ancestor <commit> origin/main` (the "Merged"
badge does not prove it), then, from the main checkout:

```sh
git worktree remove .claude/worktrees/<name>
git pull
git branch -d <branch>
```

`git worktree remove` refuses a worktree with modified or untracked files:
report them and leave the worktree, since `--force` needs the developer's
go-ahead. Remove only that pull request's worktree, and leave the others as
they are.

## 2. Documentation

**Language.** Documentation is written for software developers. Be clear,
logical and direct: say what a thing does, how to use it, and what the outcome is. Be concise and precise. Every sentence should be complete, without clipped or fragmented, telegram-style wording. Avoid these three habits:

- Ornamental or roundabout phrasing. Metaphors. Plain technical English reads faster.
- The "X is A, not B" and "not A but B" constructions. State what is true and
  stop. If a contrast genuinely carries information, give it its own sentence.
- Em dashes (`—`). A comma, a colon, a full stop or parentheses will do.

**Keep translations in step.** A document with a translated counterpart (for
example `README.zh-CN.md`) changes together with it in the same branch, so the
two say the same thing.
