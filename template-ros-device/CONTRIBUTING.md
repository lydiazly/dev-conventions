# Contributing

How we triage an issue, work it, document it and close it. Follow it for every
issue. This binds AI assistants and agent-driven workflows too; see
[AGENTS.md](./AGENTS.md) for the rules that apply to them specifically.

## 1. Reporting and triage

- **Report.** The issue is filed by the **Reporter**, who may be the issue author.
- **Assign.** The issue gets a **Project**, a **Developer** (Assignee) and a
  **Tester**.
- **Tag the subsystem.** Label it with the right subsystem, for example
  {{SUBSYSTEM_LABELS}}.
- **Set priority and effort.** Both get an estimate.
- **Categorize the type.** One of `Bug`, `Feature`, `Task`.
- **Won't fix.** An issue that cannot be fixed, or is not important, gets the
  `Won't Fix` label instead of an assignment.

## 2. Working on the issue

```bash
# 1. Get the latest state from the remote
git fetch origin

# 2. Create and switch to a temporary branch.
# Keep at most 5 temp branches open at any time.
git checkout -b <temp-branch-name>

# Confirm you are on the right branch
git branch --show-current
# or
git status

# 3. Stage your changes
git add -v <changed_files>
# To stage all (including any new files and deletions)
git add -vA

# Review exactly what has been staged
git diff --cached --name-only

# 4. Commit. The message rules are under "Commits" below.
git commit -m "fix(<component>): <short description>"
# If the commit fixes/closes the issue, add the keyword in the footer (a second -m)
# so it auto-closes on merge:
git commit -m "fix: <description>" -m "Fixes #<issue-number>"

# 5. Push the branch to the remote
git push
```

### Commits

- **Conventional Commits:** `type(scope): summary`, with one of the types
  `feat`, `fix`, `docs`, `chore`, `refactor`, `test`. Scope is optional, e.g.
  `fix(<component>): …`.
- **Imperative summary**, lower-case, no trailing period, ideally ≤ 72 chars.
  Add a body only to explain *why*, not *what*.
- **Link the issue:** end with `Fixes #<n>` (or `Closes`/`Resolves`, among
  [other keywords](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests))
  to auto-close it on merge, or `Refs #<n>` when the commit only relates to the
  issue without completing it.
- **One logical change per commit.** Don't mix unrelated edits.
- **Never commit directly to `main`**, and never commit secrets, large
  binaries, or generated artifacts.

### Opening the pull request

Before you open it:

1. **Catch up with `main`.** `git fetch origin`, see what has landed on `main`
   since you branched, and bring it into your branch per §5. Reread the diff
   against the current `main`, so you are not proposing something that has
   already changed or been fixed.
2. **Keep clear of other work.** Look for an open pull request touching the
   same files (`gh pr list`) and for a branch someone else is on. Do not push
   to, rebase or reset another person's branch.
3. **Target `main`.** No stacked pull requests by default. When a change
   depends on another that is still in review, put it in the same PR as a
   separate commit, or wait for the first to merge and rebase onto `main`. A PR
   based on another branch merges into *that branch*, and GitHub retargets it
   to `main` only when the base branch is deleted on merge, which a repository
   may not be set to do. It shows as "Merged" either way, so the work goes
   missing with no error.
4. **Give `gh` long text with `--body-file`, never `--body`.** An inline body
   is a shell string: an apostrophe, a backtick or a `>` inside it can close the
   quoting and leave the rest of the prose to run as commands. Write the text to
   a scratch file outside the repo and pass `--body-file <file>` to
   `gh issue create`, `gh issue comment`, `gh pr create` and `gh pr comment`.

Then, **on GitHub**:

- Add the `NEEDS TESTING` tag to the issue.
- Link the temporary branch to the issue under `Development` on the right side of
  the issue page, and **open a Pull Request**.
- **Assign a Reviewer and an Assignee.** The Reviewer and the previously assigned
  Tester can be the same person; they review the code in the PR and the issue
  itself.
- **For a `Bug`, post the bug doc as a comment on the issue.** See §3.

## 3. Bug documentation

Every issue of type `Bug` gets a short resolution write-up that states the root
cause, the change that fixed it, and how the fix was verified. The write-up does
not repeat the issue body, which already describes what the user saw and how to
reproduce it. It does not contain code either: the pull request contains the
diff, and the write-up links the pull request. Triage and tracking stay in GitHub
Issues per §1; the write-up complements the ticket and lives on it.

Write it from
[`docs/development/bug-doc-template.md`](docs/development/bug-doc-template.md), and
**post it as a comment on the GitHub issue**.

### Where the doc goes

```bash
cp docs/development/bug-doc-template.md /tmp/issue-<n>.md   # scratch file, outside the repo
# work it per the loop below, then:
gh issue comment <n> --body-file /tmp/issue-<n>.md
```

`<n>` is the **GitHub issue number**, and it is the only identifier a bug has.
Post the doc before requesting review, and edit that same comment as the fix
evolves. Keep the write-up in one comment so it stays readable. Status is the
issue's status, open or closed plus labels, so the doc carries no `Status:`
header of its own.

The commit carries **code only**. Nothing bug-specific is committed, and the PR
body still has to stand on its own for a reviewer who has not opened the issue.

### The doc loop

| # | Step | Action |
|---|------|--------|
| 1 | **REPRODUCE** | Confirm the bug first. If you cannot reproduce it, it stays open. |
| 2 | **DOC START** | `cp docs/development/bug-doc-template.md /tmp/issue-<n>.md` (`<n>` = the GitHub issue number), a scratch file **outside** the repo.<br>Fill **Root cause** (bullets) as you diagnose. |
| 3 | **FILL WHILE FIXING** | As you edit code, fill **Fix**. Write one bullet per change in plain language, describe what the regression test checks, and add the pull request link once the pull request is open. Do not include code or diffs, because the pull request contains them. |
| 4 | **VERIFY** | backend: `curl` the endpoint. Robot behaviour: on a test stand. {{UI-side bugs: where they are verified, for example in the web application repository}}. Fill **Verification** once the bug is actually gone. |
| 5 | **POST** | `gh issue comment <n> --body-file /tmp/issue-<n>.md`, before asking for review. Keep editing that comment as things change. |
| 6 | **CLOSE** | Once verified **live**, make sure the comment reflects the verified state, then close the issue, or let a `Fixes #<n>` commit close it on merge. |

### Rules (non-negotiable)

1. **No fix without a reproduction** (step 1). We do not fix ghosts.
2. **The bug must be gone after the fix**, verified by re-running the *same* repro
   steps. "Looks fine" does not count.
3. **Fill the doc while you fix.** The details of the root cause are easiest to
   record accurately while you work on the fix.
4. **Every doc must let a new engineer redo the test** without asking anyone.
5. **The doc lives on the issue.** One comment per bug, kept up to date. Nothing
   bug-specific is ever committed to the repo.
6. **Status is the issue's status**, open or closed plus labels. Two places to
   update means one goes stale.

### What every bug doc must contain

Copy [`docs/development/bug-doc-template.md`](docs/development/bug-doc-template.md)
and follow its inline guidance. The required sections are `Root cause`, `Fix`,
`Verification` and `Notes`.
[`docs/development/bug-doc-example.md`](docs/development/bug-doc-example.md)
shows a completed doc for an invented bug.

### Tooling reality (be honest about the gaps)

Say here what CI covers and what it leaves to a by-hand check. Typical entries:

- **CI here covers {{the API service}} only.** Its test suite runs on a PR, as
  described in {{the README or the CI document}}. The ROS workspace and anything
  hardware-facing are verified by hand (`curl`, or on a test stand) and the
  reviewer trusts that.
- **{{UI-side or other-repository bugs}} are verified in {{that repository}}.**
  Say what its CI covers. A fix that spans repositories needs an issue in each,
  cross-linked.
- {{WHETHER a red CI blocks the merge, and who decides if it does not.}}
- **Line numbers in docs become wrong when the code changes.** Cite the function
  or symbol name instead of the line number.

## 4. Review, test and close

The **Reviewer** reviews the code and the **Tester** tests the functionality. Once
everything works, the **Tester** will:

1. **Check for conflicts.** Either the **Developer (Assignee)** or the
   **Reviewer** resolves them before merging.
2. **Merge** the pull request to `main` once conflicts are resolved, then
   confirm it landed there:
   `git fetch && git merge-base --is-ancestor <commit> origin/main` says yes or
   no; the purple "Merged" badge does not.
3. Leave a comment and close the issue.
   > The issue is **closed automatically** once the commits are **merged into
   > main**, if a commit contains one of the closing
   > [keywords](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests).
4. Ask the **Developer (Assignee)** to delete the merged branch.

## 5. Pulling the latest main into your working branch

If you are in the middle of changes on your temp branch and need the newest
`main`, do not just `git pull` on your branch.

- Step 1: save your work in progress. If you have uncommitted changes, either
  commit them or stash them:

  ```bash
  # Option A: commit what you have
  git add <changed_files>
  git commit -m "<type>: WIP <short description>"

  # Option B: stash it temporarily (if not ready to commit)
  git stash
  # then `git stash pop` later in Step 4
  ```

- Step 2: update your local `main`.

  ```bash
  git fetch origin
  ```

- Step 3: bring `main` into your branch. Make sure you are on your temp branch,
  then:

  ```bash
  # Creates a merge commit (simpler, keeps original commit order):
  git merge origin/main

  # Or prefer a fast-forward when your branch has no new commits yet
  # (just catching up, no merge commit will be generated):
  git merge --ff-only origin/main

  # Or rebase: replays your commits on top of the latest main (cleaner history):
  git rebase origin/main
  ```

  After a **clean merge**, `git push` updates the remote branch. Only a
  **`rebase`** rewrites history, and only then do you need
  `git push --force-with-lease` (never on a branch others share).

  > `git rebase` gives a linear history at the cost of rewriting your commits, so
  > avoid it on branches others are already sharing. `git merge` is safer if
  > anyone else needs to pull your branch.

- Step 4: if you stashed, restore your changes.

  ```bash
  git stash pop
  ```

- Step 5: resolve any conflicts. Edit the affected files, then:

  ```bash
  git add <resolved_files>
  # If you used rebase: `git rebase --continue`
  # Continue normally (commit, push, ...)
  ```

## 6. Versioning

Adapt or delete this section.

This repository has no version file. A release tags it with the same
`vMAJOR.MINOR.PATCH` as {{the other repositories}}, taken from the version in
{{the repository that owns the version}}. All of them are tagged together, and a
published tag is never moved or reused. The procedure is in
{{LINK to the release document}}.

**Which commit a robot runs** is reported by the API as `build`
({{WHERE, for example `GET /api/system/info` and the startup log line}}). The
stamp is `git describe --tags --always --dirty` of the checkout, read once when
the service starts ({{LINK to the module that reads it}}):

| Stamp | Meaning |
| --- | --- |
| `v0.1.1` | The tagged release commit |
| `v0.1.1-3-gabc1234` | Three commits after `v0.1.1`, at commit `abc1234` |
| `abc1234` | No tag is reachable, as in a shallow clone |
| `...-dirty` | Tracked files had uncommitted edits when the service started |
| `unknown` | git could not read the checkout |

Nothing is edited to maintain it, so an ordinary change and a release need no
version edit in this repository. Do not add a hand-written version in its
place. A version number inside the application framework (for example a FastAPI
app's own `version`) does not follow the tag. The stamp does not cover build
output that is made separately, such as a ROS workspace's `install/`, which can
be older than the checkout; {{the stale-check script}} reports that.
