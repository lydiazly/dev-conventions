<!--
HOW TO USE
- Write this comment in a scratch file outside the repository, then post it on the
  GitHub issue with `gh issue comment <n> --body-file <file>`. CONTRIBUTING.md §3
  describes the procedure.
- Do not repeat the issue body. The issue body already contains the description,
  the steps to reproduce, and the expected and actual behaviour. This comment
  records the root cause, the fix and the verification.
- Do not paste code or diffs. The pull request contains them, so link the pull
  request instead.
- Do not add a status line. The open or closed state of the issue and its labels
  are the status.
- Keep each section short.
- Refer to code by function or symbol name, not by line number. Line numbers
  become wrong when the code changes.
- For a bug that is not fixed yet, rename "Fix" to "Planned fix" and
  "Verification" to "Verification plan".
- Replace each [bracketed placeholder] with your text. Keep all four headings, and
  delete the placeholder bullets that do not apply.
-->

## Root cause
- [Why the bug happens, in plain language. A new engineer must understand it without reading the code.]
- [Where the bug is: the component and the function or symbol.]

## Fix
Fixed in #[PR number].
- [One change per bullet, in plain language.]
- [The regression test that was added: what it does and what it checks.]

## Verification
- [ ] [The steps to reproduce from the issue, run again after the fix, and the result.]
- [ ] [The regression test fails without the fix and passes with it.]
- [ ] [Any other check and its result, for example in a browser or on a test stand.]

## Notes
- [Risk: what else the change affects, and what to monitor after deployment.]
- [Deployment or migration steps, if any.]
- [Follow-up work or related defects, each with its own issue number (#[number]).]
