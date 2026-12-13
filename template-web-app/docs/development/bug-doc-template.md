<!--
HOW TO USE
- Fill this out in a scratch file OUTSIDE the repo, then post it as a COMMENT on the
  GitHub issue (`gh issue comment <n> --body-file <file>`). See CONTRIBUTING.md §3.
- No status header: the issue's open/closed state and labels are the status.
- Keep it SHORT. Prose = essentials only; details go as Notes bullets.
- "## Data pipeline" is REQUIRED in every doc, even when the bug touches one layer.
  Show the relevant data/control path across layers, box where the issue is (█), and
  mark where the fix was applied. For a bug in one layer the path may be short, but it
  still shows what worked (░) vs where the gap was (█).
- In "Files & connections": mark █ changed / ░ pass-through (involved but untouched),
  and annotate 3rd-party components. Line numbers are a snapshot; cite a symbol name
  if you'd rather not have them drift.
- Define the layers once for the project (see the legend at the bottom) and keep
  that legend identical in every doc.
-->

## Problem
<1-2 sentences: what's wrong, what the user sees.>

## Root cause
- <plain-English bullet: WHY it happens; a new engineer should get it without reading code>
- <one more bullet if needed; keep each short>

## Fix
- <what was done, one bullet per distinct change>
- <(for open bugs, rename this "## Planned fix" and bullet the proposed steps)>

## Data pipeline
<!-- REQUIRED in every doc. Show the relevant data/control path across layers,
     box the issue (█) and mark where the fix landed. Short is fine for a
     single-layer bug. -->
```
L<top>  <file>            <what it does / format it emits>
     ▼  <topic / channel>   <payload format>
L<n>    <component>       ░ / █
     ▼
L<n>    <file>            ░ / █
     ▼
L<n>    <file>            █ THE BUG WAS HERE   (box the failure point)
     ▼  <event>       <payload>
L<bottom> <file>          <what the user sees>
```

## Files & connections
`█ changed` = edited for this fix &nbsp;·&nbsp; `░ pass-through` = already worked, untouched

| Layer | File / component | Function | Input | Output | Changed (lines @ fix) |
|-------|------------------|----------|-------|--------|-----------------------|
| L? | `path` | <what this file does> | <in> | <out> | █ <lines> / ░ n/a |

## Code changes
Document **every** changed file (not just the crux), grouped by file, as `diff` / before→after
blocks. For additions, before = "(new)". Pull the real code from the files, never invent a
fake "before". For bugs fixed before git history existed, show the actual current code of the
change (annotate "before not in git history").
**`<file>` (L?)**: <what changed>:
```diff
- <before>
+ <after>
```
<!-- open bugs: show the PROPOSED change labelled "proposed, not yet applied", or omit -->

## Verification
<How it was confirmed the bug is gone. (For open bugs, rename "## Verification plan": how it WILL be tested.)>

## Notes
- <gotchas, follow-ups, deploy quirks>

---
**Layers:** {{LAYER_LEGEND, for example L1 = UI · L2 = backend · L3 = device API · L4 = middleware · L5 = hardware}}
_Line numbers are as of the fix commit and may drift as code changes._
